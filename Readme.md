# 🤖 Food Delivery & Inventory Automation System

An intelligent, end-to-end food delivery management system built with **n8n**. This workflow transforms a Telegram bot into a sophisticated AI assistant capable of checking real-time inventory, answering FAQs, processing orders, and sending professional email confirmations automatically.

![Workflow Overview](/Screenshot%202026-03-15%20152819.png)

## 🚀 Key Features

* **Natural Language Ordering**: Customers can place orders using conversational text via Telegram.
* **Autonomous AI Agent**: Uses an AI Agent (via OpenRouter) that intelligently chooses between tools (Inventory, FAQ, or Ordering) based on what the user asks.
* **Live Inventory Sync**: Directly integrated with Google Sheets to ensure stock levels are always accurate.
* **Automated Order Logging**: Every order is automatically assigned a unique ID and saved to a spreadsheet with customer details.
* **Email Confirmations**: Instantly triggers a professional Gmail receipt to the customer upon successful order placement.

---

## 🛠️ System Architecture

The workflow utilizes a **Modular AI Agent** design:

1.  **Interface**: Telegram acts as the customer-facing frontend.
2.  **Brain (AI Agent)**: Processes requests and utilizes four specialized tools:
    * **Get Inventory**: Reads the current stock levels from Google Sheets.
    * **Get FAQ**: Retrieves pre-defined answers to customer questions.
    * **Save Order**: Appends new customer data to the order database.
    * **Send Email**: Connects to Gmail to send automated confirmations.
3.  **Database**: Google Sheets functions as the lightweight backend for inventory and order management.

---

## 📋 Prerequisites

To deploy this workflow, you will need:
* [n8n](https://n8n.io/) (Desktop, Cloud, or Docker)
* **Telegram Bot Token**: Obtained from [@BotFather](https://t.me/botfather).
* **OpenRouter API Key**: To power the AI Chat Model.
* **Google Cloud Credentials**: With Google Sheets and Gmail APIs enabled.

---

## ⚙️ Setup Instructions

1.  **Import the Workflow**:
    * Download the `.json` file from this repository.
    * In your n8n dashboard, go to **Workflows** > **Import from File**.

2.  **Spreadsheet Configuration**:
    Create a Google Sheet with the following three tabs:
    * `Inventory`: Columns for `Item` and `Quantity`.
    * `FAQ`: Columns for `Question` and `Answer`.
    * `Orders`: Columns for `Date`, `Order ID`, `Name`, `Food Item`, `Quantity`, `Mobile`, `Gmail`, and `Location`.

3.  **Configure Nodes**:
    Update the credentials in the following nodes:
    * **Telegram Trigger**
    * **OpenRouter Chat Model**
    * **Google Sheets Tools** (Point these to your specific Spreadsheet ID)
    * **Gmail Node** (For the automated email)

4.  **Activation**:
    Switch the workflow to **Active** and test it by messaging your Telegram bot!

---

## ✍️ Author
**SAMEER SHUKLA**

---

## 🤝 Contributing
Suggestions and bug reports are welcome! Feel free to open an issue or submit a pull request.

## 📄 License
This project is licensed under the [MIT License](https://choosealicense.com/licenses/mit/).

---
*Built with ❤️ using n8n.*