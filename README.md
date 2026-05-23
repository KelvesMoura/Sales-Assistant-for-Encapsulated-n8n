# 🤖 AI-Powered Sales Assistant for Encapsulated Products

## 📌 Project Overview
This project implements an AI-powered chatbot to assist with sales and customer support for encapsulated products. It is built using **n8n**, **OpenAI**, and **Supabase**, enabling automation, customer interaction, and order management through WhatsApp.

![alt text](Project/AI%20Sales%20Assistant.png)
![alt text](Project/Answer%20Customer.png)

## 🚀 Features
- 🔎 **Customer Identification**: Retrieves client details from the database.
- 💬 **Message Processing**: Filters and categorizes text, images, and audio messages.
- 🧠 **AI Response Generation**: Uses OpenAI to provide personalized responses.
- 🗂 **Data Storage**: Maintains conversation history in **Supabase**.
- 📊 **Memory Management**: Stores and compares previous messages.
- 🏷 **Automated Classification**: Identifies message types and processes them accordingly.
- 📞 **Call Scheduling**: Allows customers to schedule sales calls.
- 📤 **Automated Replies**: Sends follow-up messages and responses.

## 🛠 Technologies Used
- **n8n**: Workflow automation tool.
- **OpenAI (GPT-4o)**: AI-based chatbot for generating responses.
- **Supabase**: Database for storing customer interactions.
- **Redis**: Session storage for chat history.
- **Webhook**: Handles WhatsApp message inputs and forwards them for processing.

## 📁 File Descriptions
- **Agent_New_Detox.json**: Defines the chatbot's logic, data processing, and AI interactions.
- **Answer_New_Detox.json**: Handles AI-generated responses and message formatting for WhatsApp communication.

## 🔧 How It Works
1. 📨 **Webhook Receives Messages**: Customers send messages via WhatsApp.
2. 🔍 **Message Processing**: Classifies messages into text, image, or audio.
3. 🤖 **AI Response**: Uses OpenAI to generate a response based on customer input.
4. 🗄 **Memory Storage**: Saves the interaction in Redis and Supabase.
5. 📤 **Response Delivery**: Sends the AI-generated message back to the customer.
6. 📅 **Call Scheduling**: If requested, schedules a sales call.
7. 🚀 **Automation & Follow-Ups**: Ensures a smooth customer journey.

## 📌 Installation & Setup
1. Clone the repository.
2. Install **n8n** and necessary dependencies.
3. Configure API keys for OpenAI, Supabase, and WhatsApp webhook.
4. Import the **Agent_New_Detox.json** and **Answer_New_Detox.json** workflows into **n8n**.
5. Start the n8n server and activate the workflows.

## 🛠 Configuration
- **.env** file should include:
  ```env
  OPENAI_API_KEY=your_openai_api_key
  SUPABASE_URL=your_supabase_url
  SUPABASE_KEY=your_supabase_key
  WHATSAPP_WEBHOOK_URL=your_whatsapp_webhook
  ```

## 📞 Support
For any questions or issues, please contact the development team. Happy selling! 🎉

