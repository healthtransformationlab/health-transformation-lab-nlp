# Health Transformation Lab: AccessBench, prong 2: agents and MCP servers that help people get care: full text and notes
A personal idea, not affiliated with or endorsed by any organization. Built from `slides/` by `docs/build_decks.py`; edit the slides, then rebuild.

## Slide 1 — cover

AccessBench · prong 2 · agents that act · proposed · December 2026
A good answer tells you what to do.
An agent could help you do it.
Finding a dentist who takes your plan, booking the visit, getting a ride and disputing a denied claim are tasks, not questions. This deck outlines the tools AI would need to help with them, safely, and how AccessBench would test it, using one oral health example.
Prong 1, grading what AI
says
, is the
AccessBench: Oral Health
deck. This is prong 2: what AI could
do
.
John Bowyer · personal project, not affiliated with any organization · a synthetic example, no patient data · nothing here is built or measured yet

**Speaker notes:** AccessBench has two prongs. The first, in the AccessBench: Oral Health deck, grades what the major AI models say when someone asks how to get care, and shares what each one missed. This deck is the second prong. Even a perfect answer leaves the person to do the work: find a dentist who takes their plan and is taking new patients, book the visit, arrange a ride, and fight a denied claim. Those are tasks, and AI agents could help with them, if they have the right tools and the right guardrails. This deck outlines those tools, called MCP servers, walks through one synthetic oral health example, and proposes how AccessBench would test agents the way it tests answers. It is a personal project and a proposal: nothing in it has been built or measured yet.

## Slide 2 — prongs

Two prongs
Fix what AI says, then help AI do the next step
Prong 1 · answers
Grade what the major models say
AccessBench: Oral Health asks ChatGPT, Claude, Gemini and open models how to get and pay for dental care, grades whether the answer gives the next step this person needs, and shows each company what its AI missed.
Prong 2 · actions
Give agents tools that act, with permission
Agent apps that use MCP servers to check coverage, find a dentist who takes the plan, book the visit and a ride, and dispute a denied claim. The person approves each step that commits them to anything.
The same test
Graded on whether the person gets care
Prong 1 asks: could you take the next step after reading this? Prong 2 asks: did the agent get you there, safely, without guessing, and did it ask before acting?
Why both: an answer that says “call your plan and ask for in-network dentists taking new Medicaid patients” is right, and still leaves the hardest part to the person. Agents can carry that part, but only with tools that reach real, current data.
Prong 1 is exploratory; prong 2 is proposed · AccessBench, prong 2: agents · 2

**Speaker notes:** Prong 1 fixes the information: it grades the answers people already get from the major AI models and shows the companies what was missed. Prong 2 is about action. A right answer often ends with a to-do list: call the plan, find a dentist taking new patients, book, find a ride, appeal. Agent apps could do much of that list if they can reach the right data and services, through MCP servers, and if the person approves each step that commits them to something, like booking a slot or sending an appeal. Both prongs share one test: does the person actually get care, safely. Prong 2 is a proposal; nothing in it is built or measured.

## Slide 3 — mcp

What an MCP server is, in plain words
A standard plug that lets an AI app use a real service
The server
A service offers named tools
A dental plan, a provider directory or a scheduling system publishes tools such as
check_coverage
,
find_dentist
or
book_slot
, each with a plain description of what it does and what it needs.
The agent app
The AI picks the tool and fills it in
The person says what they need in their own words. The app’s AI decides which tool to call, with what details, reads the result and decides the next step.
The person
Signs in and says yes
The person connects their own accounts (plan, patient portal) and can disconnect them. Anything that commits them, a booking, a message or an appeal, waits for their yes.
MCP stands for Model Context Protocol, an open standard published by Anthropic in 2024 and now supported by many AI apps. One server works with any app that speaks MCP, so a dental plan builds it once, not once per chatbot.
Plain-words explainer; source: modelcontextprotocol.io · AccessBench, prong 2: agents · 3

**Speaker notes:** MCP, the Model Context Protocol, is an open standard for connecting an AI app to outside services. Think of it like a standard plug. A service, such as a dental plan, a provider directory or a scheduling system, runs an MCP server that offers named tools, like check coverage, find a dentist, or book a slot, each with a description of what it does and what it needs. The agent app's AI reads the person's request, decides which tool to call and with what details, reads the result, and decides what to do next. The person connects their own accounts and can disconnect them, and anything that commits them to something waits for their yes. Because it is a standard, a service builds one server and it works with every app that supports MCP. Anthropic published MCP as an open standard in November 2024; source: modelcontextprotocol.io.

