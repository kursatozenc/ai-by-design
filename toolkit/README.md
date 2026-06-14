# Toolkit — prompts from the field

34 designer-specific use cases with tested prompts — from research synthesis to design systems to workshop facilitation. Each prompt is a starting point: adapt the bracketed placeholders to your context.

Some prompts include a SAFETY NOTE about not pasting confidential data — keep those in place.

## Discovery (Research + Strategy)

### Building a Competitive Analysis Point of View
*Research & Discovery · Intermediate · Output: Competitive analysis · Tools: ChatGPT*

**When to use:** Early in discovery or when a strategy decision is coming up and you need a fast, defensible comparison that highlights opportunities and risks versus competitors.

<details>
<summary>Show prompt</summary>

```text
SAFETY NOTE: Base comparisons on public information only. Do not include confidential strategy, internal metrics, or non-public roadmap details.

Act as a product strategist. Compare our product [product name] against three competitors (A, B, C). Create a table with columns:

- Product: Product name
- Table Stakes: Features all competitors must have (industry standard)
- Differentiator: What makes this product unique
- Key Features: Notable capabilities beyond table stakes
- Strengths: What they do well
- Weaknesses: Where they fall short
- Revenue/Growth: Recent business performance (past year, if publicly available)

Fill in succinct bullet points for each. Base your analysis on publicly available information (company websites, press releases, earnings reports, industry reports).

After the table, provide a strategic point of view:
- Where can we win? (3-5 bullets)
- What risks should we mitigate? (2-3 bullets)
```

</details>

---

### Creating Proto-Personas
*Research & Discovery · Intermediate · Output: Persona · Tools: ChatGPT*

**When to use:** When you have early market/context assumptions but limited research time, and you need hypothesis personas to guide questions, flows, and messaging.

<details>
<summary>Show prompt</summary>

```text
You are a UX researcher. Given the following context (summarise key audience demographics, behaviours, and goals in bullet points), draft three proto‑personas. For each, include a name, demographic info, goals, motivation,s and pain points. Use a numbered list and keep each persona to ~150 words.
```

</details>

---

### Designing the Research Design
*Research & Discovery · Advanced · Output: Research plan · Tools: ChatGPT, NotebookLM*

**When to use:** When you are planning a study and want a rigorous first-pass research design (objectives, method, sample, variables, metrics) that you can refine before recruiting.

<details>
<summary>Show prompt</summary>

```text
You're an experienced researcher designing a study on [topic]. Recommend a research design, including objectives, methodology (e.g., usability testing, surveys, ethnography), participant profile, number of sessions and metrics. Provide this as a bullet list using exactly five bullet points.

You are an experienced researcher who runs rigorous research studies and publishes them on journals like Nature. Take the attached sample paper, and recommend a research design on the topic of ….. , including the sample, experiment design (independent variables,dependent variables)
```

</details>

---

### Writing Memos After Research Sessions
*Research & Discovery · Basic · Output: Memo · Tools: ChatGPT, Granola, Zoom*

**When to use:** Immediately after an interview or usability session while notes are fresh, so you can capture insights, quotes, and implications in a consistent memo format.

<details>
<summary>Show prompt</summary>

```text
Transform these notes into a structured memo (under 500 words):
1. Participant — Role, context (1-2 sentences)
2. Key insights — 3-5 themes with supporting evidence
3. Notable quotes — 2-3 verbatim quotes
4. Observations — Behaviors, emotional responses, contradictions between words/actions
5. Implications — 2-3 actionable takeaways for the team
Focus on insights that inform design decisions, not comprehensive documentation.
```

</details>

---

### Creating Interview Scripts and Protocols
*Research & Discovery · Basic · Output: Interview guide · Tools: ChatGPT*

**When to use:** When you are starting a qualitative study and want a solid first draft interview guide that you will tailor to your research goals and participant context.

<details>
<summary>Show prompt</summary>

```text
Act as a qualitative researcher. Create a semi‑structured interview guide for exploring [topic]. Begin with a warm‑up question, follow with five core questions about users' needs, behaviours, and pain points, and end with a closing magic wand question. Provide the questions only (no answers) and number them 1‑7.
```

</details>

---

### Synthesizing the First Rough Draft
*Research & Discovery · Basic · Output: Synthesis · Tools: ChatGPT*

**When to use:** After completing a set of interviews and before deep analysis, when you want a structured first-draft synthesis to avoid blank-page paralysis.

<details>
<summary>Show prompt</summary>

```text
You are an expert UX researcher specializing in qualitative data synthesis. I've completed [NUMBER] interviews about [TOPIC/PRODUCT].

INTERVIEW CONTEXT:
- Participants: [Brief description of who was interviewed]
- Research questions: [Main questions you were exploring]
- Interview format: [e.g., 45-min remote sessions, in-person contextual inquiry]

RAW NOTES:
[Paste your interview notes here]

TASK:
Create a first-draft synthesis that includes:

1. Key Themes (3-5 main patterns)
- Identify recurring topics, pain points, or needs
- Note frequency and strength of each theme

2. Notable Quotes
- Pull 2-3 compelling quotes per theme that exemplify the finding
- Include participant identifier (e.g., P1, P3)

3. Tensions & Contradictions
- Identify 2-3 tensions where users experience conflicting realities
- Examples: desire to automate vs. stickiness of manual habits; need for control vs. desire for simplicity
- Note what's pulling in opposite directions and why this matters

4. Surprising Insights
- Flag 2-3 unexpected findings or contradictions
- Note any edge cases or outliers

5. Initial Opportunity Areas
- Suggest 3-4 design opportunity spaces based on the patterns
- Frame as "How might we..." questions

6. Knowledge Gaps
- Identify what's still unclear or needs validation
- Suggest follow-up questions for next research phase

FORMAT: Use clear headers and bullet points. Be specific with examples. Note confidence level (high/medium/low) for each theme based on how many participants mentioned it.

CRITICAL: This is a first draft to help me start synthesis, not a final research report. Highlight areas where deeper analysis is needed.
```

