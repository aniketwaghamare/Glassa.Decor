GLASSA DECOR | FULL-STACK BOOKING WEBSITE

REQUIREMENTS: Node.js 24 or newer. No npm install required.

RUN LOCALLY:
  node server.js
  Open http://localhost:3000

BOOKINGS:
- The consultation wizard collects service, property, location, budget, date, time, contact details and consent.
- The Node.js backend validates inputs and saves booking requests to a local SQLite database (bookings.sqlite).
- Availability excludes Sundays, past dates/times and already reserved slots. Default slots: 10:00, 11:00, 12:00, 14:00, 15:00, 16:00, 17:00 IST.
- New bookings are PENDING until the team manually confirms them. The system does NOT send SMS or emails or take payments.
- Booking data persists on the host disk. Back up bookings.sqlite regularly.

ADMIN API (SET A STRONG SECRET BEFORE RUNNING):
  ADMIN_TOKEN=your_long_random_secret node server.js
  GET /api/admin/bookings with Authorization: Bearer your_long_random_secret
  POST /api/admin/status with JSON {"reference":"GD-XXXXXXXXXX","status":"confirmed"} or "cancelled" or "pending", same bearer token.
- Protect the admin token and never put it in frontend code. No public admin panel is included.

BEFORE PUBLIC LAUNCH:
1. Deploy on a Node.js host with persistent disk (not static-only Netlify Drop). Configure HTTPS, backups, monitoring, and a strong ADMIN_TOKEN.
2. Add verified Glassa Decor phone, email, WhatsApp, address, social profiles and privacy policy.
3. Replace illustrative Unsplash photos with licensed originals. The video uses a third-party stock URL and may not load; replace with a verified licensed video hosted on your CDN.
4. Integrate transactional email/SMS (e.g., Resend/Twilio) and explicit confirmation workflow if required.
5. Configure business availability, holidays, appointment durations, and cancellation policy.
6. Before collecting live customer data, arrange privacy notice, retention rules, access controls and appropriate consent.
7. The website is inspired by the premium structure of EXE Interior, but does not copy its content, branding or assets.