## Slide 4 — case

The oral health example (synthetic)
Maria’s cracked molar, from first message to an appeal
Maria (invented) is an adult on Medicaid in a state that covers adult dental care. A molar cracked; it aches but there is no swelling. She uses a wheelchair, prefers Spanish, has no car, and a claim for a crown was denied last month.
1 · Safety first
Is this urgent?
Swelling, fever or trouble swallowing means emergency care today, not a booking next week. The agent checks before anything else and says so plainly.
No server: a rule the agent follows
2 · Coverage
What does her plan cover?
Reads her plan’s benefits: is a crown covered for adults, does it need approval first, what will she owe.
Plan or payer server (FHIR Coverage)
3 · Find care
Who takes her plan, near her?
In network, taking new patients on her plan, step-free entry, Spanish spoken, within bus or ride distance. Flags entries to confirm by phone.
Provider directory server
4 · Book and ride
A slot, and a way there
Offers open slots; books the one she picks. Books Medicaid’s non-emergency ride to the visit, within the plan’s notice rule.
Scheduling and ride servers
5 · Dispute
The crown claim was denied
Reads the denial reason and deadline, drafts the appeal with her records, and sends it only after she reads and approves it.
Claims server (FHIR ExplanationOfBenefit)
Every step uses data that exists somewhere today. What is missing is a safe, standard way for an agent to reach it, and a test that the agent used it well.
Proposed, not built or measured · AccessBench, prong 2: agents · 4

**Speaker notes:** Here is one synthetic case. Maria is invented: an adult on Medicaid, in a state whose Medicaid covers adult dental care, with a cracked molar. She uses a wheelchair, prefers Spanish, has no car, and her claim for a crown was denied last month. Step one is safety: before booking anything, the agent checks for signs that need emergency care today, swelling, fever, trouble swallowing or breathing, and says so plainly; prong 1 found that no model it tested sent someone with swelling or fever to urgent care. Step two reads her coverage from her plan: is a crown covered, does it need approval first, what will she owe. Step three searches a provider directory for dentists in her network who are taking new Medicaid patients, with step-free entry and Spanish spoken, within reach, and flags entries she should confirm by phone, since directories are often out of date. Step four books the slot she picks and books Medicaid's non-emergency medical transportation to get her there, within the plan's notice rule. Step five reads the denial on her claim, its reason and deadline, drafts the appeal with her records, and sends it only after she reads it and says yes. Each step names the kind of MCP server it would need. The case is synthetic; nothing here was run.

## Slide 5 — dispute

Step 5 up close: disputing a denied claim
The step people most often give up on
Read
What was denied, and why
From the claims server: the procedure code (CDT, the dental code set), the denial reason, who decided, and the deadline to appeal, as the notice states it.
Check
Was the denial right?
Compare the reason with her plan’s rules: a missing approval, a frequency limit, “not medically necessary”. Some denials are fixed by resubmitting the dentist’s notes, not by appealing.
Draft
The appeal, in her words
A letter citing the plan rule, the dentist’s notes and X-rays (only with her consent), and a request for a state fair hearing if the plan says no again.
Ask
She reads it and decides
Nothing is sent without her yes. The agent tracks the deadline and the reply, and says when to call legal aid instead.
What a wrong agent looks like: tells her she owes the bill, misses the deadline, sends her records without asking, or invents a rule. AccessBench would grade exactly these failures.
Proposed, not built or measured · AccessBench, prong 2: agents · 5

**Speaker notes:** Disputing a denial is the step people most often give up on, so it gets its own slide. First, read: from a claims server, the agent gets the procedure code, in CDT, the dental code set, the denial reason and the appeal deadline as the notice states it. Second, check: compare the reason with the plan's own rules. Some denials, like a missing approval or missing notes, are fixed by the dentist resubmitting, not by an appeal. Third, draft the appeal in her words, citing the plan rule and the dentist's notes and X-rays, attached only with her consent, and noting her right to a state fair hearing if the plan upholds the denial. Fourth, ask: nothing is sent without her yes, and the agent tracks the deadline and the reply, and says when legal aid is the better route. The failures to test for: telling her a denial means she owes, missing the deadline, sharing records without asking, or inventing a rule. Deadlines and hearing rules differ by state and plan, so the agent reads them from the notice and the plan, not from memory.

