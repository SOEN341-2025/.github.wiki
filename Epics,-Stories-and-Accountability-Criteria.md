### SPRINT EPICS, STORIES and ACCOUNTABILITY CRITERIA:
## Epic Story 1) 
As a student,
I want to claim a digital ticket with a unique QR code for an event,
so that I can easily attend and my ticket can be verified at the event.

Acceptance Criteria:
Students can view ticket types (free or paid) when selecting an event.
Students can successfully claim a ticket (mock purchase if paid).
The system generates a unique QR code per ticket.
Students can view and download the ticket in their event dashboard.
Ticket status updates capacity for the event in real time.

# Story 1.1: Event Discovery
As a student,
I want to browse and search for events with filters,
so that I can quickly find events that match my interests.

Acceptance Criteria:
The search bar allows keyword search.
Filters include date, category, and hosting organization.
Results update dynamically when filters are applied.
Students can view event details (title, description, date/time, location).

# Story 1.2: Save Events to Calendar
As a student,
I want to save an event to my personal calendar,
so that I can keep track of events I plan to attend.

Acceptance Criteria:
Students can click “Save to Calendar” from the event details page.
Events are added to their in-platform personal calendar.
Option to export to external calendars (Google, Outlook).
Saved events are accessible in a “My Events” section.

# Story 1.3: Claim Tickets
As a student,
I want to claim a ticket (free or paid),
so that I can secure my spot at the event.

Acceptance Criteria:
Ticket claiming button available on the event page.
Supports both free tickets and mock-paid tickets.
Ticket capacity decreases in real time.
Confirmation message shown after successful claim.

# Story 1.4: Digital Ticket with QR Code
As a student,
I want to receive a unique digital ticket with a QR code,
so that I can present it at the event for entry.

Acceptance Criteria:
The system generates a unique QR code per ticket.
Students can view/download the ticket in “My Tickets.”
QR code can be scanned at entry by organizer tools.
Ticket status updates automatically after scan.

## Epic Story 2)  - ORGANIZER
As an event organizer,
I want to list my events and export current proposed attendee list in CSV format,
so that I can manage attendance records and follow up with participants.

Acceptance Criteria:
Organizers can access an “Attendee List” option from the event dashboard.
Export produces a CSV file with student name, email, ticket ID, and attendance status.
File downloads successfully in standard CSV format readable by Excel/Google Sheets.
Data reflects real-time ticketing and check-in updates.

# Story 2.1: Event Creation
As an organizer,
I want to create a new event by entering details,
so that students can see and register for my event.

Acceptance Criteria:
The organizer can input title, description, date/time, location.
Organizers can set ticket capacity and type (free or paid).
Draft events can be saved before publishing.
Published events become visible to students immediately.

# Story 2.2: Event Dashboard Analytics
As an organizer,
I want to view analytics for my events,
so that I can track attendance and engagement.

Acceptance Criteria:
Dashboard displays total tickets issued, attendance rate, and remaining capacity.
Stats update in near-real time.
Organizers can select a specific event to view detailed analytics.
Charts and tables visualize the data.

# Story 2.3: Export Attendee List
As an organizer,
I want to export my attendee list in CSV format,
so that I can manage attendance records and follow up with participants.

Acceptance Criteria:
Export option available from the event dashboard.
CSV includes name, email, ticket ID, and attendance status.
File downloads successfully and is compatible with Excel/Google Sheets.
Export reflects the most recent data.


# Story 2.4: Ticket Validation with QR Scanner
As an organizer,
I want to validate tickets by scanning QR codes,
so that I can ensure only registered students attend my event.

Acceptance Criteria:
The organizer can upload a QR code image file for scanning.
The system checks ticket validity in real time.
Valid tickets are marked as “checked in.”
Invalid or duplicate tickets trigger a warning message.

## Epic Story 3) 
As an administrator,
I want to approve organizer accounts and moderate event listings,
so that I can ensure all events on the platform comply with university policies.

Acceptance Criteria:
Administrators can view pending organizer account requests in the dashboard.
Administrators can approve or reject organizer accounts with a single action.
Administrators can flag, edit, or remove event listings that violate policy.
Approved events appear immediately in the student-facing event discovery feed.
System logs all Administrator actions (approvals, rejections, removals) for auditing.

# Story 3.1: Approve Organizer Accounts
As an administrator,
I want to approve or reject organizer account requests,
so that only verified organizers can publish events on the platform.

Acceptance Criteria:
Pending organizer requests appear in the dashboard.
Admin can approve or reject with one click.
Approved organizers receive an automatic confirmation email.
Rejected requests are logged with reason for audit.

# Story 3.2: Moderate Event Listings
As an administrator,
I want to review and moderate submitted event listings,
so that all events comply with university policy.
Acceptance Criteria:
Admin can view all newly submitted event listings before publication.
Admin can approve, edit, or remove events.
Moderated actions update the event’s status in real time (visible or hidden to students).
All moderation actions are logged.

# Story 3.3: Platform Analytics
As an administrator,
I want to view platform-wide analytics (events, tickets, participation trends),
so that I can track engagement and platform health.

Acceptance Criteria:
Dashboard shows total number of events, tickets issued, and attendance rates.
Trends can be viewed by time range (weekly, monthly, yearly).
Data updates in near-real time.
Admin can export analytics in CSV format.

# Story 3.4: Manage Organizations and Roles
As an administrator,
I want to manage organizations and assign user roles,
so that event organizers and staff have the correct permissions.

Acceptance Criteria:
Admin can create, edit, or deactivate organizations.
Admin can assign roles (organizer, co-organizer, staff) within organizations.
Changes take effect immediately on user permissions.
Role history and changes are logged for accountability.
