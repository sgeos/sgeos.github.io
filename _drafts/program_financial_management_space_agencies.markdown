---
layout: post
mathjax: true
comments: true
title: "Programme and Financial Management Standards in Space Agencies"
date: 2026-11-08 09:00:00 +0000
categories: aerospace engineering management
---

<!-- A394 -->
<script>console.log("A394");</script>

Space agencies and the aerospace industry have written down,
in considerable detail,
how to plan a programme,
how to track its progress
and how to account for its money.
This article surveys those documents.
It covers the plan and its baselines,
the work breakdown structure,
the schedule,
the cost estimate,
earned value management,
the risk register,
the periodic status report
and the financial reports that agencies and companies publish.

The survey finds three things.
The first is that the regimes keep the same small set of records under vocabularies that differ.
The second is that they measure performance in two different ways.
United States practice computes earned value,
which prices the work done at its budget and compares that figure with the plan and with the cost
[NASA 2021b][agency_nasa_evm_handbook_2021]
[DoD 2019b][mil_evmsig_2019].
The three European management standards read for this survey contain no earned value management
[ECSS 2009][ecss_m_st_10c_rev1]
[ECSS 2008a][ecss_m_st_60c]
[ECSS 2008b][ecss_m_st_80c].
They compare a baseline with a current forecast,
milestone by milestone and work package by work package.
The third is that the phrase cost per mission names at least five quantities of different kinds,
and a reader cannot compare a figure quoted without its definition with another.