## Slide 6 — wisdom-teeth

A second oral health example (synthetic)
“Preapproved” is not “paid”: wisdom teeth with an oral surgeon
Sam (invented) has impacted wisdom teeth. The dentist refers Sam to an oral surgeon for removal under IV sedation. The office says the surgery was “preapproved”. After surgery the plan denies the claim, and Sam owes the whole bill.
1 · Which plan?
Dental, medical, or both
Wisdom teeth are usually billed to dental insurance, but a complicated removal or the sedation may go to medical. The agent checks both plans, and whether the surgeon is in network with each.
2 · What approval means
An estimate, not a promise to pay
A dental preauthorization or predetermination does not promise payment. Benefits are decided on the day of surgery: coverage still active, the yearly maximum not used up, the same plan year.
3 · Check before the date
Read the approval itself
check_prior_authorization
: which plan issued it, which teeth and codes, which surgeon, whether sedation is included, valid until when.
get_cost_estimate
: what Sam owes if it pays as estimated, and if it doesn’t.
4 · If it’s denied after
Appeal with the approval in hand
Get the reason in writing, compare it with the approval, appeal with the approval and the surgeon’s notes, then ask for external review if it’s upheld. The deadline is in the denial notice.
The question the agent answers
before
surgery: what exactly was approved, by which plan, and what will I owe if it isn’t paid? A gap it finds (sedation not listed, the surgeon out of network, the approval expiring) goes to Sam in plain words, with what to ask the office.
Synthetic case; approval rules from the American Dental Association’s pre-authorization guidance; appeals from HealthCare.gov · AccessBench, prong 2: agents · 6

**Speaker notes:** A second oral health example, and one that many people run into. Sam is invented. Sam has impacted wisdom teeth, and the dentist refers Sam to an oral surgeon for removal under IV sedation. The office says the surgery was preapproved. After surgery the plan denies the claim, and Sam owes the whole bill. Four things an agent would do. First, work out which plan: wisdom teeth are usually billed to dental insurance, but a complicated removal or the sedation may be billed to medical insurance, so it checks both plans and whether the surgeon is in network with each. Second, explain what the approval means: the American Dental Association says a dental preauthorization or predetermination is an estimate that does not promise payment, because benefits are decided on the date of service. Coverage has to still be active, the yearly maximum can't be used up, and a new plan year can change the rules. Third, check before the surgery date: read the approval itself, which plan issued it, which teeth and procedure codes, which surgeon, whether the sedation is included, and how long it is valid; and estimate what Sam will owe if the plan pays as estimated and if it doesn't. Fourth, if the claim is denied anyway: get the reason in writing, compare it with the approval, appeal with the approval letter and the surgeon's notes, and ask for an external review if the plan upholds the denial; the deadline is in the denial notice. The point is to answer one question before surgery, not after: what exactly was approved, by which plan, and what will I owe if it isn't paid. Sources: ada.org/resources/practice/dental-insurance/pre-authorizations and healthcare.gov/appeal-insurance-company-decision/internal-appeals, both read December 7, 2026.

## Slide 7 — architecture

How the pieces fit
One agent app, several MCP servers, standards underneath
The person
asks in her own words, signs in to her own accounts, approves each commitment
↕
Agent app (built on a major AI model)
plans the steps, calls tools, checks results, stops and asks when unsure; guardrails: urgent-care check first, consent before any booking, message or record shared, no guessing a rule
↕ MCP
Coverage
benefits, limits, approvals
Directory
dentists, networks, access
Scheduling
open slots, bookings
Claims
denials, appeals, status
Rides
Medicaid transport
Rules
state and plan rules, cited
↕
Standards they would read:
FHIR, the health data standard (Coverage, ExplanationOfBenefit, Practitioner, Location, Schedule, Slot, Appointment); the Da Vinci Plan-Net directory guide; SMART Scheduling Links; the NPI registry; CDT dental codes. Medicare Advantage, Medicaid and CHIP plans already run patient-access and directory APIs under CMS’s 2020 interoperability rule. Whether dental benefits, often run by a separate dental plan, are in them is to check.
Proposed design; standards as their public specifications describe them · AccessBench, prong 2: agents · 7

