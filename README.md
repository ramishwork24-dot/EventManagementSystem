# Event Hub

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.x-092E20?style=for-the-badge&logo=django&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

> **A full-stack event management and ticketing platform engineered for transactional integrity, race-condition-free inventory control, and a bespoke tactile editorial UI.**

---

## Overview

**Event Hub** bridges the gap between event organizers and attendees through a streamlined, end-to-end reservation workflow. Organizers can publish events with custom banners and multi-tier ticket pricing, while attendees can browse upcoming gatherings, reserve multiple ticket tiers in a single checkout, and track approval statuses through itemized digital receipts.

Built with **Django** and **vanilla CSS**, the application emphasizes backend data safety—using atomic database transactions and row-level locking to prevent overselling—paired with a responsive, print-inspired ticket-stub aesthetic.

## Core Engineering & Architectural Highlights

Event Hub is designed around data integrity, multi-user safety, and predictable state transitions across event creation, ticket purchasing, and booking management.

### 1. Race-Condition-Free Ticket Checkout (`select_for_update` + `transaction.atomic`)
When multiple users book limited tickets concurrently, naive read-then-deduct logic can cause overselling. `BookingCreateView` wraps the order flow inside `transaction.atomic()` and locks target `Ticket` rows at the database level via `select_for_update()` before verifying stock, creating `BookingItem` records, and deducting `quantity_available`.

```Python
with transaction.atomic():
                #Begin atomic transaction block
                ticket_ids = [ticket.id for ticket, _ in selected_tickets]
                #Lock target Ticket rows in DB using select_for_update()
                locked_tickets_qs = Ticket.objects.select_for_update().filter(id__in=ticket_ids)
                locked_tickets = {t.id: t for t in locked_tickets_qs}
                #Strict inventory check against fresh, locked DB records
                for ticket, qty_requested in selected_tickets:
                    db_ticket = locked_tickets[ticket.id]
                    if db_ticket.quantity_available < qty_requested:
                        raise ValueError(f"Sorry, only {db_ticket.quantity_available} tickets left for {db_ticket.tier_name}.")
```

### 2. Strict Inventory Guardrails
During event updates (`EventUpdateView`), inventory validation checks historical sales (`get_tickets_sold_count()`) and prevents organizers from reducing ticket inventory below already-sold quantities or invalid negative thresholds.

```Python
for ticket_form in ticket_formset.forms:
                if ticket_form.cleaned_data and not ticket_form.cleaned_data.get('DELETE'):
                    ticket_instance = ticket_form.instance
                    if ticket_instance.pk:
                        tickets_sold = ticket_instance.get_tickets_sold_count()
                        new_available = ticket_form.cleaned_data.get('quantity_available')
                        if new_available < 0:
                            ticket_form.add_error(
                                'quantity_available',
                                f"Cannot reduce inventory below 0. ({tickets_sold} already sold).",
                            )
                            return self.form_invalid(form)
                        
            with transaction.atomic():
                self.object = form.save()
                ticket_formset.save()
            return redirect(self.get_success_url())
        else:
            return self.form_invalid(form)
```

### 3. Dynamic Formsets
Organizers can add, edit, or delete multiple ticket tiers (`TicketFormSet`) directly inline during event creation and editing via Django inline formsets, validated and committed atomically alongside the parent `Event` record.

```Python
TicketFormSet = forms.inlineformset_factory(
    Event, Ticket,
    fields=['tier_name', 'price', 'quantity_available'],
    extra=1,
    can_delete=True,
    min_num=1,
    validate_min=True
)
```

### 4. Inventory Restoration on Booking Cancellation
When an organizer cancels a booking (`BookingCancelView`), the view guards against duplicate cancellations, updates the booking status to `CANCELLED`, and atomically restores `quantity_available` on each locked `Ticket` row so unsold capacity returns to the pool cleanly.
```Python
with transaction.atomic():
            booking.status = Booking.Status.CANCELLED
            booking.save()

            for item in booking.items.select_related('ticket'):
                ticket = Ticket.objects.select_for_update().get(pk=item.ticket_id)
                ticket.quantity_available += item.quantity
                ticket.save()
            messages.success(request, f'Booking #{booking.id} has been cancelled')
```
### 5. Domain & Form Validation Guardrails
- **Model-level timing enforcement:** `Event.clean()` / `Event.save()` ensures `end_time` is strictly after `start_time`.
- **Dynamic tier checkout validation:** `BookingForm` generates quantity inputs dynamically per ticket tier, enforces per-tier stock limits and overall event `capacity`, and requires at least one selected ticket.
- **Unique tier naming per event:** `Ticket` enforces a `UniqueConstraint` on `['event', 'tier_name']` so duplicate tier names do not collide within the same event.

