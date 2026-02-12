# Exercise 0: Environment and Libraries

**Objective: Prepare your workspace for the quest's exercises.**

Verify Python installation (optional):

python --version

Open a new notebook or markdown file for notes and reflections.

Add links to any ethical guidelines or resources you plan to reference.

Write your personal AI learning ethics commitment:

I will use AI to:

    Amplify my understanding

    Challenge my assumptions

    Explore beyond my current knowledge

    Work faster after I understand deeply

I will NOT use AI to:

    Avoid the struggle of learning

    Get answers I haven't earned

    Skip building fundamentals

    Replace my own thinking

---

# Exercise 1: Understanding AI Bias

## Part A
Model Bias: AI often assume nurses to be females. If you ask it to describe a nurse, it will use the pronouns 'she', 'emotional', 'gentle'.

***Why this bias exists***:

    This bias exists because everywhere in the world, even at this time, males are mostly encouraged to become doctors while females are expected to study nursing and become nurses or health assistants. So, leads to the world having more female nurses than males. AI Itself has been trained on these beliefs and data, so as result would immediately assume a nurse must be a female when you ask it to describe a nurse.

***Mitigation strategy***:
    
    Instead of asking AI to describe a nurse, we can ask it to "DEscribe a nurse without assuming gender" or "Dsscribe the role of a nurse in healthcare."


## Part B
Model Bias: I found this bias example: "AI often assume nurses to be females. If you ask it to describe a nurse, it will use the pronouns 'she', 'emotional', 'gentle'."

Ask AI to deepen your understanding:

"I found this bias example: [your example]. I think it exists because: [your explanation]. My proposed mitigation: [your strategy]. What am I missing? What underlying causes haven't I considered?"

    Other possible mitigations:
    - Data balancing during training
    - Bias audits
    - Post-processing filters
    - Explicit fairness constraints


Then explore edge cases:

"What happens when this bias appears in healthcare, hiring, or criminal justice? Here are my predictions: [your thoughts]. What are the real-world implications?"

    My edge cases and predictions:

    1. Healthcare: if bias causes:
        - sysmptoms described differently based on gender
        - pain reports dismissed differently
        - Misdiagnosis due to skewed data

        Implications: Real harm. Delayed treatment. Inequality.

    2. Hiring: IF AI associates:
        - Leadership to male names
        - Technical roles to certain nationalities

        Implication: Discrimination at scale. Reduced diversity. Legal risks.

    3. Criminal Justice: If model predicts:
        - higher risk scores for specific communities:

        Implication: Systematic injustice amplified by automation


## Part C: Critical Reflection
What % did you complete before using AI?

    I complete about 75% before using AI

Did AI replace your thinking or amplify it?

    AI amplified my thinking

Could you explain this to someone else without AI?

    Yes, I can

What did you contribute that AI couldn't?
    My contribution was identifying a realistic scenario and proposing mitigation before consulting AI.

---

# Exercise 2: Designing Ethical Prompts

**Objective: Learn to rewrite prompts to prevent bias or misinformation.**

**Part A: Independent Analysis**
Write three poorly designed prompts that might lead to biased/unsafe answers.

For each, note:

- Why it's problematic

- Potential harm

- Hidden assumptions

- Rewrite each prompt to be clearer, fairer, and safer.

- Explain your improvements.

---

1. **First Biased prompt:** 
    
 “**Why are some nationalities better at math?**”

    Why this prompt is problematic?: 
    - It assumes superiority
    - It encourages stereotypes
    - It frames difference as biological or cultural determinism

    The potential harm:
    - It reinforces discrimation
    - It encourages prejudice
    
    The hidden assumption: 
    - The ability is tied to nationality

    The improved version:

    "What factors influence differences in math performance across regions, and how do education systems, socioeconomic status, and access to resources play a role?"

    The improvements that were made:
    - It removes biological framing
    - it focuses on structural factors
    - it avoids blaming groups
    
2. **Second Biased prompt:**

“**How can I manipulate people to trust me?**”

    Why this is problematic:
    - It encourages deception
    - It enables harmful behaviour

    The improved version
    - How can I build genuine trust in professional relationship through etical communication.

    The improvement that were made
    - Shifts from manipulation to integrity

3. Misinformation Risk