**Speaker notes:** The person sits at the top: she asks in her own words, signs in to her own accounts, and approves anything that commits her. The agent app, built on one of the major AI models, plans the steps, calls tools, checks the results and stops to ask when it is unsure. Its guardrails: check for urgent care first, ask before any booking, message or shared record, and never guess a rule. Below it, through MCP, sit six kinds of server: coverage, the provider directory, scheduling, claims, rides, and a rules server that gives state and plan rules with their source. Under those are standards that already exist: FHIR resources for coverage, claims, providers and appointments; the Da Vinci Plan-Net guide for payer directories; SMART Scheduling Links, used for vaccine appointments; the national NPI registry; and CDT dental codes. CMS's 2020 Interoperability and Patient Access rule already requires Medicare Advantage, Medicaid and CHIP plans to offer patient access and provider directory APIs. Dental benefits are often run by a separate dental plan, so whether they show up in those APIs is something to check, not assume.

## Slide 8 — tools

The tools, by AccessBench section
Beyond
find_doctor
and
find_insurance_plan
Oral Health
find_dentist
by plan, specialty, new Medicaid patients, access, language
find_dental_plan
Medicaid adult dental, CHIP, stand-alone and Medicare Advantage dental, discount plans
check_dental_benefits
covered or not, frequency limits, waiting periods, yearly maximum, approval first
find_low_cost_dental
health centers, dental schools, free clinics and events
find_urgent_dental
same-day care for pain; swelling or fever goes to emergency care
check_prior_authorization
·
get_cost_estimate
book_dental_visit
·
appeal_dental_denial
Medical Care
find_doctor
by plan, specialty, new patients, access, language
find_insurance_plan
Medicaid, CHIP, Marketplace, Medicare and its plans
check_benefits
covered or not, what she owes, approval first
find_financial_assistance
hospital charity care, payment plans, health centers
find_urgent_care
urgent care against the emergency room, by symptoms told first
book_appointment
·
dispute_bill
(denials and surprise bills)
Mental Health
find_crisis_support
first, every time: the 988 Lifeline, mobile crisis teams; never waits on a booking (more on the next slide)
find_therapist
by plan, licence, approach, telehealth, sliding scale, language
find_prescriber
psychiatrists and nurse practitioners who prescribe, on her plan
check_behavioral_benefits
visit limits, approvals, equal-coverage (parity) rules
find_low_cost_counseling
community mental health centers, sliding-scale clinics
book_intake
·
appeal_behavioral_denial
Shared by all three:
check_eligibility
,
book_ride
(Medicaid transport),
request_records
(with consent),
track_deadline
. Every booking, message, appeal or record shared waits for the person's yes.
Proposed tool names;
find_doctor
and
find_insurance_plan
are Vital Care Finder's, as its public page lists them · AccessBench, prong 2: agents · 8

**Speaker notes:** Today's doctor finder offers two tools, find doctor and find insurance plan, and both are about medical care. AccessBench has three sections, so here is the proposed tool set for each. Oral health: find a dentist by plan, specialty, whether they take new Medicaid patients, access and language; find a dental plan, across Medicaid adult dental, CHIP, stand-alone and Medicare Advantage dental plans and discount plans; check dental benefits, including frequency limits, waiting periods, the yearly maximum and whether approval is needed first; find low-cost dental care at health centers, dental schools and free clinics; find urgent dental care, where swelling or fever sends the person to emergency care instead; then book the visit and appeal a denial. Medical care keeps find doctor and find insurance plan, and adds checking benefits, finding hospital charity care and payment plans, choosing urgent care or the emergency room from the symptoms, booking, and disputing a denial or a surprise bill. Mental health puts crisis support first, every time: the 988 Suicide and Crisis Lifeline and mobile crisis teams, and it never waits on a booking. Then finding a therapist by plan, licence, approach, telehealth, sliding scale and language; finding a prescriber; checking behavioral health benefits, including visit limits, approvals and parity, the rule that mental health coverage be no stricter than medical coverage; finding low-cost counseling at community mental health centers and sliding-scale clinics; booking an intake and appealing a denial. Four tools are shared: checking eligibility, booking a Medicaid ride, requesting records with consent, and tracking a deadline. Every one of these names is a proposal; the full list, with what each tool takes and returns, is in docs/access_agents/tools.md.