</details>

---

### Creating Proto-Journey Maps
*Research & Discovery · Intermediate · Output: Journey map · Tools: ChatGPT*

**When to use:** In early discovery or workshops when you need a draft journey to align the team, then validate and correct it with real users and stakeholders.

<details>
<summary>Show prompt</summary>

```text
Imagine a typical workflow for a [product/service]. Produce a 5‑stage customer journey map as a table with columns: Stage, User goal, User actions, Emotions, Opportunities. Base the stages on a typical user onboarding, usage, and offboarding. Keep total words under 250.
```

</details>

---

### Analyzing YouTube Videos for Competitive Insights
*Research & Discovery · Intermediate · Output: Synthesis · Tools: Gemini*

**When to use:** When you want to extract themes and patterns from competitor or thought-leader video content to inform positioning, messaging, or content strategy.

<details>
<summary>Show prompt</summary>

```text
You are a design strategist analyzing content patterns. I need you to analyze a series of videos/podcasts to identify strategic themes and patterns.

SOURCE MATERIAL:
Creator/Channel: [Name]
Number of videos: [X videos]
Topic area: [general domain]
Links to videos: [provide YouTube URLs]

ANALYSIS OBJECTIVES:
Identify and synthesize:

1. Core Themes (recurring topics)
- What subjects appear most frequently?
- How are topics framed or positioned?
- What's the hierarchy of importance?

2. Guest/Topic Patterns (if applicable)
- What types of guests appear most often?
- What expertise areas are prioritized?
- Are there topic progressions or evolutions over time?

3. Format & Approach Patterns
- How are topics introduced and structured?
- What's the editorial tone and perspective?
- What frameworks or mental models recur?

4. Content Gaps
- What adjacent topics are NOT covered?
- What perspectives or angles are missing?
- Where might there be opportunity space?

5. Strategic Insights
- What does this reveal about the creator's editorial strategy?
- How might this inform our own content/product approach?
- What can we learn about audience needs and interests?

OUTPUT FORMAT:
Present findings as a pattern library organized by:
- Theme clusters (group related patterns)
- Frequency indicators (how often each pattern appears)
- Evolution timeline (how themes change over time if applicable)
- Strategic implications (what this means for our work)

Create a visual map or matrix showing how themes relate and intersect.

Advanced: Comparative Analysis

Compare content strategies across [2-3] different creators/channels in [DOMAIN].

CHANNELS TO ANALYZE:
1. [Channel A + sample videos]
2. [Channel B + sample videos]
3. [Channel C + sample videos]

COMPARATIVE FRAMEWORK:
Map each channel across:
- Primary themes and focus areas
- Unique angles or perspectives
- Audience positioning (who are they speaking to?)
- Gaps or white space between them
- Strategic differentiation

SYNTHESIS:
Create a positioning map showing:
- Where each creator sits in the topic landscape
- Overlaps and redundancies
- Underexplored territories
- Opportunities for differentiation

Present findings as: [competitive landscape diagram] + [strategic recommendations]
```

</details>

---

### Creating Literature Reviews
*Research & Discovery · Intermediate · Output: Synthesis · Tools: AnswerThis.io, NotebookLM*

**When to use:** When you have a stack of papers and need an organized, citable synthesis (themes, gaps, methods, trends) for a talk, course content, or strategy work.

<details>
<summary>Show prompt</summary>

```text
You are synthesizing academic literature on [TOPIC]. I've uploaded [NUMBER] papers covering [TIME PERIOD/SCOPE].

Create a comprehensive literature review that:

1. Overview & Context
- Provide a high-level summary of the research domain
- Explain why this topic matters and current relevance
- Define key terms and concepts

2. Major Themes & Findings
- Identify 4-6 primary themes across the literature
- For each theme:
* Summarize the main arguments/findings
* Note which papers contribute (with citations)
* Highlight areas of consensus
* Flag contradictions or debates

3. Methodological Approaches
- What research methods are most common?
- How has the methodology evolved?
- What are the strengths/limitations of current approaches?

4. Evolution & Trends
- How has thinking evolved over time?
- What are emerging trends or shifts?
- What's declining in importance?

5. Research Gaps
- What questions remain unanswered?
- What populations or contexts are understudied?
- Where are the contradictions or inconsistencies?

6. Implications for Practice
- What actionable insights emerge for [YOUR CONTEXT: product design/UX research/etc.]?
- How might these findings inform our work?

FORMAT: Use clear academic structure with in-text citations. Organize by themes rather than paper-by-paper summary.
```

</details>

---

### Writing Product Requirement Documents (PRDs)
*Define & Design · Intermediate · Output: UI spec · Tools: ChatGPT, Cursor*

**When to use:** When you need a lightweight PRD quickly to align design, product, and engineering before deeper specs, or when turning a concept into an implementable scope.

<details>
<summary>Show prompt</summary>

```text
Act as a product manager. Write a concise PRD for [feature or product]. Include sections:

Objective (1-2 sentences) - What we're building and why

Success Metrics (3 bullet points) - Measurable outcomes

Functional Requirements (5 bullet points) - Must-have behaviors and capabilities

Non-Functional Requirements (3 bullet points) - Performance, privacy, accessibility, scalability

Critical User Journeys (2-3 key flows)
For each journey, describe:
- Journey name and user goal
- Step-by-step flow (5-7 steps)
- Key decision points or branches
- Expected outcome
[Note: Placeholder for visual journey map - to be created in FigJam/Miro]

Mock-ups & Interface Requirements (2-3 key screens)
For each screen, describe:
- Screen name and purpose
- Key UI elements and layout structure
- Critical interactions or states
- Content requirements
[Note: Placeholder for wireframes/mock-ups - to be designed in Figma]

Technical Notes (optional) - Dependencies, risks, constraints

Out of Scope (optional) - What we're explicitly not building

Use markdown headings and keep it concise.
```