## Tech Stack & Design System

### Backend & Data Layer
- **Language & Framework:** Python 3.x, Django 5.x (Class-Based Views, ModelForms, Inline Formsets, ORM transactions, and row-level locking)
- **Database:** SQLite (local development) / PostgreSQL
- **Media Handling:** Pillow (`ImageField` for custom event banners)

### Frontend & UI Styling
- **Markup & Templating:** HTML5, Django Template Language (DTL)
- **Styling:** Custom vanilla CSS (responsive layouts, `clip-path`, and pseudo-elements for ticket-stub and stamp-inspired visuals)
- **Design Direction:** "Tactile Editorial" aesthetic centered on blue color palettes (`#2563eb` accents and gradients), structured ticket receipts, and clear typographic hierarchy

## Key Features & User Flows

### Attendee Workflows
- **Upcoming Event Discovery:** Browse paginated upcoming events sorted chronologically by start time with custom event banners, venue details, and schedules.
- **Event Details & Multi-Tier Checkout:** Inspect event specifics and select quantities across multiple ticket tiers in a single booking flow with real-time stock and capacity validation.
- **Booking Receipts & History:** View an itemized booking confirmation receipt immediately after checkout and track past and current reservations—including approval statuses (`Pending`, `Confirmed`, `Cancelled`)—in booking history.

### Organizer Workflows
- **Event Creation & Editing:** Publish new events with optional banner uploads and inline ticket tiers, or update existing events while protecting already-sold ticket counts (`EventUpdateView` restricts edits to the event owner).
- **Organizer Dashboard & Booking Moderation:** Manage owned events and review incoming bookings, approving reservations or cancelling them with automatic ticket inventory restoration (`BookingApproveView` and `BookingCancelView` restrict actions to the event organizer).

### Authentication & Account Access
- **Sign Up, Login & Logout:** Supports new user registration (`SignUpView`), session sign-in (`UserLoginView`), and sign-out (`UserLogoutView`), with `LoginRequiredMixin` protecting event creation/editing, checkout, receipts, booking history, and dashboard actions.

## Project Structure

```text
EventHub/
├── event/
│   ├── migrations/
|   ├── tests/
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── event_engine/
├── static/
├── media/
├── Screenshots/
├── templates/
│   ├── accounts/
|   ├── event/
│   └── base.html
├── manage.py
└── README.md
```

## Getting Started & Local Installation

1. **Clone the repository and enter the project directory**
   ```bash
   git clone git@github.com:ramishwork24-dot/EventManagementSystem.git
   cd EventHub
   ```
2. **Create and activate a virtual environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
4. **Apply database migrations**
   ```bash
   python manage.py migrate
   ```
5. **Run the development server**
   ```bash
   python manage.py runserver
   ```
## Development & AI Collaboration
In the interest of transparency, **Google Gemini** was used as a development assistant during the creation of this project. All system architecture, database schema design, backend logic (`models.py`, `views.py`, `forms.py`, `urls.py`), and frontend template integration were written and implemented by me, while Gemini assisted with:
- Reviewing edge cases around concurrency control (select_for_update), atomic transactions, and inventory validation
- Troubleshooting CSS layout techniques (clip-path and pseudo-element styling) and responsive refinements
- Generating placeholder graphic assets (such as sample event banners and corner accents) and structuring project documentation
This was my first project and I learned a lot of things in a short time by using Gemini. However, it is only fair and honest to disclose that AI was used in the development of this software.

## Screenshots
![Homepage](Screenshots/HomePage.png)
![Booking Confirmation](Screenshots/showcase1.png)
![Details Page](Screenshots/showcase2.png)
