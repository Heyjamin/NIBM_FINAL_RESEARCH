COBSCCOMP251P-045

## Most relevant systems to study

| #  | Platform                  | Country   | Main services / capabilities                                      | AI / Chatbot                | Voice              | Multilingual                   | Outage / Complaint | Forms / Applications | Personalization |
| -- | ------------------------- | --------- | ----------------------------------------------------------------- | --------------------------- | ------------------ | ------------------------------ | ------------------ | -------------------- | --------------- |
| 1  | **My LECO**               | Sri Lanka | Bills, payments, complaints, customer information                 | Automated response          | ❌                  | Limited                        | ✅                  | Some                 | ✅               |
| 2  | **EDLCare**               | Sri Lanka | Bills, payments, usage, smart-meter data, complaints, outage map  | AI planned/limited          | ❌                  | ❌/Limited                      | ✅                  | Limited              | ✅               |
| 3  | **CEBCare**               | Sri Lanka | Bills, payments, outages, complaints                              | Limited                     | ❌                  | Limited                        | ✅                  | Limited              | ✅               |
| 4  | **SP Utilities / SP App** | Singapore | Utility accounts, bills, meter readings, appointments, outages    | Chat/live support           | Limited            | —                              | ✅                  | ✅                    | ✅               |
| 5  | **Tata Power**            | India     | Bills, complaints, applications, outage information, consumption  | **TINA chatbot**            | Limited            | Multiple channels              | ✅                  | ✅                    | ✅               |
| 6  | **Con Edison**            | USA       | Outage reporting, restoration tracking, billing, service requests | Digital support             | ❌                  | Limited                        | **Advanced**       | ✅                    | ✅               |
| 7  | **Octopus Energy**        | UK        | Billing, account management, energy services, support             | Digital/AI support          | ❌                  | Multiple                       | ✅                  | ✅                    | ✅               |
| 8  | **OneService**            | Singapore | Citizen complaints, image submission, service requests            | **AI chatbot**              | **Voice**          | English, Chinese, Malay, Tamil | Complaint          | ✅                    | Some            |
| 9  | **VICA**                  | Singapore | Government customer/citizen services                              | **Generative + NLP AI**     | Depends on chatbot | Multiple                       | Depends on agency  | ✅                    | Depends         |
| 10 | **British Gas**           | UK        | Energy account, billing, support, service                         | AI/digital customer service | Voice channel      | Multiple                       | ✅                  | ✅                    | ✅               |

## Existing Systems: 

1. https://my.matterport.com/show/?m=HwniL2QqjKJ
2. https://app.teamwalnut.com/player/?demoId=4ce6d5f6-c8f9-4a20-8f4c-9fae7b78592f&screenId=56f854d9-057e-4b5e-a5fa-33d566bd81ab&showGuide=true&showGuidesToolbar=true&showHotspots=true&source=app
3. https://www.tech.gov.sg/products-and-services/for-government-agencies/informational-services/vica
4. https://www.oneservice.gov.sg/oneservice/oneservice-app-and-chatbot

# 6. The gap can be divided into 6 research gaps
## Gap 1 — Language gap

Most advanced utility platforms are designed primarily for English-speaking users or offer limited multilingual interaction.

There is a lack of a Sinhala-first conversational electricity-service system supporting both voice and text.

My contribution:

Sinhala + English conversational AI with ASR + LLM + TTS.

## Gap 2 — Fragmented service experience

Existing systems commonly separate:

Bill → Complaint → Application → Payment → Outage → Human support

into different screens, portals or channels.

My research can investigate:

One conversational interface → multiple electricity services.

## Gap 3 — Chatbot vs. actual service execution

Many chatbots answer questions.

But answering:

"How can I change my tariff?"

is different from actually helping the customer:

identify account → determine eligibility → explain requirements → collect documents → extract information → populate application → validate → submit → track.

This is a major research opportunity.

## Gap 4 — Document intelligence

This is one of your strongest differentiators.

The combination of:

OCR → document classification → information extraction → validation → application completion

is much more advanced than a normal FAQ chatbot.

For example:

Customer uploads NIC → OCR extracts information → AI identifies required fields → verifies document → populates application → asks customer to confirm.

This creates a concrete research component rather than simply "building a chatbot."

## Gap 5 — Human + AI collaboration

This is also academically interesting.

The system should not attempt to replace human customer-service officers.

Instead:

AI handles routine interaction

↓

AI identifies complex case

↓

Human officer joins

↓

AI transfers conversation context

↓

Human continues from where AI stopped

Research on hybrid human/virtual-agent customer service suggests that proper handoff can reduce frustration and improve satisfaction.

## Gap 6 — Sri Lankan electricity-service context

This may be your most important contextual contribution.

Existing systems can provide:

AI
chatbot
voice
mobile apps
utility services

But there is a lack of an integrated solution specifically designed around:

Sri Lankan electricity customers + Sinhala language + LECO workflows + local documents + local electricity services.

# Research comparison table

| System                     | Country       | Utility Services | Chatbot | LLM/GenAI | Voice  | Sinhala | OCR    | AI Form Filling | Prediction | Human Handover | RAG    | Virtual Officer |
| -------------------------- | ------------- | ---------------- | ------- | --------- | ------ | ------- | ------ | --------------- | ---------- | -------------- | ------ | --------------- |
| My LECO                    | Sri Lanka     | 🟢               | 🟡      | 🔴        | 🔴     | 🔴      | 🔴     | 🔴              | 🔴         | 🟡             | 🔴     | 🔴              |
| EDLCare                    | Sri Lanka     | 🟢               | 🟡      | 🟡        | 🔴     | 🔴      | 🔴     | 🔴              | 🟡         | 🟡             | 🔴     | 🔴              |
| CEBCare                    | Sri Lanka     | 🟢               | 🟡      | 🔴        | 🔴     | 🔴      | 🔴     | 🔴              | 🔴         | 🟡             | 🔴     | 🔴              |
| SP Utilities               | Singapore     | 🟢               | 🟡      | 🟡        | 🟡     | 🔴      | 🔴     | 🟡              | 🟢         | 🟢             | 🔴     | 🔴              |
| Tata Power                 | India         | 🟢               | 🟢      | 🟡        | 🟡     | 🔴      | 🟡     | 🟡              | 🟢         | 🟢             | 🟡     | 🔴              |
| Con Edison                 | USA           | 🟢               | 🟡      | 🟡        | 🔴     | 🔴      | 🔴     | 🟡              | 🟢         | 🟢             | 🔴     | 🔴              |
| Octopus Energy             | UK            | 🟢               | 🟢      | 🟢        | 🟡     | 🔴      | 🔴     | 🟢              | 🟢         | 🟢             | 🟡     | 🔴              |
| VICA                       | Singapore     | 🟡               | 🟢      | 🟢        | 🟡     | 🔴      | 🟡     | 🟡              | 🔴         | 🟢             | 🟢     | 🔴              |
| OneService                 | Singapore     | 🟡               | 🟢      | 🟢        | 🟢     | 🔴      | 🟢     | 🟡              | 🔴         | 🟢             | 🟡     | 🟡              |
| **Proposed LECO Platform** | **Sri Lanka** | **🟢**           | **🟢**  | **🟢**    | **🟢** | **🟢**  | **🟢** | **🟢**          | **🟢**     | **🟢**         | **🟢** | **🟢**          |
