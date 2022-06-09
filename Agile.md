<sub>[home](./)</sub>

# [Atlassian](https://www.atlassian.com/agile)

- "Agile is an iterative approach to project management and *software development* that helps teams deliver value to their customers faster and with fewer headaches"
  - Agile is a group of methodologies
  - "tight feedback cycles"
  - "continuous improvement"
  - It is a "set of core values that put people first"
  - Agile isn't
    - "a set of ceremonies or specific development techniques"
    - Agile doesn't prescribe two-week iterations or an ideal team size
    - Faux/Dark Agile - monetization of agile education and consulting
- Frameworks Overview
  - Scrum and XP are favored by software development teams
  - Kanban is favored by service-oriented teams like IT and HR
  - "The way each team practices agile should be unique to their needs and culture", at Atlassian:
    - No two teams have identical Agile practices
    - Each team has autonomy to cherry-pick practices to make them effective
- Manifesto
  - 2001 - original intent was within a software development environment
  - Values
    - **Individuals and interactions** over processes and tools
    - **Working software** over comprehensive documentation
    - **Customer collaboration** over contract negotiation
    - **Responding to change** over following a plan

## Agile at Scale
"Agile at scale is the ability to drive agile at the team level, while applying the same sustainable principles, practices, and outcomes at other layers of the organization."
  - Purposes
    - Decentralize decision making
    - Create greater transparency and alignment
    - Increase speed to market

# [Agile Data Science](https://www.datascience-pm.com/agile-data-science/)
- "Even though data science and software engineering are different fields, many organizations treat them the same"
  - Pushing agile in data science has led to mixed results. "[O]ften from failed attempts that force Agile software practices on data science"
