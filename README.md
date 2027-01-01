# FUTURE_PE_01
Reusable structured prompt framework that generates conversion-focused website copy for local businesses (Future Interns - Prompt Engineering Task 1).
# AI Website Copy Generator for Local Businesses

**Future Interns — Prompt Engineering Task 1 (2026)**

A structured, reusable prompt framework that generates conversion-focused, publish-ready website copy for local businesses (cafes, salons, clinics, coaching centers, and small agencies).

## Live Demo
* **Website Preview:** [Chai & Crumb — Lovable](https://neighborhood-copycraft.lovable.app)

## Business Chosen
* **Client Example:** Chai & Crumb (Neighborhood Cafe & Bakery, Tollygunge, South Kolkata)
* **Problem Solved:** Replaced generic filler text with clear value propositions, benefit-driven menu/service highlights, and strong local calls-to-action—without fabricated claims.
* **Tone Used:** Friendly & warm

## Prompt Logic
Instead of asking an AI to "write website copy," this framework uses:
1. **Role Priming:** Assigns the AI a conversion-copywriter persona with strict negative constraints against cliché AI phrasing and invented claims (no fake ratings, prices, or contact details).
2. **Parameterized Inputs:** Uses reusable variables (`{{business_name}}`, `{{location}}`, `{{usp}}`, `{{tone}}`) so the same prompt works across industries.
3. **Structured Output:** Forces a publish-ready layout covering the Homepage, Services Page, and 3 distinct CTA types (Booking, Trust, Location/Urgency).

## Tool Used
* **AI Model:** Google Gemini
* **Website Builder:** Lovable

## Repository Contents
* `prompts/website_copy_generator.md` — The master reusable prompt template.
* `outputs/sample_cafe_copy.md` — The generated website copy for Chai & Crumb.
