# 🛒 SmartCart AI – Order Tracking Agent

## 📌 Project Overview

SmartCart AI is an AI-powered E-commerce Order Management and Tracking Agent developed using n8n.

The system understands customer requests using an AI Agent and supports two main operations: placing new orders and tracking existing orders.

It automatically generates tracking IDs, stores order details, checks delivery status, and identifies delayed orders.

## 🎯 Objectives

- Automate the e-commerce order placement process.
- Understand customer requests using AI.
- Generate unique order tracking IDs.
- Store customer and order information.
- Track existing orders using tracking IDs.
- Identify delayed deliveries.
- Provide automated responses to customers.

## 🛠️ Technologies Used

- **n8n:** Workflow automation.
- **OpenAI:** AI-powered customer request understanding.
- **JavaScript:** Data processing and delivery status checking.
- **n8n Webhooks:** API request handling.
- **n8n Data Tables:** Order information storage.

## ⚙️ Workflow Architecture

### 1. Understand Customer Request
- Webhook receives customer input.
- Edit Fields extracts customer and order details.
- AI Agent identifies whether the customer wants to place or track an order.
- Parse Agent Output processes the AI response.

### 2. Place New Order
- Generate Tracking ID creates a unique tracking ID.
- Expected delivery date is calculated.
- Save Order stores order details in the SmartCart Orders Data Table.
- Respond Order Placed sends order confirmation.

### 3. Track Existing Order
- Get Order searches using the tracking ID.
- Order Found? checks whether the order exists.
- Delay Check evaluates the delivery status.
- Respond Tracking returns the order information.
- Respond Not Found handles invalid tracking IDs.

## 🔄 Main Features

### 🛍️ Order Placement
Customers can provide:
- Customer name
- Product name
- Product size
- Delivery location

The system generates a tracking ID and an expected delivery date.

### 📦 Order Tracking
Customers can enter an existing tracking ID to retrieve:
- Customer name
- Product name
- Delivery location
- Expected delivery date
- Current order status

### 🚚 Delivery Delay Detection

The system checks the expected delivery date and order status.

Possible responses:
- Order Confirmed
- Your order is on the way!
- Your order is delayed.
- Your order has been delivered!

### 🤖 AI Customer Request Understanding

The AI Agent identifies two operations:

1. PLACE ORDER
2. TRACK ORDER

It extracts the required information from customer messages and returns structured JSON.

## 📥 Sample Input – Place Order

```json
{
  "action": "place",
  "customer_name": "John",
  "product_name": "Shirt",
  "size": "M",
  "location": "Chennai"
}
```

## 📤 Sample Output – Order Confirmation

```json
{
  "success": true,
  "message": "Order placed successfully!",
  "tracking_id": "SC123456789",
  "product_name": "Shirt",
  "expected_delivery": "2026-12-21",
  "status": "Order Confirmed"
}
```

*Example output for demonstration.*

## 📥 Sample Input – Track Order

```json
{
  "action": "track",
  "tracking_id": "SC123456789"
}
```

## 📤 Sample Output – Order Tracking

```json
{
  "success": true,
  "tracking_id": "SC123456789",
  "customer_name": "John",
  "product_name": "Shirt",
  "location": "Chennai",
  "expected_delivery": "2026-12-21",
  "status": "Order Confirmed",
  "delivery_message": "Your order is on the way!"
}
```

*Example output for demonstration.*

## 🚀 How to Run

1. Download or clone this repository.
2. Open your n8n workspace.
3. Import the workflow JSON file.
4. Configure OpenAI credentials.
5. Configure the SmartCart Orders Data Table.
6. Set up the webhook.
7. Execute the workflow.
8. Send POST requests to test order placement and tracking.
9. Check the JSON response.

## 🔮 Future Enhancements

- Integration with real e-commerce platforms.
- Live courier tracking API integration.
- WhatsApp order notifications.
- Email delivery notifications.
- Customer order history.
- Payment gateway integration.
- Product inventory management.
- Interactive customer chatbot.

## 👩‍💻 Author

Developed as an AI-powered E-commerce Automation Project.

## 📄 License

This project is available for educational and learning purposes.
