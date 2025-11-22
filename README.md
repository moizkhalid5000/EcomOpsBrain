Ecommerce Ops Brain – n8n Workflow

This repository contains an n8n automation that handles two core ecommerce operations:

Abandoned Cart Tracking – captures abandoned carts, generates unique promo codes, emails customers, and logs everything to Google Sheets and your backend.

COD Order Tracking & Order Notification – sends COD confirmation requests via WhatsApp/SMS, tracks responses in Google Sheets, and updates order status when customers reply “YES”. 

Ecommerce Ops Brain

1. Features
Abandoned Cart Tracking

Webhook to receive cart data from your ecommerce backend.

Extracts customer name, email, phone, and cart item count.

Logs abandoned carts into a Google Sheet (“Empty Cart Tracking”).

Optionally checks if a promo code already exists for the user.

Generates a unique 6-character promo code (3 letters + 3 digits, shuffled). 

Ecommerce Ops Brain

Sends a personalized, responsive HTML email with:

Customer name

Number of items in cart

A 20% discount promo code

Expiry date (currently 3 days from generation)

A “Chat on WhatsApp” button for quick support

Logs generated promo codes and timestamps into a Promo Code Validation Google Sheet.

Sends the promo code to your backend via HTTP POST for validation/use.

COD Order Tracking & Order Notification

Webhook to receive successful order payloads (including payment method, order ID, amount, phone, email, etc.). 

Ecommerce Ops Brain

Normalizes phone numbers to international format (e.g., +92...).

Sends a “Your order has been placed successfully” message via Twilio WhatsApp/SMS.

For COD orders only:

Sends a confirmation message:
“Please reply with ‘YES’ to confirm your order with order id … and COD amount …”

Logs a “pending” confirmation row into a COD confirmations Google Sheet.

Twilio inbound trigger listens for replies:

Maps inbound WhatsApp messages to phone numbers.

Finds the matching row in the COD confirmations sheet.

If customer reply contains “YES” (case-insensitive), updates status to Confirmed.

Optional HTTP node to push the updated status to your backend (Update DB node is provided as a placeholder).

2. Tech Stack

n8n
 – workflow engine

Google Sheets – lightweight data store for tracking:

Abandoned carts

Promo code history

COD confirmations

Twilio – SMS/WhatsApp sending & inbound handling

SMTP Email – for abandoned cart recovery emails

Custom HTTP API – for storing/using promo codes in your ecommerce backend

3. Repository Structure

Suggested structure (you can adjust as needed):

.
├── Ecommerce Ops Brain.json      # n8n workflow export
├── Ecom_Ops_Automation.jpeg      # workflow diagram (used in README)
└── README.md                     # this file

4. Importing the Workflow into n8n

Start your n8n instance (self-hosted or cloud).

In the n8n UI:

Click Workflows → Import from File.

Select Ecommerce Ops Brain.json.

Save the workflow and give it a name (e.g., Ecommerce Ops Brain).

Make sure the workflow is inactive while you configure credentials, then activate it when ready.

5. Required Credentials & Services

Create / configure the following credentials inside n8n:

5.1 SMTP / Email

Used by the “Send email” node in the Abandoned Cart flow.

Host, Port

Username / Password

From email address (e.g. ai@yourdomain.com)

Enable SSL/TLS as required

Update in the Email Send node:

fromEmail

Optional: email subject & HTML template

5.2 Google Sheets

Used by multiple nodes:

Abandoned Cart:

Sheet for abandoned cart entries (e.g. Empty Cart Tracking)

Sheet for promo code validation (e.g. Promo Code Validation)

COD Flow:

Sheet for COD confirmations

In each Google Sheets node, configure:

OAuth credentials

documentId (spreadsheet ID)

Correct sheetName (usually Sheet1 / gid=0)

Column names must match what the workflow expects (e.g. Client Name, Client Email, Items in Cart, Status, Phone, Order_id, etc.). 

Ecommerce Ops Brain

5.3 Twilio (WhatsApp / SMS)

Used by:

