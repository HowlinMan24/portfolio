# Upwork portfolio item draft: SAP S/4HANA agent (Xient)

Status: DRAFT, not published. Needs one image (the flow diagram below as a PNG) before it goes on Upwork.
Rule: generic names only, no client data, no screenshots of the real tenant. Say "built", never "in production".

## Title (max 70)
AI Agent on SAP S/4HANA: Copilot Studio + OData via Data Gateway

## Role
AI & SAP Integration Engineer (with the CTO)

## Skills (pick 5)
SAP, SAP HANA, copilot studio, Microsoft Power Automate, AI Agent Development

## Description
The team wanted staff to ask plain questions about SAP ("which framework agreements expire this quarter?", "what's the status of production order X?") without opening SAP GUI.

What I built, with the CTO:
- A Copilot Studio agent with one Power Automate agent flow per business question: framework agreements, production order status, BOM purchased parts, GL account balances, unusual GL postings, AR dunning risk.
- Each flow turns the question into a date window, builds an OData $filter and calls a standard S/4HANA OData service through the on-premises data gateway. Read-only (GET only), so the agent can't change anything in SAP.
- Mapped 319 S/4HANA OData services to find which ones answer which question.
- Before that: live S/4HANA and BW data pulled over OData, RFC and HANA SQL into a locally hosted LLM, so no SAP data left the network.
- Every flow has test prompts with expected answers, checked against the values in SAP.

Stack: Copilot Studio, Power Automate, on-premises data gateway, SAP S/4HANA OData, Python (pyrfc, hdbcli), Ollama.

## Diagram (make as a PNG, 1600x1200)
User question (Teams / Copilot)
  -> Copilot Studio agent (picks the right tool)
  -> Power Automate agent flow (date window -> OData $filter)
  -> On-premises data gateway
  -> SAP S/4HANA OData service (GET only)
  -> answer with the numbers, back in chat
