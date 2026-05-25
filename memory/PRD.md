# Celesta Glow - E-commerce Project

## Original Problem Statement
Clone https://github.com/sta-rgbj/ecom-new.git and build it as fast as possible.
Reference design: prelauch.celestaglow.com

## User Choices
- Match design/look exactly (matched - design comes from cloned repo)
- Just clone, install dependencies & get it running locally
- Default tech stack (FastAPI + React + MongoDB - matches the repo)

## Architecture
- **Backend**: FastAPI (Python 3.11) on port 8001, Motor (async MongoDB driver)
- **Frontend**: React 19 + CRACO + Tailwind CSS + Radix UI on port 3000
- **DB**: MongoDB (local)
- **Services**: Razorpay, Cloudinary, Delhivery, WhatsApp, SendGrid, Emergent LLM integrations

## What's Implemented (cloned from upstream repo)
- Full e-commerce flow: products, cart, checkout, orders, payments (Razorpay)
- Admin dashboard, employee management, bulk import
- Push notifications, broadcast notifications
- Blog system with auto-generation
- Referral & coupon system
- Pincode / shipping integration (Delhivery)
- AI skin analysis, consultation routes
- Reviews, FAQs, routines, landing pages
- Multi-niche: Anti-Aging, Skincare, Cosmetics
- Indian locale (₹, hindi i18n)

## Setup Completed (May 25, 2026)
- Cloned repo from GitHub
- Installed Python deps via `pip install -r requirements.txt`
- Installed Node deps via `yarn install`
- Backend & frontend running via supervisor
- Homepage loads successfully matching prelauch.celestaglow.com design

## Configuration Notes
- 3rd party API keys (Razorpay, Cloudinary, Delhivery, SMTP) NOT configured — payment/shipping/email features will degrade gracefully
- Admin password defaults to `celestaglow2024` (env var `ADMIN_PASSWORD`)

## Next Action Items (P1)
- Configure Razorpay test keys for payments (if needed)
- Configure Cloudinary for image uploads
- Configure SMTP/SendGrid for order emails

## Future / Backlog
- Production deployment
- Add monitoring/error tracking
