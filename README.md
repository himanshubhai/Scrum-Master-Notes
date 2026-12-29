# Scrum-Master-Notes
In the video **"Top 10 Agile Metrics | Agile KPIs | Scrum KPIs | Scrum Metrics"**, the host is **Sunand Sharma** (Ran Sharma, Agile Consultant and creator of the *CareersTalk* YouTube channel). The guest answering all the questions ("that lady") is **Devika Joshi**, an experienced Scrum Master with over 10 years of experience working across India, Australia, the USA, and Poland.

Below is the complete transcript summary of every **question asked by Sunand Sharma**, **Devika Joshi's answers and expert insights**, and **Sunand Sharma's comments** throughout the session:

---

### **Introduction & Opening**
* **Sunand Sharma's Opening:** Welcomes viewers to *CareersTalk*, introduces the top Scrum Master metrics interview questions, introduces Devika Joshi, and asks viewers to like, subscribe, and share thoughts in the comments.
* **Devika Joshi:** Expresses her pleasure to join the channel and give back to the community.

---

### **Question 1: Velocity & Performance Metrics**
* **Sunand Sharma's Question:** *"What is velocity and how do you use it without turning it into a performance metric?"*
* **Devika Joshi's Answer:**
  * **Definition & Calculation:** Velocity is the sum of story points (or estimates) for all Product Backlog Items successfully completed (meeting the Definition of Done) during a single sprint.
  * **How to Use:** Use the **average velocity over 3–4 sprints** (maximum 4) to set realistic commitments during sprint planning and for release forecasting.
  * **Avoiding the Performance Trap:** Velocity must strictly be a planning tool. It should **never** be used to compare teams, judge individual performance, or pressure teams to inflate numbers. Showing average velocity across sprints (rather than individual sprint numbers) prevents harmful comparisons.
  * **Better Performance Indicators:** Predictability, churn rate (items added/removed mid-sprint), and sprint goal achievement.
  * **Devika's Insights:** Watch for sudden spikes or plummets in velocity trends. A plummet may signal unplanned dependencies or team absences. A spike might indicate "story point inflation" (an anti-pattern driven by stress). A good Scrum Master spots the trend; a great Scrum Master knows *why* it happened.
* **Sunand Sharma's Comment:** *"Wonderful Devika for that great elaborate answer, wonderful I thoroughly enjoying it. Great, so let's move on to our second question..."*

---

### **Question 2: Capacity vs. Velocity**
* **Sunand Sharma's Question:** *"What is capacity and how is it different from the velocity?"*
* **Devika Joshi's Answer:**
  * **Definition & Calculation:** Capacity is the total available working time (in hours) for a team in an upcoming sprint. Calculated as: `(Team size × Sprint duration × Daily working hours) − Planned non-working time (holidays, training, admin, meetings)`.
  * **Difference:** **Capacity** measures *input* (available time/effort, varies per sprint), while **velocity** measures *output* (completed work in story points based on historical averages).
  * **Devika's Insights:** Avoid the "resource allocation trap" (committing work purely based on available hours rather than historical output). Shift to story points and use the **Focus Factor** (`Average Velocity ÷ Average Capacity`). Multiply available capacity by the Focus Factor to determine realistic story point commitments. A dropping Focus Factor points to systemic issues like excessive context switching or unplanned work.
* **Sunand Sharma's Comment:** *"All right, wonderful thank you Devika for that. Okay so let's move on to our next question."*

---

### **Question 3: Sprint Predictability**
* **Sunand Sharma's Question:** *"How are you going to calculate your sprint predictability and what are the different factors that might affect its accuracy?"*
* **Devika Joshi's Answer:**
  * **Definition & Calculation:** Sprint predictability (or scope completion rate) measures how reliably a team meets commitments. Formula: `(Actual story points completed at sprint end ÷ Story points committed at sprint start) × 100`.
  * **Target Range:** A healthy range is **80% to 95%**. Below 80% means overcommitting; over 100% means undercommitting.
  * **Distorting Factors:** Mid-sprint scope changes, poor estimation, unexpected technical issues, production support, and capacity changes (e.g., sick leave).
  * **Devika's Insights:** Maintaining a consistent **100% predictability rate is an anti-pattern**—it indicates the team is artificially undercommitting to guarantee a perfect score.
* **Sunand Sharma's Comment:** *"Yep true, thank you."*

---

### **Question 4: Lead Time vs. Cycle Time**
* **Sunand Sharma's Question:** *"What's the difference between a lead time and a cycle time and most importantly how you are going to shorten them?"*
* **Devika Joshi's Answer:**
  * **Lead Time:** Total duration from when a customer makes a request/item enters the backlog until delivery (`Date Delivered − Date Entered Backlog`). Measures customer wait time.
  * **Cycle Time:** Active work time from when work starts until delivery (`Date Delivered − Date Started In Progress`). Measures team execution speed.
  * **Devika's Insights:** `Lead Time − Cycle Time = Organizational Waiting Time` (waste). Shorten all three by:
    1. Limiting Work In Progress (WIP).
    2. Breaking work into smaller batches.
    3. Automating testing and deployment.
    4. Streamlining handoffs.
    5. Tracking cycle time per workflow stage to pinpoint exact bottlenecks.