- 6 Tips for Agile in Data Science Teams
  - Have fully functional teams - cover the entire needed skillset
    - [8 Key Data Science Team Rolls](https://www.datascience-pm.com/8-key-roles-within-a-data-science-project/)
      - Data Scientist**
      - Data Engineer**
      - Data Science Architect
      - Data Science Developer
      - Product Owner**
      - Data/Business Analyst**
      - Process Master
      - Subject Matter Expert
      - **These are called out on the main article page
  - Allow teams to self-manage
  - Start simple and iterate quickly
  - Measure, measure, measure
    - [10 DS Project Metrics](https://www.datascience-pm.com/9-ways-to-measure-data-science-project-performance/)
  - Collaborate
  - Have flexible plans
- Common issues
  - Lack of DS-specific frameworks
    - "The most well-known agile frameworks are software-specific or at least stem from software environments."
    - "Applying such approaches might inhibit the exploratory nature of data science."
  - Data Science is "less straight-forward"
  - Longer time horizons
    - Data science projects often requires longer time horizons that are difficult to know up-front
    - "If you want to annoy a data scientist…ask them how long it will be before they produce a model with a pre-defined accuracy using data they don’t even have access to yet."
- [Data Driven Agile](https://www.datascience-pm.com/data-driven-agile/)
  - "The completion of the empirical process should mark the end of an iteration (not a predetermined number of elapsed hours)."

# Toward Data Science
[6 reasons why I think agile data science does not work](https://towardsdatascience.com/6-reasons-why-i-think-agile-data-science-does-not-work-ee4dd680bb59) (and why I would go find another company to work for)

1. There is no clear start or end to the project
2. The process of iterating through a backlog and prioritizing work can be difficult
   - Projects that I have been working on often require me to do a lot of research
   - This means that getting to the final outcome can be uncertain and usually has some amount of risk associated with it let alone getting a consensus on the meaning of “done”.
   - Thus, iterating through a backlog and reading through never-ending user stories to an unclear endpoint does not make a lot of sense.
3. It’s hard to estimate how long it will take to complete a task
   - data science projects represent problems that haven’t been solved before
   - That means there’s no way to know how long it will take until you’ve tried a few different approaches and compared results
4. A lot of time is spent on meetings, which means less time for working on actual tasks
5. The lack of documentation may make it harder for new team members to get up-to-speed with what has been done so far in the project
6. I don’t like agile methodology because it doesn’t allow me to explore my creativity at work as much as other methodologies do
   - Autonomy... I am free to experiment as much as I want.
   - In agile methodology, the client puts together a list of deliverables that they expect from me and my team at the end of each sprint.
   - The problem with this for data science projects is that there are so many variables involved in these of projects that I do not know what the deliverables might be until we get there.
   - This limits my exploration and creativity at work because agile methodology is so linear.
   - I do believe that the experiment aspect assumes that you test and find ways in which they do not work
   - This means that agile methodology assumes that the problem has been solved already and don’t need exploring.

# Agile on YouTube
- 5 aspects (note, these are focused on indiv. team, not agile at scale)
  - Quick daily meetings
    - 15 min's standups
    - Answer 3 questions
      - What did you achieve yesterday?
      - What will you achieve today?
      - Are there any obstacles?
  - Short personal goals (Short-term)
    - Aka Sprints: can span as short as a day, rarely more than a month
  - Flexible toward changes
  - Accountability (yourself and others)
  - Measurable metrics
    - Goal should be identified first, work backward to determine measurement
- Transparency: make "list" available
  - This is two-way
- This requires requestors are bringing their asks well in advance
  - This will not work if we keep getting asked things last minute
  - Determine what is "epic" - those should be known up-front the work can't happen overnight
    - Minimum-Viable-Deliverable = User Story; e.g. draft of something may be MVD
    - Work broken up for next deliverable - should allow the flexibility to alter "future work" as you go
- Multiple backlogs
  - "Product" backlog - planning overall work being requested
  - "Sprint" backlog - planning tasks for individual sprint
  - I am doing this as: Future List > the List > my Weekly list > my daily list
  - Should be similar, however, sprint duration should be based on each project, not pre-defined (e.g. every 2 weeks)
  - Epic > Project > MVD > tasks - think through this more
- Possible implementation
  - Project backlog - collaboration with business owners as to what is being asked and when it is being asked for
  - MVD/User stories - collaboration on a specific project request; business owner = product owner - what is the first MVD/User story?
    - Must have defined deliverable
    - Work effort must be less than one month (ideally one-two weeks)
  - Sprint - specific to each user story time deliverable, that is what is then discussed in regular sprint reviews (separated from sprint timeline)
- Weekly "retrospective"
  - What went well, what didn't?
  - What should we change about our processes?
  - Both team - e.g. let's stop daily scrum and start...
  - And individual - e.g. I want to do this differently, I want to start learning x/y/z, - performance review

# Scrum

## Roles
- Stakeholders
  - Business individuals with the idea
  - They also provide a budget to the Scrum team
- Product Owner
  - Vision, provides direction for each sprint
  - Could be business owner (note: they must "own" the backlog)
- Team Members (5-9)
  - Developers
- Scrum Master
  - Facilitator focused completely on process
  - Could be RACE team member/Jesse

## Lists or Artifacts
- Video 1
  - Product Backlog
    - List of ambitions and how you intend to achieve them
  - Sprint Backlog
    - What to produce in the next sprint
    - Includes Definition of Done
  - Scrum Board
    - Team Member Tasks for a sprint: to do, busy/active, done
- Video 2 (look for templates)
  - Working Agreements
    - Set collaboratively (facilitated by scrum master)
  - Product Goal or Vision
    - Who is the product for?
    - What are their needs?
    - What does the solution look like?
    - How does this delivery to org strategy? Business value/ROI
  - Product Backlog
    - Prioritized - clear order (customer value) how to build
    - Detailed requirements (the top - granular; bottom - high-level)
    - Living document (should also include items not pursuing)
    - Estimated (top-part) - time, sprint, release
- Product Backlog
  - Focus on the problem, not the solution
    - What is the problem that needs to be solved?
    - Developers should come up with the solution (creates ownership)
  - Only refine items that can be accomplished in the next couple sprints
  - Example columns (example row): As A (seller), I want to (list the products in the portal), so that (I can sell the products online), Priority
- Increment: definition of done
  - All of these are "living" documents

## Meetings or Ceremonies
- Each Sprint (note: sprint timeline should include time pre/execution/post)
  - Planning Meeting
    - Expected outcome?
    - Product Backlog to Sprint Backlog
    - How developers will deliver?
    - Result is Sprint Backlog
  - Standup
    - What was achieved yesterday?
    - What will we achieve today?
    - What are the roadblocks/impediments? (not to be solved now but instead in sprint planning)
    - [Thoughts]
      - Instead of "daily", these could be weekly (i.e. sprint could be a month)
  - Sprint Review

### Planning
- Three meetings need to occur
  - Backlog grooming
    - Developers not involved (Product Owner and Scrum Master)
    - 1 Groom the backlog items (note on artifacts, e.g. do not focus on lower-priority)
    - 2 Prioritize the backlog
  - Sprint planning
    - Set Sprint Goal
    - Developers involved (e.g. Chris/Kathy)
    - Set Action items and commitment to what end objectives are
  - Creating action items


### Retrospective
- Setting the stage
  - Everyone knows what is to be discussed
  - Have a white board prepared
  - Remind everyone the purpose: to improve how we work (it must be okay to recognize failure)
- Agenda
  - Shared understanding of what went well
  - Shared understanding of what didn't go well
  - Plan for improvement: decide on action to take in next sprint
    - Agree on what actions will be taken
    - Assign owners and due dates
  - Closing the retrospective
    - Summarize what was discussed
    - Highlight changes to be made
    - Collect feedback on retrospective meeting
- Tips for focus
  - Generate insights - select a couple points and dive-deep
  - Avoid the temptation to discuss solutions while discussing what worked/didn't work
    - Don't jump straight to solutions, purpose is to create a "shared understanding"

## Notes
- There need to be meetings in and out of the sprints
- Clearly define who should be in each meeting
  - May need to add multiple: retrospective - only developers; retrospective - include stakeholders
- Product Backlog
  - Should be jointly built and maintained by the Product Owner and Business Owner (my own term)
- Working Agreements
  - Multiple lists - larger group, developers, etc.
    - "Norms" - each meeting group should have agreed upon ways of meeting
- Artifacts: Roadmap
  - Longer-term document - should change (it is a wish-list, not a contract)
- Sprint Backlog
  - Healthy teams complete 80% - 115% of the backlog
  - Not a contract of what will be done but a goal-driven document
- Artifacts
  - Not contracts - forecasts
- Product Backlog vs Team Backlog
  - Recognition a team will work on multiple products at a time
- Backlog Refinement - ceremony