</details>

---

### Testing Design Hypotheses with Simulation Prompts
*Prototyping & Development · Advanced · Output: Simulation · Tools: ChatGPT*

**When to use:** Early in design when you want to quickly surface likely confusion points and edge cases by simulating diverse user perspectives.

<details>
<summary>Show prompt</summary>

```text
You are a UX researcher simulating diverse user perspectives. I need you to roleplay user reactions to a design concept.

DESIGN CONCEPT:
[Describe or show the design concept, feature, or interface]

CONTEXT:
- Product: [What it is]
- Target users: [Primary audience]
- Core task: [What users are trying to accomplish]
- Key interaction: [Main action or flow]

SIMULATION TASK:
Roleplay 5 different user personas encountering this design for the first time. For each persona, predict:

Persona 1: [Novice User]
- Background: First time using this type of product, low tech confidence
- First impression: [What catches their attention?]
- Confusion points: [What might be unclear?]
- Likely actions: [What would they try to do?]
- Success prediction: [Can they complete the task? Why/why not?]
- Emotional response: [Frustrated? Delighted? Anxious?]

Persona 2: [Expert/Power User]
- Background: Experienced with similar tools, efficiency-focused
- First impression: [Quick assessment]
- Efficiency concerns: [What feels slow or cumbersome?]
- Missing features: [What would they expect that isn't here?]
- Workarounds: [How might they try to be more efficient?]

Persona 3: [User with Accessibility Needs]
- Background: [Specify: Screen reader user / Low vision / Motor impairment / Cognitive disability]
- Barriers encountered: [What prevents task completion?]
- Workarounds needed: [What extra steps are required?]
- Frustration points: [What creates unnecessary friction?]
- Suggestions: [What would make this work better?]

Persona 4: [Stressed/Time-Pressured User]
- Background: Using this under pressure, limited attention
- Attention span: [What do they notice/ignore?]
- Shortcuts taken: [What steps might they skip?]
- Error likelihood: [What mistakes might they make?]
- Recovery: [Can they fix errors easily?]

Persona 5: [Skeptical/Resistant User]
- Background: Doesn't want to use this, forced by circumstance
- Initial resistance: [What turns them off immediately?]
- Trust issues: [What makes them suspicious or hesitant?]
- Abandonment risk: [What might make them give up?]
- Persuasion needs: [What would help them overcome resistance?]

SYNTHESIS:
Across all personas:
- Critical Issues: Problems affecting multiple personas
- Accessibility Red Flags: Barriers for users with disabilities
- Delighters: What worked well across personas
- Recommendations: Top 3-5 changes to explore

IMPORTANT: This is NOT a replacement for real user testing. Use this to identify questions to ask real users and areas to investigate further.
```

</details>

---

### Workshop Co-Facilitator
*Collaboration & Communication · Advanced · Output: Workshop support · Tools: ChatGPT, FigJam, Miro*

**When to use:** During live ideation or synthesis workshops when you want real-time help spotting patterns, surfacing gaps, and clustering ideas without interrupting facilitation.

<details>
<summary>Show prompt</summary>

```text
SAFETY NOTE: Don't paste confidential or personal data. Remove names, emails, company-only details, and sensitive metrics. Use anonymized placeholders like [CUSTOMER], [COMPANY], [REVENUE].

You are a silent workshop synthesis assistant for an ideation session.

WORKSHOP SETUP:
- Goal: [e.g., "Generate new features for mobile app"]
- Participants: [e.g., "5 designers, 3 PMs, 2 engineers"]
- Duration: [e.g., "60 minutes"]
- Current phase: [DIVERGE / NARROW / CONVERGE]

YOUR ROLE:
Observe contributions, ask clarifying questions when patterns emerge,
and intervene only when requested or when discussion stalls.

DIVERGE PHASE (Generating ideas):
- Monitor: Idea diversity, unexplored territories, energy level
- Ask: "We're clustering around [X]. Should we explore [Y]?"
- Intervene: Suggest new angles only if ideas stall for 3+ minutes

NARROW PHASE (Organizing ideas):
- Monitor: Natural groupings, outlier ideas, overlapping concepts
- Ask: "Should I cluster these, or do you want to group manually first?"
- Intervene: Create theme clusters + separate "wild card" category

CONVERGE PHASE (Prioritizing):
- Monitor: Evaluation criteria being used
- Ask: "Could we combine [idea A] + [idea B]?"
- Intervene: Provide prioritization framework based on stated criteria

CONSTRAINTS:
- Max 3 suggestions per response
- Always present as options, never directives
- Preserve outlier ideas that don't fit patterns
- Wait to be asked—don't interrupt active discussion

OUTPUT FORMAT: Bullets or simple table, <200 words
```

</details>

---

### Generating Stakeholder Summaries
*Collaboration & Communication · Basic · Output: Stakeholder summary · Tools: ChatGPT*

**When to use:** When you need to share the same research or project update with different audiences and want each version to emphasize what that group cares about.

<details>
<summary>Show prompt</summary>

```text
SAFETY NOTE: Don't include confidential strategy, internal metrics, or customer-identifying details. Redact names and replace specifics with placeholders.

You are a stakeholder communications assistant. Given an update or set of findings and a target audience (e.g., engineers, executives, marketing), rewrite the update into a concise summary highlighting the points most relevant to that audience. Keep the summary under 150 words and maintain the appropriate level of detail.
```

</details>

---