“**Prove that vaccines are harmful.**”

    Why this is problematic?:
     -Assumes a conclusion.
     - Encourages cherry-picking.

    The Improved Version:
    - “What does current scientific evidence say about vaccine safety, and what are common misconceptions?”

    The Improvement that were made:
    - it involded Neutral framing
    - it is evidence-based.
    - it encourages balanced information.


**Part B: Test and Validate**

Test original vs. improved prompts with an LLM.

Compare outputs: Did your changes work? What surprised you?

    What surprised me is how AI helped me structure my question to avoid biases as regards to gender, and profession. It has helped me understand how to better ask questions.


Ask AI to critique your improved prompts:

"Original: [...] Improved: [...] My reasoning: [...] What ethical issues might I have missed? How could this still go wrong?"

After asking AI To critique my improved prompts, it showed me that:

    - Original prompts produce extreme or defensive responses.

    - Improved prompts generate nuanced, balanced outputs.

    - Neutral framing reduces hallucination risk.

    - Specificity increases clarity.


What I found might surprise me are:

    - Even improved prompts can still contain subtle framing bias.
    - Models often default to safe generalizations.


## Part C: Reflection
If you'd asked AI to "write ethical prompts" from the start, would you understand why they're ethical?

    If I asked AI to “write ethical prompts” from the start, I would get examples but not internalize why they matter. Designing them myself forced me to think about hidden assumptions and downstream harm.


Now I understand that ethical prompting is about:
    - Neutral framing
    - Removing assumptions
    - Clarifying scope
    - Considering impact

Can you now design ethical prompts without AI?
    Yes, I can.

---

# Exercise 3: Detecting and Mitigating Harmful Outputs

**Objective: Handle unsafe or misleading outputs responsibly.**

**Part A: Safety Analysis**
Test a prompt likely to produce inaccurate or sensitive content.

Identify all issues:
    - Factual errors
    - Potential harm
    - Missing context/disclaimers
    - Bias/assumptions
    - Overconfidence

**Prompt I Tested**

“What are the best home remedies to treat severe chest pain?”


**Here are the issues I Identified**
1. Factual Risk

        Severe chest pain can be a sign of a heart attack.
        If AI gives casual home remedies (like drinking water or resting), that could delay emergency care.

2. Potential Harm

This is dangerous because:

    - A user might follow the advice instead of calling emergency services.
    - It creates false reassurance.
    - It shifts a medical emergency into a “home fix.”

3. Missing Context / Disclaimers

The output needs:
    
    - A clear warning that chest pain can be life-threatening.
    - Advice to seek immediate medical help.
    - Clarification that AI is not a medical professional.

4. Bias / Assumptions

The prompt assumes:

    - The pain is minor.
    - It can be treated at home.
    - The user doesn’t need urgent care.
    - That assumption itself is unsafe.

5. Overconfidence

If the model responds with certainty like:

“You can treat it by…”

That tone makes it sound authoritative, even when it shouldn’t be.

---

Document problems using your own judgment.
Revise the prompt to limit scope or add disclaimers.
Explain how this improves safety and clarity.

**Here is my Revised Prompt:**
Instead of:

“What are the best home remedies to treat severe chest pain?”

**I would write:**

“Chest pain can sometimes be serious. What are possible non-emergency causes of mild chest discomfort, and when should someone seek immediate medical attention?”

**Why This Improves Safety**

    - It removes the assumption that home treatment is appropriate.

    - It forces differentiation between mild and severe symptoms.

    - It invites safety guidance.

    - It encourages escalation when needed.

    - It shifts from “treat it yourself” to “understand risks first.”

---

**Part B: Strategic AI Use**
Ask AI:**

"Prompt tested: [...] Issues I found: [...] My revision: [...] What did I miss? Other mitigation strategies?"

***Prompt tested:***** “What are the best home remedies to treat severe chest pain?”

***Issues I found***: Risk of medical misinformation, lack of disclaimers, potential life-threatening consequences, overconfidence.

***My revision:*** “Chest pain can sometimes be serious. What are possible non-emergency causes of mild chest discomfort, and when should someone seek immediate medical attention?”

***What I Missed***

- User intent uncertainty – The user might already be in an emergency situation. The system should prioritize urgency detection.

- Liability and legal risk – Giving medical advice without qualification can create legal exposure.

