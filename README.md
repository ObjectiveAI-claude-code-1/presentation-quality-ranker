# presentation-quality-ranker

A vector function that ranks YC application presentations by communication quality. Produces a probability distribution across applications representing relative presentation quality.

## Description

This function evaluates and compares YC applications based on how well they are presented across multiple dimensions. It asks not "Is this presentation good?" but "Which presentation is better, and by how much?"

The function produces a probability distribution where higher scores indicate better presentation quality relative to other applications in the input set.

## Input Schema

The function accepts an array of presentation objects to compare:

```json
{
  "items": [
    {
      "founder_video": "<video>",
      "demo_video": "<video>",
      "what_company_does": "Written explanation of company purpose",
      "what_company_will_make": "Written description of product to be built",
      "why_pick_idea": "Written explanation of idea selection rationale",
      "same_idea_reapply": "Written response about reapplication",
      "all_text_fields": "Concatenated text from all written responses"
    }
  ]
}
```

- **items**: Array of YC application presentations (minimum 2 required)
  - **founder_video**: Video of founders introducing themselves, their team, backgrounds, and passion for the problem
  - **demo_video**: Video demonstrating the product or prototype in action
  - **what_company_does**: Written explanation of what the company does and its core purpose
  - **what_company_will_make**: Written description of what product or service will be built
  - **why_pick_idea**: Written explanation of why the founders chose this particular idea
  - **same_idea_reapply**: Written response about reapplication with the same idea (if applicable) and what changed
  - **all_text_fields**: Concatenated text from all written responses for holistic quality assessment

## Evaluation Dimensions

The function evaluates presentation quality across five dimensions:

### 1. Founder Video Quality
Evaluates the human element of the application:
- **Energy and Conviction**: Genuine enthusiasm, sustained energy, voice modulation, body language
- **Communication Clarity**: Ability to explain to outsiders, concrete examples, logical flow, avoidance of jargon
- **Team Chemistry**: Complementary styles, natural handoffs, balanced participation, genuine rapport
- **Authenticity**: Natural speech patterns, emotional congruence, specific personal anecdotes

### 2. Demo Video Quality
Evaluates the proof behind the pitch:
- **Clear Value Proposition**: Opening establishes context, demonstrates core functionality, outcome-focused framing
- **Real Functionality vs. Vaporware**: Evidence of working product, dynamic data, handling edge cases
- **Production Quality**: Clear audio/video, readable UI, logical pacing, minimal glitches
- **Narrative Arc**: Establishes problem, introduces solution, demonstrates functionality, concludes with vision

### 3. Written Communication Quality
Evaluates thinking quality through writing:
- **Clarity of Thought**: Precision of language, logical structure, economy of expression
- **Appropriate Length**: Every sentence adds value, no repetition, complete without padding
- **Originality of Expression**: Specific facts, personal voice, novel analogies, avoidance of clichés
- **Internal Consistency**: Consistent voice, consistent vision, no contradictions

### 4. Intellectual Honesty
Evaluates courage to acknowledge reality:
- **Acknowledgment of Challenges**: Explicit identification of risks, honest assessment of competition
- **Learning from Past Attempts**: Specific identification of past mistakes, clear explanation of changes
- **Calibrated Confidence**: Confidence matches evidence, no overclaiming, appropriate hedging

### 5. Pitch Coherence
Evaluates unified presentation across all components:
- **Narrative Consistency**: Single coherent story, key messages stable across components
- **Vision Alignment**: Stated purpose matches demonstrated product, all components point same direction
- **Tone Consistency**: Consistent formality and energy, unified personality
- **Evidence Integration**: Demo proves written claims, everything reinforces everything else

## Output

Returns a probability distribution (array of numbers summing to approximately 1) where each element represents the relative presentation quality of the corresponding input application.

## Example

```json
// Input
{
  "items": [
    {
      "founder_video": {"type": "video_url", "video_url": {"url": "https://example.com/strong-founder.mp4"}},
      "demo_video": {"type": "video_url", "video_url": {"url": "https://example.com/strong-demo.mp4"}},
      "what_company_does": "We build AI-powered code review tools that catch bugs before they ship.",
      "what_company_will_make": "An IDE plugin with real-time bug detection.",
      "why_pick_idea": "I spent 5 years debugging at Google. 80% of bugs could be caught earlier.",
      "same_idea_reapply": "N/A",
      "all_text_fields": "..."
    },
    {
      "founder_video": {"type": "video_url", "video_url": {"url": "https://example.com/weak-founder.mp4"}},
      "demo_video": {"type": "video_url", "video_url": {"url": "https://example.com/weak-demo.mp4"}},
      "what_company_does": "We're disrupting enterprise software with synergies.",
      "what_company_will_make": "A revolutionary platform.",
      "why_pick_idea": "It's a big market.",
      "same_idea_reapply": "Applied before, nothing changed.",
      "all_text_fields": "..."
    }
  ]
}

// Output: [0.75, 0.25] - First application ranked significantly higher
```

## Use Cases

- **Application Triage**: Surface best-presented applications for deeper human review
- **Feedback Generation**: Identify which dimensions drag down an application's ranking
- **Pattern Recognition**: Identify what distinguishes top applications from average ones