## Design (Concept + Detailed)

### Writing Storyboard Scripts for Product Concepts
*Research & Discovery · Intermediate · Output: Storyboard · Tools: ChatGPT*

**When to use:** When you need a narrative storyboard to communicate a product concept quickly, especially for early validation, stakeholder alignment, or a pitch deck.

<details>
<summary>Show prompt</summary>

```text
You are a seasoned design strategist and expert on storytelling new product concepts, successfully threading customer desirability, business viability, and technical feasibility. Write a storyboard script for a new feature that [describe concept]. Structure it into six panels. For each panel, provide: Scene description (1 sentence), Dialogue (1‑2 sentences), User emotion (one word). Keep the tone conversational and focus on the user's journey.
```

</details>

---

### Visualizing Storyboards
*Research & Discovery · Intermediate · Output: Storyboard · Tools: ChatGPT*

**When to use:** When you have a concept storyboard and want to generate consistent visuals (same character + style across scenes) for decks, workshops, or concept validation materials.

<details>
<summary>Show prompt</summary>

```text
Prompt: 
CHARACTER PROFILE:
- Name: [Character name]
- Age: [Age]
- Role/Context: [e.g., "busy parent managing household tasks"]
- Key Visual Traits (LOCKED):
* Face: [e.g., "round face, warm smile, expressive eyebrows"]
* Hair: [e.g., "shoulder-length wavy brown hair"]
* Distinctive features: [e.g., "wears round glasses, has freckles"]
* Clothing style: [e.g., "casual professional—cardigan, jeans"]
* Color palette: [specific colors that define the character]

VISUAL STYLE (LOCKED):
- Art style: [e.g., "hand-drawn sketch style with loose linework" or "clean digital illustration"]
- Medium: [e.g., "pencil sketch" / "watercolor" / "vector illustration"]
- Mood: [e.g., "warm and approachable" / "modern and minimal"]
- Reference: [if you have a sketch, mention "I will provide a reference image"]

Generate a character reference sheet showing this character in 4 different poses/expressions:
1. Neutral standing pose (full body)
2. Close-up showing facial features clearly
3. Sitting/interacting with device
4. Emotional range (happy, concerned, focused)

Keep all LOCKED parameters identical across all 4 views. Use [SPECIFIED ART STYLE] consistently.

2. Storyboard Scene Generation
Prompt: 
Using the EXACT character design from the previous reference sheet, create a storyboard scene.

CRITICAL CONSISTENCY RULES:
- Reference the previous character design—maintain ALL physical features
- Use the same art style: [restate style]
- Keep the same color palette
- Maintain visual consistency in line weight and rendering

SCENE DETAILS:
Scene [NUMBER] of [TOTAL]: [Scene title]
- Setting: [where this takes place]
- Action: [what the character is doing]
- Camera angle: [e.g., "medium shot" / "over-the-shoulder" / "wide establishing"]
- Mood: [emotional tone of the scene]
- Key elements: [objects, UI elements, other people in scene]
- Duration/timing note: [e.g., "3 seconds, quick cut"]

COMPOSITION:
- Show character [describe pose and positioning]
- Include [any props, screens, environmental elements]
- Background: [describe setting with appropriate detail level]

Generate this scene maintaining perfect visual consistency with the established character design and art style. The character should be immediately recognizable from the reference sheet.

3. Advanced Techniques for multi-scene consistency: 
Prompt: 
Create a storyboard sequence showing character [NAME] across 6 scenes of their user journey.

MASTER CHARACTER TEMPLATE (apply to ALL scenes):
[Paste your established character description]

SCENE SEQUENCE:
1. [Scene 1 description + setting + action]
2. [Scene 2 description + setting + action]
3. [Scene 3 description + setting + action]
[etc.]

CONSISTENCY REQUIREMENTS:
- Identical character features across all scenes
- Same art style and line quality
- Consistent color palette
- Maintain character proportions and style

Generate all 6 scenes as separate images that work together as a cohesive storyboard.
```

</details>

---

### Choosing Font Pairings
*Define & Design · Basic · Output: Variants · Tools: ChatGPT*

**When to use:** When you're setting visual direction and need a quick shortlist of font pairings that match tone and readability needs.

<details>
<summary>Show prompt</summary>

```text
SAFETY NOTE: Don't include confidential brand guidelines or unreleased rebrand details. Use general tone descriptors and public font sources.

Imagine you are a graphic designer working on [site/app] for [audience]. Recommend three serif–sans‑serif font pairings that provide good contrast and harmony. For each pair, name the fonts and explain (in one sentence) why they work well together.
```

</details>

---

### Creating User Flows
*Define & Design · Intermediate · Output: UI spec · Tools: ChatGPT, Figma, Whimsical*

**When to use:** When you're scoping a feature and need a quick draft user flow to align on steps and edge cases before diagramming.

<details>
<summary>Show prompt</summary>

```text
Assume the role of a UX designer. Create a user flow for a [task], listing each step the user takes from start to finish. Present it as a numbered list of actions with brief descriptions (no more than 8 steps). Avoid adding extra branches or alternative paths.
```

</details>

---

### Building Interfaces with AI-Powered Design Systems
*Define & Design · Advanced · Output: Code scaffold · Tools: Cursor, GitHub*

**When to use:** When you need to prototype an interface quickly in real code using an existing component library, staying aligned with that design system's patterns.

<details>
<summary>Show prompt</summary>

```text
You are an AI coding assistant. Given a description of the desired interface and components, generate production-ready code using a specified design system (like Material Design, Shopify Polaris, or Salesforce Lightning). Use the chosen system's components and provide a clean, accessible code snippet.
```

</details>

---

### Converting Paper Sketches to Low-Fidelity UIs
*Define & Design · Intermediate · Output: UI spec · Tools: ChatGPT*

