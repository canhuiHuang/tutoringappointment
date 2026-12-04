## Hours
Tutoring appointments are offered at the dates and times published by each tutor.
There is no fixed center-wide opening schedule. Use the live availability calendar
to find future times. Dates and times use the application's server-local timezone.

## Services
Sample subjects are Calculus, Algebra, Java Programming, OOP, and Physics.
Tutors can have multiple services. Each slot belongs to one service and its length
must match that service's configured duration. The live calendar is authoritative
for current tutors, durations, and availability.

## Booking
Customers must log in to book. Only available slots whose start time is in the
future can be booked. A slot can have only one non-cancelled appointment.
The assistant presents a summary and requires confirmation before saving a booking.
If another student takes the slot before confirmation, choose another available slot.

## Cancellation
Customers can cancel only their own future appointments. Cancellation is not allowed
once the appointment has started. Cancelling releases the slot and keeps the cancelled
appointment in history. No cancellation fee is implemented in this project.
The assistant requires confirmation before cancelling an appointment.

## Provider rules
Providers can create future availability for their own services. Slot duration must
match the selected service. They can remove only their own available slots and cannot
remove a booked slot. Providers can view appointments booked with them.

## Notifications and reminders
Booking and cancellation confirmations use a mock notification service. It stores
messages instead of sending real email or SMS. Notification failure does not undo
an appointment. When enabled, the AI reminder agent scans booked appointments starting
within the next 24 hours. Reminders are best-effort and do not change appointments.

## Privacy and support
Customers can manage their own appointments. Tutors can view appointments booked
with them. The assistant acts as the logged-in customer. This project does not define
tutoring prices, a physical room, refund rules, or academic credit rules. For questions
not covered here, ask the project administrator instead of inventing an answer.
