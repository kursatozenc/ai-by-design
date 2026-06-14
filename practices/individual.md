# Individual practices

Practices at the individual scale, where a single person builds their own AI fluency and habits.

## Self-Paced AI Academies
*Individual · Medium effort · Training · Async · Skill Building*

Self-paced AI academies are structured internal learning programs that guide employees through progressive AI skill-building via curated modules, hands-on exercises, and assessments — delivered through platforms like LinkedIn Learning, Workday Learning, or custom LMS instances. Microsoft's AI Skills Initiative and Google's AI Essentials program both follow this model, offering role-differentiated paths so a marketer and a data analyst follow different tracks toward the same fluency baseline. Learners work at their own pace but within organizational cohorts, so there's social accountability without scheduling pressure. The output is a measurable credential tied to real capability, not just course completion — often linked to performance review cycles or internal mobility.

**How to run it:**
1. Audit your existing LMS catalog and identify gaps against role-specific AI competencies (e.g., prompt writing for content teams, data interpretation for analysts), then commission or license modules that fill those gaps — Microsoft used LinkedIn Learning's AI library as the foundation before building proprietary content on top.
2. Structure learning paths as role-specific tracks with a shared foundational module (AI concepts, responsible use, org policy), then branch into role-relevant applications — this prevents both under-preparation and irrelevant content that kills completion rates.
3. Tie completion milestones to something visible and valued in the organization — a digital credential displayed on the intranet profile, a Slack role, or eligibility for advanced pilot programs — so finishing a module has a clear payoff beyond the learning itself.