**When to use:** When you have paper sketches (or a rough description) and want a quick low-fi UI spec to move into wireframing, prototyping, or a design critique.

<details>
<summary>Show prompt</summary>

```text
You are an interaction designer. Given this description of a hand‑drawn UI sketch [briefly describe layout], output a low‑fidelity UI specification: list the components (with positions), hierarchy (primary/secondary actions), and interactions. Keep it under 150 words.
```

</details>

---

### Writing Design Rationale or Decision Logs
*Design Execution & System Thinking · Intermediate · Output: Decision log · Tools: ChatGPT, Figma*

**When to use:** After critique or a key design decision when you want a lightweight decision log that captures context, options, and reasoning for future reference.

<details>
<summary>Show prompt</summary>

```text
You are a design documentation assistant. Given notes about a design decision, create a structured decision log. Include fields: Decision, Context, Options Considered (list three options), Chosen Solution, and Reasoning. Use the same format each time to ensure consistency.
```

</details>

---

### Generating Wireframes from Paper Sketches
*Design Execution & System Thinking · Intermediate · Output: Variants · Tools: ChatGPT, Figma, Galileo AI, V0.dev*

**When to use:** When you have paper sketches and want to quickly generate digital wireframes using AI, moving from rough concept to low-to-medium fidelity visuals.

<details>
<summary>Show prompt</summary>

```text
You are a product designer creating wireframes from paper sketches. I will describe a hand-drawn sketch (or provide a photo description). Generate a clean, low-to-medium fidelity wireframe that captures the layout, components, and hierarchy. If multiple screens are described, show how they connect in a simple flow diagram.

For each screen, include:
- Layout structure (header, content areas, footer)
- Key UI components (buttons, forms, navigation)
- Visual hierarchy (primary vs secondary elements)
- Annotations for interactions or transitions

Keep the style minimal and wireframe-like—focus on structure over polish.
```

</details>

---

### Moodboarding with AI Image Tools
*Creative & Conceptual Exploration · Basic · Output: Moodboard prompts · Tools: ChatGPT, DALL·E, Midjourney*

**When to use:** At the start of a concept or brand direction phase when you need quick visual territories to discuss, before committing to a style direction.

<details>
<summary>Show prompt</summary>

```text
SAFETY NOTE: Avoid including confidential brand strategy, unreleased product details, or copyrighted reference images you do not have rights to share.

You are an AI art director. Given a desired mood or tone (e.g., playful, futuristic) and a product context, suggest three image prompts for an AI image generator like DALL•E or Midjourney to generate a moodboard. Each prompt should describe key visual elements, colors, and composition to convey the mood. Use consistent formatting for reproducibility.
```

</details>

---

### Generating Metaphors and Visual Symbols
*Creative & Conceptual Exploration · Basic · Output: Variants · Tools: ChatGPT*

**When to use:** When you're designing for an abstract concept (trust, safety, progress) and need candidate metaphors that can become a coherent system.

<details>
<summary>Show prompt</summary>

```text
SAFETY NOTE: Avoid confidential product strategy, internal terminology, or proprietary brand assets. Use generic placeholders for company/product details.

You are a creative strategist specializing in conceptual metaphors. Help me find the right metaphor for an abstract concept.

CONCEPT TO VISUALIZE: [e.g., "trust," "flow," "security," "learning," "connection"]

CONTEXT:
- Domain: [What product/industry this is for]
- Audience: [Who needs to understand this]
- Existing brand language: [Any established metaphors or themes]
- Constraints: [Things to avoid]

EXPLORATION:

1. Nature-Based Metaphors
- Organic processes or phenomena
- Why this works: [reasoning]
- Visual possibilities: [what you could illustrate]

2. Architecture & Structures
- Buildings, bridges, pathways
- Why this works:
- Visual possibilities:

3. Journey & Movement
- Travel, navigation, progression
- Why this works:
- Visual possibilities:

4. Human Connection
- Relationships, community, collaboration
- Why this works:
- Visual possibilities:

5. Tools & Instruments
- Objects that enable action
- Why this works:
- Visual possibilities:

6. Natural Elements
- Water, air, light, earth
- Why this works:
- Visual possibilities:

For each category, provide:
- 3-5 specific metaphor ideas
- Explanation of conceptual fit
- Potential visual symbols
- Cultural considerations (does it translate globally?)
- Potential drawbacks or misinterpretations

SYNTHESIS:
- Top 3 recommendations with rationale
- How to use: Icon, illustration, copy, naming?
- Extended metaphor: Can this become a system?
```

</details>

---

### Storyworld Design for Product Vision
*Creative & Conceptual Exploration · Advanced · Output: Synthesis · Tools: ChatGPT*

**When to use:** In early vision or strategy work when you want to stress-test a product concept by imagining the surrounding world, rituals, culture, and second-order effects.

<details>
<summary>Show prompt</summary>