Send an SMS/MMS/WhatsApp message (COD confirmation request)

Send an SMS/MMS/WhatsApp message1 (order placed notification)

Twilio Trigger (listening for inbound “YES” replies)

Configure a Twilio credential in n8n:

Account SID

Auth Token

In Twilio Console, point the sandbox / WhatsApp number webhook to the URL from the Twilio Trigger node (“Reply from Customer for COD order Confirmations”).

5.4 Promo Code API (Optional but recommended)

The “Add code to DB for use” HTTP Request node calls your backend API to save promo codes.

Set your own url (e.g. https://yourdomain.com/api/promo-code)

Configure headers (e.g. X-API-Key: <YOUR_API_KEY>)

Configure body parameters (code, discount_percentage, etc.)

Important: Replace any hard-coded demo keys or URLs with your own secrets and endpoints before pushing to production / GitHub.

6. Webhook Endpoints & Payloads

The workflow exposes several HTTP endpoints via n8n webhooks:

6.1 Cart Tracking Webhook

Node: Cart Tracking Webhook

Method: POST

Path: something like /webhook/<cart-tracking-id> (see node config after import)

Expected payload (simplified):

{
  "cart_id": 15,
  "status": "active",
  "subtotal": 1700,
  "total": 1700,
  "items": [
    { "name": "Chicken Biryani", "quantity": 2, "subtotal": 700 },
    { "name": "Combo for 2", "quantity": 1, "subtotal": 1000 }
  ],
  "user": {
    "id": 11,
    "name": "Customer Name",
    "email": "customer@example.com",
    "phone": "0300xxxxxxx"
  },
  "last_activity_at": "YYYY-MM-DD HH:mm:ss"
}


The Extract Data from Payload node pulls out user.name, user.email, user.phone, and items.length. 

Ecommerce Ops Brain

6.2 Successful Order Webhook

Node: Successful Order Webhook

Method: POST

Path: /webhook/<successful-order-id>

Expected payload (simplified):

{
  "order_id": 100,
  "total_amount": "999.00",
  "payment_method": "COD",
  "phone": "03xxxxxxxxx",
  "email": "customer@example.com",
  "items": [
    { "name": "Item 1", "quantity": 1 },
    { "name": "Item 2", "quantity": 1 }
  ]
}


If payment_method === "COD", the COD confirmation flow continues; otherwise it stops. 

Ecommerce Ops Brain

6.3 Twilio Inbound Webhook

Configured by the Twilio Trigger node:

Twilio sends inbound messages (e.g. replies from customers).

Workflow extracts:

Sender phone number

Message body (e.g. "YES")

This is used to mark COD confirmations as Confirmed when appropriate.

7. Customisation
7.1 Email Template

The HTML email is defined directly in the Send email node:

Update the copy, logo, colors, and discount wording as needed.

The promo code is injected via {{ $json.data[1].promoCode }}.

The expiry date is currently calculated as “today + 3 days” in the template JS expression.

7.2 Promo Code Logic

Promo codes are generated in the Generate Unique Promo Code Code node:

3 letters (A–Z, excluding O)

3 digits (1–9)

Shuffled using Fisher–Yates

You can change:

Length of the code

Allowed characters

Pattern (e.g. SAVE-XXXX)

7.3 Phone Number Normalisation

The Code node in the COD workflow normalises phone numbers to +92 format. Adapt this logic if your store uses a different country code or phone format.

7.4 Hard-coded Values

Before using this in production, update:

Any static phone numbers in Twilio nodes (replace with dynamic {{ $json.phone }} if desired).

Any test email addresses.

Any demo API keys or URLs in HTTP nodes.

8. Testing

Use n8n’s pin data feature and the included example payloads to test flows without hitting live systems.

Trigger test executions from:

Cart Tracking Webhook for abandoned cart flow.

Successful Order Webhook for COD flow.

Twilio’s “Send test message” for inbound “YES” replies.

Check:

Emails are sent and look correct.

Google Sheets rows are created/updated as expected.

COD confirmation status changes from pending → Confirmed when replying “YES”.
