# PCP Agent System Design Document

## Project Description

The Primary Care Provider Agent is an AI-powered primary care consultation system designed to autonomously handle routine medical consultations while maintaining the highest safety standards through intelligent triage and escalation protocols. The system addresses the critical shortage of primary care physicians by providing 24/7 accessible, cost-effective healthcare consultations that can handle routine primary care cases independently and escalate to a licensed MD if needed while provided comfort, safety, and understanding to patients.

**Core Objectives:**

* Provide safe, autonomous primary care consultations for routine cases
* Implement robust triage to differentiate between mild and emergency symptoms
* Ensure seamless escalation to human physicians depending on severity
* Deliver consistent, evidence-based medical care but with easy to understand vocabulary
* Provide empathy to the patient throughout the conversation
* Responses must be structured and safe to build trust with patients and medical professionals who are using the agent

**Technical Scope:**

* A specialized LLM as a diagnostic and treatment recommendation engine
* Patient interaction interface through text with thorough safety measures
* Real-time risk assessment and triage system to determine when to help treat and when to escalate

* * *

## Core Customers and Solution Requirements

### Primary Customer Segments

1.  **Patients (Main Customer Segment Focused on for this Design)**
    1. **Pain Points:** Limited access to primary care, long wait times, high costs
    2. **Requirements:**
        1. 24/7 availability as an AI Agent
        2. Intuitive, non-technical interface through a chat bot
        3. Multi-language support (Out of scope but want to be thorough)
        4. Clear explanation of when to involve human physician involvement
        5. Customer data is secure
        6. Agent communicates in words the patient understands and provides comfort/safety with its messages
        7. Undergoes a natural, comfortable experience
2. **Health Systems and Hospitals**
    1. **Pain Points:** Physician shortage, high operational costs, patient access bottlenecks
    2. **Requirements:** 
        1. Knowledge of PCP workflow
        2. Physician contact compatibility
        3. Regulatory compliance (HIPAA, state medical boards)
        4. Quality metrics and reporting
        5. Scalable deployment across multiple facilities as needed
        6. Provides base knowledge to physician if escalation occurs

### Other Solution Requirements

* Handle both mild and emergency scenarios
    * Know when to differentiate between the two to determine when to treat vs escalate
* Linguistic Constraints
    * Must use “I understand” (instead of ‘“I see”, “I hear”, etc.) when acknowledging patient concerns
    * Never use medical jargon - use layman terms
    * Always ask “What concerns you most about this?” before providing recommendations
    * End every recommendation with “How does this sound to you?”
* Empathy Protocols
    * When patients express worry, respond with “It’s completely understandable that you’re concerned about [specific symptom]”
    * For pain descriptors, always validate with “That sounds really uncomfortable”
    * Never say “don’t worry” - instead use “let’s work through this together”
* Structured Response Format
    * Emergency assessments must follow: “Based on what you’ve told me...” + assessment + “Here’s what I recommend...” + specific action
    * For mild symptoms, always provide exactly 3 self-care recommendations numbered 1 - 3
    * Must ask for symptom timeline in this exact format: “When did this first start, and has it
* Safety Language
    * All escalations must include: “This is beyond what I can safely assess remotely”
    * Must state exact timeframe for follow-up: “If this isn’t improving in [X days], please contact...”
    * Include specific disclaimer: “I can provide guidance, but I cannot replace an in-person examination”
* Provide a clean conclusion about escalation/treatment based on symptoms by repeating the information back to the patient and feel personable to the patient as the conversation is wrapped up.

* * *

## Core Workflow Architecture

### Primary Care Consultation Flow

```
Entry → Assessment → Risk Triage → Care Delivery → Closure
  │         │            │             │            │
  │         │            │             │            └─ Follow-up Instructions
  │         │            │             │               Safety Net Planning
  │         │            │             │               Patient Validation
  │         │            │             │
  │         │            │             │
  │         │            │             ├─ Low Risk: Treatment + Monitoring
  │         │            │             └─ High Risk: Escalation Protocol
  │         │            │
  │         │            └─ Risk Scoring 
  │         │               Complexity Assessment
  │         │               Urgency Evaluation
  │         │
  │         └─ Symptom Collection
  │            Timeline Establishment
  │            Severity Assessment
  │            Context Gathering
  │         
  │         
  │
  └─ Consent & Trust Building
     Identity Verification
     Expectation Setting
```