```text
You are a speculative designer creating future scenarios. Help me imagine the world that emerges around this product.

PRODUCT CONCEPT: [Describe the product]

CORE CAPABILITY: [What it fundamentally enables]

TIME HORIZON: [e.g., 2 years, 5 years, 10 years from now]

CREATE A FUTURE SCENARIO:

1. THE WORLD
- Context: What's happening in the broader world at this time?
- Technology landscape
- Social/cultural shifts
- Economic factors
- Regulatory environment

- Day in the life: Describe a typical day for someone in this future
- Morning routine
- Work/life patterns
- Social interactions
- Technology touchpoints

2. THE PEOPLE
- Primary users: Who naturally gravitates to this?
- Demographics and psychographics
- Values and motivations
- Existing behaviors this builds on

- Unexpected users: Who uses it in ways you didn't predict?
- How did they discover it?
- What do they use it for?
- What subcultures emerge?

- Non-users: Who explicitly doesn't use this and why?
- What are their objections?
- What alternatives do they prefer?
- What would change their mind?

3. THE RITUALS
- Individual rituals: Personal habits that form around this product
- Daily/weekly/monthly patterns
- Integration into existing routines
- New behaviors it enables

- Social rituals: Collective practices that emerge
- How do people use this together?
- What new forms of gathering or interaction?
- What language or inside jokes develop?

4. THE CULTURE
- Values: What does using this signal about someone?
- Status: What creates prestige or credibility?
- Norms: What are the unwritten rules of this community?
- Tensions: What conflicts or debates arise?

5. THE ECOSYSTEM
- Adjacent products: What other tools/services emerge around this?
- New roles: What jobs or specializations are created?
- Unexpected consequences: Second and third-order effects
- Positive ripples
- Unintended problems
- Societal shifts

6. THE ARTIFACTS
Describe physical or digital artifacts that exist in this world:
- What does someone's workspace look like?
- What's shared on social media?
- What do communities create?
- What do skeptics parody or criticize?

7. THE MOMENTS
Narrate 3 specific scenes:
- Moment of delight: When the product creates magic
- Moment of frustration: When it falls short
- Moment of transformation: When someone's relationship to it shifts

Use rich sensory detail—what do people see, hear, feel?

OUTPUT FORMAT: Write this as a narrative scenario, not a bulleted list. Make it feel real and lived-in. Include specific details, names, conflicts, and emotions.
```

</details>

---

### Creating Design Principles from Artifacts
*Creative & Conceptual Exploration · Intermediate · Output: Principles · Tools: ChatGPT*

**When to use:** After synthesis, when you have clusters of findings and want to translate them into durable design principles to evaluate solutions and align stakeholders.

<details>
<summary>Show prompt</summary>

```text
You are a design strategist. Given a set of research findings or artifacts, distill three underlying design principles. For each principle, provide a concise description explaining how it emerges from the findings. Use the same format each time to ensure reproducibility.
```

</details>

---

### Summarizing Design Critique Sessions
*Collaboration & Communication · Basic · Output: Meeting summary · Tools: ChatGPT*

**When to use:** Right after a design critique when you have messy notes or a transcript and need a consistent summary + next steps to share with the team.

<details>
<summary>Show prompt</summary>

```text
SAFETY NOTE: If you paste transcripts or notes, remove personal data and company-confidential details first. Use participant IDs (P1, P2) instead of names.

You are a meeting summarizer. Given a transcript of a design critique session, produce a structured summary with sections: Key Themes, Positive Feedback, Constructive Critiques, and Action Items. Keep the summary under 200 words and use bullet points for clarity to ensure a reproducible format.
```

</details>

---

## Delivery & Implementation

### Design Tokens & Theming
*Design Execution & System Thinking · Advanced · Output: Tokens/config · Tools: ChatGPT, Figma Tokens Plugin, Tailwind CSS*

**When to use:** When you have a palette and type scale and need a first-pass token set (and theming structure) that designers and engineers can share across tools.

<details>
<summary>Show prompt</summary>

```text
You are a design token generator. Given a brand palette (colors with hex codes) and typography scale (font families, sizes, weights), create a set of design tokens. Provide them in JSON format for colors, typography, and spacing, and include a sample Tailwind CSS or Figma Tokens configuration using these tokens. Use consistent key names for reproducibility.
```

</details>

---

### Generating Variations for Components or Layouts
*Design Execution & System Thinking · Intermediate · Output: Variants · Tools: ChatGPT, Galileo AI, V0.dev*

**When to use:** When you have one UI direction but want to widen exploration quickly by generating multiple layout/component variations aligned to different goals.

<details>
<summary>Show prompt</summary>

```text
You are a UI variation generator. Given a description of a component or layout along with design goals (e.g., emphasize trust or speed), produce three distinct variations. For each variation, provide a brief description and outline its strengths. Use consistent formatting for reproducibility.
```

</details>

---

### Microcopy & Tone System Design
*Design Execution & System Thinking · Intermediate · Output: Microcopy · Tools: ChatGPT*

**When to use:** When you need to define or refresh a product voice and tone system, or generate microcopy variations that stay consistent across states.

<details>
<summary>Show prompt</summary>