* **Sunand Sharma's Comment:** *"Okay, wonderful, thank you."*

---

### **Question 5: Cumulative Flow Diagram (CFD) & Bottlenecks**
* **Sunand Sharma's Question:** *"What does a CFD or a cumulative flow diagram show basically and how you're going to interpret the bottlenecks in CFD?"*
* **Devika Joshi's Answer:**
  * **Definition:** An area graph plotting Time (X-axis) against Count of Work Items (Y-axis), with colored bands representing workflow states (To-Do, In Progress, QA, Done).
  * **Key Metrics Visualized:** WIP (vertical distance), Lead/Cycle Time (horizontal distance), and Throughput (slope of the line).
  * **Identifying Bottlenecks:** A widening vertical gap in any stage band before "Done" indicates a bottleneck (work entering faster than leaving).
  * **Devika's Insights (Anti-patterns spotted via CFD):**
    1. *WIP Overload:* Top line ("Started") is steeper than bottom line ("Done")—remedy: freeze backlog top and enforce strict WIP limits.
    2. *Batching:* "Done" line has a step-like pattern (holding work and updating in large batches)—remedy: enforce strict DoD and continuous board updates.
    3. *Scope Creep:* Sharp rise at the top band mid-sprint—remedy: protect sprint backlog.
* **Sunand Sharma's Comment & Promotional Break:** *"Wonderful Devika, if you want to take a sip it's okay. By the time let me do some promotion..."*
  * *Sunand's Announcement:* Promotes 1-on-1 mentorship calls on Topmate and his 6-week hands-on Scrum Master cohort program (links in pinned comment).
  * *Transition:* *"Okay enough Devika, let's move on..."*

---

### **Question 6: Throughput vs. Velocity**
* **Sunand Sharma's Question:** *"What is throughput first of all and how is it different from velocity? A lot of people still get confused."*
* **Devika Joshi's Answer:**
  * **Definition & Formula:** Count of work items (stories, tasks, bugs) completed over a given time period (`Completed items ÷ Time period`).
  * **Difference:** Throughput counts **objective item quantity** without relying on estimation; Velocity sums **subjective item size** (story points).
  * **Devika's Insights:** Throughput is favored in Kanban and by the "No Estimates" movement because it avoids estimation overhead. However, it requires work items to be **vertically sliced** to remain reliable.
* **Sunand Sharma's Comment:** *"Okay great, okay so next one is little interesting..."*

---

### **Question 7: Work Item Age**
* **Sunand Sharma's Question:** *"How are we going to track the work item age and why does it matter?"*
* **Devika Joshi's Answer:**
  * **Definition & Formula:** The time an active item has spent in its current state without completion (`Current Date − Date Item Entered Stage`).
  * **Why It Matters:** Aging work increases the risk of rework, technical debt, scope creep, or obsolescence. Discussed during Daily Standups to follow a First-In-First-Out (FIFO) focus.
  * **Devika's Insights:** Flag any item exceeding **50% of average cycle time** in standups. However, FIFO should never override business value—always prioritize higher-value items first.
* **Sunand Sharma's Comment:** *"Great Devika, thank you for that. Okay, so let's move on..."*

---

### **Question 8: Visualizing Flow Stability Across Sprints**
* **Sunand Sharma's Question:** *"How are you going to visualize the flow stability over multiple sprints over a period of time?"*
* **Devika Joshi's Answer:**
  * **Visualization Tool:** Use a Cumulative Flow Diagram (CFD) expanded across multiple sprints.
  * **Stable vs. Unstable Flow:**
    * **Stable Flow:** Bands run mostly parallel to each other, indicating consistent, predictable delivery.
    * **Unstable Flow:** Non-parallel bands. Widening bands indicate bottlenecks; narrowing bands indicate process improvements or that the team is starving the system of work.
* **Sunand Sharma's Comment:** *"Wonderful Devika."*

---

### **Question 9: Metrics by Scrum Event**
* **Sunand Sharma's Question:** *"Which metrics should you use in which Scrum event? It's a little tricky... so how are we going to answer this Devika?"*
* **Devika Joshi's Answer:**
  * **Sprint Planning:** Velocity, Capacity, Focus Factor, and Sprint Predictability.
  * **Daily Scrum:** Work Item Age, Sprint Burndown Chart, CFD.
  * **Sprint Review:** Sprint Predictability, Velocity, Release Forecasts, Defect Rate / Escaped Defects / Defect Density.
  * **Sprint Retrospective:** Cycle Time, Lead Time variability, Sprint Predictability, Velocity trends, Defect Rate, DoD/DoR validation, CFD, and Focus Factor (for root cause analysis of waste).

---