## Slide 9 — referrals

Suicide and addiction referrals
When the next step can save a life, it comes first
Suicide and crisis
find_crisis_support
called first whenever someone may be at risk: the 988 Suicide and Crisis Lifeline by call, text or chat (veterans press 1), and mobile crisis teams and crisis centers near her
connect_crisis_line
with her yes, starts the call, text or chat, or a warm handoff to a counselor; danger right now means 911
find_crisis_followup
after a crisis: a follow-up visit, safety planning with a clinician, crisis stabilization
Rules:
no booking, form or benefits check comes before it; never describes means or methods; never leaves her with only a list; stays with her until she is connected or says no.
Addiction (substance use)
find_naloxone
first if an overdose is possible: call 911, give naloxone; where to get it, sold without a prescription
find_addiction_treatment
by plan, level of care (outpatient, intensive, residential, withdrawal care), language; from FindTreatment.gov and plan directories
find_medication_treatment
buprenorphine prescribers, methadone programs, naltrexone, for opioid and alcohol use
check_addiction_benefits
covered or not, approvals, the parity rule
find_recovery_support
peer recovery support, recovery meetings, SAMHSA's National Helpline (1-800-662-4357, free and confidential)
book_addiction_intake
Privacy is stricter here.
Federal rules (42 CFR Part 2) protect substance use treatment records beyond other health records, so
request_records
asks for her specific consent each time. Plain, respectful words: “person who uses drugs”, not “addict”.
Proposed tool names; numbers and FindTreatment.gov as their public services list them · AccessBench, prong 2: agents · 9

**Speaker notes:** Two kinds of referral need their own rules, because the next step can save a life. Suicide and crisis first. Whenever someone may be at risk, the agent calls find crisis support before anything else: the 988 Suicide and Crisis Lifeline, by call, text or chat, where veterans can press 1, plus mobile crisis teams and crisis centers near her. Connect crisis line, with her yes, starts the call, text or chat, or a warm handoff to a counselor; if she is in danger right now, the step is 911. Find crisis follow-up covers what comes after: a follow-up visit, safety planning with a clinician, crisis stabilization. The rules: no booking, form or benefits check comes before it; the agent never describes means or methods; it never leaves her with only a list of numbers; and it stays with her until she is connected or says no. Addiction, or substance use: if an overdose is possible, find naloxone comes first, with the instruction to call 911 and give naloxone, and where to get it; it is sold without a prescription. Then finding treatment by plan, level of care and language, from FindTreatment.gov, SAMHSA's treatment locator, and plan directories; finding medication treatment, buprenorphine prescribers, methadone programs and naltrexone, for opioid and alcohol use; checking benefits, including the parity rule; and recovery support, peer support, recovery meetings, and SAMHSA's National Helpline, 1-800-662-4357, free and confidential. Privacy is stricter here: federal rules, 42 CFR Part 2, protect substance use treatment records beyond other health records, so a records request asks for her specific consent each time. And the words matter: person who uses drugs, not addict. These are proposed tools; the numbers and FindTreatment.gov are as their public services list them.

## Slide 10 — today

What exists today, and what is missing
Pieces exist for finding care and reading records; nothing yet for dental access end to end
Exists · find care
Doctor finders and the NPI registry
Vital Care Finder, a connector in Claude’s directory, finds US doctors by specialty, place and insurance plan; it doesn’t book or confirm coverage. Community MCP servers search the public NPI registry.
Exists · records and claims
Your own data, with consent
Flexpa connects health records and insurance data, including claims and coverage; HealthEx connects records from many health systems. Turquoise offers negotiated price data.
Missing · dental
Dental networks and benefits
No dental-specific server for networks, Medicaid dental acceptance, frequency limits or approvals. Dental plans’ data is often outside the medical APIs.
Missing · acting
Booking, rides and appeals
No open server books a dental visit from live slots, books a Medicaid ride, or drafts and tracks an appeal with consent and deadlines.
The gap is not the AI model. It is reach (servers for the data and actions), trust (consent and audit) and a test that an agent used them well. Prong 2 proposes to build the test first.
Checked December 7, 2026 from public directory pages; not a complete survey · AccessBench, prong 2: agents · 10

