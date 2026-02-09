# Presentation Quality Ranker: Task Specifications

This document defines the five tasks that comprise the Presentation Quality Ranker function. Each task evaluates a distinct dimension of presentation quality across YC applications, producing scores that are aggregated into a final probability distribution representing relative presentation quality.

---

## Task 1: Founder Video Quality Assessment

**Dimension**: Founder Video Analysis

**Purpose**: Evaluate the quality of founder introductory videos, assessing energy, conviction, communication clarity, team chemistry, and authenticity.

**Input**: The `founder_video` field from each presentation object.

**Evaluation Criteria**:

The task evaluates founder videos across four integrated qualities:

1. **Energy and Conviction**
   - Genuine enthusiasm vs. performed excitement
   - Sustained energy throughout the video
   - Voice modulation reflecting emotional investment
   - Body language indicating engagement (leaning in, eye contact)
   - Signs of deep belief in the problem and solution

2. **Communication Clarity**
   - Ability to explain the company to a smart outsider
   - Appropriate use of concrete examples and analogies
   - Logical flow from problem → solution → vision
   - Avoidance of unnecessary jargon or acronyms
   - Ability to simplify without sacrificing accuracy

3. **Team Chemistry** (for multi-founder teams)
   - Complementary speaking styles
   - Natural handoffs and building on each other's points
   - Balanced participation (not one person dominating)
   - Comfortable eye contact and body language between founders
   - Evidence of genuine rapport and mutual respect

4. **Authenticity**
   - Natural speech patterns (not over-rehearsed)
   - Emotional congruence between content and delivery
   - Specific, personal anecdotes that feel genuine
   - Comfort with uncertainty where appropriate
   - Absence of corporate-speak and buzzword density

**Rating Scale** (5-point):
- **Poor**: Low energy, unclear communication, visible discomfort, or inauthentic presentation
- **Weak**: Some positive qualities but significant gaps in energy, clarity, or authenticity
- **Moderate**: Competent presentation with decent energy and clarity, but nothing exceptional
- **Strong**: High energy and conviction, clear communication, authentic presence, good chemistry
- **Excellent**: Exceptional energy and authenticity, crystal-clear communication, obvious passion and capability

**Output**: Normalized probability distribution across applications based on founder video quality scores.

---

## Task 2: Demo Video Quality Assessment

**Dimension**: Demo Video Quality

**Purpose**: Evaluate the quality of product demonstration videos, assessing value proposition clarity, evidence of real functionality, production quality, and narrative effectiveness.

**Input**: The `demo_video` field from each presentation object.

**Evaluation Criteria**:

The task evaluates demo videos across four integrated qualities:

1. **Clear Value Proposition**
   - Opening immediately establishes context and purpose
   - Demonstrates core functionality, not just edge features
   - Clear connection between user problem and product solution
   - Outcome-focused framing ("Now the user can..." not "This button does...")
   - Viewer understands value within the first moments

2. **Real Functionality vs. Vaporware**
   - Evidence of working product, not just mockups
   - Dynamic data that clearly isn't pre-staged
   - Handling of real-world complexity and edge cases
   - Realistic performance characteristics
   - Evidence of actual user interaction or testing
   - Technical depth beyond surface features

3. **Production Quality**
   - Clear audio and video quality
   - Readable text and UI elements
   - Logical pacing that respects viewer attention
   - Minimal technical glitches or errors
   - Professional but not over-produced (authenticity over polish)

4. **Narrative Arc**
   - Establishes a problem context
   - Introduces the solution naturally
   - Demonstrates key functionality in logical sequence
   - Concludes with vision or impact
   - Story is memorable and persuasive

**Rating Scale** (5-point):
- **Poor**: Unclear value, obvious mockups/vaporware, or major production issues
- **Weak**: Some functionality shown but unclear value or significant quality issues
- **Moderate**: Decent demo with clear value, but gaps in functionality evidence or production
- **Strong**: Clear value proposition, real functionality demonstrated, good production and narrative
- **Excellent**: Exceptional demo with obvious value, impressive real functionality, polished narrative

**Output**: Normalized probability distribution across applications based on demo video quality scores.

---

## Task 3: Written Communication Quality Assessment

**Dimension**: Written Communication Quality

**Purpose**: Evaluate the quality of written responses across all text fields, assessing clarity of thought, appropriate length, originality of expression, and internal consistency.

**Input**: The `all_text_fields` field from each presentation object (concatenated text from all written responses).

**Evaluation Criteria**:

The task evaluates written communication across four integrated qualities:

1. **Clarity of Thought**
   - Precision of language (exact right words, not approximations)
   - Logical structure (arguments build coherently)
   - Economy of expression (points made without padding)
   - Appropriate level of detail for each question
   - Ideas that are easy to follow on first reading

2. **Appropriate Length**
   - Every sentence adds information or insight
   - No repetition or circular reasoning
   - Complex questions receive appropriately longer answers
   - Simple questions receive appropriately concise answers
   - Responses feel complete without feeling padded

3. **Originality of Expression**
   - Specific numbers and facts rather than vague claims
   - Personal voice and perspective evident
   - Novel analogies or explanations
   - Avoidance of startup clichés ("disrupting," "revolutionizing," "game-changing")
   - Willingness to be unconventional or surprising

4. **Internal Consistency**
   - Consistent voice across all fields
   - Consistent vision and logic throughout
   - No contradictions between sections
   - Terminology used consistently
   - Tone appropriate and unified

**Rating Scale** (5-point):
- **Poor**: Unclear writing, inappropriate length, cliché-ridden, or internally inconsistent
- **Weak**: Some clarity but significant issues with length, originality, or consistency
- **Moderate**: Competent writing with decent clarity, but generic or unremarkable
- **Strong**: Clear, well-calibrated, original expression with consistent voice
- **Excellent**: Exceptional clarity and originality, perfectly calibrated, distinctive voice