### **Sunand Sharma's Closing Remarks**
* **Sunand Sharma's Sign-off:** *"That is all, that's too much! Thank you Devika for sharing such valuable insight. And to all our friends watching... please smash that like button and subscribe CareersTalk... don't forget to share your thoughts or questions in the comment section... This is Sunand Sharma signing off along with Devika. Thank you for watching and we'll see you in our next session very soon."*

📌 I could organize these Scrum metrics into a structured cheat sheet or study guide if you'd like to review them for an upcoming interview.

## ---- 2 -----
Here are the scenario-based Scrum Master interview questions and detailed answers from the **Infosys Client Scrum Master Interview** video featuring host **Sunand Sharma** and guest **Devika Joshi**:

---

### **Question 1: Fixed Requirements & Compliance vs. Agile**
* **Scenario / Question:** As a Scrum Master, you are assigned to a government compliance project with strict regulations and fixed requirements, but the sponsor insists that Agile is the only way forward. What are your thoughts?
* **Answer (Devika Joshi):**
  * **Three-Part Analysis:** Avoid jumping to conclusions. Evaluate the situation across three dimensions: applicability, organizational readiness, and sponsor alignment.
  * **Part 1 – Is Agile the Right Fit? (Stacey Matrix):**
    * *Simple Projects* (e.g., Aadhaar linking, TDS filing): Requirements and technology are known; predictive/Waterfall models work best.
    * *Complicated Projects*: Require predictive planning with iterative design and testing feedback loops.
    * *Complex Projects* (e.g., government e-auction/GEM platforms): Fixed compliance rules but evolving UX, scaling, and fraud prevention needs; fit well with **Agile, Scrum, or Scrumban**.
    * *Chaotic Projects* (e.g., COVID vaccination portals, tax relief platforms during emergencies): Require rapid crisis response via **Lean-Agile or Kanban** ("act, learn, adapt").
  * **Part 2 – Is the Organization Ready for Agile?** Evaluate leadership tolerance for change, cross-functionality of teams versus functional silos with gated testing, continuous documentation/compliance needs (where a **Hybrid model** may be necessary), and organizational culture.
  * **Part 3 – Coaching the Sponsor:** Ask open-ended, curiosity-driven coaching questions to help stakeholders realize the right approach themselves—such as asking which project parts must be locked upfront versus where early feedback prevents costly rework.

---

### **Question 2: Explaining Dropping Velocity & Preventing KPI Misuse**
* **Scenario / Question:** A senior stakeholder notes that your team's velocity dropped compared to the previous sprint and assumes the team is underperforming. How do you explain velocity and prevent its misuse as a performance KPI?
* **Answer (Devika Joshi):**
  * **Velocity is a Forecasting Tool:** It measures potential capacity to plan upcoming work, **not** team productivity.
  * **Anti-Patterns of Velocity as a KPI:** Treating velocity as a target leads to **story point inflation** and teams sacrificing quality to hit artificial numbers.
  * **Healthy Reasons for Velocity Drops:** Learning new technologies, code refactoring, creating test automation, handling scope churn, or adapting to team roster changes.
  * **3 Better Performance Metrics:**
    1. **Sprint Predictability:** `(Completed Story Points ÷ Committed Story Points) × 100`. A healthy target is **80% to 100%**. Below 80% indicates overcommitting or unstable refinement; above 100% indicates undercommitting.
    2. **Sprint Goal Achievement:** Percentage of the sprint goal met based on acceptance criteria.
    3. **Scope Churn Percentage:** `[(Story Points Added + Story Points Removed) ÷ Originally Committed Story Points] × 100`. High churn signals poor backlog refinement or unstable stakeholder priorities.

---

### **Question 3: Significant Process Improvements Implemented**
* **Scenario / Question:** Tell us about a process change or significant improvement you identified and implemented in your past teams.
* **Answer (Devika Joshi – 3 Real-World Case Studies):**
  1. **Early Look Sessions:** Conducted informal demos on days 4 and 8 of the sprint prior to formal review meetings. This caught stakeholder feedback early, reducing last-minute scope changes and context switching.
  2. **Three Amigos Sessions:** Brought together the Product Owner, Tech Lead, and QA Lead prior to backlog refinement. This clarified edge cases and test criteria before refinement, reducing developer frustration and improving story quality.
  3. **WIP Limits & Staggered QA Deliveries:** Set Work-In-Progress (WIP) limits and introduced parallel testing. Developers delivered completed components in small increments rather than dumping all code at sprint end, preventing testing bottlenecks and overtime.

---

