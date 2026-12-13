# NexaFlow Reference System Architecture Diagrams

## 1. B2B Lead Intake & CRM RevOps Pipeline
Web Form / Calendly -> n8n / FastAPI Webhook -> Deduplication -> HubSpot / Airtable -> Slack Alert & Follow-Up

## 2. Guarded Omnichannel RAG Support Architecture
WhatsApp / Telegram -> OWASP Injection Filter -> Embeddings -> Qdrant Vector DB -> LLM Synthesis -> Verified Reply

## 3. 24/7 AI Voice Receptionist & Booking Flow
Inbound Call -> Vapi + ElevenLabs Voice Agent -> Qualification & FAQ Tools -> Calendly Booking -> Airtable CRM + Slack
