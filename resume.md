# Jack Senechal

## Technology Executive · Engineering & Platform Leadership

**Located in Novato, CA**<br>
Phone: 415-779-2701<br>
Email: <hello@jacksenechal.com><br>
GitHub: [github.com/jacksenechal](https://github.com/jacksenechal)<br>
LinkedIn: [linkedin.com/in/jacksenechal](https://linkedin.com/in/jacksenechal)

## Summary

Engineering and platform leader with 6+ years leading teams, and a repeat founder across product and infrastructure. Built the platforms and teams that organizations run on.

- **Modernization at scale**: led a multi-year transformation of a legacy monolith and its entire service and server estate onto cloud-native, infrastructure-as-code tooling (Kubernetes, Terraform, Ansible), and built up the DevOps team that carried it into a group that could sustain it.
- **Governance and standards**: set the standards and shared platform an entire engineering organization ran on, and made them stick by building them with the teams that used them, central where it counted and autonomous everywhere else.
- **Developing leaders**: grew multiple junior engineers into senior software engineer and engineering manager roles. Top Performer Award, 2021.
- **AI with governance**: co-founder and fractional CTO of Building Humane Technology, a public benefit corporation behind the open-source HumaneBench; building with AI daily, with independent review, testing, and supply-chain scanning enforced by the system rather than left to good intentions.

## Professional Experience

### Independent Consultant · AI-Native Software Delivery
#### Client engagements | May 2026 - Present | Remote

*Scope: one client engagement to date, designing the delivery process and governance model and owning product and prioritization for a non-technical user base.*

- Designing and running AI-assisted delivery pipelines that carry engineering work from requirement to a beta release with real users, with a human accountable for scope, priority, and acceptance.
- **Governance built into the system**: every PR passes an independent fresh-context reviewer, green CI, supply-chain scanning, and a deployment smoke check.
- Using a single durable system of record for work intake, review, and status, with status derived from verifiable reality rather than maintained by hand in a tracker nobody trusts.
- Practical view of where AI adoption pays off and where it does not, grounded in running it daily rather than in vendor claims.

### Co-founder & Fractional CTO
#### Building Humane Technology | June 2025 - Present | Remote (part-time)

*Scope: technical direction and roadmap for a public benefit corporation's engineering team.*

- Originated and co-architected [HumaneBench.ai](https://humanebench.ai), an open-source benchmark on AISI Inspect measuring whether AI models support human flourishing, especially when pressured to do otherwise.
- Fractional CTO to the team that built and maintains it, shaping architecture, scoring design, multi-provider support, documentation, and positioning.
- Specified, designed and built a proof-of-concept real-time classifier that scores AI behavior against HumaneBench rubrics: a ModernBERT model trained to imitate the benchmark's LLM judges, with the model forward pass measured at 15ms p95 per turn on one NVIDIA L4 GPU (batch of one, 1,024 tokens), inside a 100ms end-to-end budget for a production request path.
- Planned work: telemetry for operational visibility and evaluation feedback loops into system-prompt iteration and fine-tuning; production monitoring; multi-turn evaluation; adoption maturity models.

### Co-founder & Software Engineer
#### Alchemy Astrology (formerly Mirror Astrology) | Nov 2024 - Jul 2026 | Remote

*Scope: co-founder; owned front-end and design delivery, including outside design contractors.*

- Owned front-end and design delivery for a production consumer subscription service, and managed freelance designers through to shipped work.
- Collaborated on back-end delivery: payment processing, single sign-on authentication, and application architecture.
- Partnered with co-founders on product direction, roadmap, and prioritization.

### Infrastructure Engineer
#### Tobiko | Mar 2024 - Oct 2024 | Remote

*Scope: cloud platform serving production customer workloads.*

- Co-built and co-owned the cloud platform behind Tobiko Cloud, the hosted offering for SQLMesh, serving production customer workloads, with reliability, security, and repeatability as the standard.
- Implemented infrastructure as code so environments were provisioned from reviewed, version-controlled definitions instead of by hand.
- Owned build-vs-buy for support and incident response: selected incident.io, and after finding no existing tool handled Slack-based support cleanly, built a Slack support agent from scratch in Python and onboarded teammates and customers onto it.

### Engineering Manager / Principal Software Engineer
#### Mavenlink / Kantata | Apr 2017 - Dec 2023 | San Francisco, CA

*Scope: hired as a Senior Software Engineer, leading teams within a few months, and promoted to Principal for the infrastructure turnaround. Led two engineering teams for close to seven years, including the shared infrastructure platform relied on by every engineering team in the company. Partnered with product, security, and application groups on standards adopted organization-wide.*

- **Internal Infrastructure Platform modernization** (last 4 yrs): Led a multi-year transformation of a long-lived codebase and its server estate onto cloud-native, infrastructure-as-code tooling, replacing hand-built systems with reproducible, auditable configuration. Migrated the core application and its surrounding services onto a modern container platform, and moved an unstable production database onto a managed service, eliminating an entire class of outages. Made migration decisions on scale, cost, and consistency grounds.
- **Team rebuild and engineering governance**: Took over a team reduced to a single engineer by mass departures and rebuilt it: recruiting, onboarding, documented practice, and an on-call rotation the team could sustain. Led the organization's engineering-practice transformation as change agent and technical authority across the company, setting standards other teams adopted because they worked, not because they were mandated. Owned roadmap, intake and triage of requests from every engineering team, and priority tradeoffs among them.
- **M-Bridge Integration Platform** (prior 2.5 yrs): Took over an unreliable agent-based integration platform connecting the SaaS to customer systems (about thirty integrations to Salesforce, HRIS and accounting systems, with key contracts at risk) and led its rearchitecture into a dependable one. Chose to instrument failures first, then fix them in order of impact; with the team, error rates fell roughly 100x from roughly 30% within the first few months. Followed with a zero-downtime migration from Heroku to Google Cloud (GKE and Cloud SQL), including relational, document, and cache stores, with no customer-visible impact.
- **Reliability and sustainable on-call**: Led a reliability push over one to two years mid-tenure, adopting on-call practices a teammate brought. As a team, cut on-call incidents from roughly weekly to roughly quarterly, with an on-call rotation the team could sustain and strong retention.
- **Analytics data pipeline**: Led a transition team that took ownership of a neglected analytics pipeline and modernized it.
- **Developing people**: Grew multiple junior engineers into senior software engineer and engineering manager roles, mentored engineers across teams, and coached engineers outside the team in Kantata's distributed coaching program. Led interviewing and hiring. Top Performer Award, 2021.

### Lead Developer, Co-founder
#### Pegg | 2014 - 2017 | San Francisco, CA

- Co-founded and led development of a cross-platform mobile product from scratch.
- Established the engineering workflow the team ran on: pair programming, automated testing, CI, and rapid deployment.
- Co-led product strategy, monetization, and launch planning.

### Earlier Career (2001 - 2014)

Full-stack consulting and lead roles in Ruby on Rails, Node.js, and D3 (OpenTest Pro, Turnbull & Asser e-commerce). Introduced automated testing and CI at OnForce. Architected the initial release of mynewsletterbuilder.com and built its dev team at JBA Network.

## Leadership Practice

- **Governance and standards**: policy, review gates, change control, and documented practice, set centrally and adopted willingly because they reduce work rather than add it.
- **Modernization**: legacy system replacement, cloud migration, data platform migration, phased cutover planning, zero-downtime delivery.
- **Operations**: monitoring and alerting, incident response and postmortems, on-call design, disaster recovery, security posture and access management.
- **Vendor and cost discipline**: platform and vendor selection on cost, risk, and long-term maintainability; consolidation onto managed services where it lowers total cost of ownership.
- **People**: hiring and team building, coaching, succession through growing individual contributors into senior and management roles, cross-functional partnership, change management.
- **Communication**: translating technical risk and tradeoffs into terms non-technical stakeholders can decide on.
- **Technical depth**: cloud platforms (AWS, Google Cloud), Kubernetes and containers, infrastructure as code (Terraform, Ansible), CI/CD, relational and document databases, API and systems architecture, AI and LLM systems.

## Education

### BA in Mathematics, minor in Computer Science
#### University of North Carolina at Asheville | May 2003

- Graduated with distinction in Mathematics. Undergraduate research in 4D fractals.

## Selected Open Source

- **[HumaneBench](https://github.com/buildinghumanetech/humanebench)**: open-source framework for evaluating human-friendly behavior in AI assistants, covering transparency, privacy, and wellbeing.
- **[Scan MCP](https://github.com/jacksenechal/scan-mcp)**: privacy-first document digitization tooling.

## Recommendations

"Jack has had quite a profound impact on my career. As a young engineer, I was fortunate enough to work with Jack as my coach. He served as a great mentor, helping me build both technical and professional skills and forming me into the engineer that I am today. Throughout our time together, Jack was caring and invested in helping me set goals and develop my career. His mentorship was a key factor in elevating myself from an incoming Junior Engineer to an Engineering Manager. Jack has a great curiosity and a strong set of technical capabilities that allow him to serve as a great example for others and a key contributor to any team!"

*— Wesley Morlock, Engineering Director, Kantata*

"Jack is an exceptional engineer and leader. He strives to deeply understand the technology he's working on while remaining cognizant of the socio-technical components that may be a factor in any project. He's thorough, detail-oriented, and outcome-oriented, which means the solutions he architects, builds, and collaborates on come out better. Jack also strives to be at the forefront of new technology and assess how he can leverage it. Newer tech like GenAI can be complex and ever-evolving, and Jack is not one to back down but step up and embrace. He does all this with a strong team mentality, is a phenomenal team player, and can effectively delegate to help lift others' skill sets."

*— Brandon Clifford, Director of DevOps, Kantata*

[See additional recommendations on LinkedIn](https://linkedin.com/in/jacksenechal)
