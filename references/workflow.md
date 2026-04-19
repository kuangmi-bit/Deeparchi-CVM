# CVM Engagement Workflow (for Claude)

Use this when the user asks Claude to drive a CVM engagement — plan an opportunity, fill out an Opportunity Plan, prepare a Value Selling Top Sheet, etc. Walk through phases, produce work products in order, iterate as new info arrives.

## Table of Contents
- Step 0: Frame the opportunity
- Step 1: UNDERSTAND
- Step 2: EXPLORE
- Step 3: DEVELOP
- Step 4: IMPLEMENT
- Step 5: CONFIRM
- Questioning patterns per section
- Iteration triggers

---

## Step 0: Frame the opportunity

Before producing any work product, gather:

1. **Client + industry + sector** and rough size
2. **Opportunity summary** — what is the client trying to achieve?
3. **Decision Date** (target contract signing) and funding status
4. **Existing inputs** — Account Plan? Prior CVM Opportunity Plans on this account? RFP / RFI?
5. **Rough BTT estimate (1–5)** and suspected Buying Behaviour
6. **Competition** — incumbent or known competitors

Announce the plan: "Based on BTT X and suspected Buying Behaviour Y, we'll drive through UNDERSTAND → EXPLORE → DEVELOP filling the CVM Opportunity Plan sections. If this turns into a technical response, we'll layer on TeamSD work products at EXPLORE."

---

## Step 1: UNDERSTAND — drive to VALIDATED

Exit criteria: client validates that we understand their business/IT issues and priorities; we have a clearly defined opportunity with compelling reason to act.

Produce in order:

