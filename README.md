# ai-lead-scoring-system
# AI Lead Scoring System

## Overview
This project automates real estate lead qualification using Google Sheets, Make (Integromat), and Google Gemini AI.

When a new lead is entered into the sheet, the system:
- Calculates a Lead Score
- Classifies the lead as Hot / Warm / Cold
- Generates an AI explanation
- Suggests the next action for the sales team

This helps real estate consultants prioritize serious buyers quickly.

---

## Tech Stack
- Make (Automation Platform)
- Google Sheets
- Google Gemini API
- REST API Integration

---

## Workflow

1. A lead is added manually to Google Sheets
2. Make automation reads the newest row
3. Data is sent to Gemini AI through an HTTP API request
4. AI evaluates the seriousness of the buyer
5. The system updates the sheet with:
   - Lead Score
   - Lead Category
   - AI Qualification Summary

---

## Example Output

Lead Score: 95  
Category: Hot  
Reason: High urgency, strong budget, and specific property type indicate a motivated buyer.  
Next Action: Immediately contact and present relevant property options.

---

## Future Improvements
- Web form lead capture
- Automatic WhatsApp notifications
- CRM integration
- Automated follow-up sequences
