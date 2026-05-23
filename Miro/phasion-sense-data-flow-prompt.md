# Phasion Sense Data Flow Prompt

Use this prompt inside Miro AI to generate a clean API and data-flow diagram.

## Prompt

Create a data-flow diagram for `Phasion Sense`, a premium fashion e-commerce web application.

The app must use backend integrations for:

- inventory
- campaigns
- product detail retrieval
- WhatsApp checkout

The app also includes AI try-on using `FASHN tryon-v1.6`.

Show these flows:

1. Inventory Flow
- frontend requests products
- backend or adapter fetches from provided API
- normalized product data returns to frontend

2. Campaign Flow
- frontend requests campaigns
- backend or adapter fetches from provided API
- campaigns render on homepage or campaign page

3. Product Detail Flow
- frontend requests selected product details
- backend returns normalized data

4. Try-On Flow
- frontend sends product selection and uploaded image
- backend prepares request
- backend calls FASHN
- generated result returns to frontend

5. WhatsApp Checkout Flow
- frontend sends checkout summary
- backend prepares WhatsApp handoff
- user continues to WhatsApp checkout

Make the diagram simple, clear, and suitable for a hackathon presentation.
