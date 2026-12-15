# Jack Senechal

## Engineering Leader / Entrepreneur

**Located in Novato, CA**<br>
Phone: 415-779-2701<br>
Email: <hello@jacksenechal.com><br>
GitHub: [github.com/jacksenechal](https://github.com/jacksenechal)<br>
LinkedIn: [linkedin.com/in/jacksenechal](https://linkedin.com/in/jacksenechal)


## Summary

Full-stack engineering leader and founder with a strong record shipping production software and infrastructure, mostly at startups.

- **AI-native delivery**: agent-driven "software factories," from spec to shipped.
- **LLM evaluation**: originated HumaneBench, one of the benchmarks MIT Media Lab's ImpactBench builds on.
- **Platform leadership**: built the platform an entire engineering org ran on.
- **Modernization at scale**: multi-year legacy monolith to cloud-native.
- **Reliability**: led work that cut error rates roughly 100x on an integration platform, and a team reliability push that cut on-call incidents on the infrastructure platform from roughly weekly to roughly quarterly.
- **Developing people**: grew multiple engineers into senior and management roles.
- **Founder, repeatedly**: product, infrastructure, and launch.

## Industry Experience

### Independent Consultant · AI-Native Software Delivery
#### Client engagements | May 2026 - Present | Remote

*Scope: one client engagement to date, designing the delivery process and governance model and owning product and prioritization for a non-technical user base.*

- **Built and operating a "software factory"** for the rebuild of a client's web application, in beta with its first real users since late November 2026: coding agents implement, an orchestrating agent triages and merges, and the harness enforces the SDLC. Every PR passes an independent fresh-context reviewer, green CI, supply-chain scanning (Socket) and a deployment smoke check, with GitHub issues, PRs and Projects as the single ledger for intake, review and status, and status derived from verifiable state.
- **Core thesis**: the same DevOps and project-management discipline that makes human teams work is the necessary and sufficient foundation for agent teams, encoded into the harness and context.
- **Throughput**: 619 merged PRs on about 190 logged hours of human time (May to Dec 2026), median PR open-to-merge about an hour. **Quality**: product-bug issues fell from 13 per 100 merged PRs in August to under 4 in November, while the reviewer kept blocking 36 to 40% of reviewed PRs each month.
- **Changed the process on measured data**: agent rework rose past about 700 lines per PR, so capped PRs at 400 lines, later 600. Delegating merge and triage to the orchestrating agent raised merged PRs per human hour from about 1 to about 4. Steady state since then is one to two hours a day.
- **Self-improving harness, by design**: orchestration agents are tasked with running, observing and refining the process, and ship their refinements within set bounds.
- **Stack chosen for agents**: React, TypeScript, Next.js, Vercel, and Cloudflare, selected for robust tooling and feedback loops that give agents strong traction.
- **Product ownership**: rapid prototyping, requirements gathering, defining and prioritizing the work, and verifying output against deployed previews on behalf of a non-technical user base.

### Co-founder & Fractional CTO
#### Building Humane Technology | June 2025 - Present | Remote (part-time)

*Scope: technical direction and roadmap for a public benefit corporation's engineering team.*

- Originated and co-architected [HumaneBench.ai](https://humanebench.ai), an open-source benchmark on AISI Inspect measuring whether AI models support human flourishing, especially when pressured to do otherwise. Fractional CTO to the team that built it into a published, externally used product: architecture, scoring design, multi-provider support, documentation and positioning.
- MIT Media Lab's ImpactBench (Oct 2026) builds on HumaneBench: its authors collaborated with our team in constructing ImpactBench's framework, adapted HumaneBench's metrics, and draw from and extend its graded-rubric scoring and human validation of automated judgments.
- Specified, designed and built a proof-of-concept real-time classifier that scores AI behavior against HumaneBench rubrics: a ModernBERT model trained to imitate the benchmark's LLM judges, with the model forward pass measured at 15ms p95 per turn on one NVIDIA L4 GPU (batch of one, 1,024 tokens), inside a 100ms end-to-end budget for a production request path.
- Built the team's publishing system: a deliberately simple Vue.js site with an agent context file so non-technical teammates could edit it, with full continuous delivery on Cloudflare (preview deployment per PR, required review, auto-deploy on merge). The site changed daily while the team talked to press, ran events, updated the benchmark and wrote papers.
- Planned work: telemetry for operational visibility and evaluation feedback loops into system-prompt iteration and fine-tuning; production monitoring; multi-turn evaluation; adoption maturity models.

### Co-founder & Software Engineer
#### Alchemy Astrology (formerly Mirror Astrology) | Nov 2024 - Jul 2026 | Remote

*Scope: co-founder; owned front-end and design delivery, including outside design contractors.*

- Co-founded an AI-native astrology app, an LLM-powered consumer subscription product, and owned its front end: Rails views, JavaScript, HTML/CSS, Tailwind, responsive UI/UX.
- Led design and UX delivery: worked directly with freelance designers, translated Figma into the Rails framework.
- Collaborated on the back end: Rails MVC, Stripe subscription billing and payment processing, SSO authentication.
- Partnered with co-founders on product direction, roadmap, and prioritization.

### Infrastructure Engineer
#### Tobiko | Mar 2024 - Oct 2024 | Remote

*Scope: cloud platform serving production customer workloads.*

- Co-built and co-owned the cloud platform behind Tobiko Cloud, the hosted offering for SQLMesh, serving production customer workloads: Python, Pulumi, GCP, GKE, Cloud Run, Helm. Owned the Docker images and collaborated on the Helm charts for on-prem customer deployments.
- Built the CI/CD the rest of engineering adopted: workflows that build and test only the parts of the monorepo that changed, deploys to GCP on short-lived federated credentials instead of stored keys, and continuous delivery.
- Owned build-vs-buy for support and incident response: selected incident.io, and after finding no existing tool handled Slack-based support cleanly, built a Slack support agent from scratch in Python and onboarded teammates and customers onto it. Supported SOC 2 Type II evidence gathering.

### Engineering Manager / Principal Software Engineer
#### Mavenlink / Kantata | Apr 2017 - Dec 2023 | San Francisco, CA

*Scope: hired as a Senior Software Engineer, leading teams within a few months, and promoted to Principal for the infrastructure turnaround. Led two engineering teams for close to seven years, including the shared infrastructure platform relied on by every engineering team in the company. Partnered with product, security, and application groups on standards adopted organization-wide.*

- **Internal Infrastructure Platform** (last 4 yrs): inherited a one-person DevOps team after mass departures and rebuilt it, through hiring, onboarding, documentation and on-call practice, into a stable team with strong developer relations whose product was the platform every engineering team built on. Ran it as a service org with internal customers: consulted with teams on their workflows, triaged requests from every team, and turned recurring asks into shared primitives and self-serve tooling, so product teams could spin up development infrastructure and run experiments they could not before. Owned the roadmap while staying hands-on in code, architecture and review.
- **Standards other teams adopted without a mandate**: led the team in setting GitOps workflows and Kubernetes developer experience as shared standards, with clear instructions, onboarding trainings and worked examples that let product developers make PRs directly against Helm charts, Argo CD and Terraform.
- Led the multi-year modernization of that platform from legacy infrastructure to cloud-native: the whole Rails monolith and its service ecosystem onto Kubernetes (Amazon EKS) with Terraform and Ansible, including the application-level changes, replacing hand-built systems with reproducible, auditable configuration; HashiCorp Vault as an internal secrets service, with an external consultant. Moved an unstable, segfaulting production MySQL onto RDS, eliminating an entire class of outages.
- Resolved intermittent 503s that had blocked the monolith's web tier from moving onto Kubernetes for over a year, after others had tried: instrumented every layer from the AWS ALB through ingress-nginx to the Puma workers, reproduced the timeout cascade on demand, and staggered request timeouts so each layer returned within its parent's window.
- **Reliability and sustainable on-call**: led a reliability push over one to two years mid-tenure, adopting on-call practices a teammate brought. As a team, cut on-call incidents from roughly weekly to roughly quarterly, and alerts from several a week toward almost zero, with an on-call rotation the team could sustain and strong retention.
- Led a transition team that took ownership of the BI/analytics pipeline and migrated it to Kubernetes.
- **M-Bridge Integration Platform** (prior 2.5 yrs): took over an unreliable agent-based integration platform connecting the SaaS to customer systems (about thirty integrations to Salesforce, HRIS and accounting systems, with key contracts at risk) and led its rearchitecture into a dependable one. Chose to instrument failures first, then fix them in order of impact; with the team, error rates fell roughly 100x from roughly 30% within the first few months. Followed with test coverage, a message-queue swap, Redis and Postgres tuning, and a zero-downtime migration from Heroku to Google Cloud (GKE and Cloud SQL), including relational, document, and cache stores, with no customer-visible impact.
- Shipped React features in the customer-facing product and worked in its Redux state management, alongside the platform and infrastructure work.
- Grew multiple junior engineers into senior SWE and Engineering Manager roles, mentored engineers across teams, and coached engineers outside the team in Kantata's distributed coaching program; led interviewing and hiring. Top Performer Award, 2021.

### Lead Developer, Co-founder
#### Pegg | 2014 - 2017 | San Francisco, CA

- Designed, architected, and built a cross-platform mobile app from scratch for iOS and Android. Node.js backend, JavaScript frontend with Redux state management, Firebase real-time systems, CI/CD to AWS/CloudFront via CircleCI.
- Established the engineering workflow from nothing (pair programming, automated testing, CI, rapid deployment) and co-led product strategy, monetization, and launch planning.

### Earlier Career (2001 - 2014)

Full-stack consulting and lead roles in Ruby on Rails, Node.js, and D3 (OpenTest Pro, Turnbull & Asser e-commerce). Introduced automated testing and CI at OnForce. Architected the initial release of mynewsletterbuilder.com and built its dev team at JBA Network.

## Open Source Projects

**Scan MCP** (2024 - Present): MCP server giving AI agents control of document scanners, exposing scanner discovery and capture as tools an agent calls. Privacy-first architecture, JSON Schema validation, stdio and HTTP transports so it runs locally or remotely. TypeScript/Node.js. [github.com/jacksenechal/scan-mcp](https://github.com/jacksenechal/scan-mcp)

**HumaneBench** (2024 - Present): Open-source LLM evaluation framework built on AISI Inspect. See Building Humane Technology above. Python. [github.com/buildinghumanetech/humanebench](https://github.com/buildinghumanetech/humanebench)

## Skills

- **Languages & Frameworks**: Python, TypeScript, JavaScript, React, Vue, Next.js, Node.js, Ruby on Rails, Bash, HTML, CSS, Tailwind.
- **Front-end**: responsive design, UI/UX collaboration with designers, Figma handoff.
- **Back-end & Data**: API design, systems architecture, microservices, distributed systems, PostgreSQL, MySQL, MongoDB, Redis, Stripe, SSO/auth, observability and instrumentation.
- **AI/LLM**: LLM evaluation frameworks (AISI Inspect, rubric-based scoring, real-time classification), multi-provider evaluation design, evaluation telemetry, MCP servers and tool use, chatbot development, prompt engineering, context augmentation, agentic coding workflows and harness design, Claude Code and orchestrated subagents.
- **Infrastructure & CI/CD**: AWS, GCP (Google Cloud), Kubernetes, Docker, Terraform, Pulumi, Ansible, Helm, Argo CD, HashiCorp Vault, Vercel, Cloudflare, GitHub Actions, CircleCI, CI/CD, infrastructure as code, supply-chain security scanning, automated testing, TDD.
- **Product**: Roadmap ownership, product discovery with users, prioritization, scope negotiation, cross-functional collaboration.

## Leadership Practice

- **Governance and standards**: policy, review gates, change control, and documented practice.
- **Modernization**: legacy system replacement, cloud migration, data platform migration, phased cutover planning, zero-downtime delivery.
- **Operations**: monitoring and alerting, incident response and postmortems, on-call design, disaster recovery, security posture and access management.
- **Vendor and cost discipline**: platform and vendor selection on cost, risk, and long-term maintainability.
- **People**: team building, hiring, coaching and mentoring, roadmap ownership, growing individual contributors into senior and management roles, cross-functional partnership, org change management, stakeholder engagement.

## Education

### BA in Mathematics, minor in Computer Science
#### University of North Carolina at Asheville | May 2003

- Graduated with distinction in Mathematics. Undergraduate research in 4D fractals.

## Recommendations

"Jack is an exceptional engineer and leader. He strives to deeply understand the technology he's working on while remaining cognizant of the socio-technical components that may be a factor in any project. He's thorough, detail-oriented, and outcome-oriented, which means the solutions he architects, builds, and collaborates on come out better. Jack also strives to be at the forefront of new technology and assess how he can leverage it. Newer tech like GenAI can be complex and ever-evolving, and Jack is not one to back down but step up and embrace. He does all this with a strong team mentality, is a phenomenal team player, and can effectively delegate to help lift others' skill sets."

*— Brandon Clifford, Director of DevOps, Kantata*

"Jack has had quite a profound impact on my career. As a young engineer, I was fortunate enough to work with Jack as my coach. He served as a great mentor, helping me build both technical and professional skills and forming me into the engineer that I am today. Throughout our time together, Jack was caring and invested in helping me set goals and develop my career. His mentorship was a key factor in elevating myself from an incoming Junior Engineer to an Engineering Manager. Jack has a great curiosity and a strong set of technical capabilities that allow him to serve as a great example for others and a key contributor to any team!"

*— Wesley Morlock, Engineering Director, Kantata*

"Jack is a fantastic engineer always ready to help solve problems and more importantly, teach you how to solve them. He guided me and my team through a bunch of challenging gitops situations with patience and kindness, leading by example. Always diligent with his work, willing to roll up his sleeves to get things done and find creative solutions, maybe tinkering in some kind of script that would make the manual processes easier and more resilient. Everyone would be lucky to have someone like him in their teams!"

*— Cesar Palafox Garza, Principal Software Engineer, Kantata*

"Jack's ability to take on any and all projects was a core value for the migration to Kubernetes at Kantata Inc. His ability to focus in on the core Developer UX for his solutions lead to many everlasting contributions to the tech stack. His range of expertise spans multiple disciplines, allowing for full-stack solutioning from initial architecture and design, through implementation, and ongoing operations. I would recommend Jack without question, he would be a great addition to any team."

*— Jon Bardin, Engineer, Kantata*

"Jack provided invaluable leadership as a Principal Software Engineer at Kantata. He was a powerful voice for the technology but made sure to advocate for changes that were also certain to provide immediate impact to the customer. I highly recommend Jack as a excellent dev ops engineer and as a technical leader."

*— Nathan Perry, Principal Software Engineer, Kantata*

"Jack is talented both as software developer and as an operations engineer. While working together in a Principal Engineer capacity, I saw how passionate Jack is about helping his colleagues and his organization level up. He is a great engineer with excellent leadership and organizational abilities."

*— Jason Larsen, Software Engineering Manager, Kantata*

"Jack is a great co-worker. He is awesome at understanding the direction teams need to go to make important improvements in Kantata’s Engineering organization as a whole. He has been instrumental in building and implementing strategies to upgrade Ruby, Rails, and React. If I had any questions about infrastructure and Kubernetes he would be able to answer and provide solid explanations to the entire team."

*— Justin Hurstwright, Principal Software Engineer, Kantata*

"Jack is a phenomenal resource to work with. He is very knowledgeable about programming and cloud infrastructure and is always eager to learn new things."

*— Donovan Hubbard, Senior DevOps Engineer, Kantata*

"Jack has a flair for finding better, faster, and more reliable ways to get things done. He advocates best practices, like unit testing, and has a deep knowledge of OO architecture. Jack thinks on his toes, and will always be there with the team at 4 a.m. if circumstance requires it. `:%s/average developers/developers like jack/g` if you know what's good for you."

*— Greg Whitescarver, Founder, Mojave*

"With Jack, the more complex the problem, the more simple his solutions. From eradicating dynamic php bugs to providing innovative javascript capabilities, Master Senechal is more than a mind to be reckoned with, he's an integrative capacity builder with a wide range of technological expertise. If there is anything that can be done through web development, Jack can figure out how to do it, and make it happen."

*— Adam Apollo, Cofounder & CEO, Superluminal Systems*

[See all recommendations on LinkedIn](https://linkedin.com/in/jacksenechal)