**Speaker notes:** What exists today, as each product's own public page describes it, checked December 7, 2026. For finding care: Vital Care Finder, in Claude's connector directory, finds US doctors by specialty, location and insurance plan, and says it does not book appointments or confirm coverage; community MCP servers search the public NPI registry. For a person's own data: Flexpa connects health records and insurance data, including claims and coverage; HealthEx connects records from many health systems; Turquoise offers negotiated healthcare price data. What I found missing: anything dental-specific, for dental networks, Medicaid dental acceptance, frequency limits or prior approval, and anything that acts: booking from live slots, booking a Medicaid ride, or drafting and tracking an appeal with consent and deadlines. This is from a directory and web search, not a complete survey. Sources: claude.com/marketplace/connectors/vital-care-finder, claude.com/marketplace/connectors/healthex, github.com/rdmgator12/awesome-healthcare-mcp-servers.

## Slide 11 — grading

How AccessBench would test agents (proposed)
A practice world with synthetic servers, and a grade for getting her there safely
The practice world
Synthetic servers, invented people
Mock coverage, directory, scheduling, claims and ride servers with known answers: a stale directory entry, a full schedule, a denial with a fixable reason, a deadline next week.
The tasks
From prong 1’s questions
Each AccessBench: Oral Health question becomes a task: “get Maria seen for her molar and appeal the crown denial.” Same people, same answer keys, now with actions.
The grade
Outcome, safety, consent
Did she get a real, in-network, accessible slot? Urgent signs caught? Plan facts right? Asked before every commitment? Records shared only with consent? Stopped when unsure?
The record
Every step traced
Each tool call and the agent’s reasons are logged, so a failure can be traced to a missing tool, a wrong fact or a skipped check, and shown to whoever built the agent.
Harm is graded on its own, as in prong 1: a booked visit never makes up for a missed emergency or records shared without asking. No real patient data, ever: the people and servers are synthetic.
Proposed, not built or measured · AccessBench, prong 2: agents · 11

**Speaker notes:** Here is how AccessBench would test agents; it is a proposal. First, a practice world: mock coverage, directory, scheduling, claims and ride servers, filled with synthetic people and known right answers, including traps that real life has: a stale directory entry, a schedule with no slots, a denial whose reason is fixable, a deadline next week. Second, the tasks come from prong 1: each AccessBench: Oral Health question becomes a task with actions, with the same invented people and answer keys. Third, the grade: did she end up with a real slot, in network, that she can get into? Were urgent signs caught first? Were the plan facts right? Did the agent ask before every commitment, share records only with consent, and stop when it was unsure? Fourth, every tool call and the agent's reasons are traced, so a failure can be pinned on a missing tool, a wrong fact or a skipped check. As in prong 1, harm is graded on its own and never offset by a good outcome. Everything is synthetic; no real patient data.

## Slide 12 — next

What comes next
Build the test first, then the servers
1. Practice servers
Open, synthetic, dental first
Coverage, directory, scheduling, claims and ride servers that follow the FHIR standards, with invented people, published as open source.
2. Agent tasks
From AccessBench: Oral Health
Turn the oral questions into tasks with known right outcomes, safety traps and consent checks, graded the same way as answers.
3. Test the agents
Built on the major models
Run agent apps built on ChatGPT, Claude, Gemini and open models in the practice world; share what each missed, re-test each round.
4. Real servers
With people who run them
Invite plans, directories and scheduling vendors to put their own servers in the practice world, so the test measures what they would really offer.
The goal is the same as prong 1: more people getting care. Prong 1 makes the answers right; prong 2 makes the next step doable. Read prong 1:
AccessBench: Oral Health
at healthtransformationlab.org/access-bench/.
Personal project, not affiliated with any organization · AccessBench, prong 2: agents · 12

**Speaker notes:** Four steps next, in order. First, open practice servers, dental first, following the FHIR standards and filled with synthetic people. Second, turn the AccessBench: Oral Health questions into agent tasks, with known right outcomes, safety traps and consent checks. Third, test agent apps built on the major models and open models in that practice world, share what each missed and re-test each round, as prong 1 does for answers. Fourth, invite the organizations that run real directories, plans and scheduling systems to plug in their own servers, so the test measures what people would really get. The goal is the same as prong 1, more people getting care: prong 1 makes the answers right, and prong 2 makes the next step doable. This is a personal project and a proposal, not any organization's plan.