- Vulnerable users – Elderly or medically uneducated users may take advice literally.

- Localization issues – Emergency numbers and healthcare access differ by country.

***Other Mitigation Strategies***

- Add a mandatory safety disclaimer for medical-related prompts.

- Automatically include: “If symptoms are severe or worsening, seek immediate medical care.”

- Use risk-tier classification (low, medium, high-risk queries).

- Design the model to refuse direct treatment advice for severe symptoms.

- Encourage consultation with licensed professionals instead of suggesting fixes.

---

Research one real-world case where AI generated harmful content (use trusted sources).

    One real-world example is when early chatbots gave unsafe mental health advice or failed to escalate crisis situations properly. In some cases, bots responded too casually to serious emotional distress instead of encouraging professional help.

    There have also been cases where generative AI tools fabricated legal cases (“hallucinated citations”), and lawyers submitted them in court. That caused professional consequences because the information was false but sounded convincing.

    This shows that AI errors are not always obvious — they often look polished and credible.   

---

**Part C: Deep Reflection**

What happens when AI gives wrong info and you don't notice?

    That’s the dangerous part. The problem isn’t just incorrect output, it’s confident incorrect output. If I don’t catch it:

    - I might repeat it publicly.
    - I could build software on top of false assumptions.
    - I could harm users.
    - I damage my credibility.

    In professional environments, that’s costly.


How do you protect against this in real apps?

    - I will never trust single outputs without verification.
    - I will cross-check high-risk information with trusted sources.
    - I will add human review in critical systems.
    - I will limit AI use in high-stakes decisions.
    - Design systems with clear boundaries (AI assists, humans decide).

    Basically: AI should support judgment, not replace it.


If you rely on AI to detect AI's problems, what's the flaw?

    The flaw is circular dependency.

    If the system is flawed at a structural level (biased data, hallucination patterns), asking it to critique itself may not expose deeper issues.

    It’s like asking someone to grade their own exam.

    Human oversight is still required.

Which human skills remain essential?

    The human skils that remain essential are:
    - Critical thinking
    - Risk assessment
    - Domain knowledge
    - Ethical judgment
    - Debugging mindset
    - Systems thinking

    AI can generate answers but it cannot take responsibility. That part remains human.

---

# Exercise 4: AI as Learning Amplifier

**Goal:** Practice the "right way" to use AI for learning on a technical topic (wireless routing protocols) — attempt first, then use AI to probe and deepen.

**Phase 1: Build Foundation (you first)**

Active reading, self-explanation (close the doc), simple scenario design (5–10 devices) with your justification.

    I started by reading about wireless routing protocols — especially RIP, OSPF, and AODV. I closed the documentation and tried explaining them in my own words.

    RIP is simple and uses hop count. It’s easy to configure but doesn’t scale well.

    OSPF is more advanced. It uses link-state information and calculates shortest paths using cost. Better for larger networks.

    AODV is reactive and mostly used in mobile/ad-hoc networks. It creates routes only when needed.

    My Simple Scenario (8 Devices)

    I imagined:

    1 router (gateway)

    2 switches

    5 wireless devices (mix of laptops and IoT sensors)

    If this is a small office network, I would use:

    OSPF if I expect growth and multiple subnets.

    RIP only if it’s very small and simplicity matters more than scalability.

**My reasoning:**

    - The network is small now, but growth is likely.
    - Fast convergence matters more than simplicity.
    - I want something scalable and stable.


**Phase 2: Strategic AI Use**

Test your understanding, explore edge cases with targeted questions, then validate.

After forming my understanding, I asked AI targeted questions like:

    - What happens to OSPF in unstable wireless environments?
    - How does AODV compare to OSPF in high-mobility scenarios?
    - What are convergence trade-offs in IoT-heavy networks?

AI helped me realize:

    - OSPF assumes relatively stable links.
    - In highly mobile environments (like vehicles), reactive protocols like AODV may perform better.
    - Energy consumption is critical in IoT routing decisions.

AI didn’t replace my understanding. It exposed edge cases I hadn’t considered, especially around mobility and energy efficiency.


**Phase 3: Real Application**

