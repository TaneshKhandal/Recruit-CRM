<div align="center">

# Recruit CRM

### Product Analysis and Improvement Roadmap for AI Sourcing

*A hands on teardown of Recruit CRM's AI Sourcing, with three prioritized recommendations to reduce wasted credits, speed up outreach, and keep pipelines moving.*

![Feature](https://img.shields.io/static/v1?label=Feature&message=AI%20Sourcing&color=0A66C2&style=flat)
![Users](https://img.shields.io/static/v1?label=Users&message=Agency%20Recruiters&color=2E8B57&style=flat)
![Deliverables](https://img.shields.io/static/v1?label=Deliverables&message=SWOT%20and%20Roadmap&color=8A2BE2&style=flat)
![Focus](https://img.shields.io/static/v1?label=Focus&message=Product%20Management&color=E67E22&style=flat)

**Author:** Tanesh Khandal

</div>

<hr>

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Problem Statement](#problem-statement)
3. [Repository Contents](#repository-contents)
4. [Deliverable 1: SWOT Analysis](#deliverable-1-swot-analysis-of-ai-sourcing)
5. [Deliverable 2: Product Improvements](#deliverable-2-product-improvement-proposals)
6. [Q1 Prioritization](#q1-prioritization-impact-versus-effort)
7. [Key Product Insights](#key-product-insights)
8. [Methodology and Scope](#methodology-and-scope)

<hr>

## Executive Summary

Agency recruiters win or lose placements on speed. Recruit CRM's AI Sourcing replaces slow, manual Boolean searching with a plain English workflow that returns ranked candidates in minutes. The core experience is strong, but real usage surfaced friction in three areas:

<table>
  <tr>
    <td align="center" width="33%"><b>Credit Anxiety</b><br><br>Every page and every refinement costs 3 credits, so recruiters hesitate to experiment.</td>
    <td align="center" width="33%"><b>CRM Blind Spots</b><br><br>Existing candidates and Off Limits client employees are easy to miss before outreach.</td>
    <td align="center" width="33%"><b>Pipeline Stalls</b><br><br>Strong candidates sit idle on the Kanban board, and match scores are hidden.</td>
  </tr>
</table>

This repository contains two deliverables: a **SWOT analysis** grounded in live testing, and a **product improvement proposal** with three scoped recommendations, success metrics, and a Q1 prioritization.

<hr>

## Problem Statement

Recruiters working against tight client deadlines cannot afford tools that make them hesitate. Three problems compound each other:

* Every page of AI Sourcing results costs 3 AI credits, and every refinement costs another 3, which discourages experimentation.
* Sourced profiles are not clearly separated from candidates the agency already owns, or from employees of Off Limits client companies, creating risk of duplicate outreach and client poaching.
* Once candidates land on the Kanban board, strong profiles go stale silently and the AI Match Score disappears into a profile drawer.

**Goal:** Reduce wasted AI credits, speed up candidate outreach, and prevent pipeline bottlenecks.

### The Recruiter Workflow at a Glance

```mermaid
flowchart LR
    A["Search<br>Plain English, Job Description, or Filters"] --> B["Pre check<br>Existing in CRM and Off Limits"]
    B --> C["Import<br>Bulk assign up to 100 candidates"]
    C --> D["Outreach<br>Email Sequences with branching"]
    D --> E["Pipeline<br>Kanban with match score and stale alerts"]
    E --> F["Placement"]
```

<hr>

## Repository Contents

| File | Description |
|:--|:--|
| `Tanesh_Khandal_Task2_SWOT_Analysis.pdf` | SWOT analysis of Recruit CRM AI Sourcing, including a live test screenshot |
| `Tanesh_Khandal_Task3_Product_Improvements.pdf` | Three product improvement proposals with mockups and a Q1 prioritization matrix |
| `assets/` | Annotated screenshots used throughout this README |

<hr>

## Deliverable 1: SWOT Analysis of AI Sourcing

**Feature analyzed:** AI Sourcing (semantic candidate search and matching)

```mermaid
pie showData title SWOT Findings by Category
    "Strengths" : 5
    "Weaknesses" : 4
    "Opportunities" : 5
    "Threats" : 3
```

<table>
  <tr>
    <td valign="top" width="50%">
      <h3>Strengths</h3>
      <ul>
        <li><b>Flexible search modes.</b> Plain English, Job Description based, or Filter Search with Boolean control and Must have and Good to have tags.</li>
        <li><b>Transparent match scoring.</b> A 0 to 100 score with a short explanation for every candidate.</li>
        <li><b>AI clarifying questions.</b> Vague searches are narrowed before credits are spent.</li>
        <li><b>Find Similar.</b> Up to 8 comparable profiles in one click.</li>
        <li><b>Bulk actions.</b> Assign up to 100 candidates to a job or sequence with no CSV exports.</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <h3>Weaknesses</h3>
      <ul>
        <li><b>Credit anxiety.</b> No preview of how much results change before paying again.</li>
        <li><b>Weak CRM visibility.</b> Duplicates and Off Limits conflicts are easy to miss.</li>
        <li><b>No LinkedIn PDF import,</b> and AI reasoning is English only.</li>
        <li><b>Loose experience limits.</b> A "2 years of experience" query returned a 10+ year engineer at a 100 match score.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h3>Opportunities</h3>
      <ul>
        <li>An <b>Already in Your CRM</b> tab shown before credits are charged.</li>
        <li>A <b>free preview or one free tweak</b> per search.</li>
        <li><b>Stream the top 10 results</b> in 10 to 15 seconds while the rest load.</li>
        <li><b>Direct hand off</b> to pre filled, skill tailored email sequences.</li>
        <li><b>Shareable team search links</b> to avoid paying twice for the same search.</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <h3>Threats</h3>
      <ul>
        <li><b>LinkedIn Recruiter habit lock in.</b> Friction pushes recruiters back to familiar tools.</li>
        <li><b>Commoditization of AI search.</b> Manatal, Zoho Recruit, and Bullhorn are shipping similar features.</li>
        <li><b>Outdated external profile data.</b> Public web sources can go stale.</li>
      </ul>
    </td>
  </tr>
</table>

### Evidence from Live Testing

A query for "2 years of experience" returned a candidate with over 10 years of experience and a 100 match score, so recruiters must still set manual experience filters to avoid over senior matches.

<p align="center">
  <img src="assets/swot_live_test.png" alt="Live AI Sourcing test showing a 2 years of experience prompt returning a 10 plus year engineer with a 100 match score" width="100%">
</p>

<hr>

## Deliverable 2: Product Improvement Proposals

### Improvement 1: Already in Your CRM and Off Limits Guardrail

**Problem:** Recruiters spend credits on candidates they already own, or risk contacting people employed at protected client companies.

**Solution:** Run a lightweight database pre check before credits are charged, and split results into clear groups:

* **External Matches (New):** Candidates not yet in the agency's CRM, with standard credit rules.
* **Existing in CRM and Off Limits (Free Preview):** A numbered list shown at no cost, so recruiters can review or update records instead of importing duplicates.
* **Inline red Off Limits badges** beside current employers, preventing accidental bulk adds to outreach sequences.

<p align="center">
  <img src="assets/improvement1_existing_in_crm.png" alt="Proposed placement of the Existing in CRM tab and Off Limits warning inside AI Sourcing" width="100%">
</p>

**Success metrics:**

* Primary: Reduction in duplicate candidate imports from AI Sourcing.
* Secondary: Higher search to outreach conversion as recruiters trust results without manual cross checking.

<br>

### Improvement 2: Engagement Based Branching in Email Sequences

**Problem:** Most placements happen on the second or third follow up, yet sequences use fixed time delays and treat an engaged candidate the same as one who never opened the email.

**Solution:** Introduce conditional branching based on email tracking, keeping the entire outreach workflow inside Recruit CRM.

```mermaid
flowchart TD
    A["Step 1: Initial outreach email"] --> B["Wait 3 days"]
    B --> C{"Candidate engagement"}
    C -->|"Opened, no reply"| D["Branch A: Short, value focused follow up<br>Compensation, tech stack, team growth"]
    C -->|"Unopened"| E["Branch B: Resend with a new, more direct subject line"]
    C -->|"Replied or moved to Submitted to Client"| F["Auto exit: sequence pauses"]
```

<p align="center">
  <img src="assets/improvement2_email_sequence.png" alt="Native Email Sequence workflow in Recruit CRM" width="100%">
</p>

**Success metrics:**

* Primary: Increase in positive candidate reply rate per sequence.
* Secondary: Higher share of sourced candidates contacted through native Email Sequences rather than external clients.

<br>

### Improvement 3: Stale Candidate Alerts and Match Score Badges on the Kanban Pipeline

**Problem:** Recruiters managing 8 to 10 active roles lose candidates who sit untouched for a week or more, and the AI Match Score is hidden once a candidate moves onto the board.

**Solution:** Add two scannable cues to Kanban cards:

* **AI Match Score pill** (for example 94/100) so top ranked profiles are prioritized during morning reviews.
* **Stale stage aging indicator** with configurable stage SLAs (for example 5 days in Contacted, 7 days in Submitted to Client), an amber idle badge, and a one click **Filter Stale Cards** toggle.

```mermaid
flowchart LR
    A["Candidate sits in a stage"] --> B{"Idle longer than the stage SLA?"}
    B -->|"No"| C["Card stays normal"]
    B -->|"Yes"| D["Amber badge appears, for example 8d idle"]
    D --> E["Shown under Stale Only filter"]
    E --> F["Recruiter follows up today"]
```

<p align="center">
  <img src="assets/improvement3_kanban.png" alt="Job pipeline showing candidates with AI match scores of 94 and 80" width="85%">
</p>

**Success metrics:**

* Primary: Reduction in average candidate stage aging time.
* Secondary: Faster time to submit and higher interview to placement conversion.

<hr>

## Q1 Prioritization: Impact versus Effort

```mermaid
quadrantChart
    title Impact versus Effort
    x-axis Low Effort --> High Effort
    y-axis Low Impact --> High Impact
    quadrant-1 Plan carefully
    quadrant-2 Quick wins
    quadrant-3 Fill ins
    quadrant-4 Reconsider
    P1 Guardrail: [0.2, 0.9]
    P2 Kanban Badges: [0.38, 0.82]
    P3 Email Branching: [0.6, 0.68]
```

<table>
  <thead>
    <tr>
      <th align="left">Priority</th>
      <th align="left">Improvement</th>
      <th align="left">User Impact</th>
      <th align="left">Engineering Effort</th>
      <th align="left">Rationale</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>P1</b></td>
      <td>Existing in CRM and Off Limits Guardrail</td>
      <td>High</td>
      <td>Low</td>
      <td>Builds on existing database records and Off Limits flags. Immediately prevents wasted credits and client compliance mistakes.</td>
    </tr>
    <tr>
      <td><b>P2</b></td>
      <td>Kanban Match Badges and Stale Alerts</td>
      <td>High</td>
      <td>Low to Medium</td>
      <td>Surfaces existing match scores and timestamp differences on the daily workspace, directly improving recruiter speed.</td>
    </tr>
    <tr>
      <td><b>P3</b></td>
      <td>Engagement Branching in Email Sequences</td>
      <td>Medium to High</td>
      <td>Medium</td>
      <td>Requires reliable open tracking triggers in the sequence engine, with strong potential lift in reply rates.</td>
    </tr>
  </tbody>
</table>

### Proposed Q1 Roadmap

```mermaid
timeline
    title Q1 Delivery Sequence
    Month 1 : P1 Existing in CRM and Off Limits Guardrail
    Month 2 : P2 Kanban Match Badges and Stale Alerts
    Month 3 : P3 Engagement Branching in Email Sequences
```

### Expected Recruiter Experience

The charts below are directional illustrations of recruiter confidence at each stage, today versus with the proposed improvements. They are qualitative judgments, not measured data.

```mermaid
journey
    title Today
    section Source
      Run a search and worry about credits: 2: Recruiter
      Check manually for existing candidates: 2: Recruiter
    section Engage
      Send fixed delay follow ups: 3: Recruiter
    section Manage
      Miss idle candidates on the board: 2: Recruiter
```

```mermaid
journey
    title With Proposed Improvements
    section Source
      Review free existing matches first: 5: Recruiter
      Spend credits only on new candidates: 4: Recruiter
    section Engage
      Branching follow ups adapt to opens: 5: Recruiter
    section Manage
      Stale alerts and match scores guide the day: 5: Recruiter
```

<hr>

## Key Product Insights

1. **Trust drives usage.** Credit based features succeed when users feel in control of spend. Previews, free tweaks, and pre checks convert hesitation into engagement.
2. **Differentiation has moved up the stack.** With AI matching becoming table stakes, advantage now comes from workflow integration, from search to outreach to pipeline, within one platform.
3. **Existing data is an underused asset.** The first two priorities rely largely on information Recruit CRM already holds, which keeps effort low and impact high.
4. **Visibility prevents loss.** In agency recruiting, an unnoticed candidate is a lost placement. Surfacing score and idle time at a glance protects revenue.

<hr>

## Methodology and Scope

* Findings are based on hands on testing in a Recruit CRM trial workspace, including a live AI Sourcing query used to validate the experience limit weakness.
* Mockups are annotated screenshots intended to communicate placement and intent, not final designs.
* Effort estimates are directional and would be validated with engineering before roadmap commitment.

<hr>

## About the Author

**Tanesh Khandal** is a product focused analyst with an interest in recruiting technology, workflow design, and AI powered tooling. This work reflects a customer first approach: start from the recruiter's daily friction, define measurable outcomes, and sequence solutions by impact and effort.

<hr>

<div align="center">

*This repository is an independent product analysis created for evaluation and learning purposes. Recruit CRM and all related names are the property of their respective owners.*

</div>