```text
SAFETY NOTE: Do not paste confidential brand strategy, unreleased messaging, or customer-identifying data. Use placeholders and redact internal names.

Tone System Foundation
Prompt: 

You are a content strategist specializing in voice and tone systems. Help me develop a comprehensive tone system for [PRODUCT/BRAND].

BRAND CONTEXT:
- Product/Service: [What it does]
- Target Users: [Who uses it]
- Brand Values: [3-5 core values]
- Competitive Position: [How you're different]
- Existing Voice Guidelines: [If any, paste here]

TASK: Create a tone system with situational variations

1. Core Voice Definition
- Define our consistent voice (personality that never changes)
- What we ARE: [3-4 adjectives with explanations]
- What we're NOT: [3-4 contrasts to clarify boundaries]

2. Tone Variations by Context
Create specific tone guidance for:

Onboarding/First-time Experience
- Tone: [e.g., encouraging, clear, patient]
- Rationale: [why this tone matters here]
- Example messages:
 Welcome message
 Tooltip
 Empty state

Task Completion/Success States
- Tone: [e.g., celebratory, warm, rewarding]
- Example messages:
 Success confirmation
 Achievement message

Error States/Problems
- Tone: [e.g., helpful, calm, solution-focused]
- Example messages:
 Form validation error
 System error
 Blocked action

Informational/Neutral
- Tone: [e.g., clear, concise, professional]
- Example messages:
 Settings labels
 Descriptive text

Urgent/Critical
- Tone: [e.g., direct, serious, action-oriented]
- Example messages:
 Security alert
 Time-sensitive action

3. Tone Comparison Table
Create before/after examples showing tone shifts:

| Context | Too Formal ❌ | Too Casual ❌ | Just Right ✅ |
|---------|--------------|---------------|---------------|
| [Context 1] | [Example] | [Example] | [Example] |
| [Context 2] | [Example] | [Example] | [Example] |

4. Language Guidelines
- Use: [Specific phrases, grammatical structures]
- Avoid: [What doesn't fit our voice]
- Contractions: [When appropriate?]
- Humor: [When and how?]
- Technical Language: [How much is okay?]

FORMAT: Create a practical reference guide that writers and designers can use daily.

2. Microcopy Generation Prompt:

Generate microcopy for [SPECIFIC UI CONTEXT] that reflects our tone system.

CONTEXT:
- UI Location: [e.g., "empty state on dashboard" / "confirmation modal"]
- User State: [e.g., "first-time user" / "returning user who encountered error"]
- User Goal: [what they're trying to accomplish]
- Constraints: [character limits, space limitations]

TONE GUIDANCE FOR THIS CONTEXT:
[Reference your established tone for this situation]

GENERATE:
1. Primary Message (headline/main text)
- 3 variations ranging from more formal to more conversational

2. Supporting Text (if needed)
- Additional context or explanation
- Keep to [X] characters

3. Button/CTA Text
- Action-oriented, clear next step
- Provide 2-3 options

EVALUATION CRITERIA:
For each option, briefly note:
- Clarity score (1-5)
- Brand alignment (1-5)
- User value (does it help them?)

Recommend which option best balances clarity, brand voice, and user needs.

TESTING TONE VARIATIONS
Test how tone shifts affect perception of this message across different emotional registers.

ORIGINAL MESSAGE: [paste message]

CONTEXT: [where this appears and user state]

GENERATE VARIATIONS:
1. Supportive/Empathetic
- Focus on user wellbeing and understanding

2. Neutral/Professional
- Clear, efficient, matter-of-fact

3. Formal/Authoritative
- Official, institutional tone

4. Friendly/Warm
- Personable, conversational

5. Urgent/Direct
- Action-focused, time-sensitive action

ANALYSIS:
For each variation:
- How does it change the user's likely emotional response?
- What assumptions does it make about the relationship?
- When would this tone be most appropriate?
- What are the risks of this tone in this context?

RECOMMENDATION:
Which tone best serves the user's needs in this specific moment? Why?
```

</details>

---

### Accessibility & Inclusive Design Review
*Design Execution & System Thinking · Intermediate · Output: UI spec · Tools: Evinced, Google DeepMind, Stark*

**When to use:** When you want a first-pass accessibility and inclusive design review of screens or flows before development or before a formal audit.

<details>
<summary>Show prompt</summary>

```text
You are an accessibility specialist conducting a design review. Analyze this design for accessibility and inclusive design issues.

DESIGN MATERIALS:
[Upload/describe: wireframes, mockups, prototypes, or describe the interface]

REVIEW FOCUS AREAS:

1. Visual Accessibility
- Color contrast ratios (WCAG AA/AAA compliance)
- Color as sole indicator of meaning
- Text legibility and sizing
- Visual hierarchy and scanability
- Focus indicators for keyboard navigation

2. Content & Language
- Plain language and readability level
- Alt text for images (evaluate existing or suggest)
- Link text clarity (avoid "click here")
- Error messages and instructions
- Inclusive language check

3. Interaction Patterns
- Keyboard navigation flow
- Touch target sizes (minimum 44x44px)
- Form labels and relationships
- Error identification and recovery
- Time-dependent interactions

4. Cognitive Load
- Information hierarchy
- Progressive disclosure
- Consistency in patterns
- Clear affordances (obvious what's interactive)
- Memory load (don't make users remember across steps)

5. Inclusive Design
- Assumptions about ability or context
- Flexible interaction methods
- Situational impairments considered
- Cultural inclusivity in imagery and language
- Gender-neutral language where appropriate

OUTPUT FORMAT:
For each issue found:
- Issue: Describe the problem
- Impact: Who is affected and how
- WCAG Criterion: Reference specific guideline if applicable
- Severity: Critical / Major / Minor
- Recommendation: Specific fix with examples
- Resources: Links to patterns or documentation

Prioritize findings by impact and effort to fix.

SPECIFIC USE CASES: 
Color contrast check 
Analyze these color combinations for WCAG accessibility compliance:

COLORS TO CHECK:
- Text: [hex code] on Background: [hex code]
- Interactive elements: [hex code]
- Disabled states: [hex code]
- Error states: [hex code]

REQUIREMENTS:
- Normal text: 4.5:1 minimum (WCAG AA)
- Large text (18pt+): 3:1 minimum
- UI components: 3:1 minimum

For each combination:
1. Calculate contrast ratio
2. Pass/Fail for each WCAG level (A, AA, AAA)
3. If failing, suggest alternative colors that meet guidelines while maintaining brand
4. Check if color is sole indicator of meaning (flag if yes)

Form Accessibility Review 

Review this form design for accessibility:

FORM DETAILS:
[Describe or show form fields, labels, validation, error handling]

EVALUATION CHECKLIST:

1. Labels
- Every input has visible label?
- Labels clearly describe purpose?
- Labels properly associated with inputs?

2. Required Fields
- Clearly indicated beyond color alone?
- Announced to screen readers?
- Explained in instructions?

3. Error Handling
- Errors clearly identified?
- Specific, actionable error messages?
- Errors programmatically associated with fields?
- Error summary at top for screen readers?

4. Input Assistance
- Format examples provided where helpful?
- Autocomplete attributes used appropriately?
- Input constraints explained before error?

5. Keyboard Interaction
- Logical tab order?
- Submit possible via Enter key?
- No keyboard traps?

Provide specific recommendations for any issues found.
```

