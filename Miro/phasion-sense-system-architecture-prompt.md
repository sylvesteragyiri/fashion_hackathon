# Phasion Sense System Architecture Prompt

Use this prompt inside Miro AI to generate a clean system architecture diagram.

## Prompt

Create a system architecture diagram for `Phasion Sense`, a premium contemporary fashion e-commerce platform built for a hackathon.

Required business capabilities:

- inventory display
- campaign display
- product details
- WhatsApp checkout
- AI virtual try-on

Technology direction:

- frontend web app
- provided backend hackathon API
- optional internal adapter routes
- AI try-on integration with `FASHN tryon-v1.6`

Show these architectural parts:

Frontend:
- homepage
- product listing
- product details
- try-on page or modal
- checkout handoff page

Backend integration:
- inventory endpoint integration
- campaign endpoint integration
- product detail integration
- WhatsApp checkout integration
- try-on orchestration route

External services:
- provided hackathon API
- FASHN tryon-v1.6

Show data flowing between:

- frontend and provided API
- frontend and try-on adapter route
- try-on adapter route and FASHN
- frontend and WhatsApp checkout flow

Keep the architecture business-readable and presentation-ready.