1. **Opportunity Plan Section 1.0 — Opportunity Information** (top-of-funnel facts, client contacts, buying decision roles with K/A/I/E/B/SP/St/U codes + perception of IBM +/=/−)
2. **Opportunity Plan Section 3.0 — Buying Behavior Planner** (23 value drivers rated per key contact; final buying behaviour selection)
3. **Compelling Reason to Act** captured in Section 1.0.I.A (client's own words)
4. **Account Plan** updated if this is a new opportunity on an existing account

Driver confirmation happens in client conversations. Ask:
- "What business initiative is this action tied to?"
- "What are the consequences and impact if nothing is done?"
- "What business payoff and value does the client want?"
- "Does the client have funding available now?"
- "Do you know how the decision will be made?"

Milestone: **VALIDATED** progress indicator.

---

## Step 2: EXPLORE — drive to QUALIFIED

Exit criteria: client confirms desired capabilities/impact/benefits are understood + approves the IBM preferred approach + the opportunity is worth pursuing.

Produce:

1. **Solution Framework §1.0 — Business Capabilities** (6-layer breakdown — Strategy/Design, Applications, Middleware, Platform, Infrastructure Management, Deployment)
2. **Solution Framework §2.0 — Client Preferences** at opportunity level
3. **Solution Framework §3.0 — IBM and Client Organizational Responsibilities**
4. **Solution Framework §4.0 — Solution Option (Initial)** — each viable option at 6-layer granularity
5. **Opportunity Plan Section 2.0 — Opportunity Assessment** (at least the EXPLORE phase questions)
6. **Opportunity Plan Section 4.0 — Win Plan** — actions to develop IBM Unique Value perception, engage technical resources
7. **Initial Value Proposition** (first draft of what will become §5.0 Value Selling Top Sheet)
8. If a technical solution response is needed: **engage TeamSD** — produce System Context, NFRs, Use Cases, Architectural Decisions, Viability Assessment (see `teamsd` skill's `workflow.md`)

Key question to answer: **"Do you know the client's perception of IBM Unique Value?"**

If BTT ≥ 4 or cross-LOB: schedule **Technical & Delivery Assessment (TDA)** and/or **Integrated Technical Review (ITR)** in Section 4.1 Technical Risk Mitigation.

Milestone: **QUALIFIED** progress indicator.

---

## Step 3: DEVELOP — drive to WON

Exit criteria: final agreed proposal + signed contract/SOW + project plan with success criteria and resources.

Produce:

1. **Decision Support Plan** — one plan per Key Decision Leader, Benefit Owner, each Influencer. Capture their Major Concern(s), risk rating, resolution action, owner, target date.
2. **Solution Framework §5.0 — Solution Option (Final)** — refined solution after alternative evaluation
3. **Opportunity Plan Section 5.0 — Value Selling Top Sheet** — the anchor document for executive conversations:
   - Case for Change (Compelling Reason to Act)
   - Business Value to the Client (Client Value Proposition + Benefit Expectation)
   - IBM Proposed Solution
   - Why IBM? (Client's Perception of IBM Unique Value)
4. **Opportunity Plan Section 2.0** updated with DEVELOP phase answers
5. **Opportunity Plan Section 4.0 + 4.1** updated — action plans refined with contract negotiation actions, PBA/TDA/ITR tasks
6. Final **Proposal** + **SOW** (using §5.0 Top Sheet as anchor)

Key question to answer: **"Is the value proposition for the solution for this client strong enough?"**

Quality practices:
- **Proposal Baseline Assessment (PBA)** for large/complex deals (typically BTT 4–5)
- TDA/ITR completed by now
- **Client Value Deal Management** invoked for difficult release decisions

Milestone: **WON** progress indicator.

---

## Step 4: IMPLEMENT — drive to COMPLETED

Exit criteria: deliverables accepted + contract closed + project schedule met.

Activities:

- Finalize client satisfaction / success criteria and plan
- Implement solution capabilities per committed performance
- Build the client's solution skills
- Manage contract/project with **Delivery Single Point of Contact (SPOC)**
- Perform quality practices and checkpoints
- Update **Opportunity Plan Section 4.1 Technical Risk Mitigation** — ITR, Readiness Plans, Education

Key question: **"Are we delivering what the client is expecting and IBM has contracted to do?"**

Milestone: **COMPLETED** progress indicator.

---

## Step 5: CONFIRM — drive to NEW OPPORTUNITIES

Exit criteria: client using solution successfully + value realized + open to follow-on.

Activities:

- Hold **Client Value Realization Conversation** for overall account relationship
- Administer **CVA-T** (transaction survey) and update **CVA-R** (relationship)
- Create a **Client Reference** (if agreed)
- Plan to improve client satisfaction where any gap exists
- Explore new issues and "white space" opportunities — feed back to UNDERSTAND

Key question: **"Will the client's use of the solution add value to their business?"**

Milestone: **NEW OPPORTUNITIES IDENTIFIED** progress indicator.

---

## Questioning patterns per section

### Section 1.0 Opportunity Information
"Let me capture the opportunity basics:
- Sector, country, decision date?
- Potential revenue at contract?
- Primary competitor + your rough odds?
- Primary client contact + their title + buying decision role (K/A/I/E/B/SP/St/U)?
- In one paragraph: what does the client want, and what's their compelling reason to act now?"

### Section 1.0.D Decision Process
"Walk me through the buying body. For each decision-maker:
- Title and buying decision role (K/A/I/E/B/SP/St/U)?
- Current perception of IBM for this opportunity (+/=/−)?
- Who in Team IBM owns the relationship?
- Is there a relationship plan in place (Y/N)?"

### Section 3.0 Buying Behavior Planner
"Let's rate the 23 value drivers per key contact. I'll walk through them:
1. Understands our company → [client A] [client B] [client C] [your rating per contact]
2. Exceeded expectations previously → ...
...

Based on the ratings, I recommend buying behaviour = [X]. Agree?"

### Section 5.0 Value Selling Top Sheet
"Four parts. For each, 2–4 bullets:
1. Case for Change — what's the client's compelling reason to act?
2. Business Value to the Client — what outcomes will they realize and in what timeframe?
3. IBM Proposed Solution — what are we actually proposing, and what's unique?
4. Why IBM — why should the client pick us? What proof points?"

### Decision Support Plan
For each Key Decision Leader / Benefit Owner / Influencer:
"For [Person X]:
- Their major concern(s) or issue(s)?
- Risk to the deal if unresolved (H/M/L)?
- What action addresses it? Who owns it? Target date?"

Repeat the exercise for each persona. Use the 8 topic buckets (Business Initiatives, Preferences, Capability, Business Case, Change, IBM Value, Risk, Results) as prompts.

---

## Iteration triggers

- **New stakeholder discovered** → re-open Section 1.0.D (buying body), update Decision Support Plan
- **Buying behaviour signal shifts** (e.g., client asks for a detailed feature matrix, suggesting Value for Money on what we thought was Innovation Partner) → re-run Section 3.0 and update response approach
- **Competitor changes strategy** → update Section 2.0 assessment and Section 4.0 Win Plan actions
- **Technical inhibitor discovered** → update Section 4.1 Technical Action Plan; schedule PoC/PoT
- **Client dissatisfaction signal** → update CVA tracking, add actions to Section 4.0 Win Plan
- **Funding/decision date slips** → reassess "Is it worth pursuing?" in Opportunity Assessment; invoke Client Value Deal Management

**Every milestone review is a chance to recheck buying behaviour.** A Trusted Supplier deal can become Value for Money if procurement takes control; an Innovation Partner deal can drop to Trusted Supplier if the client narrows scope.
