---
description: Writes a fact-based personal line for every contact in a campaign, with a fallback where the facts say too little
argument-hint: "[campaign name, and what the line should say]"
---

Use the personalization-at-scale skill. The request is $ARGUMENTS

If no campaign is named, list the campaigns with argorant_list_campaigns and take the one that fits, or ask which one if several do.

Design the variable (name, instruction, fallback and the sentence it goes into) and save it with argorant_set_campaign_personalization. Research the contacts from the facts in argorant_campaign_personalization_status, the company website and argorant_company_people, and use the lead-researcher agent for thin or high-value ones. Never invent a fact. Show 5 sample lines inside their sentences with fact and source, then write the rest in large batches with argorant_set_lead_custom_fields, using keep_fallback when the facts say too little, and report progress after each batch. This sends nothing and costs no credits.