The article has three parts.
The first describes the records one at a time,
from the plan to the status report,
and sets the practice of the National Aeronautics and Space Administration,
NASA,
beside United States defence practice
and the standards of the European Cooperation for Space Standardization,
ECSS.
The second describes reporting to overseers and to the public,
the several meanings of cost per mission,
the financial reporting of a commercial launch company,
the launch manifest
and the policy on lessons learned.
The third draws out what the practices share
and consolidates it into a status report and a set of financial records that a small programme can use.
The description of each document rests on the document itself.
The synthesis and the consolidated structures are the author's,
and the [Epistemic State](#epistemic-state) section separates the two.

The article does not teach accounting or scheduling,
it gives no legal or financial advice,
and it characterises the performance of no agency and no company.

## Kinds of Record

Eight kinds of record recur.

- **The plan.**
  A signed agreement states what the programme will do,
  how it will manage the work
  and what it commits to.
- **The baseline.**
  An approved statement of scope,
  schedule
  and cost serves as the reference for every later measurement.
- **The work breakdown structure.**
  A tree divides all the work into elements that someone can plan,
  cost
  and report.
- **The schedule.**
  A network of activities and milestones carries dates and logical links.
- **The estimate.**
  A documented prediction of cost appears before the work as a cost estimate
  and during the work as an estimate at completion.
- **The risk register.**
  A list holds the things that may go wrong,
  each with a likelihood,
  a consequence
  and a decision.
- **The status report.**
  A periodic account sets progress against the baseline.
- **The financial statement.**
  An accounting report shows resources,
  costs
  and position for a period.

The words differ by regime.

| Term | NASA and United States usage | European usage |
|---|---|---|
| Programme and project | A programme directs one or more projects, and a project has requirements, a life-cycle cost, a beginning and an end | The ECSS management standards speak of the project and of a chain of customers and suppliers |
| Plan | Program Plan and Project Plan | Project management plan |
| Baseline | Agency Baseline Commitment, Management Agreement and performance measurement baseline | Baseline schedule, original baseline cost plan and current baseline cost plan |
| Work breakdown structure | A product-oriented family tree | A hierarchy of activities derived from a product tree |
| Schedule | Integrated master schedule | Baseline schedule and current working schedule |
| Estimate | Life-cycle cost estimate and estimate at completion | Cost estimate report and estimate at completion |
| Risk | The potential for shortfalls against stated objectives | An undesirable situation with a likelihood and a negative consequence |
| Status report | Monthly reviews and the contractor's monthly performance report | Progress report, schedule progress report and cost and manpower report |
| Financial statement | Balance sheet, net cost, changes in net position and budgetary resources | Financial position, financial performance, changes in net assets and cash flows |

This article writes programme in the British spelling.
It keeps the spelling Program where the word is part of the name of a NASA document,
and it leaves every quotation as its source prints it.

NASA defines the first pair of terms in its directive on space flight programmes and projects.
A programme has
"a management structure that initiates and directs one or more projects."
A project is narrower.
"Space flight projects are a specific investment identified in a Program Plan having defined requirements, a life-cycle cost, a beginning, and an end."
[NASA 2024a][agency_nasa_nid_7120_148].
The directive names four types of programme,
namely single-project,
uncoupled,
loosely coupled
and tightly coupled,
and it sorts projects into three categories by life-cycle cost and priority,
with breaks at 365 million and 2 billion dollars
[NASA 2024a][agency_nasa_nid_7120_148].

The European terms have a weaker footing than a reader might expect.
The ECSS standard on cost and schedule management defines only six terms of its own.
It sends the reader to the ECSS glossary for cost breakdown structure,
estimate at completion
and estimate to completion
[ECSS 2008a][ecss_m_st_60c].
The current glossary,
issued in 2023,
does not contain those three terms,
and neither document defines schedule,
baseline
or milestone as a term
[ECSS 2023][ecss_s_st_00_01c_rev1]
[ECSS 2026a][ecss_definitions_2026].
The working definitions are therefore the descriptive sentences of the standard itself,
which later sections quote.

## Plans and Baselines

### The Governing NASA Directive

NASA governs space flight programmes and projects with one directive,
NASA Procedural Requirements 7120.5.
Revision F took effect on 3 August 2021,
and its fourth change dates from 14 November 2024
[NASA 2021a][agency_nasa_npr_7120_5f].
An interim directive of 9 December 2024 restates and amends it.
The page of the directives library for revision F says of the interim text that it
"is the interim directive to NPR 7120.5F and contains the most recent requirements. Please use NID 7120.148."
[NASA 2021a][agency_nasa_npr_7120_5f].
NPR stands for NASA Procedural Requirements
and NID for NASA Interim Directive.
The standing of the interim text needs a caution.
Its cover prints an expiration date of 9 December 2025,
which has passed.
A single line in the library's listing of interim directives records an extension to 1 August 2027
[NASA 2026d][agency_nasa_nodis_opd_list],
and the author found no reissued cover.
This article cites revision F as amended by the interim directive,
and its quotations follow the interim text
[NASA 2024a][agency_nasa_nid_7120_148].

### The Program Plan and the Project Plan

The directive requires two plans and gives a template for each in an appendix.
The Program Plan
"is an agreement among the program manager, Center Director, and Mission Directorate Associate Administrator (MDAA)."
The Project Plan adds one party.
"H.1.1 The Project Plan is an agreement among the project manager, program manager, Center Director, and the Mission Directorate Associate Administrator (MDAA)."
The template leaves no section to choice.
"H.1.3 Each section of the Project Plan template is required. If a section is not applicable to a particular project, indicate by stating that in the appropriate section and provide a rationale."
The Program Plan carries the same rule,
and the omission of a section that does apply needs a waiver
[NASA 2024a][agency_nasa_nid_7120_148].

The Project Plan template has six numbered parts
[NASA 2024a][agency_nasa_nid_7120_148].

| Part | Heading | Sections |
|---|---|---|
| 1.0 | Project Overview | Introduction, objectives, mission description and technical approach, authority and governance and management structure and implementation approach, stakeholder definition |
| 2.0 | Project Baselines | Requirements baseline, work breakdown structure baseline, schedule baseline, resource, joint cost and schedule confidence level |
| 3.0 | Project Control Plans | Twenty-nine plans, beginning with the technical, schedule and cost control plan, the safety and mission assurance plan and the risk management plan |
| 4.0 | Waivers or Deviations Log | A log |
| 5.0 | Change Log | A log |
| 6.0 | Appendices | Appendices |

The remaining control plans cover,
among other subjects,
acquisition,
technology development,
systems engineering,
software,
verification and validation,
reviews,
mission operations,
logistics,
science data,
configuration management,
security
and knowledge management.
The Program Plan template follows the same pattern with six sections in its overview,
five baselines
and twenty-two control plans.
The project template prints the heading of its section 2.4 as the single word Resource,
where the programme template prints Resource Baseline
[NASA 2024a][agency_nasa_nid_7120_148].

Part 2.0 is the part that matters for later measurement.
The template describes what it holds.
"Project baselines consist of a set of requirements, cost (including project-held UFE), schedule, and technical content that forms the foundation for program/project execution and reporting done as part of NASA's performance assessment and governance process."
UFE stands for unallocated future expenses,
which a later paragraph defines.
The section on the work breakdown structure asks for the structure and its dictionary down to the second level.
The section on the schedule asks for a summary.
"Present a summary of the project's IMS, including all critical milestones, major events, life-cycle reviews, and KDPs throughout the project life cycle."
IMS stands for integrated master schedule
and KDP for key decision point,
the event at which a decision authority allows a project to pass to its next phase.
The section on resources asks for money by year and by element.
"Present the project funding requirements by fiscal year."
The template asks for the new obligation authority in real-year dollars for prior,
current
and remaining years,
and it continues with a second instruction.
"Provide a breakdown of the project's funding requirements to the WBS Level 2 elements."
[NASA 2024a][agency_nasa_nid_7120_148].
WBS stands for work breakdown structure.

The first control plan binds the project to report.
The template tells the author of the plan to
"Describe how the project plans to report technical, schedule, and cost status to the program manager, including the frequency and level of detail of reporting."
The same section asks how the project will monitor its commitment
and how it will act before cost growth reaches the threshold for a new baseline
[NASA 2024a][agency_nasa_nid_7120_148].

### Two Baselines and the Rule for Rebaselining

NASA keeps two nested envelopes of cost and schedule for each project.
The inner one belongs to the manager.
"2.4.1.2 The Management Agreement contained within the Decision Memorandum defines the parameters and authorities over which the program or project manager has management control."
The outer one is the Agency's baseline,
which for a programme or project of 250 million dollars or more is a commitment to the Office of Management and Budget and to Congress,
and the agency sets it in the decision memorandum at the key decision point that opens implementation,
known as KDP C.
The directive calls it the Agency Baseline Commitment,
which it abbreviates to ABC,
and insists that it is unique.
"Only one official baseline exists for a NASA program or project, and it is the Agency Baseline Commitment."
[NASA 2024a][agency_nasa_nid_7120_148].
The difference between the two is money held above the project.
Unallocated future expenses,
as the directive defines them,
are the part of the estimated cost,
needed to meet a stated confidence level,
that the estimate has not yet allocated to elements of the work breakdown structure.
An advisory of May 2025 states the arithmetic.
"This UFE is equal to the ABC minus the MA"
[NASA 2025a][agency_nasa_naii_7120_1].
MA stands for Management Agreement.
That NASA therefore runs each project against two nested baselines is the author's reading of these passages.
An audit of the joint confidence process by NASA's Office of Inspector General,
dated 29 September 2015,
when revision E of the directive was in force,
describes the same nesting.
"Based on this analysis, projects are funded at a minimum of the 50 percent confidence level (the Management Agreement) and budgeted at the 70 percent confidence level (the Agency Baseline Commitment or external commitment)"
[NASA OIG 2015][agency_nasa_oig_ig_15_024].
The audit places the difference above the project.
"Funds associated with the difference between the 50 and 70 percent confidence levels are held outside of the project at the Mission Directorate level as unallocated future expenses"
[NASA OIG 2015][agency_nasa_oig_ig_15_024].

A third baseline serves earned value.
The directive defines the performance measurement baseline as
"The time-phased budget plan for accomplishing all authorized work scope in a project's life cycle, which includes both NASA internal costs and supplier costs."
It excludes the unallocated future expenses
[NASA 2024a][agency_nasa_nid_7120_148].

The outer baseline may change only on occasions that the directive limits.
NASA must rebaseline a programme or project when its estimated development cost exceeds the development cost in the commitment by 30 per cent or more,
and for a project above 250 million dollars Congress must also have reauthorised it.
Two further triggers are judgements of the NASA Associate Administrator,
namely that events outside the agency make a new baseline appropriate,
or that the scope has changed or an interruption has halted the project.
The paragraph ends by closing the door on anything less.
"ABCs for projects are not rebaselined to reflect cost or schedule growth that does not meet one or more of these criteria."
Development cost has a defined span in the directive,
from the approval to proceed to implementation at the start of Phase C
to operational readiness at the end of Phase D
[NASA 2024a][agency_nasa_nid_7120_148].

The author's formalisation of the cost criterion is an inequality.
With $D\_{\mathrm{ABC}}$ the development cost in the Agency Baseline Commitment
and $D\_{\mathrm{est}}$ the current estimate of development cost,
both in dollars,
the criterion holds when the following inequality holds.

$$
D_{\mathrm{est}} - D_{\mathrm{ABC}} \ge 0.30 \times D_{\mathrm{ABC}}
\tag{1}
$$

[NASA 2024a][agency_nasa_nid_7120_148]

The formalisation is the author's.
The directive's words or more make the boundary itself a trigger,
so the inequality is not strict.
The inequality captures the cost criterion alone.
It leaves out the condition of reauthorisation for a project above 250 million dollars
and the two judgements of the Associate Administrator,
which are separate triggers.

Growth below that threshold leads to a replan rather than a new baseline.
The Government Accountability Office,
GAO,
describes the replan in its annual assessment of NASA's major projects.
"It is driven by changes in program or project cost parameters, such as if development cost growth is 15 percent or more of the estimate in the baseline report or a major milestone is delayed by 6 months or more from the baseline's date."
[GAO 2026][gao_26_108556].
The auditor's words such as mark the figure of 15 per cent as an example,
not a rule.

Consider a project whose commitment carries a development cost of 600 million dollars.
The cost criterion for a new baseline holds from an estimate of 780 million dollars upward.
An estimate of 720 million dollars is a growth of 20 per cent.
That growth leaves the commitment in place,
and it exceeds the growth of 15 per cent that the auditor gives as an example of a reason to replan.
The figures of the case are the author's illustration.

An audit of one project records a commitment as the agency set it.
NASA's Office of Inspector General reports that the Dragonfly project passed KDP C in April 2024,
when the Agency Program Management Council
"granted the project authority to formally proceed from Formulation to Implementation with an ABC of \\$3.35 billion and a July 2028 launch readiness date."
[NASA OIG 2025][agency_nasa_oig_ig_25_011].
A footnote of the same report states the standing of that figure.
"The ABC is the official cost and schedule baseline for a program or project against which NASA's performance is measured and forms the basis for the Agency's commitments to the Office of Management and Budget and Congress."
[NASA OIG 2025][agency_nasa_oig_ig_25_011].
The article cites the audit for the form of the commitment and passes no judgement on the project.

### The European Project Management Plan

The ECSS standards arrange the same matter around a contract between a customer and a supplier,
and the chain of such contracts runs from the agency down to the smallest subcontractor.
The standard on project planning and implementation is ECSS-M-ST-10C,
whose first revision dates from 6 March 2009
[ECSS 2009][ecss_m_st_10c_rev1].
The standards on cost and schedule management,
ECSS-M-ST-60C,
and on risk management,
ECSS-M-ST-80C,
both date from 31 July 2008
[ECSS 2008a][ecss_m_st_60c]
[ECSS 2008b][ecss_m_st_80c].
All three stood on the list of active ECSS standards in November 2026
[ECSS 2026b][ecss_active_standards].

Every supplier writes a plan.
"Each supplier in the customer-supplier chain shall prepare a project management plan (PMP) in conformance with Annex A."
The supplier submits it to the customer for approval.
The annex fixes eleven sections
[ECSS 2009][ecss_m_st_10c_rev1].

1. Introduction.
2. Applicable and reference documents.
3. Objectives and constraints of the project.
4. Project organization.
5. Project breakdown structures.
6. Configuration,
   information and documentation management.
7. Cost and schedule management.
8. Integrated logistic support.
9. Risk management.
10. Product assurance management.
11. Engineering management.

Sections 6,
7,
10
and 11 may give a brief description and refer to a separate plan.
Section 8 refers to a standard numbered ECSS-M-ST-70
[ECSS 2009][ecss_m_st_10c_rev1].
The ECSS lists of active and superseded standards hold no document of that number
[ECSS 2026b][ecss_active_standards]
[ECSS 2026c][ecss_superseded_standards].
They hold only ECSS-M-70A of 1996,
which the ECSS site marks as cancelled and superseded by a standard on integrated product support issued in November 2024
[ECSS 2026d][ecss_m_70a_page]
[ECSS 2024][ecss_i_st_30_10c].

The European baselines are two,
one of dates and one of money.
The baseline schedule
"is developed by the supplier and agreed by the contractual parties and is the reference for schedule reporting and performance measurement."
The baseline cost plan is the set of financial data on which customer and supplier have agreed.
The standard states its evolution as a sum.
"Original Baseline Cost Plan (OBCP) + Approved changes = Current Baseline Cost Plan (CBCP)"
The only route to a new baseline is therefore an approved change,
which the standard calls a contract change notice and abbreviates to CCN.
"The implementation of the CCN results in a new baseline agreed for the project, against which cost control, analysis and reporting is performed."
The standard gives the change notice twelve fields,
among them the reason for the change,
its price,
its effect on the schedule
and the signatures
[ECSS 2008a][ecss_m_st_60c].

The two regimes thus answer the question of rebaselining differently.
NASA sets a numerical threshold and two judgements above the project.
ECSS sets no threshold and requires the agreement of both parties to each change.
That comparison is the author's inference from the two texts.

## The Work Breakdown Structure

### Definition and Completeness

NASA's handbook on the subject is in its fifth revision,
Revision E of June 2025,
and carries a new report number.
The directive still cites the number of the 2010 edition
[NASA 2025b][agency_nasa_wbs_handbook_2025].
The handbook defines the structure by its products.
"A WBS is a product-oriented family tree that identifies the hardware, software, services, and all other deliverables required to achieve an end project objective."
It then states that the tree holds everything.
"Work scope not contained in the project WBS should not be considered part of the project."
A second sentence covers every performer.
"All project effort must be included, including all NASA in-house, contracted, international partner, university, and any other performing entity implementations."
A third forbids double counting,
since a properly structured tree lets cost,
schedule
and performance data roll up from the lowest elements
"without allocation of a single element of work scope to two or more WBS elements."
[NASA 2025b][agency_nasa_wbs_handbook_2025].
The handbook does not use the phrase 100 per cent rule.

The defence standard does use it.
MIL-STD-881F of 13 May 2022 is the standard practice of the Department of Defense,
DoD,
for the work breakdown structures of defence materiel
[DoD 2022a][mil_std_881f].
Its definition begins with the same image,
"A product-oriented family tree composed of hardware, software, services, data, and facilities."
Its rule of completeness carries a name.
"This is called the 100% rule, which states the next level of decomposition of a WBS element (child level) must represent 100% of the work applicable to the next higher level (parent level)."
[DoD 2022a][mil_std_881f].

The European standards build the tree in two steps.
The glossary defines the product tree as a
"hierarchical representation of the product into successive levels of detail"
and the work breakdown structure as a
"hierarchical representation of the activities necessary to complete a project"
[ECSS 2026a][ecss_definitions_2026].
The planning standard derives the second from the first by adding support functions such as management,
engineering
and product assurance.
It states the purpose of the structure in one sentence.
"The WBS is the principal structure used in managing a project and provides a framework for managing cost, schedule and technical content."
Its rule of completeness sits among the requirements for the document.
"All defined work-packages together shall cover the total work scope."
[ECSS 2009][ecss_m_st_10c_rev1].
The cost and schedule standard adds that proper use of the structure ensures
"that all work is included without duplication of effort."
[ECSS 2008a][ecss_m_st_60c].
ECSS does not call this a hundred per cent rule either.
The customer approves the product tree,
the work breakdown structure
and the project's organisation breakdown structure,
and each work package has a single responsible manager
[ECSS 2009][ecss_m_st_10c_rev1].

### NASA's Standard Level 2 Elements

NASA fixes the top of the tree.
"The top two levels of a project WBS are dictated and controlled by the Agency through standard, level-two WBS templates."
Level 1 is the whole project.
Project management develops and controls the levels below the second,
and the agency's accounting system captures cost to a depth of seven levels
[NASA 2025b][agency_nasa_wbs_handbook_2025].

The handbook's dictionary gives the eleven standard elements of the second level for a space flight project.
The directive shows the same eleven numbers in a figure,
and the two documents do not word five of the elements alike
[NASA 2025b][agency_nasa_wbs_handbook_2025]
[NASA 2021a][agency_nasa_npr_7120_5f].

| Number | Handbook dictionary, Revision E | Directive figure, read by eye |
|---|---|---|
| 01 | Project Management | Project Management |
| 02 | Systems Engineering | Systems Engineering |
| 03 | Safety and Mission Assurance | Safety and Mission Assurance |
| 04 | Science / Technology | Science/Technology |
| 05 | Payload | Payloads |
| 06 | Spacecraft(s) | Spacecraft |
| 07 | Mission Operations System | Mission Operations |
| 08 | Launch Vehicle / Services | Launch Vehicle/Services |
| 09 | Ground System(s) | Ground Systems |
| 10 | Systems Integration and Testing | Systems Integration and Testing |
| 11 | Education and Public Outreach | STEM and Public Outreach |

The figure in the directive is an image,
and the author read its labels by eye from the edition of revision F that the directives library publishes as web pages
[NASA 2021a][agency_nasa_npr_7120_5f].
The differences in elements 05,
06,
07
and 09 are small.
Element 11 differs in a word.
The figure's label begins with the abbreviation STEM,
commonly read as science,
technology,
engineering
and mathematics,
where the handbook's label begins with Education.
A project that copies the template should say which of the two documents it followed.

The handbook's dictionary defines each element.
Project management,
for example,
covers
"The business and administrative planning, organizing, directing, coordinating, analyzing, controlling, and approval processes used to accomplish overall project objectives, which are not associated with specific hardware or software elements."
The handbook notes that the template assumes a typical spacecraft development project,
and it allows a project to delete an element that does not apply.
"The elements such as payload, launch vehicle/services, ground system(s), and mission operations (system) that are not applicable may be deleted."
[NASA 2025b][agency_nasa_wbs_handbook_2025].

### The Defence Standard's Appendices

MIL-STD-881F gives a template for each kind of system in an appendix.
Its foreword makes the standard binding.
"This Standard is mandatory for all Acquisition Category (ACAT) programs."
[DoD 2022a][mil_std_881f].
The standard defines three levels,
the whole system,
its major elements
and their subordinate hardware,
software
and services,
and its appendices run deeper.
"In the appendices of this MIL-STD, the WBS is defined to Level 3, 4, or 5 depending on the system."
The standard contains no rule that a structure must have three levels.
That rule appears in the cost guide of the Government Accountability Office.
"However, each WBS should, at the very least, include three levels."
[GAO 2020][gao_20_195g].

Appendix F covers space systems
[DoD 2022a][mil_std_881f].
Its first level is the space system,
and its second level has five elements.

- 1.1 SEIT/PM and Support Equipment
- 1.2 Space Vehicle 1...n (Specify)
- 1.3 Ground Segment
- 1.4 Orbital Transfer Vehicle (OTV)
- 1.5 Launch Vehicle 1...n (Specify)

The abbreviation in the first element stands for systems engineering,
integration,
test
and programme management.
The fifth element refers the reader to Appendix I,
which covers launch vehicle systems and has twelve elements at its second level
[DoD 2022a][mil_std_881f].

- 1.1 Systems Engineering, Integration, Test, Program Management (SEIT/PM)
- 1.2 Launch Vehicle
- 1.3 Mission Integration and Analysis 1...f (Specify)
- 1.4 Launch Operations Site 1...n (Specify)
- 1.5 Launch Site 1...n (Specify)
- 1.6 System Test and Evaluation
- 1.7 Training
- 1.8 Data
- 1.9 Peculiar Support Equipment
- 1.10 Common Support Equipment
- 1.11 Industrial Facilities
- 1.12 Initial Spares and Repair Parts

The two templates differ in kind.
NASA's second level mixes products,
such as the spacecraft,
with functions,
such as systems engineering and safety.
The defence template for a space system gathers the functions into one element and gives the rest to products.
That observation comes from the author.

### The Dictionary and the Work Package Description

A tree of titles is not enough,
and each regime requires a text for each element.
NASA's handbook explains why.
"A WBS dictionary lists and defines the WBS element contents. It is prepared by the project team for the purposes of ensuring that all work scope has been identified and to eliminate duplication and overlap of work assignments."
[NASA 2025b][agency_nasa_wbs_handbook_2025].
It lists eight items for each element.

1. The element title.
2. The element code.
3. A description of the content,
   with quantities,
   associated work
   and contract end items where they apply.
4. The index of the structure.
5. The paragraph number of the scope definition,
   for example in a statement of work.
6. The number and title of any specification associated with the element.
7. The date,
   the revision number,
   the authorisation of the revision
   and the approved changes.
8. The budget and reporting number,
   which is the charge code.

A dictionary for a contract adds the contract line item and the contract number.
The handbook treats the dictionary as a controlled document under the baseline
[NASA 2025b][agency_nasa_wbs_handbook_2025].

The ECSS counterpart is the work package description,
which the planning standard defines in a normative annex with eighteen elements
[ECSS 2009][ecss_m_st_10c_rev1].

1. Project name and project phase.
2. Title of the work package.
3. Unique identification and issue number.
4. Supplier or entity in charge.
5. Name and organisation of the work package manager.
6. Supplier's country.
7. Product to which the tasks belong,
   as a link to the product tree.
8. Objectives.
9. Tasks.
10. Inputs needed.
11. Interfaces or links with other tasks or work packages.
12. Constraints,
    requirements,
    standards
    and regulations.
13. Expected outputs.
14. Deliverables.
15. Location of delivery.
16. Start event,
    with its date.
17. End event,
    with its date.
18. Excluded tasks.

The last element is worth copying,
since a statement of what a package excludes prevents two packages from each assuming that the other holds a task.
The description carries no field for cost or labour.
Cost enters through the forms of the cost and schedule standard,
which a later section describes
[ECSS 2008a][ecss_m_st_60c].
That reading of the annex is an inference.

ECSS also names the level at which reporting happens.
"Control work packages are identified by the supplier at the level in the WBS where visibility and control is required, and for which reporting is to be performed. The control work packages represent the total work-scope and are agreed by the customer."
An informative annex offers eleven questions to decide whether an element needs further decomposition
[ECSS 2009][ecss_m_st_10c_rev1].

## The Schedule

### The NASA Schedule Handbook

NASA's handbook on schedule management is in its second revision,
effective 15 March 2024
[NASA 2024b][agency_nasa_schedule_handbook_2024].
It defines the central record as a network.
"Integrated Master Schedule. An IMS is the complete, time-phased, logically-linked network of all P/p effort that is required to ensure that all objectives are met within approved commitments."
The handbook writes P/p for programme or project.
The word integrated has a stated meaning.
In the handbook's words,
it
"implies the incorporation of all activities, even contractor and subcontractor efforts, necessary to complete the P/p."
[NASA 2024b][agency_nasa_schedule_handbook_2024].

Four further terms carry most of the weight.

- **Baseline.**
  "The schedule performance baseline, or simply, the schedule baseline or baseline IMS, is the time-phased schedule of all the work to be performed, against which performance measurements are tracked and corrective actions are taken to ensure that the P/p is performing to plan with acceptable risk."
  The project keeps it under change control
  [NASA 2024b][agency_nasa_schedule_handbook_2024].
- **Critical path.**
  "Critical Path. The longest continuous string of activities from time now to P/p completion with the least amount of float."
  [NASA 2024b][agency_nasa_schedule_handbook_2024].
- **Float.**
  "Float or Slack. In general terms, float is the number of workdays that an activity can be delayed without impacting the start of a later activity."
  The schedule computes it.
  "It is calculated by subtracting early dates from late dates (i.e., Float = Late Dates - Early Dates)."
  [NASA 2024b][agency_nasa_schedule_handbook_2024].
- **Margin.**
  "Margin is intentionally loaded in the IMS just like any other activity; however, these activities do not have any defined scope, nor do they have any associated budget."
  [NASA 2024b][agency_nasa_schedule_handbook_2024].

The handbook keeps the last two apart.
Float falls out of the logic of the network,
and margin is a quantity of time that the project plans on purpose against its risks and uncertainties.
The project manager owns the margin and releases it only by a formal process.
"P/ps will create a margin burndown curve and track against that burndown curve."
[NASA 2024b][agency_nasa_schedule_handbook_2024].

Milestones come in two kinds.
Sponsors own the control milestones.
The project controls the notification milestones and must tell the sponsor of any change to them,
and the handbook has the project compile these into a milestone registry
[NASA 2024b][agency_nasa_schedule_handbook_2024].

Schedule reports fall into three kinds in the handbook.
"These include: Status Reporting, Progress Reporting, and Forecasting."
Status reporting gives actual data alone.
On that boundary the handbook is strict.
"It does not include any analysis of schedule metrics, trends, comparisons to previous versions, or forecast projections."
Progress reporting compares the plan with the actual data,
and forecast reporting projects forward.
Under the first kind the handbook describes a timeline report and a milestone status report.
Under the second it adds a milestone variance report that compares baseline dates with current dates.
The figures in the handbook are examples,
and the author found no mandatory layout among them.
The rhythm is monthly.
"Typically, the IMS is statused at least monthly to support routine P/p reporting, such as monthly status reviews and other internal reviews."
[NASA 2024b][agency_nasa_schedule_handbook_2024].

The schedule file itself is also a deliverable.
A memorandum of the Office of the Chief Financial Officer of 15 August 2025 requires projects to submit their integrated master schedules in the native format of the scheduling tool
[NASA 2025c][agency_nasa_bpm_25_05].
"a. All NPR 7120.5 projects and single project programs over Life Cycle Cost (LCC) of \\$50 Million dollars shall submit quarterly."

### The Auditor's Ten Best Practices

The Government Accountability Office publishes a guide to best practices for project schedules,
dated December 2015
[GAO 2015][gao_16_89g].
The guide names ten best practices.

1. Capturing all activities.
2. Sequencing all activities.
3. Assigning resources to all activities.
4. Establishing the duration of all activities.
5. Verifying that the schedule can be traced horizontally and vertically.
6. Confirming that the critical path is valid.
7. Ensuring reasonable total float.
8. Conducting a schedule risk analysis.
9. Updating the schedule using actual progress and logic.
10. Maintaining a baseline schedule.

The guide warns against reading the list as a procedure.
"These best practices are in no particular order; they are not intended as a series of steps for developing the schedule."
It groups the ten under four characteristics.
"GAO's research tells us that the four characteristics of a high-quality, reliable schedule are that it is comprehensive, well-constructed, credible, and controlled."
A table in the guide assigns practices 1,
3
and 4 to the first characteristic,
practices 2,
6
and 7 to the second,
practices 5
and 8 to the third,
and practices 9
and 10 to the fourth.
The guide's definition of the critical path is shorter than NASA's.
It is the path of longest duration through the sequence of activities
[GAO 2015][gao_16_89g].

### The Defence Master Plan and Master Schedule

Defence practice places a plan of events above the schedule.
A guide of May 2023 defines the pair
[DoD 2023b][mil_imp_ims_guide_2023].
"The IMP is an event-based plan consisting of a hierarchy of project events, with each event supported by specific accomplishments, which are to be satisfied by specific criteria."
IMP stands for integrated master plan.
The schedule extends the plan downward.
"The IMS is an extension of the information contained within the IMP, reflecting not only the Events, Accomplishments, and Criteria identified in the IMP, but also Tasks and subtasks subordinate to the Criteria."
The guide adds that the approved plan generally becomes part of the contract
[DoD 2023b][mil_imp_ims_guide_2023].

### European Practice

The ECSS cost and schedule standard uses one document definition for two schedules,
the baseline schedule and the current working schedule.
"The schedule shall provide the following information, for both the baseline and current working schedules: 1. key milestones; 2. main and key inspection points (MIP / KIP); 3. identification of the activities; 4. flow of the activities (logical links between activities); 5. start / finish date of activities; 6. duration of activities; 7. identification of the critical path activities; 8. lower suppliers planned end dates."
The total float of each activity against the agreed milestones must be available,
and the standard recommends presentation as a Gantt chart.
The supplier submits the baseline schedule for the customer's approval.
The standard itself gives the working schedule a lesser standing.
"The current schedule identifies the most realistic view of the project status given by the supplier to the customer, and hence does not necessarily reflect an agreed and accepted project status."
[ECSS 2008a][ecss_m_st_60c].

The standard and the glossary define the critical path in different words.
The standard has
"chain of activities critical to the timely completion of the project"
and the glossary has
"chain of activities that determines the earliest completion of the project"
with a note that a delay of any task on the path extends the project
[ECSS 2008a][ecss_m_st_60c]
[ECSS 2026a][ecss_definitions_2026].

ECSS names two instruments for watching the schedule.
The first is the milestone trend chart,
which plots the forecast date of each milestone against the date of each report.
A flat line means a steady milestone,
a rising line a delay
and a falling line an acceleration.
The second is a traffic light.
The standard prints thresholds of ten days for it,
in a descriptive clause and under a figure that it labels as an example
[ECSS 2008a][ecss_m_st_60c].
The author therefore reads those thresholds as an illustration,
not as a requirement.

## Cost Estimating

### Methods

NASA's handbook on cost estimating stands at Version 4.0 of February 2015,
and NASA's page of guidance documents still offered that version in November 2026
[NASA 2015a][agency_nasa_ceh_2015].
It names three basic methods and describes each.

- **Analogy.**
  "The analogy method uses the cost of a similar system, adjusts for differences, and estimates the cost of the new system."
  [NASA 2015a][agency_nasa_ceh_2015].
- **Parametric.**
  "Parametric cost estimates are a result of a cost estimating methodology using statistical relationships between historical costs and other program variables such as system physical or performance characteristics, contractor output measures, or personnel loading."
  [NASA 2015a][agency_nasa_ceh_2015].
- **Engineering build-up.**
  This method,
  which the handbook also calls grassroots,
  "produces a detailed project cost estimate that is computed by estimating the cost of every activity in a Work Breakdown Structure, summing these estimates, and adding appropriate overheads."
  [NASA 2015a][agency_nasa_ceh_2015].

The handbook adds a fourth technique for a project already under way,
which is extrapolation from actual costs by means of earned value.
It states the weakness of the parametric method.
"The implicit assumption in parametric cost estimating is that the same forces that affected cost in the past will affect cost in the future."
[NASA 2015a][agency_nasa_ceh_2015].

An appendix of the handbook works through the most common nonlinear form of a parametric relation,
which it calls the power model
[NASA 2015a][agency_nasa_ceh_2015].
The model relates the estimated cost $Y$,
in a unit of currency,
to a cost driver $X$ in its own unit,
such as a mass in kilograms,
through a fitted coefficient $A$
and a fitted exponent $B$ without dimension.

$$
Y = A X^{B}
\tag{2}
$$

[NASA 2015a][agency_nasa_ceh_2015]

The handbook fits the model by least squares on the natural logarithms of both variables,
since the logarithm of the power model is a straight line with slope $B$.
Each doubling of the driver multiplies the cost by $2^{B}$.
In the handbook's example five observations fall by roughly a fifth at each doubling of the driver.
The fit returns an exponent of about negative 0.3222
and a coefficient of about 99.98.
The factor for one doubling is then 0.80,
and the fitted cost at a driver of 8 is about 51.2 against an observed 51
[NASA 2015a][agency_nasa_ceh_2015].

The auditor's cost guide applies the same form to repeated production,
where it calls the relation a learning curve
[GAO 2020][gao_20_195g].
There $Y$ is the cost of unit number $X$
and $A$ is the cost of the first unit.
The exponent follows from the slope of the curve.
That slope $L$ is the fraction of its cost that a unit retains each time the cumulative quantity doubles.
The guide writes the exponent in lower case.

$$
B = \ln L / \ln 2
\tag{3}
$$

[GAO 2020][gao_20_195g]

At a slope of 90 per cent the exponent is about negative 0.152.
If a first unit costs 100 units of a programme's currency,
the curve gives a second unit at 90,
a fourth at 81
and a tenth at about 70.5.
A cumulative average formulation of the same form also appears in the guide,
in which $Y$ is the average cost of the first $X$ units,
and the guide holds that some space systems are better modelled that way.
It confines learning to recurring costs
[GAO 2020][gao_20_195g].
A slope of 80 per cent gives an exponent of about negative 0.322,
so the handbook's example of the power model traces nearly an 80 per cent learning curve.
That remark is the author's.

The informative annex of the ECSS cost and schedule standard lists the same three families under the names parametric,
analogy based
and bottom-up
[ECSS 2008a][ecss_m_st_60c].

### The Steps of an Estimate

The NASA handbook divides the work into three parts and twelve tasks
[NASA 2015a][agency_nasa_ceh_2015].

1. Receive the customer request and understand the project.
2. Build or obtain a work breakdown structure.
3. Define or obtain the project technical description.
4. Develop ground rules and assumptions.
5. Select the cost estimating methodology.
6. Select or build the cost model or tool.
7. Gather and normalise data.
8. Develop the cost estimate.
9. Develop and incorporate the cost risk assessment.
10. Document the cost estimate.
11. Present the cost estimate results.
12. Update the cost estimate as required.

Tasks 1 to 3 form the part on project definition,
tasks 4 to 7 the part on cost methodology
and tasks 8 to 12 the part on the estimate itself.
The handbook cautions that the order is not rigid.
"It is in practice often an iterative process that is rarely linear."
[NASA 2015a][agency_nasa_ceh_2015].

The cost guide of the Government Accountability Office,
dated March 2020,
also counts twelve steps,
and they are not the same twelve
[GAO 2020][gao_20_195g].

1. Define the estimate's purpose.
2. Develop the estimating plan.
3. Define the program.
4. Determine the estimating structure.
5. Identify ground rules and assumptions.
6. Obtain the data.
7. Develop the point estimate.
8. Conduct sensitivity analysis.
9. Conduct risk and uncertainty analysis.
10. Document the estimate.
11. Present the estimate to management for approval.
12. Update the estimate to reflect actual costs and changes.

The guide attaches eighteen best practices to the steps,
and its table attaches none to the second step.
It measures the result against four characteristics.
"The four characteristics of a high-quality, reliable cost estimate are that it is comprehensive, well documented, accurate, and credible."
The first of them restates the rule of the work breakdown structure in terms of money.
"A comprehensive estimate includes all possible costs, ensures that no costs were omitted or double-counted, and explains and documents key assumptions."
[GAO 2020][gao_20_195g].

The two lists agree on the frame.
Both open with what the estimate is for and with a structure for it,
both place ground rules and assumptions before data,
both require documentation and presentation,
and both end with an update.
The auditor's list separates sensitivity analysis from risk analysis,
where NASA's has a single task for cost risk.
The author draws that comparison.
NASA's directive adds a duty of record.
"The program or project shall document the basis of estimate (BOE) for cost estimates and planned schedules in retrievable program or project records."
[NASA 2024a][agency_nasa_nid_7120_148].

### The European Cost Estimate Report

The ECSS standard defines the document but not the procedure.
Its cost estimate report has nine sections
[ECSS 2008a][ecss_m_st_60c].

1. Introduction.
2. Applicable and reference documents.
3. Quality of estimate.
4. Hypothesis used.
5. Method and cost model description.
6. Cost breakdown tables.
7. Cost sensitivity analysis.
8. Cost risk assessment.
9. Recommendations.

The fourth section must state eleven hypotheses,
among them the economic conditions,
the currency,
the inclusions and exclusions,
the technology readiness
and the main cost drivers.
The fifth must name the method used for each cost item.
The eighth rests on the risk register,
and it asks for a range.
"The supplier shall provide cost figures associated with confidence level."
The standard also fixes the cost categories into which every estimate and report must fall.
The five main categories are direct manpower,
internal special facilities,
supplies and other direct costs,
subcontracts
and non-production expenses.
Profit is not among them,
since the standard does not count it as an expense of the supplier
[ECSS 2008a][ecss_m_st_60c].

### Life-Cycle Cost

NASA's directive defines the quantity that its baselines commit to.
"Life-Cycle Cost. The total of the direct, indirect, recurring, nonrecurring, and other related expenses both incurred and estimated to be incurred in the design, development, verification, production, deployment, prime mission operation, maintenance, support, and disposal of a project, including closeout, but not extended operations."
The definition adds that the figure includes the cost of the launch vehicle
[NASA 2024a][agency_nasa_nid_7120_148].
Two features deserve notice.
The figure joins costs already incurred to costs still estimated,
so it is part record and part forecast for most of a project's life.
And it includes disposal and closeout but excludes extended operations.

The United States statute on defence acquisition reporting defines a quantity that the author reads as wider.
Its full life-cycle cost
"means all costs of development, procurement, military construction, and operations and support, without regard to funding source or management control."
[United States Code 2026a][usc_10_4351].

The ECSS standard on integrated product support describes life cycle cost analysis in a clause of principles.
The author found no requirement in it that defines a cost record,
and reads the cost records of the European standards as remaining in the cost and schedule standard
[ECSS 2024][ecss_i_st_30_10c].

### The Joint Cost and Schedule Confidence Level

NASA does not commit to a point estimate alone.
It commits to a probability.
"Joint Cost and Schedule Confidence Level. The probability that cost will be equal to or less than the targeted cost and schedule will be equal to or less than the targeted schedule date."
The directive abbreviates the term to JCL
[NASA 2024a][agency_nasa_nid_7120_148].
The cost handbook gives the method,
which loads cost and risk onto a summary schedule.
Its numbering of the steps starts from zero
[NASA 2015a][agency_nasa_ceh_2015].

- Step 0 identifies the goals of the analysis.
- Step 1 develops a summary analysis schedule.
- Step 2 loads cost onto the schedule activities.
- Step 3 incorporates the risk list.
- Step 4 conducts an uncertainty analysis.
- Step 5 calculates and views the results.

The author translates the definition into symbols.
Let $C$ be the cost at completion in dollars
and $T$ the completion date,
both uncertain quantities in the analysis,
and let $C\_{\mathrm{T}}$ and $T\_{\mathrm{T}}$ be the targeted cost and the targeted date.

$$
\mathrm{JCL} = \Pr ( C \le C_{\mathrm{T}} \ \mathrm{and} \ T \le T_{\mathrm{T}} )
\tag{4}
$$

[NASA 2024a][agency_nasa_nid_7120_148]

The single levels are $\mathrm{CL}\_{\mathrm{cost}}$,
the probability that the cost alone meets its target,
and $\mathrm{CL}\_{\mathrm{sched}}$,
the probability that the date alone meets its target.
The joint event occurs only when both single events occur,
so the joint probability cannot exceed either of them.

$$
\mathrm{JCL} \le \min ( \mathrm{CL}_{\mathrm{cost}} , \mathrm{CL}_{\mathrm{sched}} )
\tag{5}
$$

The formalisation and the bound are the author's.
The handbook's appendix on the method gives an example
[NASA 2015a][agency_nasa_ceh_2015].
A project's point estimate of 600 million dollars has a cost confidence of 29.7 per cent,
its planned completion date has a schedule confidence of 31.6 per cent,
and the joint confidence of meeting both is 19.6 per cent.
The joint figure lies below the smaller of the two,
as the bound requires.
Were cost and schedule independent,
the joint figure would be their product,
about 9.4 per cent.
The handbook's figure is higher,
which the author reads as a sign that cost and schedule outcomes move together in that simulation.
Within one analysis,
a confidence level for cost alone is therefore at least as high as the joint level at the same targets,
and the note of the budget request quoted below keeps the two apart.

The requirement applies at KDP C to every single-project programme and to every project whose estimated life-cycle cost exceeds 250 million dollars.
The directive sets two levels.
Mission directorates plan and budget such projects
"based on a 70 percent JCL or as approved by the Decision Authority."
Funding must be consistent with the Management Agreement and
"in no case less than the equivalent of a 50 percent JCL"
unless the decision authority approves otherwise.
A single-project programme,
or a project whose estimated life-cycle cost exceeds 250 million dollars,
must calculate the figure again when NASA rebaselines it
[NASA 2024a][agency_nasa_nid_7120_148].
The inspector general's audit of 2015 dates the requirement.
"In 2009, NASA implemented NASA Policy Directive (NPD) 1000.5 requiring use of joint cost and schedule estimates in Agency acquisitions."
[NASA OIG 2015][agency_nasa_oig_ig_15_024].

The budget request shows how the figure reaches the public.
Its table of development cost for each project carries a column for the confidence level,
with a note on what the number means.
"Estimates that include combined cost and schedule risks are denoted as JCL (joint confidence level); all other CLs (confidence levels) reflect cost confidence without necessarily factoring the potential impacts of schedule changes on cost."
[NASA 2026c][agency_nasa_budget_2027].

### The Cost Analysis Data Requirement

NASA also requires each project to leave its cost history behind for later estimators.
In the directive the cost analysis data requirement is a document in three parts
[NASA 2024a][agency_nasa_nid_7120_148].
The first is a narrative,
the second is technical data in tables,
and the third holds the project's life-cycle cost estimate,
its schedule
and its risk identification.
The cost handbook says that a project prepares the document six times in its life,
at the system requirements review,
the preliminary design review,
the critical design review,
the systems integration review,
launch
and the end of the mission
[NASA 2015a][agency_nasa_ceh_2015].
The directive gives the purpose,
which is to supply data for the cost and schedule estimates of new projects
[NASA 2024a][agency_nasa_nid_7120_148].

## Earned Value Management

### The Idea and Its Standard

NASA's directive defines the method in one sentence.
"Earned Value Management. A project management approach for measuring and assessing project performance through the integration of technical scope with schedule and cost objectives during the execution of the project."
[NASA 2024a][agency_nasa_nid_7120_148].
The governing industry standard is Standard 748 of the Electronic Industries Alliance,
EIA,
which the documents cite as EIA-748,
Earned Value Management Systems.
Its owner sells it,
and the author did not read it.
The Department of Defense restates its thirty-two guidelines in an interpretation guide of 14 March 2019,
which says of itself that it
"is used as the basis for the DoD to assess EVMS compliance with the 32 Guidelines."
[DoD 2019b][mil_evmsig_2019].
EVMS stands for earned value management system.
The guide arranges the guidelines in five categories
[DoD 2019b][mil_evmsig_2019].

| Category | Guidelines | Subjects, abridged from the guide's short titles |
|---|---|---|
| Organization | 1 to 5 | Authorised work elements, organisational structure, integration of subsidiary processes, overhead management, control accounts |
| Planning, Scheduling, and Budgeting | 6 to 15 | Scheduling, products and milestones, the performance measurement baseline, budgets by cost element, objective measures, level of effort, management reserve and undistributed budget, reconciliation to target cost |
| Accounting Considerations | 16 to 21 | Direct costs, summaries by work breakdown structure and by organisation, indirect costs, unit and lot costs, material cost and quantities |
| Analysis and Management Reporting | 22 to 27 | Schedule and cost variance, significant variances, indirect cost variances, management reporting, corrective actions, estimates at completion |
| Revisions and Data Maintenance | 28 to 32 | Timely changes, reconciliation of baseline and budget, retroactive changes, unauthorised revisions, documented baseline changes |

NASA's implementation handbook of November 2021 reproduces the guidelines,
and its text of guideline 22 shows where the two variances come from
[NASA 2021b][agency_nasa_evm_handbook_2021].
The guideline asks for two comparisons at least monthly.
"Comparison of the amount of planned budget and the amount of budget earned for work accomplished. This comparison provides the schedule variance."
The second follows in the same form.
"Comparison of the amount of the budget earned and the actual (applied where appropriate) direct costs for the same work. This comparison provides the cost variance."
[NASA 2021b][agency_nasa_evm_handbook_2021].

### The Quantities

A project measures three quantities and sets or estimates two.
Each of the three measured quantities has an older name and a newer one,
and the documents use both.
The cost guide of the Government Accountability Office defines the three measured ones in a table that it credits to the Department of Defense
[GAO 2020][gao_20_195g].

- **Budgeted cost for work scheduled.**
  The guide abbreviates it to BCWS,
  and the newer name is planned value,
  PV.
  "The sum of the budgets for all work packages and planning packages scheduled to be accomplished within a given time period."
  [GAO 2020][gao_20_195g].
- **Budgeted cost for work performed.**
  Its abbreviation is BCWP,
  and it now also goes by earned value,
  EV.
  "The sum of the budgets for completed work and completed portions of ongoing work within a given time period."
  [GAO 2020][gao_20_195g].
- **Actual cost of work performed.**
  The short form is ACWP,
  and the newer name is actual cost,
  AC.
  "The costs actually incurred and recorded in the earned value management system for accomplishing the work performed within a given time period."
  [GAO 2020][gao_20_195g].
- **Budget at completion.**
  Its abbreviation is BAC.
  "The sum of the estimated budgets for all cost elements."
  [GAO 2020][gao_20_195g].
- **Estimate at completion.**
  The short form is EAC.
  NASA's handbook defines it as
  "A value (expressed in dollars and/or hours) developed to represent a realistic projection of the final cost of a task (or group of tasks) when completed."
  [NASA 2021b][agency_nasa_evm_handbook_2021].

The second quantity is the one that gives the method its name.
It is neither a cost nor a date.
It is the budget of the work that the project has done.

### Variances and Indices

No single free document prints every formula.
The defence implementation guide prints none in symbols except the variance at completion
[DoD 2019a][mil_evmig_2019].
The cost guide of the Government Accountability Office prints the two indices,
one to-complete index
and one general form of the estimate at completion,
and gives the variances in words
[GAO 2020][gao_20_195g].
NASA's handbook prints the two variances and four indices in its glossary
[NASA 2021b][agency_nasa_evm_handbook_2021].
A one-page reference card of the Department of Energy,
DOE,
dated 10 July 2019,
prints every one in symbols except the to-complete index against the budget
[DOE 2019][doe_evms_gold_card_2019].
The equations below follow those sources,
and the text names the source of each.
The extracted copies flatten subscripts,
so the subscripts shown here restore what the sources print.

Let $\mathrm{CV}$ be the cost variance,
$\mathrm{SV}$ the schedule variance,
$\mathrm{BCWP}$ the budgeted cost for work performed,
$\mathrm{ACWP}$ the actual cost of work performed
and $\mathrm{BCWS}$ the budgeted cost for work scheduled.
NASA's glossary prints the two variances as follows
[NASA 2021b][agency_nasa_evm_handbook_2021].

$$
\mathrm{CV} = \mathrm{BCWP} - \mathrm{ACWP}
\tag{6}
$$

$$
\mathrm{SV} = \mathrm{BCWP} - \mathrm{BCWS}
\tag{7}
$$

The energy card prints the same pair and also writes each in the newer names,
as earned value less actual cost and as earned value less planned value.
Both variances are in the unit of the budget,
which the defence report gives in both dollars and hours
[DoD 2021][mil_di_mgmt_81861c],
including the schedule variance,
which measures the budget of the work that is late rather than the number of days.
A positive value is favourable.
The card adds percentage forms.
They give the cost and schedule variances as fractions,
$\mathrm{CV}\_{\mathrm{pct}}$ and $\mathrm{SV}\_{\mathrm{pct}}$,
which a report multiplies by one hundred to state in per cent.

$$
\mathrm{CV}_{\mathrm{pct}} = ( \mathrm{BCWP} - \mathrm{ACWP} ) / \mathrm{BCWP}
\tag{8}
$$

$$
\mathrm{SV}_{\mathrm{pct}} = ( \mathrm{BCWP} - \mathrm{BCWS} ) / \mathrm{BCWS}
\tag{9}
$$

[DOE 2019][doe_evms_gold_card_2019]

The cost variance is thus taken against the earned value
and the schedule variance against the planned value,
so the two percentages have different denominators.

With $\mathrm{CPI}$ the cost performance index
and $\mathrm{SPI}$ the schedule performance index,
NASA's glossary,
the auditor's guide
and the energy card all print the two ratios in the same form
[NASA 2021b][agency_nasa_evm_handbook_2021]
[GAO 2020][gao_20_195g]
[DOE 2019][doe_evms_gold_card_2019].

$$
\mathrm{CPI} = \mathrm{BCWP} / \mathrm{ACWP}
\tag{10}
$$

$$
\mathrm{SPI} = \mathrm{BCWP} / \mathrm{BCWS}
\tag{11}
$$

The auditor's guide explains the reading.
"A CPI value greater than 1.0 indicates the work accomplished cost less than planned, while a value less than 1.0 indicates the work accomplished cost more than planned."
The schedule index reads the same way.
"An SPI value greater than 1.0 indicates more work was accomplished than planned, while an SPI value less than 1.0 indicates less work was accomplished than planned."
[GAO 2020][gao_20_195g].

### Estimates at Completion

The estimate at completion has several forms,
and the auditor's cost guide treats the plurality as a virtue.
"EVM data can be used to develop a multitude of EACs, and it is a best practice to develop more than one EAC."
[GAO 2020][gao_20_195g].
EVM stands for earned value management.

The energy card defines the work remaining first.
Let $\mathrm{WR}$ be the work remaining,
$\mathrm{BAC}$ the budget at completion
and $\mathrm{EV}\_{\mathrm{cum}}$ the cumulative earned value,
which is the cumulative budgeted cost for work performed.

$$
\mathrm{WR} = \mathrm{BAC} - \mathrm{EV}_{\mathrm{cum}}
\tag{12}
$$

The card then prints four forms of the estimate.
They use $\mathrm{EAC}$ for the estimate at completion,
$\mathrm{AC}\_{\mathrm{cum}}$ for the cumulative actual cost,
$\mathrm{CPI}\_{\mathrm{cum}}$ and $\mathrm{SPI}\_{\mathrm{cum}}$ for the two indices computed from cumulative values,
and $\mathrm{CPI}\_{\mathrm{3mo}}$ for the cost performance index of the three most recent reporting periods.
The card labels the first form general.

$$
\mathrm{EAC} = \mathrm{BAC} / \mathrm{CPI}_{\mathrm{cum}}
\tag{13}
$$

It labels the second by the index that it uses.

$$
\mathrm{EAC}_{\mathrm{CPIcum}} = \mathrm{AC}_{\mathrm{cum}} + \mathrm{WR} / \mathrm{CPI}_{\mathrm{cum}}
\tag{14}
$$

The third it calls composite,
because it divides the work remaining by the product of both indices.

$$
\mathrm{EAC}_{\mathrm{composite}} = \mathrm{AC}_{\mathrm{cum}} + \mathrm{WR} / ( \mathrm{CPI}_{\mathrm{cum}} \times \mathrm{SPI}_{\mathrm{cum}} )
\tag{15}
$$

The fourth replaces the cumulative index by the recent one.

$$
\mathrm{EAC}_{\mathrm{CPI3mo}} = \mathrm{AC}_{\mathrm{cum}} + \mathrm{WR} / \mathrm{CPI}_{\mathrm{3mo}}
\tag{16}
$$

Where the third equation here sets a multiplication sign,
the card prints an asterisk.
It defines the recent index from the incremental values of the last three periods.
Here $\mathrm{EV}\_{n}$ and $\mathrm{AC}\_{n}$ are the earned value and the actual cost of period $n$ alone,
and $n$ is the most recent period.

$$
\mathrm{CPI}_{\mathrm{3mo}} = \frac{ \mathrm{EV}_{n} + \mathrm{EV}_{n-1} + \mathrm{EV}_{n-2} }{ \mathrm{AC}_{n} + \mathrm{AC}_{n-1} + \mathrm{AC}_{n-2} }
\tag{17}
$$

[DOE 2019][doe_evms_gold_card_2019]

The index is a ratio of sums,
not the mean of three monthly ratios,
so a month of heavy spending weighs more in it than a quiet month.
That reading of the formula is the author's.
The first two forms give the same number whenever both use cumulative values,
since the actual cost equals the earned value divided by the cost index.
The card does not say so,
and the remark is the author's algebra.

The auditor's guide prints one general form that contains all of these.
Its terms are the cumulative actual cost of work performed,
the budget at completion,
the cumulative budgeted cost for work performed
and an efficiency index that the estimator chooses.

$$
\mathrm{EAC} = \mathrm{ACWP}\ (\mathrm{cumulative}) + ( \mathrm{BAC} - \mathrm{BCWP}\ (\mathrm{cumulative}) ) / \mathrm{efficiency\ index}
\tag{18}
$$

The guide says that the index may be the cost index,
the schedule index
or their product,
and that each may be cumulative,
current
or an average over time
[GAO 2020][gao_20_195g].

A last form needs no index at all.
With $\mathrm{ETC}$ the estimate to complete,
the card defines the estimate at completion as the cost to date plus a fresh estimate of the rest
[DOE 2019][doe_evms_gold_card_2019].

$$
\mathrm{EAC} = \mathrm{ACWP} + \mathrm{ETC}
\tag{19}
$$

This is the form that a manager's own bottom-up forecast takes.
It corresponds to the estimate of the European standards,
which add forecast expenses to actual expenses and use no index
[ECSS 2008a][ecss_m_st_60c].

With $\mathrm{VAC}$ the variance at completion,
the card and the glossary of the defence implementation guide print the final difference alike
[DoD 2019a][mil_evmig_2019].

$$
\mathrm{VAC} = \mathrm{BAC} - \mathrm{EAC}
\tag{20}
$$

A negative value forecasts an overrun.

### The To-Complete Performance Index

The last index looks forward.
NASA's glossary defines it in words before it gives the formulas.
"The future cost efficiency needed to accomplish the remaining work within a financial goal such as the Budget at Completion (BAC) or the Estimate at Completion (EAC)."
NASA abbreviates it to TCPI
[NASA 2021b][agency_nasa_evm_handbook_2021].
The energy card prints the form that takes the estimate at completion as the goal.

$$
\mathrm{TCPI}_{\mathrm{EAC}} = \mathrm{WR} / ( \mathrm{EAC} - \mathrm{AC}_{\mathrm{cum}} )
\tag{21}
$$

In the older names the auditor's guide prints the same relation,
with $\mathrm{BCWR}$ the budgeted cost of work remaining,
which a footnote defines as the budget at completion less the budgeted cost for work performed
[GAO 2020][gao_20_195g].

$$
\mathrm{TCPI} = \mathrm{BCWR} / ( \mathrm{EAC} - \mathrm{ACWP} )
\tag{22}
$$

The guide credits its table of indices to the Department of Defense and to the Project Management Institute.
The institute sells its practice standard,
and the author did not read it.
NASA's glossary prints two forms,
one against each goal,
with $\mathrm{BCWP}\_{\mathrm{cum}}$ and $\mathrm{ACWP}\_{\mathrm{cum}}$ the cumulative values
[NASA 2021b][agency_nasa_evm_handbook_2021].

$$
\mathrm{TCPI}_{\mathrm{BAC}} = ( \mathrm{BAC} - \mathrm{BCWP}_{\mathrm{cum}} ) / ( \mathrm{BAC} - \mathrm{ACWP}_{\mathrm{cum}} )
\tag{23}
$$

$$
\mathrm{TCPI}_{\mathrm{EAC}} = ( \mathrm{BAC} - \mathrm{BCWP}_{\mathrm{cum}} ) / ( \mathrm{EAC} - \mathrm{ACWP}_{\mathrm{cum}} )
\tag{24}
$$

Neither the energy card nor the auditor's guide prints the form against the budget,
although the guide names it in a later table
[GAO 2020][gao_20_195g].
The auditor's guide supplies its use.
"A rule of thumb is that if the TCPI is more than 5 percentage points higher than the CPI, the EAC is too optimistic."
[GAO 2020][gao_20_195g].
NASA's description of its own earned value system states a wider margin.
"When the CPI varies by more than ten percent (10%) points (e.g., CPI = 0.93 and TCPI = 1.03), the EAC needs to be questioned and justified."
[NASA 2021c][agency_nasa_evm_system_description_2021].
The two documents therefore disagree on the margin,
which is 5 percentage points in the auditor's guide and 10 in NASA's system description.
NASA's text also speaks of a variation in either direction,
where the auditor's rule concerns only a to-complete index above the cost index.
The author's test of the rule takes $\mathrm{TCPI}$ as the to-complete index against the estimate at completion
and $\mathrm{CPI}$ as the cumulative cost index,
and it reads a percentage point as one hundredth of the index.

$$
\mathrm{TCPI} - \mathrm{CPI} > 0.05
\tag{25}
$$

[GAO 2020][gao_20_195g]

When the test holds,
the guide's rule judges the estimate at completion too optimistic.

### A Worked Example

The case applies the formulas of the energy card
[DOE 2019][doe_evms_gold_card_2019]
and of the auditor's guide
[GAO 2020][gao_20_195g]
to figures that are the author's.
Consider a small programme with a budget at completion of 1,000 units of its currency.
At the status date the plan called for work budgeted at 400 units.
The work actually completed carried a budget of 360 units,
and it cost 450 units.

The cost variance is negative 90 units,
and the schedule variance is negative 40 units.
As fractions of their own denominators they are negative 25 per cent of the earned value
and negative 10 per cent of the planned value.
The programme has overspent on the work it did,
and it has done less work than it planned.
The cost performance index is 0.80
and the schedule performance index is 0.90.
Each unit spent has bought 80 hundredths of a unit of planned work.

The work remaining is 640 units.
The general estimate at completion is 1,250 units,
and the form that adds the remaining work to the actual cost gives the same 1,250 units,
as the algebra requires.
The composite form gives about 1,339 units,
because it assumes that the schedule shortfall will also cost money to recover.
Against the general estimate the variance at completion is negative 250 units.

The to-complete index against the budget is about 1.16.
To finish within the original 1,000 units the programme would have to earn 116 hundredths of a unit for every unit it spends from now on,
after earning 80 hundredths so far.
The gap from the cost index is 36 hundredths,
far wider than the 5 hundredths of the test.
By the reasoning of that rule,
with the budget standing in for the estimate,
a forecast that the programme will finish on its budget would be too optimistic.
The to-complete index against the general estimate is 0.80,
which equals the cost index,
since that estimate assumes by construction that the efficiency to date continues.

### When It Is Required

NASA's directive sets one threshold for the project as a whole.
Projects and single-project programmes whose life-cycle cost or initial capability cost is
"estimated to be greater than \\$250M shall perform earned value management (EVM) and comply with EIA-748"
for the work done in house and the work under contract alike
[NASA 2024a][agency_nasa_nid_7120_148].
Reporting against the performance measurement baseline begins in Phase B.
Below the threshold the method is optional for in-house work
[NASA 2024a][agency_nasa_nid_7120_148].
The 2021 handbook records the origin of the figure.
"In late 2017, NASA raised the EVM project threshold from \\$20 million (M) to \\$250M Life Cycle Cost (LCC) for in-house work"
[NASA 2021b][agency_nasa_evm_handbook_2021].
Contracts follow NASA's supplement to the federal acquisition regulation whatever the size of the project.
The author did not read the supplement.
The 2021 handbook states the contract thresholds as 20 million dollars for compliance with the standard
and 100 million dollars for a system that the agency or its designee has accepted
[NASA 2021b][agency_nasa_evm_handbook_2021].
The directive also requires an integrated baseline review wherever it requires earned value
[NASA 2024a][agency_nasa_nid_7120_148].

The defence thresholds appear in the Defense Federal Acquisition Regulation Supplement,
which the author read as displayed in November 2026 under a change dated 7 May 2026
[DoD 2026][mil_dfars_234_2].
The first threshold is clear.
"For cost or incentive contracts and subcontracts valued at \\$20,000,000 or more, the earned value management system shall comply with the guidelines in the American National Standards Institute/Electronic Industries Alliance Standard 748, Earned Value Management Systems (ANSI/EIA-748)."
Below it the application of the method
"is optional and is a risk-based decision"
and for firm-fixed-price contracts of any value the regulation discourages it.
The second threshold is the one at which the government must formally determine that the contractor's system complies.
The regulation sets it at a higher value.
"For cost or incentive contracts and subcontracts valued at \\$50,000,000 or more, the contractor shall have an earned value management system that has been determined by the cognizant Federal agency to be in compliance with the guidelines in ANSI/EIA-748."
[DoD 2026][mil_dfars_234_2].
The department's own implementation guide of 18 January 2019 gives a different figure for the same determination.
"Compliance with the Guidelines and an EVMS that has been determined to be acceptable by the Cognizant Federal Agency (CFA) are required for DoD cost reimbursement or incentive contracts and agreements valued at or greater than \\$100M."
[DoD 2019a][mil_evmig_2019].
The guide adds that its thresholds are in then-year dollars.
The author could not resolve the difference between 50 million and 100 million dollars from the documents read,
and reports both figures as their sources state them.
A reader who must apply the threshold should consult the contracting authority.

### What the European Standards Use Instead

The three ECSS management standards read here contain no earned value management.
The phrase does not occur in the standards on planning,
on cost and schedule
or on risk,
and the publisher's export of the defined terms of all active ECSS standards holds no such term
[ECSS 2009][ecss_m_st_10c_rev1]
[ECSS 2008a][ecss_m_st_60c]
[ECSS 2008b][ecss_m_st_80c]
[ECSS 2026a][ecss_definitions_2026].
The cost and schedule standard names no cost performance index and no schedule performance index.
The author did not search the ECSS handbooks.

The standard does require measurement.
"The supplier shall perform continuous performance measurement of the project."
[ECSS 2008a][ecss_m_st_60c].
What it measures is the distance between a baseline and a forecast.
On the side of the schedule the instruments are the milestone trend chart
and the comparison of the current working schedule with the baseline schedule.
On the side of cost there are two.
The first is the deviation between planned and actual cost for each control work package.
The second is the estimate at completion,
which the standard defines together with the estimate to completion.
"The EAC gives an estimate of the total expenses of the project upon its completion."
The second term follows.
"The ETC is a part of the EAC. The ETC is the total expenses estimated for work to be performed from the defined cut-off date and until the work is completed."
The supplier must build the estimate from the facts of the project,
without an index.
The requirement asks for an estimate
"showing commitments and payments, taking account of the schedule, physical progress of the work, including all agreed, submitted or known potential changes."
[ECSS 2008a][ecss_m_st_60c].
Physical progress thus enters the European estimate as a judgement,
where earned value turns it into a number.
That contrast is the author's inference.

For a fixed price contract the European estimate at completion is simpler still.
"For Fixed Price contracts, the EAC is based on the agreed milestone payment plans."
The milestone payment plan lists each milestone with its number,
the nature of the payment,
its definition,
its indicative date
and its amount,
and the supplier certifies the achievement of each one
[ECSS 2008a][ecss_m_st_60c].
Payment by milestone is itself a coarse measure of earned value,
though the standard does not describe it so,
and that remark is also the author's.

The standard does print one formula,
for restating a price from the economic conditions of the contract to those of the present
[ECSS 2008a][ecss_m_st_60c].
Let $P$ be the revised amount at current economic conditions,
$P\_{0}$ the basis amount at the reference economic conditions,
$a$,
$b$
and $c$ weighting factors that sum to one,
$S$ and $M$ agreed indices at current conditions,
and $S\_{0}$ and $M\_{0}$ the values of those indices at the reference conditions.

$$
P = P_{0} \times ( a + b \times S / S_{0} + c \times M / M_{0} )
\tag{26}
$$

The standard explains that the indices generally reflect the prices of raw materials and the pay of the labour categories that the project uses.
Suppliers must express cost information in the economic conditions that the customer specifies
[ECSS 2008a][ecss_m_st_60c].

A worked case shows the role of the fixed weight.
Take a basis amount of 1,000 units,
weights $a$,
$b$
and $c$ of 0.15,
0.55
and 0.30,
an index $S$ that has risen by 6 per cent
and an index $M$ that has risen by 10 per cent since the reference conditions.
The revised amount is 1,063 units.
Only 85 per cent of the price moves with the indices,
because the weight $a$ multiplies no index.
The weights and indices of the case are the author's illustration.

## Risk

### Definitions

Each regime defines risk in a sentence,
and the three sentences differ in what a risk threatens.
NASA's directive on risk management,
NASA Procedural Requirements 8000.4C,
took effect on 19 April 2022
[NASA 2022a][agency_nasa_npr_8000_4c].
It ties risk to objectives.
"Risk. The potential for shortfalls with respect to achieving explicitly established and stated objectives."
The directive characterises a risk operationally as a set of triplets,
each made of a scenario,
its likelihood
and its consequence
[NASA 2022a][agency_nasa_npr_8000_4c].
The defence guide on the subject,
dated September 2023 and read with its change 2.2,
ties risk to three kinds of programme objective
[DoD 2023a][mil_rio_guide_2023].
"A risk is a potential future event or condition that may have a negative effect on achieving program objectives for cost, schedule, and performance."
[DoD 2023a][mil_rio_guide_2023].
The ECSS glossary ties it to the project.
A risk is an
"undesirable situation or circumstance that has both a likelihood of occurring and a potential negative consequence on a project"
[ECSS 2026a][ecss_definitions_2026].

The defence guide separates a risk from two neighbours.
"An issue is an event or condition with negative effect that has occurred (such as a realized risk) or is certain to occur (likelihood of 5) that should be addressed."
The second neighbour looks the other way.
"An opportunity offers potential future benefits to the program's cost, schedule, or performance baseline."
The guide allows a programme to keep the three in one register
[DoD 2023a][mil_rio_guide_2023].

### The Risk Statement

NASA recommends a sentence form.
NASA's risk directive gives it in a note
and attributes the form to NASA's risk management handbook of 2011.
"Given that [CONDITION], there is a possibility of [DEPARTURE] from the baseline adversely impacting [ASSET], thereby leading to [CONSEQUENCE]."
[NASA 2022a][agency_nasa_npr_8000_4c].
The second version of NASA's risk management handbook,
dated November 2024,
adds a fifth slot for the objective
[NASA 2024c][agency_nasa_rm_handbook_2024].
"Given that [Condition], there is a possibility of [Departure] affecting [Asset], which can result in [Consequence], adversely affecting the achievement of [Affected Objective(s)]"
The handbook defines the slots.
The condition is a present fact that causes concern.
The departure is a possible change from the baseline plan.
The asset is an element of the organisation's portfolio,
which the handbook compares to an element of a work breakdown structure.
The consequence is the undesired state of the asset
[NASA 2024c][agency_nasa_rm_handbook_2024].
The same note adds a narrative to the sentence.
"Each risk statement or scenario is accompanied by a descriptive narrative, which captures the context of the risk by describing the circumstances, contributing factors, uncertainty, range of possible consequences, and related issues (such as what, where, when, how, and why)."
[NASA 2022a][agency_nasa_npr_8000_4c].

The other two regimes are looser.
In the defence guide a programme may describe the risk event as an if-then statement
[DoD 2023a][mil_rio_guide_2023].
The ECSS standard speaks of a risk scenario,
which it defines as a
"sequence or combination of events leading from the initial cause to the unwanted consequence"
[ECSS 2008b][ecss_m_st_80c].

### The Register

The defence guide describes the register in its glossary.
"It includes information for each risk such as risk category, risk statement, likelihood, consequence, planned mitigation measures, the risk owner, WBS/IMS linkage, and, where applicable, expected closure dates and documentation of changes."
Its sample table has thirteen columns.
They are the risk number,
the linked identifier in the work breakdown structure or the schedule,
the owner,
the type of risk,
the status,
the risk event,
a single rating of likelihood and consequence,
the mitigation strategy,
the dates on which the programme identified and approved the risk,
the planned closure date,
the target rating
and the status of the plan.
The guide presents the table as an excerpt,
and the author found no requirement in it for a particular layout
[DoD 2023a][mil_rio_guide_2023].

The ECSS standard requires a register and offers a form for it.
The risk assessment report must carry the register in its annexes.
"The assessment report shall contain the following information: 1. risk register (see ECSS-M-ST-80, Annex D); 2. ranked risk log; 3. rating scheme; 4. overall risk rating; 5. other analysis."
[ECSS 2008b][ecss_m_st_80c].
The annex that shows the form is informative,
so the form is an example.
Its header names the project,
the organisation,
the source,
the date,
the reference in the work breakdown structure,
the controlling and supporting parties
and the issue.
Its first block holds the number and title of the risk scenario with its cause and consequence,
the severity,
the likelihood,
the risk index,
a colour
and the risk domain,
which may be technical,
cost
or schedule.
Its second block holds the decision to accept or to reduce,
the reduction measures,
the means of verifying them,
the expected reduction,
the action and its status,
the agreement of project management with name,
signature
and date,
and the rank of the risk.
A companion example,
the ranked risk log,
lists the risks in order of rank with their colour,
domain,
actions
and status
[ECSS 2008b][ecss_m_st_80c].

No NASA agency document that the author read lists the fields of a risk record.
The directive states instead what the risk database must hold for each decision,
as the section on dispositions below describes
[NASA 2022a][agency_nasa_npr_8000_4c].
A minimum record that satisfies those duties would hold an identifier,
the statement,
the narrative,
the likelihood and the consequence with their basis,
one disposition,
the owner
and the content that the disposition demands.
That list is an inference from the directive,
and its field names are not NASA's.

### Scales and the Matrix

The three regimes differ most on scales,
and a reader should know which of the published scales bind anyone.

**Defence.**
The defence guide prints a five-level scale of likelihood under the title of typical criteria
[DoD 2023a][mil_rio_guide_2023].

| Level | Name | Probability of occurrence |
|---|---|---|
| 5 | Near Certainty | More than 80 per cent and up to 99 per cent |
| 4 | Highly Likely | More than 60 per cent and up to 80 per cent |
| 3 | Likely | More than 40 per cent and up to 60 per cent |
| 2 | Low Likelihood | More than 20 per cent and up to 40 per cent |
| 1 | Not Likely | More than 1 per cent and up to 20 per cent |

Its scale of consequence has five levels,
named critical,
significant,
moderate,
minor
and minimal impact,
with separate criteria for cost,
schedule
and performance.
The guide labels that table a sample.
Its cost criteria for the three highest levels are increases of 10 per cent or more,
of 5 to less than 10 per cent
and of 1 to less than 5 per cent over the acquisition programme baseline
[DoD 2023a][mil_rio_guide_2023].
The worst of the three scores governs.
"The assessment should capture the greatest anticipated impact in any area as if the risk were fully realized, that is, without further risk reduction or mitigation activities."
A matrix then turns the two numbers into a level.
"This matrix converts the combination of likelihood and the maximum of the cost, schedule, and performance consequence scores to form a risk level for each risk: low (green); moderate (yellow); or high (red)."
[DoD 2023a][mil_rio_guide_2023].
The matrix is a colour figure with no text layer.
The author read its cells from the image,
so the table below is a reading and not a quotation.

| Likelihood level | Consequence levels rated moderate | Consequence levels rated high |
|---|---|---|
| 5 | 2 | 3, 4 and 5 |
| 4 | 2 and 3 | 4 and 5 |
| 3 | 3 and 4 | 5 |
| 2 | 4 and 5 | None |
| 1 | 5 | None |

Every other cell is low.
On that reading 6 cells are high,
8 are moderate
and 11 are low.
The guide also prices a risk.
"The cost exposure or risk-weighted consequence of a risk can be expressed as its EMV, which is the likelihood of the risk multiplied by the cost consequence of the risk if realized."
[DoD 2023a][mil_rio_guide_2023].
EMV stands for expected monetary value.

**Europe.**
Every scale in the ECSS standard is an example.
The standard requires the project to state its scales in a risk management policy document,
and it offers its own figures as a proposal
[ECSS 2008b][ecss_m_st_80c].
"In the examples, five categories are used for illustration only; more or fewer categories or designations are also possible."
The example scale of severity runs from 1 to 5 under the names negligible,
significant,
major,
critical
and catastrophic,
and the figure leaves its cost thresholds for the project to determine.
The example scale of likelihood runs from A to E under the names minimum,
low,
medium,
high
and maximum,
each with a frequency.
"B Low Will seldom occur, about 1 in 1000 projects"
[ECSS 2008b][ecss_m_st_80c].
The standard defines the risk index as a combination of the two scores,
and in the example the index is a pair such as E4 and not a product.
The example then sorts the 25 pairs into five magnitudes.
Three pairs are very high,
3 are high,
4 are medium,
8 are low
and 7 are very low.
The example marks the first three magnitudes as unacceptable and the last two as acceptable
[ECSS 2008b][ecss_m_st_80c].
The author read the shading of the printed figure from the page image.
Red covers very high and high,
yellow covers medium and low,
and green covers very low.
Yellow therefore spans one unacceptable magnitude and one acceptable one,
and a template that used three colours as a proxy for the decision would misread the example.

**NASA.**
No NASA agency document that the author read prints a standard matrix with scales.
The directive leaves the categories to each project's risk management plan,
which defines categories of likelihood and of consequence severity where the project needs them
[NASA 2022a][agency_nasa_npr_8000_4c].
The 2024 handbook argues against the traditional use of the matrix.
It says that the practice of placing each risk scenario into a cell of such a matrix
"purely on the basis of mostly qualitative assessment criteria, can no longer be considered valid."
It still allows the display.
Once a project has assessed and classified a risk,
"such a risk can, if so desired for any practical reasons, still be displayed and communicated by means of a 5x5 matrix."
[NASA 2024c][agency_nasa_rm_handbook_2024].
The author did not obtain the standards of NASA's individual centres
and cannot say what scales they print.

### Dispositions

NASA's directive requires a decision on every risk and allows exactly one.
"i. Only one of the following possible risk dispositions is applied to any given risk."
[NASA 2022a][agency_nasa_npr_8000_4c].

| Disposition | What the risk database must then hold |
|---|---|
| Accept | The rationale, the assumptions, the acceptance criteria and the interval at which someone reviews the assumptions |
| Mitigate | A mitigation plan with contingency planning, and the parameters that will show whether the mitigation works |
| Close | The rationale for closure and the approval of management |
| Watch | Tracking requirements, with triggering events, decision points, dates or milestones |
| Research | The effort to obtain more information, documented and tracked |
| Elevate | The action taken, when none of the five applies and the decision passes to the next higher level |

For the dispositions of mitigate,
watch
and research the directive requires that
"an entity is designated to implement the disposition."
[NASA 2022a][agency_nasa_npr_8000_4c].

The defence guide names four options,
"the four risk mitigation options: accept, avoid, transfer, or control"
[DoD 2023a][mil_rio_guide_2023]
and the ECSS standard two,
to accept or to reduce
[ECSS 2008b][ecss_m_st_80c].
ECSS adds a rule about who may accept.
"Risks are formally accepted by the next higher level responsibility within the customer/supplier chain."
The ECSS process as a whole is normative.
It has four steps and nine tasks,
which run from defining the policy and the plan,
through identifying and assessing the risks
and deciding and acting on them,
to monitoring,
communicating
and submitting the remaining risks for acceptance
[ECSS 2008b][ecss_m_st_80c].

## Status Reporting

### NASA Reviews and Reports

NASA publishes no single template for a monthly status report on a space flight project,
so far as the documents read here show.
That statement is an inference from absence.
The documents fix the content indirectly.
The Project Plan must say how the project reports technical,
schedule
and cost status,
how often
and in what detail
[NASA 2024a][agency_nasa_nid_7120_148].
The template for the Program Plan names leading indicators for the programme to report,
among them
"Cost Trends (Plan vs. actual, UFE, EVM). Schedule Trends (critical path slack/float, critical milestone dates)."
[NASA 2024a][agency_nasa_nid_7120_148].
The schedule handbook supplies the milestone reports,
the earned value documents supply the cost and schedule performance data,
and the risk management plan supplies the list of risks
[NASA 2024b][agency_nasa_schedule_handbook_2024]
[NASA 2021c][agency_nasa_evm_system_description_2021]
[NASA 2022a][agency_nasa_npr_8000_4c].

The reports rise through monthly reviews at the project,
the centre
and the mission directorate to one agency forum.
"Baseline Performance Review. A monthly Agency-level independent assessment to inform senior leadership of performance and progress toward the Agency's mission and program/project performance."
[NASA 2024a][agency_nasa_nid_7120_148].
NASA's handbook on programme and project management,
which is guidance,
not requirement,
describes what the forum looks at
[NASA 2022b][agency_nasa_pm_handbook_2022].
"A typical BPR agenda includes an assessment of each Mission Directorate's project performance against Management Agreements and ABCs, with rotating in-depth reviews of specific mission areas."
BPR stands for Baseline Performance Review.
The two baselines of the earlier section are thus the yardsticks of the monthly review.

NASA's description of its own earned value system shows the cost page of an in-house report
[NASA 2021c][agency_nasa_evm_system_description_2021].
For each control account the report has a row for the current period and a row for the cumulative position.
Each row gives the budget,
the earned value,
the actual cost,
the schedule variance in dollars and in per cent,
the cost variance in dollars and in per cent,
and the two performance indices.
A third row,
at complete,
gives the budget at completion,
the estimate at completion,
the variance at completion in dollars and in per cent,
and the to-complete index against each of the two.
The system reports by exception.
"The NASA EVM Capability employs the principle of management by exception."
[NASA 2021c][agency_nasa_evm_system_description_2021].
The project sets thresholds,
and a variance beyond a threshold obliges the manager of the control account to write an analysis.
The form asks the same three things of each variance,
namely an explanation of the variance or description of the problem,
its impact
and the corrective action.
It asks them five times,
for the current and the cumulative schedule variance,
the current and the cumulative cost variance
and the variance at completion.
The figures must agree with the books.
"After each month-end close and actual cost download from the Core Financial System to the EVM Tool, the project business office performs a reconciliation of the WBS actual costs."
[NASA 2021c][agency_nasa_evm_system_description_2021].

A contractor reports to NASA in the Integrated Program Management Report of seven formats,
according to the 2021 handbook
[NASA 2021b][agency_nasa_evm_handbook_2021].
The formats cover cost and schedule data by work breakdown structure,
the same data by organisation,
the baseline,
the workforce,
the variance analysis,
the integrated master schedule
and a time-phased history and forecast of cost.
The description of the system adds that
"The two most commonly required formats are Formats 1 and 5."
[NASA 2021c][agency_nasa_evm_system_description_2021].
The defence standard on work breakdown structures calls that report a legacy format
[DoD 2022a][mil_std_881f],
and the author did not check whether NASA's contracts have since moved to its successor.
The 2025 memorandum requires projects to submit their monthly earned value reports to a central repository
and to assess the data for anomalies each month
[NASA 2025c][agency_nasa_bpm_25_05].

### The Contractor's Performance Report

The successor in defence practice is the Integrated Program Management Data and Analysis Report,
which a data item description numbered DI-MGMT-81861C and approved on 30 August 2021 defines
[DoD 2021][mil_di_mgmt_81861c].
The description states the purpose.
"The IPMDAR's primary purpose to the Government is to reflect current contract performance status and the forecast of future contract performance."
IPMDAR is the abbreviation of the report's name.
The report has three components.

- **The contract performance dataset.**
  It carries performance data from the contractor's management systems,
  in dollars and in hours,
  structured by work breakdown structure,
  by organisation
  and by control account.
- **The schedule.**
  It comprises the native file of the contractor's integrated master schedule and a schedule performance dataset.
- **The performance narrative report.**
  It comprises an executive summary and a detailed analysis.

The description fixes the frequency and the deadline.
"IPMDAR data shall be required at least monthly."
All parts must reflect the same accounting period,
and the contractor must deliver them no later than sixteen business days after that period ends
[DoD 2021][mil_di_mgmt_81861c].

The narrative is the nearest thing in this survey's sources to a prescribed status report.
Its executive summary has five headings.

1. Programme and contract overview,
   with the description,
   the period of performance,
   the value
   and the type of the contract.
2. Contract performance overview,
   which must include
   "an integrated schedule, cost, and technical performance summary."
   [DoD 2021][mil_di_mgmt_81861c].
3. Contract modifications since the last report.
4. Integrated baseline review,
   with the date of the most recent one.
5. The contractor programme manager's forecast of cost and schedule,
   with the most likely,
   best case
   and worst case estimate at completion.

The detailed analysis has nine required elements.
They are the variances at the level of the control account,
the three management estimates at completion,
the baseline changes,
the analysis of undistributed budget,
the analysis of management reserve,
the critical path,
the driving path,
the schedule margin
and the schedule risk assessment.
A variance needs three things.
"Provide the root cause, impact, and mitigation plan for variance analyses at the control account level."
[DoD 2021][mil_di_mgmt_81861c].
The report prescribes no format for technical measures.
The defence guidebook on systems engineering defines them
[DoD 2022b][mil_se_guidebook_2022].
"TPMs are measures collected over time for the purpose of seeing trends and forecasting program progress to plan."
TPMs are technical performance measures.

### The Supplier's Progress Report

The ECSS planning standard requires a periodic report from each supplier.
"The supplier shall prepare and submit progress reports to his customer in conformance with Annex E."
[ECSS 2009][ecss_m_st_10c_rev1].
The annex is short enough to quote whole.
"The progress report shall contain the following information: 1. The project manager's assessment of the current situation in relation to the forecasts and risks, at a level of detail agreed between the relevant actors. 2. The status of the progress of work being performed by the supplier. 3. Status and trends of agreed key performance and engineering data parameters. 4. Adverse trends in technical and programmatic performance and proposals for remedial actions. 5. Planning for implementation of remedial actions. 6. A consolidated report derived from the lower tier suppliers status reports. 7. Progress on all actions since the previous report."
[ECSS 2009][ecss_m_st_10c_rev1].

The standard does not fix the period.
The customer at the top of the chain specifies the reporting system,
and the parties agree the frequency of their meetings.
A second duty runs outside the cycle.
The supplier must notify the customer within an agreed time of any event that could seriously affect cost,
technical performance
or schedule
[ECSS 2009][ecss_m_st_10c_rev1].

The seventh item of the report rests on a record of actions,
and the standard gives each action eight attributes.
"Each action shall be allocated 1. a unique identification, 2. the identification of the origin (e.g. meeting), 3. the initiator, 4. the description of the action (clear and concise), 5. the person responsible for the action, 6. the close-out date, 7. the current status, and 8. the close-out reference (e.g. document, letter)."
[ECSS 2009][ecss_m_st_10c_rev1].

Three further documents travel with the progress report.
The schedule progress report comes from the cost and schedule standard.
"The schedule progress report shall provide following information: 1. baseline schedule and associated key milestones; 2. current working schedule; 3. milestone trend analysis for the key milestones; 4. clarification and justification on deviations with respect to the baseline schedule; 5. proposal of remedy actions; 6. validity assessment of defined sequences, relationships and constrains of the planned activities; 7. status of deliverable items."
[ECSS 2008a][ecss_m_st_60c].
The cost and manpower report applies to cost reimbursement contracts.
Its header gives the project and the business agreement,
the date of issue,
the currency,
the economic conditions,
the applicable schedule
and the control work package.
Its body gives the start and finish of the reporting period and then,
for each control work package and each cost category,
three measures for the period and cumulatively from the start of the project.
They are the planned man-hours,
quantities
and costs under the current baseline cost plan,
the actual ones,
and the deviation between the two
[ECSS 2008a][ecss_m_st_60c].
This report is the European budget against actual statement,
which is the author's description and not the standard's.
The third document is the risk assessment report of the risk standard
[ECSS 2008b][ecss_m_st_80c].
That a complete European status package consists of these four documents is an inference,
since no single clause assembles them.

## Reporting to Overseers and the Public

### The Agency Financial Report

A United States agency publishes its accounts each year in a form that the Office of Management and Budget,
OMB,
prescribes in Circular A-136.
The current issue bears the date 29 May 2026
[OMB 2026][omb_a136_2026].
The Circular defines the set of statements.
In its words the term financial statements refers
"to the balance sheet (Balance Sheet), statement of net cost (SNC), statement of changes in net position (SCNP), statement of budgetary resources (SBR), statement of custodial activity (SCA), statement of social insurance (SOSI), statement of changes in social insurance amounts, and the accompanying notes."
The last three apply to agencies that collect revenue for others or run social insurance,
and a space agency publishes the first four
[OMB 2026][omb_a136_2026].

NASA's report for fiscal year 2025 carries a transmittal dated 16 January 2026
[NASA 2026b][agency_nasa_afr_2025].
It has three sections,
namely management's discussion and analysis,
financial information
and other information.
The financial section holds four principal statements,
and the report describes each.

- **The balance sheet.**
  "Consolidated Balance Sheet provides information on assets, liabilities, and net position as of the end of the reporting period."
  [NASA 2026b][agency_nasa_afr_2025].
- **The statement of net cost.**
  "Consolidated Statement of Net Cost reports net cost of operations during the reporting period by theme and at the entity level."
  [NASA 2026b][agency_nasa_afr_2025].
- **The statement of changes in net position.**
  "Consolidated Statement of Changes in Net Position reports the beginning balances of net position, current financing sources and use of resources, unexpended resources for the reporting period, and ending net position for the current reporting period."
  [NASA 2026b][agency_nasa_afr_2025].
- **The statement of budgetary resources.**
  "Combined Statement of Budgetary Resources reports information on the sources and status of budgetary resources for the reporting period."
  [NASA 2026b][agency_nasa_afr_2025].

The statement of net cost is the one that states what the agency's work cost.
The report explains the measure.
"It is a measure of gross costs of operations less earned revenue, and represents the cost to taxpayers for achieving each theme at the entity level."
NASA reports four themes,
which it names discover,
explore,
innovate
and advance.
For fiscal year 2025 the statement shows gross costs of 25,599 million dollars,
earned revenue of 1,900 million
and a net cost of 23,699 million
[NASA 2026b][agency_nasa_afr_2025].
The author expresses the measure as a difference,
with $\mathrm{NC}$ the net cost of operations,
$\mathrm{GC}$ the gross costs
and $\mathrm{ER}$ the earned revenue,
all in dollars for the reporting period.

$$
\mathrm{NC} = \mathrm{GC} - \mathrm{ER}
\tag{27}
$$

[NASA 2026b][agency_nasa_afr_2025]

The figures for fiscal year 2025 satisfy it,
since 25,599 million less 1,900 million is 23,699 million dollars.
The Circular requires the net cost of operations as a whole and by major programmes as the entity defines them
[OMB 2026][omb_a136_2026].
NASA's chosen level is the theme.
The statement therefore gives no cost for any single mission,
and the Circular defines no cost per mission and no cost per launch.

The statement of budgetary resources is the budget against actual statement of the federal system,
with a qualification.
The Circular describes it.
"The SBR and related disclosures provide information about how budgetary resources were made available during the period and their status at the end of the period."
Its form follows the government's report on budget execution,
and the Circular's illustration has three blocks
[OMB 2026][omb_a136_2026].

| Block | Leading lines | What it answers |
|---|---|---|
| Budgetary Resources | Unobligated balance from prior year budget authority, appropriations, spending authority from offsetting collections, total budgetary resources | What the agency had available to commit |
| Status of Budgetary Resources | New obligations and upward adjustments, unobligated balance at end of year, total budgetary resources | What the agency committed and what remains |
| Outlays, Net and Disbursements, Net | Outlays, distributed offsetting receipts, agency outlays | What the agency paid out |

The first two blocks must balance.
"The total amount shown for the status of budgetary resources must equal total budgetary resources in the section above."
NASA's statement for fiscal year 2025 shows total budgetary resources of 41,460 million dollars,
new obligations and upward adjustments of 28,773 million
and net agency outlays of 24,576 million
[NASA 2026b][agency_nasa_afr_2025].
As the author formalises it,
the rule of balance is an identity,
with $\mathrm{TBR}$ the total budgetary resources,
$\mathrm{OBL}$ the new obligations and upward adjustments
and $\mathrm{UNOB}$ the unobligated balance at the end of the year,
all in dollars.

$$
\mathrm{TBR} = \mathrm{OBL} + \mathrm{UNOB}
\tag{28}
$$

[OMB 2026][omb_a136_2026]
[NASA 2026b][agency_nasa_afr_2025]

NASA's statement prints an unobligated balance of 12,687 million dollars at the end of the year,
and 28,773 million plus 12,687 million is 41,460 million,
as the rule requires.
Net outlays do not enter the identity.
The qualification is this.
The statement sets resources against their use.
It has no column headed budget beside a column headed actual,
it does not arrange its figures by mission,
and it measures obligations and outlays and not the accrued cost of work.
That reading of the Circular is the author's.
The two views meet in the notes of NASA's report.
Note 13 explains the differences between the statement of budgetary resources and the Budget of the United States Government.
The budget that presents the actual amounts for fiscal year 2025 had not appeared when NASA issued the statements,
so the note reconciles the column for fiscal year 2024 to the President's Budget for fiscal year 2026.
Note 15 reconciles net cost to net outlays,
and it states the purpose of the reconciliation.
"The reconciliation serves not only to identify costs in the past and those paid in the future, but also to assure integrity between budgetary and financial accounting."
[NASA 2026b][agency_nasa_afr_2025].

### The Budget Request

The budget request looks forward where the financial report looks back.
NASA's request for fiscal year 2027 appeared in April 2026
[NASA 2026c][agency_nasa_budget_2027].
Its summary table has seven columns of years
[NASA 2026c][agency_nasa_budget_2027].
The first two,
for 2025 and 2026,
carry the heading enacted.
The third,
for 2027,
carries the heading request,
and four further columns run from 2028 to 2031.
The row for the whole agency reads 24,838.3 and 24,438.3 million dollars for the two enacted years
and 18,829.1 million for the request year and for each year after it
[NASA 2026c][agency_nasa_budget_2027].

The rows follow a hierarchy.
The appropriation account stands at the top and largely matches a mission directorate.
Below it come the theme,
the programme
and the project.
A dash stands in the enacted columns wherever the appropriation gives no breakdown below the account
[NASA 2026c][agency_nasa_budget_2027].

A project in development receives two further tables that set a baseline beside a current value.
The table of schedule commitments lists each milestone with its date at confirmation and its date in the present request.
The table of development cost has ten columns.
They are the base year,
the development cost estimate of the base year,
the confidence level,
the current year,
the current development cost estimate,
the change in per cent,
the key milestone,
its date in the base year,
its current date
and the change in months.
For the project named NEO Surveyor,
whose requirement derives from the Near-Earth Object Survey Act,
the request prints a base year of 2023 with an estimate of 1,228.6 million dollars at a confidence level of 86 per cent,
a current estimate of 1,208.3 million for 2026,
a change of 1.6 per cent downward,
and a launch readiness date of June 2028 in both columns
[NASA 2026c][agency_nasa_budget_2027].
A summary table later in the same request prints the same two estimates
with a base year of 2022 and a change of 1.7 per cent downward
[NASA 2026c][agency_nasa_budget_2027].
The author did not resolve the difference of base year.
The two estimates themselves give a change of about 1.65 per cent downward,
so the two printed changes are consistent with a difference of rounding alone.
That arithmetic is the author's.
A third table breaks the same two estimates down by element
[NASA 2026c][agency_nasa_budget_2027].
The author observes that its headings resemble the second level of the work breakdown structure.

### The Auditor's Annual Assessment

The Government Accountability Office assesses NASA's major projects each year.
The 2026 report appeared on 23 July 2026,
and the author read its web edition
[GAO 2026][gao_26_108556].
It contains three sections of findings,
an appendix of individual project assessments
and further appendices on projects in early formulation,
on method,
on estimated life-cycle costs and launch dates,
on completed projects
and on cumulative performance.
The highlights give the number of projects summarised.
"This report also includes summaries of NASA's 36 major projects."
The appendix of assessments counts its profiles.
"There are 20 assessments in a two-page or one-page profile format."
[GAO 2026][gao_26_108556].

Each profile follows one layout.
It gives a description of the mission,
a timeline of key dates,
a short account of current status,
a block of project information,
a block on cost performance,
a block on schedule performance
and the comments of the project office.
The block of project information for one project lists the lead mission directorate,
the lead centre or developer,
the international partners,
the launch location,
the launch vehicle,
the mission duration,
the source of the requirement
and the next major project event
[GAO 2026][gao_26_108556].

The cost and schedule blocks are charts,
which the web edition carries as images.
The author read one pair by eye.
The cost chart sets a baseline estimate beside a latest estimate,
each with its date,
for four quantities in then-year dollars,
namely total cost,
formulation cost,
development cost
and operations cost,
with the percentage change of each.
The schedule chart sets the baseline launch readiness date beside the latest estimate of it.
The tables of the fourth appendix are text,
and they tabulate the same comparison for every project in development.
Their columns are the project,
the original baseline date of the key schedule milestone,
its current date,
the original baseline life-cycle cost estimate
and the current estimate,
in millions of dollars.
A further table restates the comparison against the latest approved rebaseline for projects that have had one
[GAO 2026][gao_26_108556].

### The European Agency's Annual Report

The Convention of the European Space Agency,
ESA,
places a duty on its Director General.
"He shall make an annual report to the Council, and this report shall be published."
[ESA 2025][esa_convention_sp_1344].
The report for 2025 appeared on 27 July 2026
[ESA 2026][esa_annual_report_2025].
Its chapters cover science and exploration,
applications,
space safety and security,
enabling and support,
commercialisation,
resources management,
which includes finance,
strategy and legal and external matters,
and communication.
It shows the budget by thirteen domains,
by source of funding
and by member state.
The final budget for 2025 was 8.33 billion euro
[ESA 2026][esa_annual_report_2025].
A separate page reports cost on an accrual basis.
"ESA total cost accrued in 2025 to 7,607 M€, of which 5,357 M€ related to ESA programmes and activities and 2,251 M€ to Third Party activities."
[ESA 2026][esa_annual_report_2025].
Budget and accrued cost appear on different pages and under different groupings,
and it gives no table of budget against actual by domain.
A reader can set the two figures side by side only for the agency as a whole,
and they rest on different bases.

Its pages print four financial statements without their notes.
They are the statement of financial position,
the statement of financial performance,
the statement of changes in net assets
and the statement of cash flows.
The agency prepares them under the International Public Sector Accounting Standards,
and an audit commission examines them under the Convention
[ESA 2026][esa_annual_report_2025]
[ESA 2025][esa_convention_sp_1344].
The report is inconsistent about their status.
One page says that
"The 2025 Financial Highlights are based on the unaudited 2025 ESA Financial Statements."
The next says that
"The Financial Information presented herewith was extracted from the audited ESA Financial Statements for the financial year 2025."
[ESA 2026][esa_annual_report_2025].
The author did not find the full statements with their notes or the auditor's report.

The Convention also contains what the author takes to be the nearest European counterpart to a rebaselining threshold.
An optional programme has a financial envelope,
and the Council adopts annual budgets within it.
The Convention sets the consequence of an overrun.
"If the cumulative cost overrun is greater than 20% of the relevant financial envelope, any participating State may withdraw from the programme."
The rule is a right of withdrawal.
It does not stop the programme,
and revisions for changes in price level follow a separate procedure
[ESA 2025][esa_convention_sp_1344].
The author writes the condition with $O\_{\mathrm{cum}}$ the cumulative cost overrun
and $E\_{\mathrm{env}}$ the relevant financial envelope,
both in euro.

$$
O_{\mathrm{cum}} > 0.20 \times E_{\mathrm{env}}
\tag{29}
$$

[ESA 2025][esa_convention_sp_1344]

The inequality is strict,
where NASA's cost criterion for a new baseline includes its boundary.
For an envelope of 500 million euro an overrun of exactly 100 million euro gives no right of withdrawal,
and any larger overrun does.
The author supplies the comparison of the two boundaries.
The European Court of Auditors restates the rule in a footnote of its special report of 2009 on the Galileo programme,
where it calls the threshold a
"de facto contingency allowance of"
20 per cent.
"20 % applies: if the cumulative cost overrun is lower than 20 % of the programme's financial envelope, no participating Member State is allowed to withdraw from the programme."
[ECA 2009][eca_sr_2009_07].
The Court's wording states only the case below the threshold,
and it is consistent with the Convention's.
The only public account that the author found of how cost at completion reaches the member states is a status report on the mandatory scientific programme for the year 2005
[ESA 2005][esa_dsci_status_2005].
That report states its schedule performance against the launch date held when the programme committee approved each project,
in a table whose columns are the project,
the launch date at approval,
the actual launch date,
the variance
and the reasons for it.
It is twenty-one years old,
and the author did not obtain the agency's present financial regulations.

The Court's report of 2009 shows a second form in which a European space programme's cost meets a baseline.
Its table of Galileo cost estimates covers the definition phase,
the development and validation phase
and deployment
under two column headings.
"Original cost estimate in million euro (COM(2000)750) Updated cost estimate in million euro (COM(2007)261 and ESA documents)"
[ECA 2009][eca_sr_2009_07].
The baseline is therefore an estimate of the European Commission named by its document number,
and the comparison rests on a later estimate of the Commission together with documents of the agency.
The article reports the form of the table and infers nothing from its figures.

### Unit Cost Reporting to the Legislature

United States defence law defines cost per unit by statute.
Section 4351 of Title 10 of the United States Code defines two unit costs for a major defence acquisition programme
[United States Code 2026a][usc_10_4351].
The programme acquisition unit cost is the total cost of development,
procurement
and system-specific military construction,
divided by the number of fully configured end items that the programme is to produce.
The procurement unit cost is the total of all funds programmed to be available for obligation for procurement,
divided by the number of fully configured end items that the programme is to procure.
The author's formalisation of the two definitions follows.
Let $U\_{\mathrm{acq}}$ be the programme acquisition unit cost,
$C\_{\mathrm{dev}}$,
$C\_{\mathrm{proc}}$
and $C\_{\mathrm{con}}$ the total costs of development,
procurement
and system-specific military construction,
and $N\_{\mathrm{prod}}$ the number of fully configured end items that the programme is to produce.
For the second definition,
$U\_{\mathrm{proc}}$ is the procurement unit cost,
$F\_{\mathrm{proc}}$ the funds programmed to be available for obligation for procurement
and $N\_{\mathrm{proc}}$ the number of fully configured end items that the programme is to procure.
Costs and funds are in dollars,
and each unit cost is in dollars per end item.

$$
\begin{aligned}
U_{\mathrm{acq}} &= ( C_{\mathrm{dev}} + C_{\mathrm{proc}} + C_{\mathrm{con}} ) / N_{\mathrm{prod}} \\
U_{\mathrm{proc}} &= F_{\mathrm{proc}} / N_{\mathrm{proc}}
\end{aligned}
\tag{30}
$$

[United States Code 2026a][usc_10_4351]

The first denominator counts the end items that the programme is to produce
and the second counts those that it is to procure.
The statute's own term is procurement unit cost,
without the word average that departmental usage adds
[United States Code 2026a][usc_10_4351].

The same section required periodic reports under a fixed name.
"Reports under this section shall be known as Selected Acquisition Reports."
[United States Code 2026a][usc_10_4351].
The quarterly report had to state the quantity of items,
the programme acquisition cost,
both unit costs,
the procurement cost,
the reasons for any change in cost or schedule since the previous report,
the major contracts with the reasons for their variances
and the highlights of the programme.
The comprehensive annual report added the baseline estimates,
the risks,
a history
and a full life-cycle cost analysis
[United States Code 2026a][usc_10_4351].
The article uses the past tense because the section ends with a termination clause.
"The requirements under this section shall terminate after the final submission covering fiscal year 2023."
[United States Code 2026a][usc_10_4351].
The clause stood in the code as the author read it in November 2026.
On the face of the statute the duty to submit these reports has therefore lapsed,
while the definitions in the section remain in use by the chapter that follows it.
That the duty has lapsed is an inference from the text of the section and not a statement of any department,
and the author did not investigate what reporting has replaced it.

The following chapter turns the unit costs into thresholds
[United States Code 2026b][usc_10_4371].
Growth in either unit cost of at least 15 per cent over the current baseline estimate,
or at least 30 per cent over the original baseline estimate,
is significant.
Growth of at least 25 per cent over the current estimate,
or at least 50 per cent over the original,
is critical.
The statute states the percentages in constant base year dollars
[United States Code 2026b][usc_10_4371].
The author states each threshold as an inequality.
Let $U$ be the current estimate of either unit cost,
$U\_{\mathrm{cur}}$ the same unit cost in the current baseline estimate
and $U\_{\mathrm{orig}}$ the same unit cost in the original baseline estimate,
all in constant base year dollars per end item.
Growth is significant when either line of the first pair holds.

$$
\begin{aligned}
U / U_{\mathrm{cur}} - 1 &\ge 0.15 \\
U / U_{\mathrm{orig}} - 1 &\ge 0.30
\end{aligned}
\tag{31}
$$

Growth is critical when either line of the second pair holds.

$$
\begin{aligned}
U / U_{\mathrm{cur}} - 1 &\ge 0.25 \\
U / U_{\mathrm{orig}} - 1 &\ge 0.50
\end{aligned}
\tag{32}
$$

[United States Code 2026b][usc_10_4371]

Consider a unit cost of 50 million dollars in the original baseline,
60 million in the current baseline
and a current estimate of 70 million,
all in constant dollars of the base year.
The growth is about 16.7 per cent over the current baseline
and 40 per cent over the original.
Both figures cross the significant threshold of their line,
and neither reaches the critical threshold.
The test uses the unit cost,
not the total.
A programme that buys fewer items for the same total therefore raises its unit cost,
and it can cross a threshold without spending more.
The figures of the case and that consequence are the author's.
After a critical breach the statute presumes termination unless the Secretary certifies the programme to Congress
[United States Code 2026b][usc_10_4371].

## Cost per Mission and Cost per Launch

The phrase cost per mission has no single meaning in the sources surveyed.
Five examples show five quantities of different kinds.
Each appears below with its date and with what its source says it includes.

| Kind of quantity | Example, source and date | What the source says it includes |
|---|---|---|
| An audit projection of production and operations cost | 4.1 billion dollars per launch of the Space Launch System and Orion for Artemis I through IV, NASA Office of Inspector General, 15 November 2021 | Production of the rocket and the operations needed to launch, with materials, labour, facilities and overhead, and no prior development |
| A life-cycle cost against a baseline | 14,756.0 million dollars for Orion against an original baseline of 11,283.5 million, Government Accountability Office, data of January 2026 | The baseline for the initial capability demonstration with Artemis II, which such baselines generally break out by formulation, development and operations |
| A list price | A Falcon 9 launch to geosynchronous transfer orbit, SpaceX price sheet captured in May 2025 | Not stated on the sheet |
| A contract award value | About 69 million dollars for one launch service, NASA contract release of 2 July 2024 | Launch services and other mission related costs, in the release's words |
| A company's own cost metric | 4.8 million dollars per launch for 2025, Rocket Lab annual report for fiscal year 2025 | Actual costs of the launch vehicles and all period costs in the period of launch, in the report's words |

**The audit figure.**
The Office of Inspector General,
OIG,
of NASA audited the management of the Artemis missions and published its report on 15 November 2021
[NASA OIG 2021][agency_nasa_oig_ig_22_003].
"We also project the current production and operations cost of a single SLS/Orion system at \\$4.1 billion per launch for Artemis I through IV"
SLS stands for Space Launch System.
The report draws the boundary of the figure with care.
"The \\$4.1 billion total cost represents production of the rocket and the operations needed to launch the SLS/Orion system including materials, labor, facilities, and overhead, but does not include any money spent either on prior development of the system"
A footnote gives the components.
They are 1 billion dollars for the Orion capsule,
300 million for the service module that the European Space Agency supplies,
which the report values through a barter agreement,
2.2 billion for the rocket
and 568 million for the ground systems costs of the launch
[NASA OIG 2021][agency_nasa_oig_ig_22_003].
The four components sum to 4,068 million dollars,
which is consistent with the report's figure of 4.1 billion.
The figure is a projection by an auditor and not a line in NASA's accounts.
One of its components is not a payment but the value of a barter.

**The life-cycle cost.**
The Government Accountability Office reports the cost of the same Orion spacecraft as a different quantity.
Its table gives an original baseline life-cycle cost estimate of 11,283.5 million dollars and a current estimate of 14,756.0 million,
with the key schedule milestone moved from April 2023 to April 2026.
A second table gives the estimate at the latest approved rebaseline,
of August 2021,
as 13,811.0 million
[GAO 2026][gao_26_108556].
The report states that the Orion programme completed its baseline for its initial capability demonstration with Artemis II.
The auditor's baselines generally include formulation,
development
and operations.
These figures are therefore not a cost of any one flight.
For NEO Surveyor the same report shows 1,595.1 million dollars in both columns
[GAO 2026][gao_26_108556].

**The list price.**
Space Exploration Technologies Corp.,
known as SpaceX,
published a one-page sheet of capabilities and services
[SpaceX 2025][spacex_capabilities_2025].
The copy that the author read is an archive capture of May 2025,
and the sheet no longer appears at its former address.
It is an image with no text layer,
and the author read it by eye.
On that reading the sheet gives 69.85 million dollars for a Falcon 9 launch of up to 5.5 metric tons to geosynchronous transfer orbit under a standard payment plan through 2025.
The sheet does not say which services the price includes,
and it gives no price per kilogram
[SpaceX 2025][spacex_capabilities_2025].
The figure is out of date and the article does not rely on its last digits.

**The award value.**
NASA announces the value of each launch service contract that it awards.
The release of 2 July 2024 for a space telescope mission on a Falcon 9 reads as follows
[NASA 2024d][agency_nasa_release_c24_026].
"The firm-fixed-price contract has a value of approximately \\$69 million, which includes launch services and other mission related costs."
The release of 25 November 2024 for the Dragonfly mission on a Falcon Heavy uses the same sentence with a value of approximately 256.6 million dollars
[NASA 2024e][agency_nasa_release_c24_042].
Each figure is a price to one customer for one mission.
It is not the provider's cost,
and neither release says what the other mission related costs are.

**The company metric.**
Rocket Lab Corporation defines a cost per launch among the key metrics of its annual report
[Rocket Lab 2026][rocketlab_10k_fy2025].
"Cost per launch is calculated by taking actual costs of the launch vehicles that occur in the period, regardless of whether the costs were recognized at point-in-time or over-time method and all period costs in the period of launch."
The report states the result.
"For the years ended December 31, 2025, 2024 and 2023, our revenue per launch was \\$8.5 million, \\$7.8 million and \\$7.1 million, respectively. Meanwhile, cost per launch was \\$4.8 million, \\$5.7 million and \\$7.0 million for the years ended December 31, 2025, 2024 and 2023, respectively."
[Rocket Lab 2026][rocketlab_10k_fy2025].
The definition does not say whether research and development expense or selling,
general
and administrative expense enters the figure.

Two further quantities sit near these five.
The first is a cost per kilogram.
An audit of commercial resupply of the International Space Station,
dated 26 April 2018,
prints a row headed cost per kilogram with the values 63,200 dollars,
marked estimated,
for the first round of contracts
and 71,800 dollars,
marked projected,
for the second
[NASA OIG 2018][agency_nasa_oig_ig_18_016].
The denominator is the cargo capability to the station under those contracts.
The second is the statutory unit cost of the previous section,
which divides development and procurement by a number of end items.

The five quantities differ in at least four respects.
They differ in whose money they count,
since a price is a customer's cost and not a provider's.
They differ in whether development is inside the figure.
They differ in whether they record a past amount or project a future one.
And they differ in the denominator,
which may be a launch,
a mission,
a kilogram
or an end item.
A figure for cost per mission is therefore meaningful only with its definition attached.
That conclusion is the author's.

## A Commercial Launch Company's Reporting

A company reports to investors and not to an appropriating legislature,
and its statements answer different questions.
The example here is the annual report on Form 10-K of Rocket Lab Corporation for the fiscal year ended 31 December 2025
[Rocket Lab 2026][rocketlab_10k_fy2025].
The author read an archived copy from the company's investor site.
The article describes the form of the report and passes no judgement on the company.

The report contains four consolidated statements,
namely balance sheets,
statements of operations and comprehensive loss,
statements of changes in stockholders' equity
and statements of cash flows.
The statement of operations sets revenues against cost of revenues to give gross profit,
and then deducts operating expenses.
The company defines the cost side.
"Cost of revenues consists primarily of direct material and labor costs, manufacturing overhead, freight expense, depreciation and amortization and other personnel-related expenses, which include salaries, bonuses, benefits and stock-based compensation expense, directly associated with generating revenues."
[Rocket Lab 2026][rocketlab_10k_fy2025].

The company reports by segment.
"The Company has determined that it operates in two reportable segments: launch services and space systems."
Each segment shows revenues,
cost of revenues
and gross profit,
and the report names the measure by which management judges a segment.
"The CODM uses gross profit as the measure of segment profit or loss to assess performance and allocate resources."
[Rocket Lab 2026][rocketlab_10k_fy2025].
CODM stands for chief operating decision maker.

Revenue on long contracts follows the cost.
"Over-time revenue recognition is generally based on an input measure of progress based on costs incurred compared to estimated total costs at completion."
[Rocket Lab 2026][rocketlab_10k_fy2025].
The energy card defines the percentage complete of earned value management,
written here as a fraction $\mathrm{PC}$.

$$
\mathrm{PC} = \mathrm{EV}_{\mathrm{cum}} / \mathrm{BAC}
\tag{33}
$$

[DOE 2019][doe_evms_gold_card_2019]

The author writes the company's measure of progress in the same notation,
with $\mathrm{PC}\_{\mathrm{cost}}$ the fraction of progress,
$\mathrm{AC}\_{\mathrm{cum}}$ the costs incurred
and $\mathrm{EAC}$ the estimated total costs at completion.

$$
\mathrm{PC}_{\mathrm{cost}} = \mathrm{AC}_{\mathrm{cum}} / \mathrm{EAC}
\tag{34}
$$

The company's measure resembles the percentage complete of earned value management,
with the difference that it recognises revenue and does not price work at its budget.
The two fractions agree whenever the estimate at completion takes the general form of the energy card,
since that estimate equals the budget multiplied by the actual cost and divided by the earned value.
In the worked example of earned value both fractions are 0.36.
They part when the estimate rests on a fresh estimate to complete.
The comparison and the algebra are the author's.

The report defines backlog twice.
The management discussion defines it as future revenue.
"Backlog represents future revenues that we would recognize in connection with the completion of all contracts and purchase orders that have been entered into by our customers but have not yet been fulfilled, excluding any customer options for future products or services that have not yet been exercised."
The notes to the statements define it by transaction price.
"The Company's backlog represents the estimated transaction prices on performance obligations to the Company's customers for which work remains to be performed."
Customers,
the report adds,
may typically terminate contracts for launch services on notice and on payment of a fee,
which bears on how firm the figure is
[Rocket Lab 2026][rocketlab_10k_fy2025].

The per-launch measures are management metrics.
The report states a count.
"We launched ten Electron vehicles in 2023, 16 Electron vehicles in 2024 and 21 Electron vehicles in 2025."
It defines revenue per launch as the average transaction price of the launch contracts in the period in which the launch occurs,
and cost per launch as the previous section quotes it.
Both appear in the management discussion and neither is a line of the audited statements
[Rocket Lab 2026][rocketlab_10k_fy2025].

The contrast with the agency's reports is one of purpose,
as the author reads the two.
The agency's statement of budgetary resources supports the control of spending against appropriations.
The company's statements set revenue against cost.
Neither says what one mission cost without a further definition.

## The Launch Manifest

A manifest is a schedule of flights,
and the documents read here establish less about its form than about any other record in this survey.

NASA's budget request defines the term in its glossary.
The manifest of the agency's Flight Planning Board is a list that NASA publishes periodically
and that includes the expected launch dates of NASA missions
[NASA 2026c][agency_nasa_budget_2027].
The glossary stresses that the list moves.
"A launch manifest is a dynamic schedule that is affected by real world operational activities conducted by NASA and multiple other entities."
It warns that the dates are of two kinds.
Missions launching within about six months carry range dates that the glossary calls confirmed,
and missions beyond six months carry contractual or planning dates.
It also explains that the manifest date is normally earlier than the date in the Agency Baseline Commitment,
which leaves room for operational delays outside the project's control
[NASA 2026c][agency_nasa_budget_2027].
A NASA policy directive on orbital space transportation services gives the board its chair,
the Associate Administrator for the Space Operations Mission Directorate,
and has the board assess proposals to fly two or more payloads together
[NASA 2015b][agency_nasa_npd_8610_12h].

The author could not verify the fields of the board's manifest.
Neither the board's charter nor the manifest itself turned up in public form,
nor did any NASA source that lists its columns.
What the author could verify is the public launch schedule on NASA's website
[NASA 2026a][agency_nasa_launch_schedule].
Each entry there carries a date expression and a mission name.
The date expression takes several forms,
which in November 2026 included a date and time preceded by the words no earlier than,
a bare year
and the words under review
[NASA 2026a][agency_nasa_launch_schedule].
The page for a single event adds a time zone and a paragraph of description
[NASA 2026a][agency_nasa_launch_schedule].
The auditor's project profiles add the launch location and the launch vehicle
[GAO 2026][gao_26_108556].

The European side is thinner still.
In November 2026 the website of Arianespace showed no table of forthcoming launches.
It announced its next flight in a press release of 14 October 2026
[Arianespace 2026][arianespace_va271_2026].
"The target date for the launch is no earlier than November 23, and a final launch window will be set closer to the mission."
That one release carries a flight designator,
the customer's mission name,
the launcher and its configuration,
the number of payloads,
the launch site,
the date in the form no earlier than,
the orbit,
the duration of the mission
and running counts of the operator's launches
[Arianespace 2026][arianespace_va271_2026].
The author found no forward launch schedule on the website of the European Space Agency.

A manifest record therefore holds,
at the least,
a mission name,
a planned date,
a statement of how firm the date is,
a vehicle
and a site.
That list is an inference from a glossary,
a policy directive
and public pages,
and no document read here prescribes it.

## Lessons Learned

Lessons learned are part of programme management in NASA,
and this article does no more than name the policy that governs them.
The policy is NASA Policy Directive 7120.6A,
Knowledge Policy for Programs and Projects,
effective 16 December 2019
[NASA 2019][agency_nasa_npd_7120_6a].
The Project Plan requires a knowledge management plan that covers the capture of lessons learned throughout the life cycle,
and the directive on programmes and projects defines a lesson learned as
"Captured knowledge or understanding gained through experience which, if shared, would benefit the work of others."
[NASA 2024a][agency_nasa_nid_7120_148].

## What the Practices Share

The regimes differ in vocabulary and agree in structure.
Thirteen elements appear in most of them.
The list is the author's synthesis,
and each item names the sources behind it.

1. **Write a plan that accounts for every section, and have it approved.**
   NASA's templates require each section and a rationale for any that does not apply.
   The ECSS plan has eleven fixed sections,
   and the customer approves it
   [NASA 2024a][agency_nasa_nid_7120_148]
   [ECSS 2009][ecss_m_st_10c_rev1].
2. **Fix a baseline, and change it only by a controlled act.**
   NASA rebaselines its commitment only on stated criteria.
   ECSS reaches a current baseline cost plan only by adding approved changes to the original.
   NASA's schedule handbook keeps the schedule baseline under change control,
   and the defence performance report requires an analysis of baseline changes
   [NASA 2024a][agency_nasa_nid_7120_148]
   [ECSS 2008a][ecss_m_st_60c]
   [NASA 2024b][agency_nasa_schedule_handbook_2024]
   [DoD 2021][mil_di_mgmt_81861c].
3. **Divide all the work in one tree, and count each piece once.**
   NASA's handbook,
   the defence standard
   and the ECSS planning standard each state the rule,
   and only the defence standard calls it the 100 per cent rule.
   The auditor's cost guide states the same rule for money
   [NASA 2025b][agency_nasa_wbs_handbook_2025]
   [DoD 2022a][mil_std_881f]
   [ECSS 2009][ecss_m_st_10c_rev1]
   [GAO 2020][gao_20_195g].
4. **Give each element of the tree a written definition.**
   NASA's dictionary has eight items for each element.
   The ECSS work package description has eighteen,
   including the tasks that the package excludes
   [NASA 2025b][agency_nasa_wbs_handbook_2025]
   [ECSS 2009][ecss_m_st_10c_rev1].
5. **Build the schedule as a network with logic and a critical path.**
   NASA's handbook,
   the auditor's ten practices,
   the defence guide
   and the ECSS schedule definition all call for activities,
   links
   and a critical path.
   Only the ECSS annex states the call as a requirement.
   The others are guidance
   [NASA 2024b][agency_nasa_schedule_handbook_2024]
   [GAO 2015][gao_16_89g]
   [DoD 2023b][mil_imp_ims_guide_2023]
   [ECSS 2008a][ecss_m_st_60c].
6. **Keep the baseline schedule apart from the current one.**
   NASA distinguishes the baseline from the current schedule.
   ECSS distinguishes the baseline schedule from the working schedule
   and says that the second need not reflect an agreed status.
   The auditor's tenth practice is the maintenance of a baseline schedule
   [NASA 2024b][agency_nasa_schedule_handbook_2024]
   [ECSS 2008a][ecss_m_st_60c]
   [GAO 2015][gao_16_89g].
7. **Document the estimate with its assumptions and its uncertainty.**
   NASA's twelve tasks and the auditor's twelve steps both include ground rules,
   risk
   and documentation.
   The ECSS report requires the hypotheses and a confidence level.
   NASA commits at a stated joint confidence level
   [NASA 2015a][agency_nasa_ceh_2015]
   [GAO 2020][gao_20_195g]
   [ECSS 2008a][ecss_m_st_60c]
   [NASA 2024a][agency_nasa_nid_7120_148].
8. **Report cost on the same tree, and reconcile it with the books.**
   NASA's Project Plan breaks funding down to the second level of the tree,
   and its earned value system reconciles actual costs with the financial system each month.
   ECSS requires that claimed expenditures be reconcilable with the supplier's accounts.
   The defence report requires each control account to trace to one element of the tree
   [NASA 2024a][agency_nasa_nid_7120_148]
   [NASA 2021c][agency_nasa_evm_system_description_2021]
   [ECSS 2008a][ecss_m_st_60c]
   [DoD 2021][mil_di_mgmt_81861c].
9. **Forecast the final cost again at every report.**
   The estimate at completion appears in NASA's handbook,
   the auditor's guide,
   the energy card,
   the defence performance report
   and the ECSS standard.
   The auditor's guide and the defence report both ask for more than one
   [NASA 2021b][agency_nasa_evm_handbook_2021]
   [GAO 2020][gao_20_195g]
   [DOE 2019][doe_evms_gold_card_2019]
   [DoD 2021][mil_di_mgmt_81861c]
   [ECSS 2008a][ecss_m_st_60c].
10. **Explain each variance beyond a threshold by cause, effect and remedy.**
    NASA's form asks for the problem,
    the impact
    and the corrective action.
    The defence report asks for the root cause,
    the impact
    and the mitigation plan.
    The ECSS schedule progress report asks for the justification of deviations and for remedy actions
    [NASA 2021c][agency_nasa_evm_system_description_2021]
    [DoD 2021][mil_di_mgmt_81861c]
    [ECSS 2008a][ecss_m_st_60c].
11. **Record each risk with a statement, two scores, a decision and an owner.**
    NASA recommends a form for the statement and sets the content that each disposition requires.
    The defence guide and the ECSS standard supply example registers
    [NASA 2022a][agency_nasa_npr_8000_4c]
    [DoD 2023a][mil_rio_guide_2023]
    [ECSS 2008b][ecss_m_st_80c].
12. **Report periodically, with an assessment or overview first.**
    The ECSS progress report opens with the manager's assessment.
    The defence executive summary opens with an overview of the contract and gives the manager's forecast at its end.
    NASA and defence practice report monthly,
    and ECSS leaves the period to the customer
    [ECSS 2009][ecss_m_st_10c_rev1]
    [DoD 2021][mil_di_mgmt_81861c]
    [NASA 2024a][agency_nasa_nid_7120_148].
13. **Keep public accounts and programme performance reports as separate documents.**
    NASA's financial report states cost by theme.
    The cost of a project against its baseline appears in the budget request and in the auditor's assessment.
    The European agency's annual report shows budget and accrued cost for the agency and not for a project
    [NASA 2026b][agency_nasa_afr_2025]
    [NASA 2026c][agency_nasa_budget_2027]
    [GAO 2026][gao_26_108556]
    [ESA 2026][esa_annual_report_2025].

The regimes differ on points that a designer of records must decide.

| Regime | Measure of cost and schedule performance | How the baseline changes |
|---|---|---|
| NASA directive and handbooks | Earned value above 250 million dollars of life-cycle cost, with schedule status, progress and forecast reports | Replan below a threshold, rebaseline at 30 per cent development cost growth or on two stated judgements |
| United States defence contracts | Earned value on cost or incentive contracts from 20 million dollars, reported monthly | Baseline changes reported and analysed each month, and unit cost breaches reported under statute |
| ECSS management standards | Planned against actual cost per control work package, milestone trends and a supplier's estimate at completion | Contract change notice agreed by customer and supplier |
| European Space Agency optional programmes | Not established from the documents read | Right of withdrawal above a 20 per cent overrun of the financial envelope |

Four choices follow from the differences.

- **Earned value or baseline against forecast.**
  Earned value yields indices and a formula-driven forecast,
  and it demands a budget for every piece of work and an objective measure of completion.
  The European method needs only a baseline,
  actual figures
  and an honest forecast,
  and it yields no index
  [DoD 2019b][mil_evmsig_2019]
  [ECSS 2008a][ecss_m_st_60c].
- **A fixed top of the tree or a derived one.**
  NASA dictates the second level,
  the defence standard supplies a template for each kind of system,
  and ECSS derives the tree from the product tree of each project
  [NASA 2025b][agency_nasa_wbs_handbook_2025]
  [DoD 2022a][mil_std_881f]
  [ECSS 2009][ecss_m_st_10c_rev1].
- **Fixed scales of risk or declared ones.**
  The defence guide prints typical numerical criteria.
  ECSS requires a project to declare its scales and offers examples.
  NASA's current handbook warns against relying on the matrix as the assessment
  [DoD 2023a][mil_rio_guide_2023]
  [ECSS 2008b][ecss_m_st_80c]
  [NASA 2024c][agency_nasa_rm_handbook_2024].
- **What a cost per mission includes.**
  No document read here settles it,
  and the five examples of the earlier section settle it five ways.

The characterisations in the table and in the list of choices are the author's.

## Structures for a Small Programme

A small programme cannot run a validated earned value system or staff a monthly review board.
It can still keep the records,
because their structure costs little and the standards themselves scale down.
NASA makes earned value optional below its threshold for in-house work,
though not for contracts
[NASA 2021b][agency_nasa_evm_handbook_2021],
the defence regulation makes it a risk-based decision below its own
[DoD 2026][mil_dfars_234_2],
and ECSS leaves the period and the level of detail of reporting to agreement
[ECSS 2009][ecss_m_st_10c_rev1].
The structures below are the author's consolidation for a programme of that size,
such as a campaign of simulated flights.
Each part names the document it comes from,
and the text marks each part that comes from none.

### The Programme Status Report

| Part | Content | After |
|---|---|---|
| Identification | Programme name, report number, reporting period with start and finish, status date, currency and price basis, author | ECSS cost and manpower report header, defence performance report |
| Manager's assessment | The current situation against forecasts and risks, in a few sentences | ECSS progress report item 1 |
| Baseline in force | The versions of the work breakdown structure, the baseline schedule and the budget, with each change approved since the last report | NASA Project Plan part 2.0, ECSS baseline cost plan, defence detailed analysis |
| Milestones | For each key milestone the baseline date, the current forecast or actual date, the variance and the margin that remains | NASA milestone status and variance reports, ECSS schedule progress report, auditor's project profile |
| Cost and earned value | For the period and cumulatively the planned value, earned value and actual cost, the two variances and the two indices, then the budget at completion, the estimate at completion, the variance at completion and the to-complete index | NASA earned value system description, energy card |
| Variance explanations | For each variance beyond the programme's threshold the cause, the impact and the corrective action | NASA variance form, defence detailed analysis |
| Technical performance | The agreed measures with their trend | ECSS progress report item 3, defence executive summary |
| Risks | The leading risks, each with its statement, likelihood, consequence, disposition and owner, and the changes since the last report | NASA risk directive, defence register, ECSS register example |
| Actions | Each open action with its identifier, origin, description, responsible person, close-out date and status | ECSS action attributes |
| Flights | The flights completed in the period and those forthcoming, each with its planned date and how firm the date is | NASA budget glossary and public schedule, as an inference |
| Forecast | The most likely, best case and worst case estimate at completion and completion date | Defence executive summary |

Five rules of use go with the table.

- **Status and analysis stay apart.**
  The milestone and cost parts give figures.
  The variance part explains them.
  NASA's schedule handbook draws the same line between status reporting and progress reporting
  [NASA 2024b][agency_nasa_schedule_handbook_2024].
- **Every figure is traceable to a record.**
  The actual cost in the report equals the ledger for the same period,
  after the ECSS rule of reconcilability and NASA's monthly reconciliation
  [ECSS 2008a][ecss_m_st_60c]
  [NASA 2021c][agency_nasa_evm_system_description_2021].
- **The baseline changes only by a recorded decision.**
  The report lists each change with its reason,
  after the ECSS contract change notice
  [ECSS 2008a][ecss_m_st_60c].
  A small programme should also state in advance the growth at which it will replan,
  after NASA's thresholds
  [NASA 2024a][agency_nasa_nid_7120_148].
  The values of such thresholds are the programme's own choice,
  and no figure from a programme of billions transfers to a small one.
- **More than one estimate at completion appears.**
  The report shows the index-based forms and the manager's own estimate together,
  after the auditor's guide
  [GAO 2020][gao_20_195g].
- **An unknown stays marked as unknown.**
  The report states a date under review or a cost not yet estimated in those words,
  as NASA's public schedule does with a date
  [NASA 2026a][agency_nasa_launch_schedule].
  This rule is the author's addition.

The part on flights is the weakest in its sourcing.
Its fields follow the author's inference about a manifest record,
and the three grades of firmness that a programme might use,
such as confirmed,
planned
and under review,
are the author's suggestion and come from no standard.

### The Financial Records

| Record | Content | After |
|---|---|---|
| Budget | The original budget, each approved change and the current budget, by element of the work breakdown structure and by period | ECSS baseline cost plans, NASA Project Plan section 2.4 |
| Ledger of actual costs | Each cost with its date, its element of the tree and its cost category | ECSS cost breakdown structure, accounting guidelines of earned value |
| Budget against actual statement | For each element, for the period and cumulatively, the planned cost, the actual cost and the deviation, with totals | ECSS cost and manpower report |
| Statement of resources | Resources available, resources committed, resources not yet committed and amounts paid, with the first equal to the sum of the second and third | Statement of budgetary resources under Circular A-136 |
| Statement of net cost | Gross cost less any revenue, by major element as the programme defines it | Statement of net cost under Circular A-136 |
| Estimate at completion | Issue date, cut-off date, currency, price basis and applicable schedule, then by element the actual cost to date, the estimate to complete and the estimate at completion, with the method of each estimate and the variance at completion | ECSS estimate at completion, energy card, auditor's guide |
| Cost per mission record | The stated definition, the costs included and excluded, the denominator, the period and the resulting figure | Inspector general's report, statutory unit cost, company metric |

The budget against actual statement and the statement of resources answer different questions,
and a programme that wants both should keep both.
The first compares a plan of cost with the cost incurred,
element by element.
The second shows what the programme had available,
what it committed
and what it paid.
The federal statement balances by rule
[OMB 2026][omb_a136_2026],
and the small version should balance in the same way.

The cost per mission record needs the most care,
because the standards leave the quantity undefined.
The examples in this survey suggest what a definition must settle.

- **Whose cost.**
  The record states whether the figure is the programme's own cost or a price paid to a supplier.
- **Which phases.**
  The record states whether development is inside the figure,
  as in a life-cycle cost,
  or outside it,
  as in the inspector general's figure for production and operations
  [NASA OIG 2021][agency_nasa_oig_ig_22_003].
- **Which overheads.**
  The record states whether facilities,
  management
  and other shared costs fall to the mission and by what rule.
- **Which denominator.**
  The record states whether the unit is a launch,
  a mission
  or a unit of payload mass
  [NASA OIG 2021][agency_nasa_oig_ig_22_003]
  [NASA OIG 2018][agency_nasa_oig_ig_18_016].
- **Record or projection.**
  The record states whether the figure is an amount incurred or an estimate,
  and at what date.

A programme may reasonably keep two such records,
one for the recurring cost of a flight
and one for the life-cycle cost of the programme divided by its flights.
The two should not share a name.
The list of five points and the advice to keep two records are the author's.

### A Simulated Currency

A programme that runs in a simulation spends the simulation's own currency.
No document read for this article addresses such a currency,
and the author expected none to.
The structure carries over without change,
because none of it depends on what the unit of account is.
The work breakdown structure,
the baseline,
the three measured quantities of earned value,
the estimate at completion
and the two statements are relations among amounts in one unit.

Three points need attention.
The first is the price basis.
Several ECSS cost reports must name their currency and their economic conditions in the header,
namely the company price breakdown forms,
the milestone payment plan,
the cost and manpower report
and the estimate at completion
[ECSS 2008a][ecss_m_st_60c].
The author takes the reason to be that prices move.
In a simulation prices move when the simulation changes its price tables or its rules,
so the report should name the version of the simulation or of the price data to which its figures refer.
The second is the boundary of cost.
A simulated programme should say whether its costs include only what the simulation charges
or also the effort of the people who run it,
which the simulation does not price.
The third is comparison.
A reader cannot compare a figure in a simulated currency with a figure in dollars or euro,
and a report should not suggest otherwise.
These three points are the author's additions and come from no standard.

## Epistemic State

**Facts and their sources.**
The requirements described above come from the documents themselves.
The author read a saved copy of each,
confirmed its number and date from its own cover,
header
or library page,
and matched each quotation against the saved text.
The weaknesses follow.

- **Mirror copies.**
  Several government hosts refused the requests.
  The author read the two guides of the Government Accountability Office,
  MIL-STD-881F,
  the defence guides on risk,
  on the master plan and schedule
  and on systems engineering,
  the Rocket Lab annual report
  and the SpaceX price sheet from captures in the Wayback Machine of the Internet Archive.
  The two defence guides on earned value and the data item description for the contractor's report came from the website of a private consultancy.
  The References give the official address where the author knows one.
  For those three defence documents the address given is the consultancy's copy.
  The copy of the inspector general's audit of the Dragonfly project is from Oversight.gov,
  the portal of the federal inspectors general,
  and the References give that address.
  For the auditor's 2026 assessment the source is its web edition rather than a paginated file.
- **Documents read in part.**
  The author read the two audits of the inspector general of 2015 and 2025
  and the special report of the European Court of Auditors of 2009 in the passages cited,
  not in full.
  The text layer of the Court's report is letter-spaced in its body,
  so the article quotes from it only a footnote and a table heading.
  The audit of 2015 predates revision F of NASA's directive and describes the practice of its time.
- **Sold standards.**
  The author did not read EIA-748
  or the practice standard of the Project Management Institute.
  The thirty-two guidelines appear here through the short titles of the defence interpretation guide,
  and the article attributes every formula to the government document that prints it.
- **Images read by eye.**
  The author read by eye the labels of the work breakdown structure figure in NASA's directive,
  the charts in the auditor's project profiles,
  the colours of the defence risk matrix,
  the shading of the ECSS risk figure,
  the cover dates of the two defence guides on earned value,
  the charts of the budget by source of funding and by member state in the European agency's annual report
  and the whole of the SpaceX price sheet.
  The article quotes none of these as exact text.
  The one figure taken from the price sheet rests on a hand transcription.
- **The interim directive.**
  The cover of NASA's interim directive on programmes and projects prints an expiration date that has passed.
  Its continued force rests on one line of a listing in the directives library
  [NASA 2026d][agency_nasa_nodis_opd_list].
  The author compared the passages used here with the text of revision F and found them in both.
  The figure of the eleven standard elements of the second level is an image.
  The reading of it rests on revision F alone,
  without a comparison against the figure in the interim directive.
- **The ECSS glossary.**
  The file of the 2023 glossary forbids copying.
  The author took its definitions from the publisher's export of the defined terms of all active standards,
  dated 4 February 2026,
  and checked the definition of risk against an image of the glossary page
  [ECSS 2023][ecss_s_st_00_01c_rev1]
  [ECSS 2026a][ecss_definitions_2026].
- **Documents not obtained.**
  The author did not obtain NASA's supplement to the federal acquisition regulation,
  the charter or the manifest of the Flight Planning Board,
  the risk standards of NASA's centres,
  the financial regulations of the European Space Agency,
  the agency's full financial statements with notes,
  or any ECSS handbook.
- **Negative findings.**
  That NASA has no single status report template,
  that no NASA agency document prints a standard risk matrix or a list of risk record fields,
  that the three ECSS management standards read contain no earned value management
  and that the ECSS product support standard defines no cost record are findings of absence.
  So are the absence of a table of forthcoming launches on the website of Arianespace
  and of a forward launch schedule on the website of the European Space Agency.
  Both sites may load such content by script,
  which the author's copies did not run.
  Each rests on a search of the documents read and is weaker than a positive statement by the issuing body.
- **Currency of editions.**
  The author did not confirm against the authoritative index that MIL-STD-881F,
  the data item description
  and the two defence guides of 2019 are the latest editions.
  The cover of the second revision of NASA's schedule handbook shows no report number.
  That the Rocket Lab report is the company's most recent rests on its fiscal year and not on the filing index.
  That the issue of Circular A-136 dated 29 May 2026 is current rests on a search result,
  and the author did not confirm that the defence systems engineering guidebook of February 2022 is current.
- **Tables.**
  The tables condense their sources and are not quotations.
  The list of the auditor's ten practices and the two lists of twelve steps give the sources' own titles.

**Dates.**
Every reading of the documents dates from November 2026.
NASA's directive on programmes and projects expires in February 2027
and its risk directive in April 2027.
The three ECSS management standards date from 2008 and 2009.
On the face of the statute the requirement for Selected Acquisition Reports ended with the submission for fiscal year 2023.
The SpaceX price sheet states a price through 2025.
The European status report on the scientific programme dates from 2005.
A reader who relies on a particular clause should check the current issue.

**Unresolved.**
The threshold above which a defence contractor's earned value system needs a formal determination of compliance is 50 million dollars in the regulation as displayed in November 2026
and 100 million dollars in the department's guide of 2019.
The author did not resolve the difference
[DoD 2026][mil_dfars_234_2]
[DoD 2019a][mil_evmig_2019].
The margin by which a to-complete index may exceed the cost index before an estimate at completion is in doubt is 5 percentage points in the auditor's cost guide
[GAO 2020][gao_20_195g]
and 10 in NASA's description of its earned value system
[NASA 2021c][agency_nasa_evm_system_description_2021].
The article reports both and applies the auditor's figure in its test.
NASA's budget request gives NEO Surveyor two base years,
2023 in its project table and 2022 in its summary table,
with changes of 1.6 and 1.7 per cent on the same two estimates
[NASA 2026c][agency_nasa_budget_2027].
The changes differ only in rounding,
and the base years remain unresolved.
The European agency's annual report calls the financial statements behind its highlights unaudited on one page
and audited on the next
[ESA 2026][esa_annual_report_2025].
The author did not find the auditor's report that would settle their status.

**Inferences.**
The following are inferences,
and the text names each as one where it appears.

- That NASA runs each project against two nested baselines,
  which the inspector general's audit of 2015 also describes under the previous revision of the directive.
- That NASA and ECSS answer the question of rebaselining differently.
- That NASA's second level mixes products with functions where the defence template gathers the functions.
- That the ECSS work package description carries no cost field.
- That the ECSS traffic light thresholds are an illustration.
- That the statute's full life-cycle cost is a wider quantity than NASA's life-cycle cost.
- That NASA's twelve tasks of estimating and the auditor's twelve steps agree on their frame.
- That cost and schedule outcomes move together in the cost handbook's example of a joint confidence level.
- That the three-month cost index weighs a month of heavy spending more than a quiet one.
- That the first two forms of the estimate at completion on the energy card are algebraically equal.
- That the company's measure of progress equals the percentage complete of earned value under the general estimate at completion.
- That the European estimate at completion treats physical progress as a judgement,
  and that payment by milestone is a coarse measure of earned value.
- That a minimum NASA risk record holds the fields listed.
- That the ECSS cost and manpower report is the European budget against actual statement.
- That a complete European status package consists of four documents.
- That the statement of budgetary resources is a statement of resources against use and not a table of budget beside actual by mission.
- That the headings of the budget request's table of cost by element resemble the second level of the work breakdown structure.
- That the Convention's right of withdrawal is the nearest European counterpart to a rebaselining threshold.
- That the duty to submit Selected Acquisition Reports has lapsed on the face of the statute.
- That a manifest record holds a mission,
  a date,
  the firmness of the date,
  a vehicle
  and a site.
- That the five examples of cost per mission are quantities of different kinds.
- That the agency's reports and the company's reports differ in purpose.

**The author's view.**
The list of thirteen shared elements,
the table of differences,
the four choices,
the status report,
the set of financial records,
the five points that a definition of cost per mission must settle
and the three remarks on a simulated currency are the author's.
The worked example of earned value is the author's,
and so are the worked cases of rebaselining,
the learning curve,
price variation,
withdrawal
and unit cost growth.
The figures of the power model and of the joint confidence level come from the cost handbook's own examples.
The author recomputed every worked figure independently of the text.
The equations that the Equations section marks as bespoke formalise rules and definitions that their sources state in words,
or in one case derive a bound from such a definition,
and those formalisations are the author's.
The author offers all of these as a reading of the documents,
open to disagreement on the evidence.
None of them is a requirement of any standard.

## Out of Scope

- **Other agencies.**
  The article covers NASA,
  United States defence practice,
  the ECSS standards
  and the European Space Agency.
  It does not cover the agencies of Japan,
  Russia,
  China
  or India.
- **Accounting standards.**
  The article names the federal and the international public sector accounting standards
  and describes neither.
- **Contract law and pricing.**
  The article describes what the regulations say about earned value and gives no advice on contracts.
- **Scheduling and estimating technique.**
  The article does not teach network scheduling,
  parametric modelling
  or probabilistic risk analysis.
- **Configuration and review processes.**
  The life-cycle reviews and the control of configuration receive mention only where a record depends on them.
- **Agency and company performance.**
  The article reports how agencies and one company define and present their measures
  and draws no conclusion about the performance of any agency,
  project
  or company.
- **Investment advice.**
  Nothing in the article is financial advice.

## Conclusion

Space agencies and the aerospace industry keep a small set of records about their programmes and their money,
under vocabularies that do not match.
NASA requires a Program Plan and a Project Plan with every section accounted for,
a Management Agreement and an Agency Baseline Commitment,
a work breakdown structure whose second level it dictates,
an integrated master schedule
and a commitment at a stated joint confidence level
[NASA 2024a][agency_nasa_nid_7120_148].
United States defence practice adds a template of the tree for each kind of system,
a monthly performance report from the contractor
and unit costs defined by statute
[DoD 2022a][mil_std_881f]
[DoD 2021][mil_di_mgmt_81861c]
[United States Code 2026a][usc_10_4351].
The European standards arrange the same records around a contract between a customer and a supplier,
and they change a baseline only by an agreed change
[ECSS 2009][ecss_m_st_10c_rev1]
[ECSS 2008a][ecss_m_st_60c].

The practices part company on measurement.
United States practice computes earned value,
with two variances,
two indices,
several estimates at completion
and an index of the efficiency still required.
The three European management standards read here contain none of this
[ECSS 2009][ecss_m_st_10c_rev1]
[ECSS 2008a][ecss_m_st_60c]
[ECSS 2008b][ecss_m_st_80c].
They set planned against actual cost for each control work package,
watch the trend of each milestone
and ask the supplier for an estimate at completion.
A small programme can use either method,
and the formulas of the first cost little once the programme has written down the budget of each piece of work.

The public reports answer other questions.
An agency's financial statements show resources and net cost at the level of the agency or its themes
[NASA 2026b][agency_nasa_afr_2025]
[ESA 2026][esa_annual_report_2025].
A project's cost against its baseline appears in the budget request and in the auditor's assessment
[NASA 2026c][agency_nasa_budget_2027]
[GAO 2026][gao_26_108556].
A company's report shows revenue against cost by segment
[Rocket Lab 2026][rocketlab_10k_fy2025].
None of them yields a cost per mission without a definition,
and the primary examples show at least five definitions in use.
A programme that keeps its baseline under control
and explains its variances has adopted two of the elements that the regimes share,
and one that states which cost per mission it means has settled a choice that they leave open,
whatever its size and whatever its currency.

## Equations

<!-- Equations generated by _lib/equations.py from _sources/equations/. Edit the data file and regenerate. Do not edit this section by hand. -->

This section collects the 34 display equations of the article in the order they appear,
each under its number and reproduced exactly as it stands in the text.
A title in bold names an established result,
and a title in italics beginning with the word Bespoke names a construction made for this analysis.
Of the 34, 23 are established and 11 are bespoke.
The earned value equations take every quantity in one unit of account, money or hours, at one status date, and their subscripts restore what the sources print. The price variation equation takes dimensionless weights and indices. The growth thresholds and confidence levels are dimensionless fractions, and the unit cost thresholds take every unit cost in constant base year dollars. The letters Y, A, X and B serve both the power model and the learning curve, and the capital B and C of those equations and of the confidence level are distinct from the lower-case weights b and c of the price variation equation.

*Equation 1, Bespoke Cost Criterion for a New Baseline.*
The directive's cost trigger for rebaselining written as an inclusive inequality, leaving out its other triggers and the condition of reauthorisation.
[NASA 2024a][agency_nasa_nid_7120_148]

$$
D_{\mathrm{est}} - D_{\mathrm{ABC}} \ge 0.30 \times D_{\mathrm{ABC}}
\tag{1}
$$

**Equation 2, Power Model of a Cost Estimating Relationship.**
Cost as a coefficient times a cost driver raised to a fitted exponent, the form the auditor's guide also uses for the learning curve.
[NASA 2015a][agency_nasa_ceh_2015]
[GAO 2020][gao_20_195g]

$$
Y = A X^{B}
\tag{2}
$$

**Equation 3, Learning Curve Exponent From Its Slope.**
The exponent of the learning curve from the fraction of cost a unit retains at each doubling of quantity.
[GAO 2020][gao_20_195g]

$$
B = \ln L / \ln 2
\tag{3}
$$

*Equation 4, Bespoke Joint Cost and Schedule Confidence Level.*
The directive's definition written as a joint probability, treating cost at completion and completion date as uncertain quantities of one analysis.
[NASA 2024a][agency_nasa_nid_7120_148]

$$
\mathrm{JCL} = \Pr ( C \le C_{\mathrm{T}} \ \mathrm{and} \ T \le T_{\mathrm{T}} )
\tag{4}
$$

*Equation 5, Bespoke Bound on the Joint Confidence Level.*
The joint probability cannot exceed either single probability, assuming all three come from one analysis at the same targets.

$$
\mathrm{JCL} \le \min ( \mathrm{CL}_{\mathrm{cost}} , \mathrm{CL}_{\mathrm{sched}} )
\tag{5}
$$

**Equation 6, Cost Variance.**
The budget of the work done less what that work cost, so that a negative value is an overspend.
[NASA 2021b][agency_nasa_evm_handbook_2021]
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{CV} = \mathrm{BCWP} - \mathrm{ACWP}
\tag{6}
$$

**Equation 7, Schedule Variance.**
The budget of the work done less the budget of the work planned to date, in units of money and not of time.
[NASA 2021b][agency_nasa_evm_handbook_2021]
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{SV} = \mathrm{BCWP} - \mathrm{BCWS}
\tag{7}
$$

**Equation 8, Cost Variance as a Fraction.**
The cost variance divided by the earned value.
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{CV}_{\mathrm{pct}} = ( \mathrm{BCWP} - \mathrm{ACWP} ) / \mathrm{BCWP}
\tag{8}
$$

**Equation 9, Schedule Variance as a Fraction.**
The schedule variance divided by the planned value.
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{SV}_{\mathrm{pct}} = ( \mathrm{BCWP} - \mathrm{BCWS} ) / \mathrm{BCWS}
\tag{9}
$$

**Equation 10, Cost Performance Index.**
The budget of the work done divided by its actual cost, favourable above one.
[NASA 2021b][agency_nasa_evm_handbook_2021]
[GAO 2020][gao_20_195g]
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{CPI} = \mathrm{BCWP} / \mathrm{ACWP}
\tag{10}
$$

**Equation 11, Schedule Performance Index.**
The budget of the work done divided by the budget of the work planned to date, favourable above one.
[NASA 2021b][agency_nasa_evm_handbook_2021]
[GAO 2020][gao_20_195g]
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{SPI} = \mathrm{BCWP} / \mathrm{BCWS}
\tag{11}
$$

**Equation 12, Work Remaining.**
The budget at completion less the cumulative earned value.
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{WR} = \mathrm{BAC} - \mathrm{EV}_{\mathrm{cum}}
\tag{12}
$$

**Equation 13, Estimate at Completion, General Form.**
The budget at completion divided by the cumulative cost performance index.
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{EAC} = \mathrm{BAC} / \mathrm{CPI}_{\mathrm{cum}}
\tag{13}
$$

**Equation 14, Estimate at Completion by the Cumulative Cost Index.**
The actual cost to date plus the work remaining at the cumulative cost efficiency.
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{EAC}_{\mathrm{CPIcum}} = \mathrm{AC}_{\mathrm{cum}} + \mathrm{WR} / \mathrm{CPI}_{\mathrm{cum}}
\tag{14}
$$

**Equation 15, Estimate at Completion, Composite Form.**
The actual cost to date plus the work remaining at the product of the cumulative cost and schedule indices.
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{EAC}_{\mathrm{composite}} = \mathrm{AC}_{\mathrm{cum}} + \mathrm{WR} / ( \mathrm{CPI}_{\mathrm{cum}} \times \mathrm{SPI}_{\mathrm{cum}} )
\tag{15}
$$

**Equation 16, Estimate at Completion by the Three-Month Cost Index.**
The actual cost to date plus the work remaining at the cost efficiency of the three most recent periods.
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{EAC}_{\mathrm{CPI3mo}} = \mathrm{AC}_{\mathrm{cum}} + \mathrm{WR} / \mathrm{CPI}_{\mathrm{3mo}}
\tag{16}
$$

**Equation 17, Three-Month Cost Performance Index.**
The earned value of the three most recent periods divided by their actual cost, a ratio of sums.
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{CPI}_{\mathrm{3mo}} = \frac{ \mathrm{EV}_{n} + \mathrm{EV}_{n-1} + \mathrm{EV}_{n-2} }{ \mathrm{AC}_{n} + \mathrm{AC}_{n-1} + \mathrm{AC}_{n-2} }
\tag{17}
$$

**Equation 18, Estimate at Completion With a Chosen Efficiency Index.**
The general form of the auditor's guide, in which the estimator chooses the index that divides the remaining budgeted work.
[GAO 2020][gao_20_195g]

$$
\mathrm{EAC} = \mathrm{ACWP}\ (\mathrm{cumulative}) + ( \mathrm{BAC} - \mathrm{BCWP}\ (\mathrm{cumulative}) ) / \mathrm{efficiency\ index}
\tag{18}
$$

**Equation 19, Estimate at Completion From an Estimate to Complete.**
The actual cost to date plus a fresh estimate of the cost of the remaining work.
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{EAC} = \mathrm{ACWP} + \mathrm{ETC}
\tag{19}
$$

**Equation 20, Variance at Completion.**
The budget at completion less the estimate at completion, so that a negative value forecasts an overrun.
[DOE 2019][doe_evms_gold_card_2019]
[DoD 2019a][mil_evmig_2019]

$$
\mathrm{VAC} = \mathrm{BAC} - \mathrm{EAC}
\tag{20}
$$

**Equation 21, To-Complete Performance Index Against the Estimate, Energy Card Form.**
The work remaining divided by the money remaining under the estimate at completion.
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{TCPI}_{\mathrm{EAC}} = \mathrm{WR} / ( \mathrm{EAC} - \mathrm{AC}_{\mathrm{cum}} )
\tag{21}
$$

**Equation 22, To-Complete Performance Index, Auditor's Form.**
The budgeted cost of work remaining divided by the estimate at completion less the actual cost.
[GAO 2020][gao_20_195g]

$$
\mathrm{TCPI} = \mathrm{BCWR} / ( \mathrm{EAC} - \mathrm{ACWP} )
\tag{22}
$$

**Equation 23, To-Complete Performance Index Against the Budget.**
The cost efficiency needed on the remaining work to finish at the budget at completion.
[NASA 2021b][agency_nasa_evm_handbook_2021]

$$
\mathrm{TCPI}_{\mathrm{BAC}} = ( \mathrm{BAC} - \mathrm{BCWP}_{\mathrm{cum}} ) / ( \mathrm{BAC} - \mathrm{ACWP}_{\mathrm{cum}} )
\tag{23}
$$

**Equation 24, To-Complete Performance Index Against the Estimate, NASA Form.**
The cost efficiency needed on the remaining work to finish at the estimate at completion.
[NASA 2021b][agency_nasa_evm_handbook_2021]

$$
\mathrm{TCPI}_{\mathrm{EAC}} = ( \mathrm{BAC} - \mathrm{BCWP}_{\mathrm{cum}} ) / ( \mathrm{EAC} - \mathrm{ACWP}_{\mathrm{cum}} )
\tag{24}
$$

*Equation 25, Bespoke Optimism Test on the Estimate at Completion.*
The auditor's rule of thumb written as a strict inequality, reading a percentage point as one hundredth of the index.
[GAO 2020][gao_20_195g]

$$
\mathrm{TCPI} - \mathrm{CPI} > 0.05
\tag{25}
$$

**Equation 26, Price Variation Formula.**
A basis amount restated from reference to current economic conditions by weighted agreed indices.
[ECSS 2008a][ecss_m_st_60c]

$$
P = P_{0} \times ( a + b \times S / S_{0} + c \times M / M_{0} )
\tag{26}
$$

*Equation 27, Bespoke Net Cost of Operations.*
The financial report's description of net cost written as a difference for one reporting period.
[NASA 2026b][agency_nasa_afr_2025]

$$
\mathrm{NC} = \mathrm{GC} - \mathrm{ER}
\tag{27}
$$

*Equation 28, Bespoke Balance of Budgetary Resources.*
The Circular's rule that the status of resources equals the resources available, with the status split into its two lines.
[OMB 2026][omb_a136_2026]
[NASA 2026b][agency_nasa_afr_2025]

$$
\mathrm{TBR} = \mathrm{OBL} + \mathrm{UNOB}
\tag{28}
$$

*Equation 29, Bespoke Condition for a Right of Withdrawal.*
The Convention's overrun condition written as a strict inequality against the relevant envelope.
[ESA 2025][esa_convention_sp_1344]

$$
O_{\mathrm{cum}} > 0.20 \times E_{\mathrm{env}}
\tag{29}
$$

*Equation 30, Bespoke Statutory Unit Costs.*
The two statutory definitions of unit cost written as quotients, with costs and counts as the statute names them.
[United States Code 2026a][usc_10_4351]

$$
\begin{aligned}
U_{\mathrm{acq}} &= ( C_{\mathrm{dev}} + C_{\mathrm{proc}} + C_{\mathrm{con}} ) / N_{\mathrm{prod}} \\
U_{\mathrm{proc}} &= F_{\mathrm{proc}} / N_{\mathrm{proc}}
\end{aligned}
\tag{30}
$$

*Equation 31, Bespoke Significant Unit Cost Growth.*
Either inequality marks significant growth, with every unit cost in constant base year dollars.
[United States Code 2026b][usc_10_4371]

$$
\begin{aligned}
U / U_{\mathrm{cur}} - 1 &\ge 0.15 \\
U / U_{\mathrm{orig}} - 1 &\ge 0.30
\end{aligned}
\tag{31}
$$

*Equation 32, Bespoke Critical Unit Cost Growth.*
Either inequality marks critical growth, with every unit cost in constant base year dollars.
[United States Code 2026b][usc_10_4371]

$$
\begin{aligned}
U / U_{\mathrm{cur}} - 1 &\ge 0.25 \\
U / U_{\mathrm{orig}} - 1 &\ge 0.50
\end{aligned}
\tag{32}
$$

**Equation 33, Percentage Complete.**
The cumulative earned value divided by the budget at completion, written as a fraction.
[DOE 2019][doe_evms_gold_card_2019]

$$
\mathrm{PC} = \mathrm{EV}_{\mathrm{cum}} / \mathrm{BAC}
\tag{33}
$$

*Equation 34, Bespoke Cost-to-Cost Measure of Progress.*
The company's input measure of progress written as costs incurred over estimated total costs at completion.
[Rocket Lab 2026][rocketlab_10k_fy2025]

$$
\mathrm{PC}_{\mathrm{cost}} = \mathrm{AC}_{\mathrm{cum}} / \mathrm{EAC}
\tag{34}
$$

### Notation

- $\mathrm{CV}$, the cost variance
- $\mathrm{SV}$, the schedule variance
- $D_{\mathrm{ABC}}$, the development cost in the Agency Baseline Commitment
- $D_{\mathrm{est}}$, the current estimate of development cost
- $Y$, the estimated cost, or in the learning curve the cost of unit number X
- $X$, the cost driver, or in the learning curve the unit number
- $A$, a fitted coefficient, or in the learning curve the cost of the first unit
- $B$, the fitted exponent of the power model or the learning curve
- $L$, the slope of the learning curve, the fraction of cost a unit retains at each doubling of quantity
- $\mathrm{JCL}$, the joint cost and schedule confidence level
- $C$, the cost at completion, an uncertain quantity
- $T$, the completion date, an uncertain quantity
- $C_{\mathrm{T}}$, the targeted cost
- $T_{\mathrm{T}}$, the targeted date
- $\mathrm{CL}_{\mathrm{cost}}$, the probability that the cost alone meets its target
- $\mathrm{CL}_{\mathrm{sched}}$, the probability that the date alone meets its target
- $\mathrm{CV}_{\mathrm{pct}}$, the cost variance as a fraction of the earned value
- $\mathrm{SV}_{\mathrm{pct}}$, the schedule variance as a fraction of the planned value
- $\mathrm{BCWP}$, the budgeted cost for work performed, also called the earned value
- $\mathrm{ACWP}$, the actual cost of work performed, also called the actual cost
- $\mathrm{BCWS}$, the budgeted cost for work scheduled, also called the planned value
- $\mathrm{CPI}$, the cost performance index
- $\mathrm{SPI}$, the schedule performance index
- $\mathrm{WR}$, the work remaining
- $\mathrm{BAC}$, the budget at completion
- $\mathrm{EV}_{\mathrm{cum}}$, the cumulative earned value
- $\mathrm{EAC}$, the estimate at completion
- $\mathrm{AC}_{\mathrm{cum}}$, the cumulative actual cost
- $\mathrm{CPI}_{\mathrm{cum}}$, the cost performance index computed from cumulative values
- $\mathrm{SPI}_{\mathrm{cum}}$, the schedule performance index computed from cumulative values
- $\mathrm{CPI}_{\mathrm{3mo}}$, the cost performance index of the three most recent reporting periods
- $\mathrm{EAC}_{\mathrm{CPIcum}}$, the estimate at completion by the cumulative cost index
- $\mathrm{EAC}_{\mathrm{composite}}$, the estimate at completion by the product of both indices
- $\mathrm{EAC}_{\mathrm{CPI3mo}}$, the estimate at completion by the three-month cost index
- $\mathrm{EV}_{n}$, the earned value of period n alone, with n the most recent period
- $\mathrm{AC}_{n}$, the actual cost of period n alone
- $\mathrm{ETC}$, the estimate to complete
- $\mathrm{VAC}$, the variance at completion
- $\mathrm{TCPI}_{\mathrm{EAC}}$, the to-complete performance index against the estimate at completion
- $\mathrm{BCWR}$, the budgeted cost of work remaining
- $\mathrm{TCPI}$, the to-complete performance index
- $\mathrm{TCPI}_{\mathrm{BAC}}$, the to-complete performance index against the budget at completion
- $\mathrm{BCWP}_{\mathrm{cum}}$, the cumulative budgeted cost for work performed
- $\mathrm{ACWP}_{\mathrm{cum}}$, the cumulative actual cost of work performed
- $P$, the revised amount at current economic conditions
- $P_{0}$, the basis amount at the reference economic conditions
- $a$, a weighting factor, with $a + b + c = 1$
- $b$, the weighting factor of the index $S$
- $c$, the weighting factor of the index $M$
- $S$, an agreed index at current economic conditions
- $M$, a second agreed index at current economic conditions
- $S_{0}$, the value of $S$ at the reference economic conditions
- $M_{0}$, the value of $M$ at the reference economic conditions
- $\mathrm{NC}$, the net cost of operations
- $\mathrm{GC}$, the gross costs
- $\mathrm{ER}$, the earned revenue
- $\mathrm{TBR}$, the total budgetary resources
- $\mathrm{OBL}$, the new obligations and upward adjustments
- $\mathrm{UNOB}$, the unobligated balance at the end of the year
- $O_{\mathrm{cum}}$, the cumulative cost overrun
- $E_{\mathrm{env}}$, the relevant financial envelope
- $U_{\mathrm{acq}}$, the programme acquisition unit cost
- $C_{\mathrm{dev}}$, the total cost of development
- $C_{\mathrm{proc}}$, the total cost of procurement
- $C_{\mathrm{con}}$, the total cost of system-specific military construction
- $N_{\mathrm{prod}}$, the number of fully configured end items to be produced
- $U_{\mathrm{proc}}$, the procurement unit cost
- $F_{\mathrm{proc}}$, the funds programmed to be available for obligation for procurement
- $N_{\mathrm{proc}}$, the number of fully configured end items to be procured
- $U$, the current estimate of either unit cost
- $U_{\mathrm{cur}}$, the same unit cost in the current baseline estimate
- $U_{\mathrm{orig}}$, the same unit cost in the original baseline estimate
- $\mathrm{PC}$, the percentage complete as a fraction
- $\mathrm{PC}_{\mathrm{cost}}$, the cost-to-cost measure of progress as a fraction

## References

- [Reference, Arianespace 2026, Arianespace to Launch 36 Amazon Leo Satellites on November 23 at the Earliest, for 10th Ariane 6 Flight][arianespace_va271_2026]
- [Reference, DoD 2019a, Department of Defense Earned Value Management Implementation Guide (EVMIG)][mil_evmig_2019]
- [Reference, DoD 2019b, Department of Defense Earned Value Management System Interpretation Guide (EVMSIG)][mil_evmsig_2019]
- [Reference, DoD 2021, DI-MGMT-81861C, Data Item Description, Integrated Program Management Data and Analysis Report (IPMDAR)][mil_di_mgmt_81861c]
- [Reference, DoD 2022a, MIL-STD-881F, Work Breakdown Structures for Defense Materiel Items][mil_std_881f]
- [Reference, DoD 2022b, Systems Engineering Guidebook][mil_se_guidebook_2022]
- [Reference, DoD 2023a, Department of Defense Risk, Issue, and Opportunity (RIO) Management Guide for Defense Acquisition Programs, with Change 2.2][mil_rio_guide_2023]
- [Reference, DoD 2023b, Integrated Master Plan and Integrated Master Schedule Preparation and Use Guide][mil_imp_ims_guide_2023]
- [Reference, DoD 2026, Defense Federal Acquisition Regulation Supplement, Subpart 234.2, Earned Value Management System][mil_dfars_234_2]
- [Reference, DOE 2019, DOE EVMS Gold Card, Version of 10 July 2019][doe_evms_gold_card_2019]
- [Reference, ECA 2009, Special Report No 7/2009, The Management of the Galileo Programme's Development and Validation Phase][eca_sr_2009_07]
- [Reference, ECSS 2008a, ECSS-M-ST-60C, Space Project Management, Cost and Schedule Management][ecss_m_st_60c]
- [Reference, ECSS 2008b, ECSS-M-ST-80C, Space Project Management, Risk Management][ecss_m_st_80c]
- [Reference, ECSS 2009, ECSS-M-ST-10C Rev.1, Space Project Management, Project Planning and Implementation][ecss_m_st_10c_rev1]
- [Reference, ECSS 2023, ECSS-S-ST-00-01C Rev.1, ECSS System, Glossary of Terms][ecss_s_st_00_01c_rev1]
- [Reference, ECSS 2024, ECSS-I-ST-30-10C, Industrialization, Production and Maintenance, Integrated Product Support (IPS)][ecss_i_st_30_10c]
- [Reference, ECSS 2026a, ECSS Definitions, Export of 4 February 2026][ecss_definitions_2026]
- [Reference, ECSS 2026b, Active Standards][ecss_active_standards]
- [Reference, ECSS 2026c, Superseded Standards][ecss_superseded_standards]
- [Reference, ECSS 2026d, ECSS-M-70A, Integrated Logistic Support, Standard Status Page][ecss_m_70a_page]
- [Reference, ESA 2005, Yearly Status Report on the Scientific Programme, Year 2005][esa_dsci_status_2005]
- [Reference, ESA 2025, SP-1344, ESA Convention and Council Rules of Procedure, 9th Edition][esa_convention_sp_1344]
- [Reference, ESA 2026, ESA Annual Report 2025][esa_annual_report_2025]
- [Reference, GAO 2015, GAO-16-89G, Schedule Assessment Guide, Best Practices for Project Schedules][gao_16_89g]
- [Reference, GAO 2020, GAO-20-195G, Cost Estimating and Assessment Guide, Best Practices for Developing and Managing Program Costs][gao_20_195g]
- [Reference, GAO 2026, GAO-26-108556, NASA, Assessments of Major Projects][gao_26_108556]
- [Reference, NASA 2015a, NASA Cost Estimating Handbook, Version 4.0][agency_nasa_ceh_2015]
- [Reference, NASA 2015b, NPD 8610.12H, Orbital Space Transportation Services, Revalidated with Change 2][agency_nasa_npd_8610_12h]
- [Reference, NASA 2019, NPD 7120.6A, Knowledge Policy for Programs and Projects, with Change 1][agency_nasa_npd_7120_6a]
- [Reference, NASA 2021a, NPR 7120.5F, NASA Space Flight Program and Project Management Requirements, with Change 4][agency_nasa_npr_7120_5f]
- [Reference, NASA 2021b, NASA/SP-20210024466, Earned Value Management (EVM) Implementation Handbook, Revision 3][agency_nasa_evm_handbook_2021]
- [Reference, NASA 2021c, NASA/SP-20210023921, Earned Value Management (EVM) System Description, Revision 4][agency_nasa_evm_system_description_2021]
- [Reference, NASA 2022a, NPR 8000.4C, Agency Risk Management Procedural Requirements][agency_nasa_npr_8000_4c]
- [Reference, NASA 2022b, NASA/SP-20220009501, NASA Space Flight Program and Project Management Handbook][agency_nasa_pm_handbook_2022]
- [Reference, NASA 2024a, NID 7120.148, NASA Space Flight Program and Project Management Requirements, Interim Directive to NPR 7120.5F][agency_nasa_nid_7120_148]
- [Reference, NASA 2024b, NASA Schedule Management Handbook, Revision 2][agency_nasa_schedule_handbook_2024]
- [Reference, NASA 2024c, NASA/SP-20240014019, NASA Risk Management Handbook, Version 2.0, Part 1][agency_nasa_rm_handbook_2024]
- [Reference, NASA 2024d, Contract Release C24-026, NASA Awards Launch Services Contract for Space Telescope Mission][agency_nasa_release_c24_026]
- [Reference, NASA 2024e, Contract Release C24-042, NASA Awards Launch Services Contract for Dragonfly Mission][agency_nasa_release_c24_042]
- [Reference, NASA 2025a, NAII 7120.1, Funding Agency Baseline Commitment and Management Agreement Guidance][agency_nasa_naii_7120_1]
- [Reference, NASA 2025b, NASA/SP-20250006071, NASA Work Breakdown Structure (WBS) Handbook, Revision E][agency_nasa_wbs_handbook_2025]
- [Reference, NASA 2025c, Business Process Memorandum 25-05, OCFO Agency Policy Guidance Memo for Earned Value Management (EVM) and Schedule Repository][agency_nasa_bpm_25_05]
- [Reference, NASA 2026a, Launch Schedule][agency_nasa_launch_schedule]
- [Reference, NASA 2026b, FY 2025 Agency Financial Report][agency_nasa_afr_2025]
- [Reference, NASA 2026c, FY 2027 Budget Estimates][agency_nasa_budget_2027]
- [Reference, NASA 2026d, NASA Online Directives Information System, Other Policy Documents][agency_nasa_nodis_opd_list]
- [Reference, NASA OIG 2015, IG-15-024, Audit of NASA's Joint Cost and Schedule Confidence Level Process][agency_nasa_oig_ig_15_024]
- [Reference, NASA OIG 2018, IG-18-016, Audit of Commercial Resupply Services to the International Space Station][agency_nasa_oig_ig_18_016]
- [Reference, NASA OIG 2021, IG-22-003, NASA's Management of the Artemis Missions][agency_nasa_oig_ig_22_003]
- [Reference, NASA OIG 2025, IG-25-011, NASA's Management of the Dragonfly Project][agency_nasa_oig_ig_25_011]
- [Reference, OMB 2026, Circular A-136, Revised, Financial Reporting Requirements][omb_a136_2026]
- [Reference, Rocket Lab 2026, Annual Report on Form 10-K for the Fiscal Year Ended December 31, 2025][rocketlab_10k_fy2025]
- [Reference, SpaceX 2025, Capabilities and Services][spacex_capabilities_2025]
- [Reference, United States Code 2026a, 10 U.S.C. 4351, Selected Acquisition Reports][usc_10_4351]
- [Reference, United States Code 2026b, 10 U.S.C. 4371 to 4377, Cost Growth, Unit Cost Reports (Nunn-McCurdy)][usc_10_4371]

[agency_nasa_afr_2025]: https://www.nasa.gov/wp-content/uploads/2023/11/fy25-afr-final-tagged.pdf
[agency_nasa_bpm_25_05]: https://www.nasa.gov/wp-content/uploads/2024/10/evm-and-schedule-repository-memo.pdf
[agency_nasa_budget_2027]: https://www.nasa.gov/wp-content/uploads/2026/04/fiscal-year-2027-full-budget-request.pdf
[agency_nasa_ceh_2015]: https://www.nasa.gov/wp-content/uploads/2020/11/263676main_2008-NASA-Cost-Handbook-FINAL_v6.pdf
[agency_nasa_evm_handbook_2021]: https://ntrs.nasa.gov/citations/20210024466
[agency_nasa_evm_system_description_2021]: https://ntrs.nasa.gov/citations/20210023921
[agency_nasa_launch_schedule]: https://www.nasa.gov/event-type/launch-schedule/
[agency_nasa_naii_7120_1]: https://nodis3.gsfc.nasa.gov/OPD_Docs/NAII_7120_1_.pdf
[agency_nasa_nid_7120_148]: https://nodis3.gsfc.nasa.gov/OPD_Docs/NID_7120_148_.pdf
[agency_nasa_nodis_opd_list]: https://nodis3.gsfc.nasa.gov/OPD/OPD_list.cfm
[agency_nasa_npd_7120_6a]: https://nodis3.gsfc.nasa.gov/displayDir.cfm?t=NPD&c=7120&s=6A
[agency_nasa_npd_8610_12h]: https://nodis3.gsfc.nasa.gov/displayDir.cfm?t=NPD&c=8610&s=12H
[agency_nasa_npr_7120_5f]: https://nodis3.gsfc.nasa.gov/displayDir.cfm?t=NPR&c=7120&s=5F
[agency_nasa_npr_8000_4c]: https://nodis3.gsfc.nasa.gov/displayDir.cfm?t=NPR&c=8000&s=4C
[agency_nasa_oig_ig_15_024]: https://oig.nasa.gov/docs/IG-15-024.pdf
[agency_nasa_oig_ig_18_016]: https://oig.nasa.gov/docs/IG-18-016.pdf
[agency_nasa_oig_ig_22_003]: https://oig.nasa.gov/docs/IG-22-003.pdf
[agency_nasa_oig_ig_25_011]: https://www.oversight.gov/sites/default/files/documents/reports/2025-09/IG-25-011.pdf
[agency_nasa_pm_handbook_2022]: https://ntrs.nasa.gov/citations/20220009501
[agency_nasa_release_c24_026]: https://www.nasa.gov/news-release/nasa-awards-launch-services-contract-for-space-telescope-mission/
[agency_nasa_release_c24_042]: https://www.nasa.gov/news-release/nasa-awards-launch-services-contract-for-dragonfly-mission/
[agency_nasa_rm_handbook_2024]: https://ntrs.nasa.gov/citations/20240014019
[agency_nasa_schedule_handbook_2024]: https://www.nasa.gov/wp-content/uploads/2024/09/schedule-management-handbook-20240315-update.pdf
[agency_nasa_wbs_handbook_2025]: https://ntrs.nasa.gov/citations/20250006071
[arianespace_va271_2026]: https://newsroom.arianespace.com/arianespace-to-launch-36-amazon-leo-satellites-on-november-23-at-the-earliest-for-10th-ariane-6-flight/?lang=eng
[doe_evms_gold_card_2019]: https://www.energy.gov/sites/default/files/2022-06/DOE%20EVMS%20Gold%20Card%20%2820190710%29.pdf
[eca_sr_2009_07]: https://www.eca.europa.eu/Lists/ECADocuments/SR09_07/SR09_07_EN.PDF
[ecss_active_standards]: https://ecss.nl/standards/active-standards/
[ecss_definitions_2026]: https://ecss.nl/wp-content/uploads/2026/02/ECSS-Definitions-(4Feb2026).xlsx
[ecss_i_st_30_10c]: https://ecss.nl/wp-content/uploads/2024/12/ECSS-I-ST-30-10C(15November2024).pdf
[ecss_m_70a_page]: https://ecss.nl/standard/ecss-m-70a-integrated-logistic-support-19-april-1996/
[ecss_m_st_10c_rev1]: https://ecss.nl/wp-content/uploads/standards/ecss-m/ECSS-M-ST-10C_Rev.16March2009.pdf
[ecss_m_st_60c]: https://ecss.nl/wp-content/uploads/standards/ecss-m/ECSS-M-ST-60C31July2008.pdf
[ecss_m_st_80c]: https://ecss.nl/wp-content/uploads/standards/ecss-m/ECSS-M-ST-80C31July2008.pdf
[ecss_s_st_00_01c_rev1]: https://ecss.nl/wp-content/uploads/2023/10/ECSS-S-ST-00-01C_Rev.1(11October2023).pdf
[ecss_superseded_standards]: https://ecss.nl/standards/superseded-standards/
[esa_annual_report_2025]: https://esamultimedia.esa.int/docs/corporate/ESA_2025_Annual_Report.pdf
[esa_convention_sp_1344]: https://esamultimedia.esa.int/multimedia/publications/SP-1344/ESA_Convention_SP-1344_EN.pdf
[esa_dsci_status_2005]: https://sci.esa.int/documents/33859/36320/1567254810298-dsci-report-2005.pdf
[gao_16_89g]: https://www.gao.gov/assets/gao-16-89g.pdf
[gao_20_195g]: https://www.gao.gov/assets/gao-20-195g.pdf
[gao_26_108556]: https://files.gao.gov/reports/GAO-26-108556/index.html
[mil_dfars_234_2]: https://www.acquisition.gov/dfars/subpart-234.2-earned-value-management-system
[mil_di_mgmt_81861c]: https://www.humphreys-assoc.com/evms/evms-documents/dids/IPMDAR-DID-DIMGMT81861C08302021.pdf
[mil_evmig_2019]: https://www.humphreys-assoc.com/evms/evms-documents/dod/DOD%20EVMIG-01-18-2019.pdf
[mil_evmsig_2019]: https://www.humphreys-assoc.com/evms/evms-documents/dod/DoD_EVMSIG_14MAR2019.pdf
[mil_imp_ims_guide_2023]: https://ac.cto.mil/wp-content/uploads/2023/05/IMP-IMS-Guide-2023.pdf
[mil_rio_guide_2023]: https://www.cto.mil/wp-content/uploads/2023/11/RIO-2023-2-2.pdf
[mil_se_guidebook_2022]: https://ac.cto.mil/wp-content/uploads/2022/02/Systems-Eng-Guidebook_Feb2022-Cleared-slp.pdf
[mil_std_881f]: https://cade.osd.mil/Content/cade/files/coplan/MIL-STD-881F_Final.pdf
[omb_a136_2026]: https://www.whitehouse.gov/wp-content/uploads/2026/05/OMB-Circular-No.-A-136-2026.pdf
[rocketlab_10k_fy2025]: https://investors.rocketlabcorp.com/static-files/57a8d0da-27ff-499c-8d85-18907743b7a8
[spacex_capabilities_2025]: https://web.archive.org/web/20250511135440/https://www.spacex.com/media/Capabilities&Services.pdf
[usc_10_4351]: https://uscode.house.gov/us/usc/t10/s4351/
[usc_10_4371]: https://uscode.house.gov/us/usc/t10/s4371/
