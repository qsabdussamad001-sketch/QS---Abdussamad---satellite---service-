QS ABDUSSAMAD SATELLITE SERVICES — VERSION 7

New feature: Customer Booking Status Tracking.
Customers receive a unique Booking Reference after submitting a booking. They can open Track Booking and enter that reference plus the same phone number used on the booking to see Pending, Confirmed, Declined, or Completed.

SETUP:
1. Extract this ZIP.
2. Open SETUP_v7_SQL.txt and run its SQL in the same Supabase project's SQL Editor.
3. Open index.html using Chrome. Use the same saved Supabase project URL and Publishable Key already configured in your browser.
4. Test by submitting a NEW booking, saving its reference, then update its status in Owner Dashboard and check it in Track Booking.

Existing bookings from before v7 have no booking reference and cannot be tracked using this feature. Do not share your Supabase password or secret/service_role key.
WhatsApp still opens a prefilled message; the customer must tap Send. Status tracking is in-app, not automatic WhatsApp notification.