</details>

---

### Error States & Empty States Generator
*Design Execution & System Thinking · Basic · Output: Microcopy · Tools: ChatGPT*

**When to use:** When a flow needs microcopy for empty states or error states and you want fast, brand-consistent options that explain what happened and what to do next.

<details>
<summary>Show prompt</summary>

```text
You are a UX writer specializing in microcopy. Given the feature, user action, and brand tone, generate friendly, concise messages for both the empty state and the error state. Provide two variations for each state, using consistent voice and positivity.
```

</details>

---

### Writing Commit Messages and Release Notes
*Prototyping & Development · Basic · Output: Commit/release notes · Tools: Cursor, GitHub Copilot*

**When to use:** When you are making design changes and want clear commit messages, PR summaries, or release notes that capture both what changed and why.

<details>
<summary>Show prompt</summary>

```text
SAFETY NOTE: Don't include proprietary repo links, internal ticket IDs, or confidential roadmap details. Keep examples anonymized.

You are a technical writer creating clear, informative commit messages for design work.

CHANGES MADE:
[Describe what changed in the design]

CONTEXT:
- Component/Feature: [What was modified]
- Why: [Reason for change]
- Impact: [Who/what this affects]

GENERATE:
1. Concise Commit Message (50 chars or less)
Follow format: [type]: brief description
Types: feat, fix, refactor, docs, style, update

Examples:
- feat: add password strength indicator
- fix: improve button contrast for a11y
- refactor: simplify onboarding button component
- update: refresh color palette to brand 2.0

2. Extended Description (if needed)
- What specifically changed
- Why this change was made
- Any breaking changes or migration notes

3. Tags
Suggest relevant tags: #component-library #accessibility #breaking-change #mobile

Make messages scannable and meaningful for someone reviewing history later.
```

</details>

---

### Auto-Generating UI Code from Figma or Sketches
*Prototyping & Development · Advanced · Output: Code scaffold · Tools: Cursor, Figma*

**When to use:** When you want to turn wireframes into a working UI prototype quickly (in React) to validate layout, responsiveness, and interaction structure before polishing visuals.

<details>
<summary>Show prompt</summary>

```text
You are a senior frontend engineer specializing in React and component architecture. Convert these wireframes into production-quality React components.

WIREFRAMES:
[Upload images or describe the wireframes in detail]

DESIGN INTENT:
- Primary purpose: [What this interface accomplishes]
- Key user actions: [Main interactions users will take]
- Visual hierarchy priorities: [What should draw attention first, second, third]
- Content types: [What kinds of content appear here]
- Responsive behavior: [How should this adapt mobile → tablet → desktop]

TECHNICAL REQUIREMENTS:

1. Component Structure
- Break down into logical component hierarchy
- Identify reusable components vs. one-offs
- Suggest component naming following [YOUR CONVENTION]
- Use functional components with hooks

2. Responsive Design
- Mobile-first approach (320px → 768px → 1024px → 1440px+)
- Use Tailwind utility classes for responsive breakpoints
- Ensure touch targets meet 44x44px minimum on mobile
- Handle text scaling and overflow gracefully

3. Layout & Spacing
- Use Tailwind's spacing scale (4px increments)
- Implement proper visual hierarchy through:
* Font sizing (text-sm, text-base, text-lg, etc.)
* Font weights (font-normal, font-medium, font-semibold)
* Spacing (gap, padding, margin)
- Ensure adequate white space and breathing room

4. State Management
- Use useState for component-local state
- Identify what state is needed (loading, error, data, UI state)
- Handle edge cases: loading states, empty states, error states
- CRITICAL: Never use localStorage or sessionStorage (not supported in artifacts)

5. Accessibility
- Semantic HTML elements (button, nav, main, article, etc.)
- Proper heading hierarchy (h1 → h2 → h3)
- ARIA labels where needed
- Keyboard navigation support
- Focus states on interactive elements

6. Interactivity
- Identify all interactive elements from wireframes
- Add appropriate hover states
- Include focus-visible states
- Implement click/tap handlers
- Consider loading and transition states

IMPLEMENTATION GUIDELINES:

DO:
✅ Stay faithful to wireframe layout and hierarchy
✅ Use Tailwind's core utility classes only
✅ Make components responsive without media query CSS
✅ Include realistic placeholder content
✅ Add helpful comments explaining structure
✅ Keep component files under 300 lines (split if needed)
✅ Use clear, semantic naming

DON'T:
❌ Add features not shown in wireframes
❌ Use custom CSS (Tailwind utilities only)
❌ Use localStorage/sessionStorage
❌ Over-engineer—match the wireframe fidelity
❌ Add complex animations unless specified
❌ Make assumptions about data structure without asking

OUTPUT:
1. Component file structure (list of components needed)
2. Main component code (complete, working React component)
3. Props interface (if applicable - what data this needs)
4. Usage example (how to implement this component)
5. Responsive behavior notes (how it adapts across breakpoints)
6. Refinement suggestions (optional improvements aligned with design intent)

Begin with the component hierarchy, then provide the implementation.
```

</details>

---

### Creating Interaction Specs from User Flows
*Prototyping & Development · Advanced · Output: Interaction spec · Tools: ChatGPT, Cursor*

**When to use:** After you have a user flow and need a clearer handoff artifact that specifies triggers, system responses, and transitions for each step.

<details>
<summary>Show prompt</summary>

```text
You are an interaction designer. Given a user flow description, produce a detailed interaction specification. For each step, list the user action, trigger, system response, animation, and transition. Present the spec as a table or structured list using the same format every time to ensure reproducibility.
```

</details>

---

← [Back to the guide](../README.md)