Reference: [learn.microsoft.com](https://learn.microsoft.com/en-us/ai/)

---

## Prompt Practice Logs
*Individual · Low effort · Experiment · Async · Skill Building*

A prompt practice log is a personal record — kept in Notion, a shared doc, or even a simple spreadsheet — where an individual captures the prompts they write, the outputs they receive, what worked, what didn't, and what they changed on the next attempt. The practice turns what is typically informal trial-and-error into a deliberate learning loop that compounds over time. Teams at HubSpot and Salesforce have encouraged this through internal AI learning sprints, where employees share excerpts from their logs in team retrospectives. The log becomes a personal prompt portfolio and a source of institutional knowledge when shared.

**How to run it:**
1. Give people a simple, low-friction template — task context, the prompt used, the output received, a one-line rating, and what you'd change next time — and host it somewhere they already work (Notion, Google Docs, Confluence) so logging doesn't require switching tools.
2. Set a weekly five-minute ritual: at the end of a work session, log the most interesting or frustrating prompt interaction of the day — specificity matters more than volume, so one detailed entry beats five bullet points.
3. Create a lightweight sharing norm: once a month, each team member brings their single best prompt from their log to a team meeting — this surfaces learnings without requiring people to publicly expose failures, and gradually builds the team prompt library organically.

Reference: [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/prompt-engineering)

---

## AI Office Hours
*Individual · Low effort · Support · Live · Support & Coaching*

AI office hours are recurring, low-barrier drop-in sessions — typically 30–60 minutes, weekly or biweekly — where employees bring real work problems and get live, hands-on help using AI tools to address them. Unlike training courses, office hours are demand-driven: the facilitator (often an AI champion or L&D specialist) responds to whatever a person is actually stuck on that week. IBM and Accenture have both run variations of this model at scale, embedding facilitators within business units rather than centralizing them in IT. The format builds confidence faster than any course because it uses real tasks, not synthetic exercises.

**How to run it:**
1. Book a recurring slot on a shared calendar and host it in a low-stakes format — a video call with screen sharing, or a physical room with a laptop projected — and explicitly invite people to bring half-formed problems or things that "didn't work last week," setting the expectation that struggle is the point of attending.
2. Have the facilitator co-pilot live: they work through the task with the person rather than just explaining how to do it, so attendees leave with a completed artifact and a mental model of the process, not just instructions to follow later.
3. Keep a running log of questions and solutions from each session — anonymized if needed — and circulate it as a brief after the session so non-attendees benefit from what was covered and the content accumulates into a searchable FAQ over time.

Reference: [learnprompting.org](https://learnprompting.org/)

---

## Micro-learning Modules
*Individual · Low effort · Training · Async · Skill Building*

Micro-learning modules are short, focused learning interventions — typically three to seven minutes — delivered in the flow of work through Slack, email, Teams, or an LMS push notification, rather than requiring employees to navigate to a learning platform. The format works because it meets people where attention is available: between meetings, during a commute, or at the start of a workday. Salesforce's Trailhead and HubSpot's internal Academy both use this pattern, with short video walkthroughs, one-page tip sheets, or interactive quizzes that teach a single skill or concept at a time. The cumulative effect of consistent micro-exposure outperforms quarterly training marathons for retention and behavior change.

**How to run it:**
1. Design each module around a single, named behavior change — "how to write a better system prompt" or "when not to use AI output without checking it" — rather than a topic area, so the learning objective is immediately actionable and the module stays short enough to finish in one sitting.
2. Deliver modules through a channel employees already check daily (a dedicated Slack channel, a weekly email digest, or a Teams tab) and include one hands-on prompt or exercise at the end so the learning transfers immediately into practice rather than sitting as abstract knowledge.
3. Sequence modules deliberately over a rolling eight-to-twelve week curriculum — starting with foundational concepts, moving into role-relevant applications, then finishing with responsible use and edge cases — so the drip feels like a coherent journey rather than random tips.

Reference: [coursera.org](https://www.coursera.org/articles/microlearning)

---

## Personal Prompt Playgrounds
*Individual · Low effort · Experiment · Any · Skill Building*

A personal prompt playground is a pre-approved, sandboxed environment where employees can experiment with AI tools using non-sensitive data without risk of violating data governance policies, exposing customer information, or affecting production systems. Organizations like Microsoft (through Azure AI Studio environments) and large financial institutions like HSBC have established these sandboxes specifically because fear of doing something wrong is one of the most common barriers to experimentation. The playground includes approved models, clear guardrails about what data can be used, and sometimes example scenarios to get people started. It removes the ambiguity of "can I use this?" and replaces it with a clear, safe space for curiosity.

**How to run it:**
1. Work with IT and legal to define what counts as "safe to experiment with" — synthetic data, publicly available information, anonymized internal examples — and make that boundary explicit and easy to understand, so employees don't have to ask permission each time they want to try something new.
2. Provision the environment through tools people already have access to (a dedicated workspace in an existing AI tool, a shared Jupyter environment, or a company-licensed ChatGPT or Copilot instance with data controls enabled) rather than requiring a new tool request, which introduces friction and delays.
3. Seed the playground with three to five starter scenarios relevant to common job roles — "draft a client summary from these anonymized notes," "generate five subject line options for this campaign" — so employees who don't know where to start have something to riff on rather than staring at a blank prompt box.

Reference: [pmc.ncbi.nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC11756645/)

---

## AI Skills Gap Assessment
*Individual · Low effort · Support · Async · Measurement*

An AI skills gap assessment is a structured self-diagnostic — often a fifteen-to-thirty-minute survey or interactive tool — that maps an individual's current AI capabilities against a defined competency framework relevant to their role, producing a personalized gap report and recommended learning path. Google, Microsoft, and IBM have all published AI competency frameworks that organizations adapt internally for this purpose, scoring dimensions like prompt fluency, critical output evaluation, data literacy, and responsible use awareness. The assessment gives L&D teams aggregate data to prioritize investment and gives individuals a specific, credible answer to "what should I focus on?" rather than a generic suggestion to "learn more about AI." It works best when repeated every six to twelve months to track progression.

**How to run it:**
1. Build the assessment around a role-differentiated competency matrix — identify three to five AI skills that matter most for each major job family in your organization, then score each skill on a three-point scale (awareness, application, expertise) so the output is precise enough to guide action rather than just categorizing people as "basic" or "advanced."
2. Deploy it through a tool that produces an immediate, personalized output — a recommended learning path, a list of specific modules, or a prompt to book office hours — so the assessment has a clear next step rather than ending with a score that people file and forget.
3. Use aggregate (anonymized) results across teams to brief managers and L&D leads on where the highest-need skill gaps are concentrated, enabling targeted cohort-based learning interventions rather than relying on individuals to self-direct into areas they may not know they need.

Reference: [wildnetedge.com](https://www.wildnetedge.com/blogs/how-to-assess-ai-readiness-with-a-proven-ai-maturity-model)

---

## AI Fluency Badges & Credentials
*Individual · Low effort · Training · Async · Skill Building*

AI fluency badges are internal micro-credentials — issued through platforms like Credly, Workday, or a custom badge system — that certify demonstrated AI capability at defined levels (for example, Practitioner, Proficient, Expert) and are displayed on employee intranet profiles, email signatures, or internal directories. Microsoft's internal AI badge program and Salesforce's Trailhead certification system both use this mechanism to make skill progression visible and socially valued, which research on organizational learning consistently shows increases completion rates and sustained engagement. Critically, the most effective programs require demonstrated application — submitting a prompt portfolio, passing a scenario-based assessment, or completing a live challenge — rather than just logging course hours. The credential becomes a signal peers and managers can act on.

**How to run it:**
1. Define clear, observable criteria for each badge level — not "completed Module 3" but "submitted a prompt portfolio with five use-case examples and passed a scenario-based quality evaluation" — so the credential signals real capability and holds its meaning across the organization over time.
2. Integrate badges into existing systems employees already use (LinkedIn profile sync via Credly, Workday skills profile, Slack profile flair) so earning a badge has immediate visibility payoff — people are far more motivated when the reward is social recognition, not just a PDF in their downloads folder.
3. Create a tiered progression with a low entry bar (Practitioner badge achievable in a few hours) so the majority of employees have a reachable near-term goal, while Expert-level badges remain aspirational and tied to substantive contribution like running a prompt circle or contributing to the team prompt library.

Reference: [trailhead.salesforce.com](https://trailhead.salesforce.com/credentials/aiassociate)

---

## AI Onboarding Module
*Individual · Medium effort · Training · Async · Skill Building*

An AI onboarding module is a dedicated segment of the new hire onboarding journey — typically thirty to sixty minutes on day one or within the first week — that introduces the organization's AI tools, use policies, responsible use guidelines, and the specific ways AI is used in the new hire's role. Organizations that embed this earliest in the journey report higher baseline AI adoption among newer employees, because habits and norms form fast in the first weeks. Companies like Accenture and Deloitte have standardized this as a core onboarding component alongside IT setup and compliance training. The module should not just explain policy — it should give new hires their first hands-on prompt experience with an approved tool before their first week ends.

**How to run it:**
1. Position the AI module immediately after IT setup in the onboarding sequence — so new hires have their tool access confirmed and their first prompt experience on the same day, creating a positive association between "I have my accounts" and "I can already do something useful with AI."
2. Include a role-specific use case in the module — not a generic demo, but a realistic scenario from the new hire's actual team — so the relevance is immediate and the person leaves with a mental model of how AI fits their specific work, not just the organization's AI strategy in the abstract.
3. End the module with a warm handoff: introduce the new hire to their team's AI champion, send them the link to the prompt library and sandbox environment, and give them a specific optional challenge to try in their first week — this bridges onboarding into ongoing adoption rather than treating it as a one-time information dump.

---

## Manager AI Briefings
*Individual · Low effort · Training · Live · Leadership*

Manager AI briefings are short, focused sessions — typically sixty to ninety minutes, delivered as a cohort — that equip people managers with the context, talking points, and practical coaching strategies they need to actively support AI adoption on their teams rather than becoming a passive or skeptical bottleneck. Research from MIT Sloan and McKinsey on technology adoption consistently identifies middle management as the highest-leverage intervention point: when managers understand and model AI use, adoption rates on their teams increase substantially. The briefing covers what the AI tools are and aren't, how to have productive conversations with team members about adoption, and specific things managers can do in the next thirty days. Organizations like IBM and Unilever have run these as pre-launch cohorts before org-wide AI rollouts.

**How to run it:**
1. Run briefings as small cohorts (eight to fifteen managers) rather than all-hands presentations so there's enough psychological safety for managers to admit uncertainty or ask basic questions — and schedule them before the broader employee rollout so managers feel ahead of their teams, not behind.
2. Give managers a concrete "manager toolkit" — a one-page FAQ, three suggested talking points for team meetings, and a list of AI use cases relevant to their team's work — so they leave with materials they can immediately use rather than relying on recall from the briefing alone.
3. Follow up with a thirty-day check-in: a brief pulse survey or a fifteen-minute group call to surface what questions their teams are asking, what's working, and what blockers have emerged — this makes managers feel supported rather than abandoned after the briefing.

Reference: [microsoft.com](https://www.microsoft.com/en-us/worklab/work-trend-index/ai-at-work-is-here-now-comes-the-hard-part)

---

← [All practices](README.md)