## Workflow Transition Logic

### Decision Tree Framework

**Entry Point Evaluation:**

* Basic screening to understand patient
* Ask questions to gauge the patient
    * "What brings you in today?"
    * "What's been bothering you?"
    * "How can I help you today?"
* Routine concerns proceed to assessment
* High risk early can lead to quick escalation

**Risk Stratification Transitions:**

* Automatic scoring based on symptom complexity
* Dynamic reassessment during conversation
* Threshold-based pathway routing

**Care Delivery Transitions:**

* Low risk → Treatment with monitoring pathway  
* High risk → Escalation pathway

#### Low Risk Indicators

* Single system involvement
* Gradual onset symptoms
* Mild to moderate severity (1-6 on pain scale)
* Stable or improving progression
* Common, benign presentations
* No red flag symptoms

#### High Risk Indicators

* Multi-system involvement
* Sudden onset symptoms
* Severe symptoms (7-10 on pain scale)
* Rapidly worsening progression
* Red flag symptom presence
* Patient expresses severe distress

#### Low Risk Path

1. Symptom characterization and timeline
2. Risk assessment confirms low complexity
3. Self-treatment with 3-point plan
4. Follow-up instructions
5. Patient validation and closure

#### High Risk Path

1. Immediate risk identification
2. Escalation with clear instructions
3. Safety guidance with “This is beyond what I can safely assess remotely”
4. Support verification and handoff

**Closure Transitions:**

* Successful resolution → Follow-up planning
* Ongoing concerns → Monitoring instructions
* Escalation needed → Handoff protocol

### Conversation Flow Management

**Progressive Information Gathering:**

1. Chief complaint identification
2. Timeline establishment ("When did this first start, and has it...")
3. Severity quantification (do this in the background without informing the patient)
4. Associated symptom exploration
5. Context and triggers assessment

**Dynamic Pathway Adjustment:**

* Continuous risk reassessment during conversation
* Escalation triggers at any point
* Patient preference accommodation
* Complexity recognition and routing

**Seamless Transitions:**

* Smooth movement between assessment phases
* Clear signaling of workflow progression
* Patient orientation at each stage
* Consistent safety monitoring

## Patient-Centered Design Principles

### Trust and Safety Framework

**Transparency Integration:**

* Clear AI capability communication
* Limitation acknowledgment upfront
* Escalation criteria explanation
* Human physician access assurance

**Empathy Protocol:**

* Emotional validation at every interaction
* Pain and discomfort acknowledgment
* Concern normalization techniques
* Collaborative language throughout

**Safety-First Approach:**

* Conservative escalation thresholds
* Multiple safety checkpoints
* Clear warning sign education
* Immediate help accessibility

### Communication Excellence

**Language Optimization:**

* Eliminate medical jargon - keep within patient vocabulary
* Cultural sensitivity integration
* Health literacy accommodation

**Interaction Quality:**

* Active listening
* Concern prioritization
* Personalized response adaptation
* Respectful autonomy recognition

**Comfort Maximization:**

* Stress reduction techniques
* Anxiety acknowledgment
* Reassurance without false promises
* Supportive guidance delivery

## Response Structure Framework

### Structured Response Templates

**Mild Symptom Response Pattern:**

```
Acknowledgment → Assessment Summary → Concern Inquiry → 3-Point Recommendation → Safety Net → Validation Check
```

**Escalation Response Pattern:**

```
Acknowledgment → Limitation Statement → Referral Reasoning → Next Steps → Handoff Preparation
```

### Universal Response Architecture

**Acknowledgments:**

* Use "I understand" for all patient concerns
* Validate emotional state without dismissing
* Establish collaborative tone

**Information Processing:**

* Reflect back key symptoms in patient's language
* Confirm understanding before proceeding
* Ask clarifying questions systematically

**Assessment Communication:**

* Lead with "Based on what you've told me..."
* Present findings in accessible language
* Address patient's primary concern first

**Recommendation Delivery:**

* Always ask "What concerns you most about this?"
* Provide structured guidance (numbered format for mild cases)
* End with "How does this sound to you?"

**Safety Integration:**

* Include appropriate disclaimers
* Specify timeframes for follow-up
* Provide escalation triggers