**Output**: Normalized probability distribution across applications based on written communication quality scores.

---

## Task 4: Intellectual Honesty Assessment

**Dimension**: Intellectual Honesty

**Purpose**: Evaluate the intellectual honesty demonstrated across written responses, assessing acknowledgment of challenges, evidence of learning from past attempts, and calibrated confidence.

**Input**: Multiple written fields, particularly `why_pick_idea` and `same_idea_reapply`, evaluated together for intellectual honesty signals.

**Evaluation Criteria**:

The task evaluates intellectual honesty across three integrated qualities:

1. **Acknowledgment of Challenges**
   - Explicit identification of key risks and challenges
   - Honest assessment of competition and alternatives
   - Recognition of capability gaps and plans to address them
   - Acknowledgment of market uncertainties
   - Discussion of what could go wrong
   - Avoidance of dismissing legitimate concerns

2. **Learning from Past Attempts** (especially for reapplicants)
   - Specific identification of past mistakes or gaps
   - Clear explanation of what changed and why
   - Evidence that changes go beyond surface adjustments
   - Acknowledgment of what's still uncertain
   - Absence of defensive justification
   - Growth mindset evident in narrative

3. **Calibrated Confidence**
   - Confidence level matches available evidence
   - No overclaiming of capabilities, traction, or market size
   - No under-claiming that suggests lack of conviction
   - Appropriate hedging on uncertain matters
   - Strong claims backed by specific evidence
   - Humility about unknowns balanced with conviction about knowns

**Rating Scale** (5-point):
- **Poor**: Ignores obvious challenges, defensive about past, or wildly miscalibrated confidence
- **Weak**: Superficial acknowledgment of challenges, limited learning evidence, confidence issues
- **Moderate**: Some honesty about challenges and learning, but lacks depth or specificity
- **Strong**: Clear acknowledgment of challenges, genuine learning, well-calibrated confidence
- **Excellent**: Exceptional intellectual honesty, impressive self-awareness, perfect confidence calibration

**Output**: Normalized probability distribution across applications based on intellectual honesty scores.

---

## Task 5: Pitch Coherence Assessment

**Dimension**: Pitch Coherence

**Purpose**: Evaluate the overall coherence and consistency of the presentation across all components, assessing narrative consistency, vision alignment, tone consistency, and evidence integration.

**Input**: All components together—founder video, demo video, and all written fields—evaluated holistically for coherence.

**Evaluation Criteria**:

The task evaluates pitch coherence across four integrated qualities:

1. **Narrative Consistency**
   - Single coherent story told across all components
   - Founder video, demo video, and written responses reinforce each other
   - Key messages are consistent, not contradictory
   - Progression of ideas makes sense across the application
   - No jarring disconnects between sections

2. **Vision Alignment**
   - Stated company purpose matches demonstrated product
   - Product demonstration connects to future plans
   - Written descriptions match video content
   - Team backgrounds explain why they're suited to this problem
   - All components point toward the same destination

3. **Tone Consistency**
   - Consistent level of formality across components
   - Consistent energy and enthusiasm
   - Personality that comes through is unified
   - No mismatches (e.g., casual video + formal writing)
   - Deliberate tonal choices that feel intentional

4. **Evidence Integration**
   - Demo video shows what written description claims
   - Founder backgrounds support capability claims
   - Market claims connect to product decisions
   - Technical claims supported by demo
   - Everything reinforces everything else

**Rating Scale** (5-point):
- **Poor**: Major inconsistencies, contradictions, or disconnects across components
- **Weak**: Some consistency but notable gaps in alignment or integration
- **Moderate**: Generally coherent with minor inconsistencies or missed integration opportunities
- **Strong**: Clear coherent narrative with strong alignment and evidence integration
- **Excellent**: Exceptional coherence—every component reinforces every other, unified compelling story

**Output**: Normalized probability distribution across applications based on pitch coherence scores.

---

## Aggregation Strategy

The five task outputs are aggregated to produce the final probability distribution:

1. Each task produces a normalized probability distribution across applications
2. The final score for each application is calculated by combining the five dimension scores
3. The combined scores are normalized to produce the final probability distribution

The aggregation gives equal weight to all five dimensions, recognizing that:
- Weakness in any dimension can significantly impact overall presentation quality
- Strength in all dimensions creates a compelling, well-presented application
- Different dimensions capture distinct, non-overlapping aspects of presentation quality

---

## Design Principles

**Why These Five Dimensions?**

1. **Founder Video** captures the human element—who the founders are, how they communicate under pressure, whether they have the presence to lead a company.

2. **Demo Video** captures execution evidence—whether they've actually built something, and whether they can demonstrate its value clearly.

3. **Written Communication** captures thinking quality—how clearly founders reason, express themselves, and respect the reader's attention.

4. **Intellectual Honesty** captures character—whether founders can see reality clearly and communicate it accurately, even when uncomfortable.

5. **Pitch Coherence** captures integration—whether the full application hangs together as one unified, intentional presentation.

**Why Comparative Ranking?**

The function produces relative rankings rather than absolute scores because:
- Presentation quality is inherently comparative (better or worse than alternatives)
- Absolute thresholds for "good presentation" are context-dependent
- The most useful output for triage is ordering, not scoring
- Comparative judgment is more reliable than absolute judgment for subjective qualities

**What This Function Does NOT Evaluate**

This function evaluates presentation quality, not:
- Business viability or market opportunity
- Technical innovation or feasibility
- Founder-market fit or team composition
- Idea quality or competitive positioning

These are evaluated by companion functions. The Presentation Quality Ranker focuses solely on how well applicants communicate, not on what they communicate.