### **Question 4: Managing Agile Transition Overload & Scope Creep**
* **Scenario / Question:** When transitioning a team from Waterfall to Agile for the first time, team members feel overwhelmed by meetings and frustrated by mid-sprint scope changes. How do you manage this without team burnout?
* **Answer (Devika Joshi):**
  * **Avoid Rigid Purism:** Agile is an adaptive mindset, not a strict dogma. Start small by introducing only core ceremonies and adjusting them in retrospectives based on team feedback.
  * **Mindset Shift on Scope Changes:** Frame requirement changes as opportunities to deliver actual customer value rather than building obsolete features.
  * **Protecting Sprint Integrity:**
    * Mid-sprint scope changes should require **churn** (swapping out equal story point items) rather than unmanaged scope creep.
    * Reserve a **10% to 20% capacity buffer** for unexpected bugs or operational support.
    * Enforce **WIP limits** to protect team focus and prevent burnout.

📌 I could organize these interview scenarios into a study guide or flashcards to help you practice answering client interview questions.

## ---- 3 -----
Here are the Scrum Master interview questions, detailed answers, and comments from the **HSBC Scrum Master Interview** video hosted by **Sunand Sharma** (Ran Sharma on *CareersTalk*) featuring guest **Devika Joshi**:

---

### **Introduction & Context**
* **Host:** Sunand Sharma, Agile Consultant based in the Netherlands and founder of *CareersTalk*.
* **Guest:** Devika Joshi, Scrum Master based in Poland with 10+ years of IT/non-IT experience across India, Australia, the US, and Poland.
* **Source:** Real-world interview questions shared by a community member who recently completed a Scrum Master interview at **HSBC**.

---

### **Question 1: Balancing Scrum Master & Project Manager Roles in One Job Description**
* **Sunand Sharma's Question:**
  *"A company hires you with a job description that mentions both Scrum Master and Project Manager responsibilities. How would you interpret this expectation and how would you balance the two roles in actual practice?"*
* **Devika Joshi's Answer:**
  * **Role Interpretation:** The organization is looking to balance **team coaching** (Scrum Master) with **delivery predictability** (Project Manager).
  * **Scrum Master Responsibilities:**
    * Facilitate events, coach the team on Agile principles, remove blockers, and support the PO to maintain a healthy backlog using **INVEST criteria** (Independent, Negotiable, Valuable, Estimable, Small, Testable).
    * Foster **self-organization** (the team decides *how* to do the work, task pickup, story slicing) leading to **self-management** (taking ownership of *what* gets done, *why*, negotiating scope, and setting realistic commitments).
    * Maintain process transparency using burndown charts, sprint boards, daily standup blocker tracking, and Cumulative Flow Diagrams (CFDs), cycle time, and bug counts during retrospectives.
    * Address the "elephants in the room" directly.
  * **Project Manager Responsibilities:**
    * Provide stakeholder delivery predictability without slipping into command-and-control management.
    * Use **burnup charts** (progress vs. scope) and **velocity trends** in Sprint Reviews.
    * Highlight epic progress, dependency trackers, and risks in Scrum of Scrums meetings.
    * Track **velocity, capacity, and story age** during refinement and planning to prevent stale stories and avoid over/under-burdening the team.
* **Sunand Sharma's Comment:**
  * Notes that hybrid `Scrum Master / Project Manager` roles are common in both European and Indian markets where companies seek candidates who can deliver "the best of both worlds".

---

### **Question 2: Responding to "Agile is Just a Mini-Waterfall"**
* **Sunand Sharma's Question:**
  *"During a team meeting, a team member says 'Agile is just a mini-waterfall'. How would you respond to this statement, and what examples or strategies would you use to clarify the difference?"*
* **Devika Joshi's Answer:**
  * **Root Cause:** The team is replicating traditional Waterfall phases sequentially inside a sprint (requirements in the first few days, design, dev, and QA crammed at the very end).
  * **Tell-Tale Signs / Anti-Patterns:**
    * Sprint burndown chart shows a flat plateau for most of the sprint followed by a steep cliff drop at the very end.
    * Splitting a story across sprints (e.g., Development in Sprint 1, QA in Sprint 2), resulting in nothing shippable at sprint end.
    * Definition of Done (DoD) marking stories as "done" when coding finishes, excluding QA.
    * Developers and QA operating in functional silos without shared ownership, or horizontal story slicing (subtasks split strictly into backend, frontend, QA).
  * **Prevention & Solution Strategies:**
    1. **Vertical Slicing:** Slice stories like a piece of cake—cutting through frontend, backend, UX, and QA so every increment is fully testable and shippable.
    2. **Swarming:** Encourage cross-functional collaboration on single stories to finish items faster instead of working in silos.
    3. **Early QA Involvement:** Pair QA with developers from Day 1 to write test cases early and use test automation/mocks.
    4. **Robust Definition of Done:** Ensure DoD requires complete integration and testing so work is ready to ship.
    5. **Mid-Sprint Milestones & WIP Limits:** Ensure small, demoable items are ready by mid-sprint and enforce Work-In-Progress (WIP) limits with Continuous Integration (CI).
* **Sunand Sharma's Comment:**
  * *"Friends, of course you don't have to explain that much, but I think she is like a powerhouse, so it's great to hear!"*

---

