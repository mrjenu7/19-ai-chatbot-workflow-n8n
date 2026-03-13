# AI Chatbot Workflow using n8n

## Objective
Create a simple AI chatbot workflow using n8n automation platform.

## Workflow Steps

1. Webhook Trigger  
Receives user message from an external application.

2. Extract Message  
Reads the text sent by the user.

3. AI Processing  
Sends the message to an AI model to generate a response.

4. Return Response  
Returns the generated response to the user.

## Workflow Architecture

User Message → Webhook → AI Model → Response → User

## Tools Used
- n8n
- AI API
- Webhook Trigger

## Use Cases
- Customer support chatbot
- FAQ automation
- Website chatbot backend

## Learning Outcome
Learned how AI models can be integrated with automation workflows to build chatbot systems.


# Workflow on n8n :
Webhook Trigger
      ↓
Receive User Message
      ↓
Send Prompt to AI Model
      ↓
Process AI Response
      ↓
Return Response to User