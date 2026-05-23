# Phasion Sense Backend Plan

## Goal

Design a backend integration plan for `Phasion Sense` that satisfies the hackathon rules and supports a believable premium e-commerce flow.

The backend must clearly support:

- inventory fetching
- campaign fetching
- product detail data
- WhatsApp checkout handoff
- AI try-on integration

## Backend Priorities

- clear integration with the provided hackathon API
- clean data flow
- reliable inventory display
- correct campaign rendering
- correct WhatsApp checkout behavior
- optional AI try-on orchestration

## Required Backend Capabilities

### Inventory Management

The system must:

- fetch products from the provided API
- expose product data to the frontend
- support product listing and detail views
- handle images provided by the API resources

### Campaign Management

The system must:

- fetch active campaigns or promotions
- expose them to the homepage and campaign surfaces
- map campaigns to related products if applicable

### WhatsApp Checkout

The system must:

- gather selected product and order details
- prepare a WhatsApp-friendly checkout handoff
- ensure the flow is clearly connected to backend data

### AI Try-On Integration

This is the differentiator, not the official requirement.

The system should:

- accept a selected product
- accept an uploaded portrait image
- send the garment and photo to `FASHN tryon-v1.6`
- return a generated try-on result

## Suggested Backend Shape

### Core Data Sources

- hackathon inventory API
- hackathon campaigns API
- hackathon checkout or WhatsApp-related API flow
- `FASHN tryon-v1.6` for try-on generation

### Suggested Internal Routes

- `GET /api/products`
- `GET /api/products/[id]`
- `GET /api/campaigns`
- `POST /api/checkout/whatsapp`
- `POST /api/try-on`

These can act as adapters between the frontend and the provided external services.

## Data Flow

### Inventory Flow

1. frontend requests products
2. backend fetches inventory from provided API
3. backend normalizes the data
4. frontend renders products

### Campaign Flow

1. frontend requests campaigns
2. backend fetches active campaigns from provided API
3. backend normalizes the campaign structure
4. frontend renders the promotion surfaces

### Product Detail Flow

1. user opens a product page
2. frontend requests product detail
3. backend fetches and normalizes the product data
4. frontend renders the page

### Try-On Flow

1. user selects a product
2. user uploads portrait photo
3. frontend posts product and image to backend
4. backend resolves garment image
5. backend calls `FASHN tryon-v1.6`
6. backend returns generated result

### WhatsApp Checkout Flow

1. user selects product or order summary
2. frontend sends checkout payload
3. backend prepares the WhatsApp handoff
4. user is redirected or guided into the WhatsApp flow

## Validation Rules

The backend should validate:

- product identifiers
- campaign payload shape
- uploaded file type and size
- required checkout fields
- presence of WhatsApp checkout data before handoff

## Normalization Layer

The hackathon API may not perfectly match frontend needs.

Create a normalization layer so the frontend receives stable shapes for:

- product card data
- product detail data
- campaign data
- checkout summary data

## Error Handling

Handle clearly:

- inventory fetch failure
- campaign fetch failure
- invalid product id
- try-on generation failure
- WhatsApp checkout preparation failure

Frontend messages should remain short and user-friendly.

## Commercial Viability Notes

To score well, the backend story should feel believable for a real brand:

- campaigns affect merchandising
- inventory is live data
- checkout is grounded in a real customer channel
- AI try-on improves conversion confidence

## Miro Translation

Represent the backend in Miro through:

- system context diagram
- service interaction diagram
- API/data flow map
- simple entity model

Keep the backend explanation clean and business-relevant.

## Recommended Scope Boundaries

Do not spend board space on:

- deep payment architecture
- wallet systems
- advanced auth systems
- broad admin tooling
- unrelated social features

Stay close to the hackathon requirements and let AI try-on be the premium differentiator.