### **Question 3: Onboarding a Newly Formed Team**
* **Sunand Sharma's Question:**
  *"Suppose you are assigned to a newly formed team. What steps would you take to onboard them, build rapport, and set up Agile practices from day one?"*
* **Devika Joshi's Answer:**
  * **Week 1 (Structure & Skill Alignment):**
    * *Skill Gap Analysis:* Ensure senior Tech Lead guidance is present (temporary TL assignment, mentorship, or pair programming to address technical gaps).
    * *Tool Handoff:* Grant access to communication and tracking tools (Slack, Jira, GitHub) and project documentation.
    * *Client Kickoff & Hopes/Concerns Session:* Prepare the client to lead the business context kickoff; run an internal "Hopes and Concerns" session with the team to identify risks early.
    * *MVP Scoping:* Partner with the Product Owner (PO) and client to define clear scope boundaries (what will and won't be done).
  * **Month 1 (Processes, Rhythms & Working Agreements):**
    * *Observation:* Observe existing client workflows, communication habits, and release cycles.
    * *Co-design Ceremonies:* Co-design standups, refinements, planning, release cadences, Definition of Ready (DoR), and Definition of Done (DoD).
    * *Role Clarity:* Establish PO accountability for backlog prioritization and team expectations. Create a **"Go-To People for Problem Solutions" document** so team members know who to approach for specific impediments without making the Scrum Master a single bottleneck.
    * *Working Agreements & Hygiene:* Set up initial team working agreements and maintain transparent project trackers and knowledge repositories.
* **Sunand Sharma's Comment:**
  * *"I'm going to hire you in my team!"*

---

### **Question 4: Delivering an MVP in 2 Months Under High Pressure**
* **Sunand Sharma's Question:**
  *"You join a team that has to deliver an MVP in just two months. How would you approach planning, coaching, and execution in this high-pressure situation?"*
* **Devika Joshi's Answer:**
  * **Phase 1: Day 0 Readiness Assessment:**
    * Evaluate existing artifacts: Check if a concrete roadmap exists rather than just a presentation deck.
    * Address skill/headcount gaps immediately through targeted hiring or borrowing experienced staff (no time for basic training).
    * Verify development environments, CI/CD pipelines, test setups, a refined seed backlog for Sprint 1, and a DoD that includes testing.
  * **Phase 2: Execution & Coaching (During 2 Months):**
    * *Sprint 1 Alignment:* Align with the PO on MVP goals and coach the team on strict **vertical slicing** to fail fast and catch bugs early.
    * *Swarming & Fast Feedback:* Encourage cross-functional swarming to complete small stories by mid-sprint.
    * *Lightweight Transparency:* Maintain visible burnup charts against MVP scope, track blockers daily, and conduct regular backlog health checks.
    * *Ruthless Prioritization:* Help the PO protect core must-haves while ensuring testing and integration are not deferred to the end.
  * **Phase 3: Post-Release (Stabilization & Learning):**
    * Establish an immediate post-release support and bug-fixing plan.
    * Evaluate MVP success against adoption criteria, run a dedicated MVP retrospective, and help the PO evolve the backlog for post-MVP iterations.
* **Sunand Sharma's Comment:**
  * *"Wonderful, I think that's a great approach step by step."*

---

### **Question 5: Managing Retrospective Challenges (Venting Loops & Disengaged Teams)**
* **Sunand Sharma's Question:**
  *"Think about a situation where your team faced challenges during retrospectives (e.g., low participation, conflict, or repeated issues). How did you manage these kinds of challenges?"*
* **Devika Joshi's Answer (2 Real-World Case Studies):**
  * **Scenario 1: Retros Turning into Negative "Venting Loops"**
    * *Problem:* The team continuously complained about systemic issues outside their control (e.g., lack of hiring, poor tooling), lowering overall morale.
    * *Solution:* Shifted to the **Circle of Control / Influence / Concern** format:
      * Categorized identified issues into items within team control vs. items outside team control.
      * Created team action items **strictly** for issues within their control/influence.
      * For external issues, the Scrum Master and PO took ownership to escalate them and provided progress updates in standups and retros.
  * **Scenario 2: Disengaged Team Members with Retrospective Stigma**
    * *Problem:* New hires from a previous company refused to participate (cameras off, silent) due to past experiences with toxic "blame game" retrospectives.
    * *Solution:* **Rebranded Retrospectives & Async Boards:**
      * Rebranded retros into targeted workshops (e.g., *"Bug Prevention Workshop"* or *"Flow Check"*) using structured techniques (opening, brainstorming, converging) without explicitly using the word "Retrospective".
      * Implemented **asynchronous retro boards** where team members could submit feedback anonymously prior to sessions.
* **Sunand Sharma's Closing Remarks:**
  * Praised the practical real-time scenario examples and concluded the session, reminding viewers to like, subscribe to *CareersTalk*, and leave feedback in the comments.

📌 Would you like me to synthesize these interview answers into a quick study guide or flashcards to help you practice for your upcoming Scrum Master interviews?

## ---- 4 -----
I've added the video **"10 Metrics scrum master interview questions and answers ⭐ Agile Project Manager interview questions"** to your notebook sources so you can reference and query it anytime.

Here are the 5 advanced, scenario-based Agile metrics interview questions and detailed answers provided by **Devika Joshi** in this video:

---

### **Question 1: Measuring & Improving a Simple Definition of Done (DoD)**
* **Scenario / Question:** If you were asked to measure the quality of a team’s Definition of Done (DoD)—which is currently a simple checklist—what two specific metrics would you introduce? How would you use the trend of one of those metrics to advocate for adding an automated step to the DoD?
* **Answer (Devika Joshi):**
  * **Two Metrics Introduced:**
    1. **Defect Escape Rate (DER)** (*Reactive Failure Metric*):
       \\[\text{DER} = \left(\frac{\text{Defects found post-sprint / in production}}{\text{Total defects found (pre- and post-production)}}\right) \times 100\\]
       * *Insight:* Sourced from QA/DevOps logs. An upward DER trend shows current DoD checklists give a false sense of security.
    2. **Manual Effort in DoD Completion (MEDC)** (*Proactive Cost Metric*):
       \\[\text{MEDC} = \frac{\text{Manual hours spent per story executing repetitive steps (regression, deployment checks)}}{\text{Story points delivered}}\\]
       * *Insight:* High or rising MEDC signals human labor is the primary bottleneck and failure point.
  * **Advocating for Automation to Leadership:**
    * Combine a rising DER (e.g., from 8% to 15%) with MEDC data to frame manual checks as wasted capacity (e.g., 20+ hours per sprint without preventing defects).
    * **Winning Pitch:** *"Our Defect Escape Rate has increased by X% over 3 sprints while we spend 20 hours monthly on manual checks. Automating regression testing will simultaneously reduce DER and free up ~£15,000 in annual team capacity."*

---

### **Question 2: Quantifying Cost of Delay for Backlog Blockers**
* **Scenario / Question:** Leadership wants to know the Cost of Delay (CoD) for items currently blocked in the backlog. Since this is often subjective, what process-related metric can you present alongside the Product Owner’s value assessment to give a holistic view of the system’s inability to deliver, and why is this combination powerful?
* **Answer (Devika Joshi):**
  * **Metric & Formula:**
    \\[\text{Cost of Delay (CoD)} = \text{Value (Financial Revenue OR Business Value Points from PO)} \times \text{Blockage Duration}\\]
  * **Data Sources:** Value points from PO; exact blockage timestamps from Jira, Azure DevOps, or ClickUp.
  * **Why the Combination is Powerful:**
    * Subjective point values alone feel hypothetical to executives, diluting the perceived urgency.
    * Combining value points with **objective timestamp data** converts subjective claims into a quantifiable financial penalty caused by system dependencies or architectural blockers.

---

### **Question 3: Addressing Low Predictability (75%) Without Blaming the Team**
* **Scenario / Question:** The team consistently meets its sprint goal, but commitment reliability (ratio of committed vs. completed stories) averages 75%. How do you use the retrospective and relevant metrics to address this without turning the retro into a blame session?
* **Answer (Devika Joshi):**
  * **Root Cause Metric:** **Scope Change Index (SCI)**
    \\[\text{SCI} = \frac{\text{Unplanned points added mid-sprint}}{\text{Original committed points}}\\]
  * **Retrospective Framing:** Present neutral data: *"Our commitment reliability was 75% (3 out of 4 stories completed). We need to understand where the missing 25% of capacity went."*
  * **Two Outcomes & Coaching Questions:**
    1. **Low SCI (< 5% - No scope creep):** Capacity/estimation issue. Praise the team/PO for protecting sprint boundaries, then ask: *"Assuming our estimates were perfect, what internal or hidden work consumed that remaining capacity that we didn't budget for?"* (Focuses on *what*, avoiding blame or "why").
    2. **High SCI (Scope creep occurring):** Ask: *"How can we protect sprint commitments, and what mechanisms can we establish so unplanned work is visible and prioritized by the PO?"*

---

### **Question 4: Release Forecasting via Burnup Charts & Monte Carlo Simulation**
* **Scenario / Question:** During release planning, the Product Owner wants to predict a delivery date for a major feature. Describe how you would use a burnup chart coupled with Monte Carlo simulation to provide a range of likely completion dates and articulate outer-bound risks to stakeholders.
* **Answer (Devika Joshi):**
  * **Shift to Probabilistic Forecasting:** Never promise a single date; provide confidence probability ranges.
  * **4 Steps:**
    1. **Historical Data:** Collect team velocity over 8–12 sprints.
    2. **Monte Carlo Analysis:** Simulate thousands of completion scenarios using velocity variance.
    3. **Probability Ranges:** Present confidence tiers (e.g., 50% chance by Date X, 75% by Date Y, 90% by Date Z).
    4. **Communicate Risk:** Clearly outline boundary risks so stakeholders understand trade-offs.

---

### **Question 5: Financial Cost of Unplanned Emergency Work (30%)**
* **Scenario / Question:** A team reports that 30% of their work each sprint is unplanned emergency work. What single metric or ratio would you calculate to clearly show the financial and opportunity cost of this unplanned work to management, and what organizational change would you recommend?
* **Answer (Devika Joshi):**
  * **Key Metric:** **Monthly Opportunity Cost**
    \\[\text{Monthly Opportunity Cost} = \text{Total Feature Value per Month} \times \text{Unplanned Work Ratio (30\%)}\\]
  * **Data Sourcing:** Tag work as planned vs. unplanned; use fully burdened team costs (HR/Finance) or feature values (PO).
  * **Recommendations:**
    1. **Dedicated Support Buffer:** Set a **20% capacity buffer** for interruptions so sprint goals aren't derailed.
    2. **Escalation Threshold:** Any sprint exceeding the 20% support buffer triggers a mandatory management root-cause analysis to enforce upstream stability investments.

📌 I could compile all the metrics and formulas from these 4 videos into a single master cheat sheet or quiz if you'd like to test your knowledge!
## ---- 5 -----
I have added the video **"Top 10 Agile Metrics | Agile KPIs | Scrum KPIs | Scrum Metrics"** to your notebook sources. 

This video is part of **Devika Joshi's** series covering the most difficult scenario-based Scrum Master and Agile metrics interview questions. Below are all **5 questions, detailed answers, special notes, and coaching tips** provided in the session:

---

### **Question 1: Baseline Metric for Scaling & Dependency Resolution Time**
* **Scenario / Question:** Your organization is exploring scaling (e.g., LeSS or SAFe). To justify the investment, leadership asks for a baseline metric on dependency resolution time across teams. How would you define, measure, and visualize this metric for the first 3 months, and what action would the resulting data prompt the Scrum of Scrums to take?
* **Devika Joshi's Answer:**
  * **Definition & Formula:** **Dependency Resolution Time** measures how long teams spend waiting on external teams (e.g., Checkout team waiting on a Payments API). 
    \\[\text{Dependency Resolution Time} = \text{End Date of Blockage} - \text{Start Date of Blockage} \quad (\text{measured in working days})\\]
  * **Measurement (No Fancy Tools Needed):** Tag stories with a `dependency` label and log the story ID, start/end blockage dates, and blocking team in Jira/comments or a simple Excel sheet.
  * **3 Key Numbers to Track Each Sprint:** (1) Total stories blocked, (2) Average waiting time, and (3) Number of blocked stories that became sprint carryovers.
  * **Visualization:** Plot a line chart with **Sprints on the X-axis** and **Average Waiting Time on the Y-axis**:
    * *Line sloping down:* Cross-team coordination is improving.
    * *Flat line:* Process stability (waiting time remains constant).
    * *Line sloping up:* Friction and dependencies across teams are actively increasing.
  * **Scrum of Scrums (SoS) Action Plan:** 
    * If ~25% of stories are blocked and carryovers stem from the same blocking teams over 3 months, it indicates a **structural issue** (e.g., teams organized around components instead of end-to-end features).
    * **Start Small Before Scaling:** Before committing to expensive, complex scaling frameworks, try lightweight fixes first: map dependencies before sprint planning, clarify feature ownership, and vertically slice work to reduce interdependencies.
    * **Re-measure for 2–3 Months:** If the waiting line drops, coordination was solved without adding overhead. If the line remains high despite small fixes, scaling frameworks (SAFe/LeSS) are mathematically justified with concrete data because the problem is systemic.
* **Special Note:** Never jump directly into large scaling frameworks overnight; they require significant time, cost, and organizational effort. Always experiment with lightweight structural fixes first.

---

### **Question 2: Financial Cost of Unplanned Emergency Work (30%)**
* **Scenario / Question:** A team reports that 30% of their work each sprint is unplanned emergency work. What single metric or ratio would you calculate to show the financial/opportunity cost to management, and what organizational changes would you recommend?
* **Devika Joshi's Answer:**
  * **Key Metric:** **Capacity Loss Ratio**
    \\[\text{Capacity Loss Ratio} = \frac{\text{Unplanned Work}}{\text{Total Sprint Capacity}} \quad (\text{in hours or story points})\\]
  * **Humanizing Data for Leadership:** Do not present raw percentages alone. Translate it into human terms: 30% unplanned work means **3 out of 10 working days** are spent reactively. Over 3 sprints, **1 full sprint of productivity is completely lost**. This realization impacts leadership much harder than standard burndown charts.
  * **5 Systemic / Organizational Solutions:**
    1. **Explicit Capacity Reservation:** If unplanned work happens every sprint, stop treating it as a surprise. Calculate the 4-sprint average of unplanned work and explicitly reserve that capacity buffer during sprint planning instead of overcommitting.
    2. **Rotating Support Model:** Assign 1–2 team members to a rotating support role per sprint to handle production noise/bugs, allowing the rest of the team to focus uninterrupted on planned deliverables.
    3. **Intake Controls & Justification:** Require Product Owners/Managers to provide strict business justification before interrupting active sprint work.
    4. **Scrumban & WIP Limits:** Shift toward Scrumban and cap Work-In-Progress (WIP). If the "In Progress" column is full, adding an emergency item forces an existing item to be removed (**scope churn**), compelling stakeholders to make conscious trade-offs.
    5. **Expedite Lane:** Create a visible expedite lane where adding an item explicitly pauses another active item, making the financial and delivery cost of urgency immediately visible to stakeholders.
* **Special Note / Coaching Insight:** If unplanned work consistently consumes capacity across 2–3 months (approx. 6 sprints), **it is not a team discipline issue—it is a system design issue**.

---

### **Question 3: High QA Pass Rate (95%) vs. Rising Defect Escape Rate**
* **Scenario / Question:** The team achieves a 95% first-time pass rate in QA, but post-deployment defect escape rates (production bugs) are rising. Which two metrics would you track in the next sprint to shift focus toward building quality in?
* **Devika Joshi's Answer:**
  * **The Trap:** A 95% QA pass rate paired with rising production defects means the metric is misleading—it only proves the team is good at passing its own internal tests.
  * **Two Metrics to Track Immediately:**
    1. **Defect Escape Rate (DER):** Number of bugs reaching production per sprint (measures direct customer pain).
    2. **Defect Origin Ratio (DOR):** Categorizes where production defects actually originated (e.g., missing acceptance criteria, unhandled edge cases, weak test automation, or logic gaps).
  * **Driving Upstream Improvement:** Trace every production bug back to its root cause during Sprint Reviews and Retrospectives. If most bugs stem from unhandled edge cases, the bottleneck is not QA testing—it is **shallow technical design and refinement upfront**. Shift the team focus from *"Did QA pass it?"* to *"Where should this have been prevented upstream?"*

---

### **Question 4: Retrospective Action Completion Rate Dropping Below 50%**
* **Scenario / Question:** Your metric for retrospective action item completion drops below 50% for two consecutive sprints. How would you use data categorized by item type (tools, processes, skills) to diagnose whether this is a commitment issue or a capacity issue?
* **Devika Joshi's Answer:**
  * **Diagnostic Strategy:** Do not panic over the 50% threshold. Categorize unfinished retrospective items by type: **Tools, Processes, Skills, and Heavy Technical/Architectural Work**.
  * **Capacity Pressure vs. Commitment Issue:**
    * **Capacity Issue (Heavy Technical Work):** If incomplete items consist of heavy technical tasks (e.g., setting up automation frameworks, refactoring legacy code, writing complex documentation), it is a **capacity issue**. Under sprint delivery pressure, technical improvement tasks are the first to be dropped.
      * *Solution:* Treat retro improvements as real sprint backlog work. Size them in story points, plan them explicitly during Sprint Planning, and allocate fixed sprint capacity for them.
    * **Commitment Issue (Lightweight Behavioral Tweaks):** If incomplete items are small behavioral or process adjustments, it points to a **lack of ownership or commitment**.
      * *Solution:* Cap retrospective action items (enforce WIP limits on retro actions), assign a single clear owner to each item, review completion before introducing new actions, and provide active Scrum Master follow-up during standups.
* **Special Note / Rule of Thumb:** 
  * Heavy technical retro failures = **Capacity pressure**.
  * Lightweight behavioral retro failures = **Ownership & commitment breakdown**.

---

### **Question 5: Business Value per Unit of Effort & Coaching the PO**
* **Scenario / Question:** You introduce a metric to measure value delivered per unit of effort (Business Value Points ÷ Story Points). Describe the difficulties in obtaining the business value numerator and how you would coach the Product Owner to define these points objectively.
* **Devika Joshi's Answer:**
  * **The Challenge with Business Value Points:** Product Owners and stakeholders frequently tag *every* backlog item as "high priority" or "urgent" (especially items requested by sales or executives), rendering value-per-effort metrics meaningless.
  * **Coaching the PO to Define Business Value:**
    * Challenge the PO on top items with a concrete question: *"If we ship this item today, what specific metric actually changes in the business?"*
    * **Establish 4 Value Pillars:**
      1. Revenue Impact (direct monetization)
      2. Cost Savings / Operational Efficiency (e.g., saving manual hours)
      3. Risk Reduction & Compliance
      4. Customer Experience
    * **Weighted Scoring Matrix:** Build a comparative scoring sheet where every item is evaluated across these 4 pillars to generate an objective weighted score.
    * **Relative Value Comparison:** Score backlog items relatively against one another on a unified matrix rather than rating items in isolation.
  * **Outcome:** Removes political bias and emotional pressure, transforming prioritization into an objective, data-backed business decision.

---

📌 I can organize these 5 scenario questions along with the previous video summaries into a structured study guide or set of practice flashcards for your interview prep.
## ---- 6 -----

