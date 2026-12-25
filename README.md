# StageVerse

StageVerse is a Salesforce-based live-event ticketing prototype. It is designed around
the complete booking journey: event and seat setup, seat selection, booking confirmation,
automated customer communications, role-based access, and sales analytics.

This repository contains the StageVerse project documentation. The Salesforce implementation
is built and tested in a Developer Edition org using Lightning Experience.

## Features

- Custom Salesforce data model for venues, seats, events, price tiers, bookings, and tickets
- Seat-category and dynamic-price support
- Lightning Web Component seat map with available, held, booked, and selected states
- Five-step booking wizard for event, seat, customer, payment, and confirmation
- Simulated payment workflow
- Double-booking prevention with Apex locking and database transactions
- Real-time seat availability updates through Salesforce Platform Events
- Confirmation, reminder, cancellation/refund, and reschedule email automation
- Role-based profiles, permission sets, sharing rules, and field-level security
- Executive dashboards for revenue, occupancy, booking trends, and check-in activity

## Architecture

The prototype uses the Salesforce platform and Lightning Experience:

| Area | Salesforce technology |
| --- | --- |
| Data model | Custom objects and custom fields |
| User interface | Lightning Web Components and Lightning App Builder |
| Server-side booking | Apex controller with `FOR UPDATE`, savepoints, and bulk-safe patterns |
| Concurrency updates | Platform Event `Seat_Status_Update__e` and `lightning/empApi` |
| Automation | Record-triggered Flows and email templates |
| Security | Profiles, permission sets, sharing settings, and field-level security |
| Reporting | Salesforce reports and Lightning dashboards |

## Core objects

The implementation plan uses the following Salesforce objects:

- `Venue__c`
- `Seat__c`
- `Event__c`
- `Price_Tier__c`
- `Booking__c`
- `Ticket__c`

The standard `Contact` object represents a customer.

## Booking flow

1. Select an event.
2. Select one or more available seats.
3. Enter customer name, email, and phone.
4. Review the event, seats, and calculated total.
5. Confirm the simulated payment and receive a booking reference.

UI seat selection is temporary. The server must recheck availability and create the booking
within one transaction before confirming it.

## Milestones

### M1: Data model and security

- Define custom objects, relationships, fields, validations, and roll-up summaries
- Prevent double booking with a unique ticket key and before-save Flow
- Configure profiles, permission sets, organization-wide defaults, sharing, and field security

### M2: Seat map and booking flows

- Build the `stageVerseSeatMap` Lightning Web Component
- Build the `bookingWizard` Lightning Web Component
- Support responsive seat rendering, selection, totals, navigation, validation, and payment simulation

### M3: Apex locking and email automation

- Lock selected event seats with Apex
- Publish seat-status Platform Events after commit
- Create record-triggered email flows and merge-field templates
- Add positive, concurrency, and negative test coverage

### M4: Dashboards and final integration

- Add executive KPIs and reports
- Configure event, venue, and date dashboard filters
- Integrate seat selection, booking, Platform Events, email, security, and analytics
- Complete end-to-end and user acceptance testing

## Repository contents

- [StageVerse.pdf](./StageVerse.pdf) - StageVerse implementation plan and milestone documentation
- [StageVerseproject.docx](./StageVerseproject.docx) - Project implementation plan
- [StageVerse Lightning App/StageVerse.pdf](./StageVerse%20Lightning%20App/StageVerse.pdf) - Lightning app implementation documentation

## Salesforce setup

The implementation is intended for a Salesforce Developer Edition org.

1. Open Salesforce **Setup** and create the StageVerse custom objects and relationships.
2. Configure the global seat-category values and custom fields.
3. Configure profiles, permission sets, sharing settings, and field-level security.
4. Create the Lightning seat-map and booking-wizard components.
5. Implement the Apex booking controller and seat-status Platform Event.
6. Configure confirmation, reminder, cancellation, and reschedule email templates and Flows.
7. Create the reports and **StageVerse Executive Dashboard** in Lightning Experience.
8. Add test users for Administrator, Event Organizer, and Customer roles.

Exact setup steps and test scenarios are documented in the [PDF](./StageVerse.pdf) and
[DOCX](./StageVerseproject.docx) files in this repository.

## Testing

The project plan calls for:

- Apex unit tests for successful booking and rejection of sold or mismatched seats
- Apex test coverage of at least 75 percent
- Two-session concurrency testing for the same seat
- Positive and negative Flow tests
- Customer confirmation, reminder, cancellation, and reschedule email checks
- End-to-end booking tests across two browser sessions
- Profile, permission set, sharing, and field-level-security validation
- Lightning dashboard and report verification

## Current limitations

- The payment step is a prototype stub. It does not connect to a live payment provider.
- The repository documentation confirms simulated payment success, but does not confirm a
  live payment gateway or persistent booking creation outside the documented Salesforce setup.
- Salesforce configuration and compiled Lightning/Apex source are not stored in this repository.
- A live Salesforce org and sample records are required for end-to-end testing.
