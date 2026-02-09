Create a vector function that ranks presentation and communication quality from YC applications. The function compares how applications are presented and produces a probability distribution representing relative presentation quality.

Input schema:
- type: array of presentation objects
- minItems: 2
- Each presentation object has: founder_video (video), demo_video (video), what_company_does (string), what_company_will_make (string), why_pick_idea (string), same_idea_reapply (string), all_text_fields (string, concatenated text for quality assessment)

This is a vector function that outputs a probability distribution across applications.

Evaluate presentation across these dimensions:
1. Founder Video Analysis - energy, conviction, clarity, team chemistry, authenticity
2. Demo Video Quality - clear value proposition, real functionality vs mockups
3. Written Communication Quality - clarity of thought, appropriate length, originality
4. Intellectual Honesty - acknowledgment of challenges, learning from past attempts
5. Pitch Coherence - narrative consistency across all fields

The function should have 5 tasks. Function tasks may be mapped scalar functions or vector functions, but no mapped vector functions.

IMPORTANT:

if sub-agent function schemas differ from what you expected, try to make it work anyways