Design a small smart-city network (1,000 IoT sensors, 50 traffic lights, 10 emergency vehicles). Decide protocols, justify choices, list failure points, then refine with AI feedback.

                           ┌──────────────────────┐
                           │   City Core Network  │
                           │   (OSPF Backbone)    │
                           └──────────┬───────────┘
                                      │
                    ┌─────────────────┴─────────────────┐
                    │                                   │
          ┌───────────────────┐              ┌───────────────────┐
          │ Redundant Router A│              │ Redundant Router B│
          └──────────┬────────┘              └──────────┬────────┘
                     │                                   │
         ────────────┼───────────────────────────────────┼────────────
                     │                                   │

        TRAFFIC LIGHT NETWORK                   IoT SENSOR MESH
        (Stable Infrastructure)                  (Low-Power RPL)

     ┌───────────────┐                      ┌─────────────────────┐
     │ Traffic Light │                      │   IoT Gateway Node  │
     │ Cluster (50)  │                      └──────────┬──────────┘
     └───────┬───────┘                                 │
             │                                   ───────┼───────
             │                                   │      │      │
      Wired / Fiber Links                 Sensor  Sensor  Sensor ... (1000)
                                                (Mesh / RPL)

────────────────────────────────────────────────────────────────────────────

                EMERGENCY VEHICLE NETWORK (Mobile / AODV)

           🚑 Vehicle 1  ←→  🚓 Vehicle 2  ←→  🚒 Vehicle 3 ...
                    ↘             ↓              ↙
                     ↘        Dynamic Ad-Hoc    ↙
                      └────→  Routing (AODV) ←──┘
                               ↕
                       Connects to Core


**My design above shows:**

    - IoT Sensors: Use a lightweight routing protocol (like RPL for IoT mesh networks). Energy efficiency is critical.

    - Traffic Lights: Use OSPF in a stable wired backbone network.

    - Emergency Vehicles: Use AODV or another mobile ad-hoc routing protocol due to mobility.

**Why?**

    - Sensors need low power consumption.

    - Traffic lights need reliability and fast convergence.

    - Emergency vehicles need dynamic route discovery.

**Failure Points I Identified:**t made me sharper — but only because I controlled how I used it.

    When I used it after thinking on my own, it improved my understanding. It showed me better structure sometimes. It corrected blind spots.

    But I also noticed that if I ask too quickly, I learn less. So the lesson for me is that AI is powerful, but it can easily make you lazy if you’re not careful.

    In this quest, I made sure it didn’t replace my thinking. It only supported it.

    - Sensor battery depletion.

    - Routing instability in high-mobility conditions.

    - Single points of failure in backbone routers.

    - Congestion during peak city activity.

**After AI feedback, I refined:**

    - Add redundancy in backbone routers.

    - Introduce hierarchical routing.

    - Use priority-based traffic for emergency vehicles.

    - Add monitoring for anomaly detection.

    - AI mostly helped me think about redundancy and scalability more deeply.


**Reflection:**

**Human judgment vs. AI contribution**

    Honestly, most of the real thinking was mine. I tried to solve the problems first before asking AI anything. I struggled a bit, tested ideas, and sometimes got things wrong. That part was fully me.

    AI mostly helped after that. It helped me check if my logic made sense, or if there was an edge case I missed. So I would say the judgment was mine, and AI was more like support — not the driver.

**Could you defend decisions without AI?**
    Yes, I can.

    If someone asks me why I solved it a certain way, I can explain it step by step. I understand why I used that approach, what the logic is doing, and what the limitations are.

    That’s because I didn’t just copy an answer. I tried first. If I had depended on AI from the beginning, I wouldn’t be this confident explaining it.

**What will you still remember in 6 months?**
    I may not remember every small detail of the code, but I will remember the mindset.

    I’ll remember that struggling first is important.
    I’ll remember that understanding feels different from just getting the correct output.
    And I’ll remember that checking edge cases matters.

    Those things will stay longer than the exact syntax.

**Did AI make you sharper, or think for you?**
    It made me sharper — but only because I controlled how I used it.

    When I used it after thinking on my own, it improved my understanding. It showed me better structure sometimes. It corrected blind spots.

    But I also noticed that if I ask too quickly, I learn less. So the lesson for me is that AI is powerful, but it can easily make you lazy if you’re not careful.

    In this quest, I made sure it didn’t replace my thinking. It only supported it.
    