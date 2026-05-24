# CONEXO

CONEXO is a social media project forked from the StudyFlow codebase into its own separate folder. This version keeps the social features from the original app and starts removing planner-first surfaces.

## Current Focus

- Social home dashboard
- People search, followers, and following
- One-to-one messages, calls, notes, reactions, replies, and animated chat list media
- Animated profile photo and banner support through Cloudinary
- Avatar decorations and NexoCoin rewards
- Verified creator tools: admin dashboard, support inbox, and audit logs
- CON AI powered by Groq

## Environment

Use the same style of Flask environment variables as the original app:

- `SECRET_KEY`
- `GROQ_API_KEY`
- `TURSO_DB_URL`
- `TURSO_DB_TOKEN`
- `CLOUDINARY_CLOUD_NAME`
- `CLOUDINARY_API_KEY`
- `CLOUDINARY_API_SECRET`
- `ABLY_API_KEY`

The copied legacy planner routes are still present internally while CONEXO is being carved into a social-first app, but the main navigation and core pages now point to the social experience.
