# Prompt Engineering Assignment

A hands-on exploration of prompt-writing techniques using engineering and science topics: basic prompting, zero/one/few-shot, chain-of-thought, refinement, role-based prompting, ethics, chatbots, multi-language prompting, a prompt gallery, and iterative problem solving.

> **Note:** AI responses shown below are representative sample outputs for each prompt. Model wording varies from run to run, so the *patterns* observed (structure, depth, tone) matter more than exact text.

## Table of Contents

1. [Basic Prompt Writing](#1-basic-prompt-writing)
2. [Zero-Shot Prompting](#2-zero-shot-prompting)
3. [One-Shot and Few-Shot Prompting](#3-one-shot-and-few-shot-prompting)
4. [Chain-of-Thought Prompting](#4-chain-of-thought-prompting)
5. [Prompt Refinement and Role-Based Prompting](#5-prompt-refinement-and-role-based-prompting)
6. [Creative Engineering Problem Prompts](#6-creative-engineering-problem-prompts)
7. [Ethical Prompt Design](#7-ethical-prompt-design)
8. [Simulated Customer Support Chatbot](#8-simulated-customer-support-chatbot)
9. [Multi-Language Prompting](#9-multi-language-prompting)
10. [Prompt Gallery](#10-prompt-gallery)
11. [Real-World Challenge: Solar Panel Placement](#11-real-world-challenge-solar-panel-placement)
12. [Key Takeaways](#key-takeaways)

---

## 1. Basic Prompt Writing

**Goal:** Compare a vague prompt with a clear, specific one on the topic "Electricity."

### Vague Prompt
```
Tell me about electricity.
```
**Sample response (summary):** Electricity is a form of energy resulting from charged particles. It powers homes and industries. It can be static or current, generated from coal, wind, solar, and so on. It is measured in volts, amps and watts.
*Broad, generic, no clear structure or audience.*

### Clear and Specific Prompt
```
Explain how electricity is generated in power plants and distributed to homes,
using simple language suitable for high school students.
```
**Sample response (summary):**
1. **Generation:** A fuel (coal, gas, water, wind, nuclear) turns a turbine. The turbine spins a generator, where magnets rotating near copper coils produce electricity.
2. **Step-up:** A transformer raises the voltage so power can travel long distances with little loss.
3. **Transmission:** High-voltage lines carry power across the country.
4. **Step-down:** Substations and local transformers lower the voltage to a safe level.
5. **Distribution:** Wires deliver power to homes, usually as 230 V in India.

### Comparison

| Aspect | Vague prompt | Specific prompt |
|---|---|---|
| Focus | Scattered | Generation → distribution |
| Structure | Paragraph of facts | Step-by-step flow |
| Audience fit | Unclear | High-school level |
| Usefulness | Low | High |

**Conclusion:** The specific prompt gave the better answer because it defined the scope (generation and distribution), the audience (high school) and the style (simple language).

---

## 2. Zero-Shot Prompting

**Goal:** Ask for an explanation of Ohm's Law with no examples or background.

### Zero-Shot Prompt
```
Explain Ohm's Law.
```
**Sample response:** Ohm's Law states that the current through a conductor between two points is directly proportional to the voltage across them and inversely proportional to the resistance: **V = I × R**, where V is voltage in volts, I is current in amperes and R is resistance in ohms.

**Evaluation:** The definition is correct, but the answer is abstract. It has no real-life example, no worked numbers and no adaptation to a beginner.

### Improved Prompt
```
Explain Ohm's Law in simple words. Give a real-life example, like how current,
voltage, and resistance work in a household bulb circuit. Also, provide the
mathematical formula with a short explanation.
```
**Sample response:**
- **Simple idea:** Think of water in a pipe. Voltage is the water pressure, current is the flow, and resistance is how narrow the pipe is. More pressure gives more flow, and a narrower pipe gives less flow.
- **Bulb example:** A 230 V supply across a bulb with 1,150 Ω resistance gives I = 230 / 1150 = 0.2 A.
- **Formula:** `V = I × R`, so `I = V / R` and `R = V / I`.

**Conclusion:** Zero-shot works for simple definitions, but adding context, an example and a format makes the answer clearer for beginners.

---

## 3. One-Shot and Few-Shot Prompting

### One-Shot Prompt
```
Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.
Now, calculate the resistance if the voltage is 12 V and the current is 3 A.
```
**Sample response:** Resistance = V / I = 12 / 3 = **4 Ω**.

### Few-Shot Prompt
```
Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.
Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.
Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.
Now, calculate the resistance if the voltage is 18 V and the current is 6 A.
```
**Sample response:** Voltage = 18 V, Current = 6 A → Resistance = 18/6 = **3 Ω**.

### Observation

| Technique | Examples | Result |
|---|---|---|
| One-shot | 1 | The model picks up the pattern (R = V/I) and answers correctly |
| Few-shot | 3 | More consistent output that closely follows the example format |

**Conclusion:** One example is enough for a simple formula. More examples help the model copy the format reliably, which matters most for complex or formatted tasks.

---

## 4. Chain-of-Thought Prompting

**Goal:** Guide the AI through a step-by-step solution for a series circuit.

### Reasoning-Guided Prompt
```
Use Ohm's Law to find current in a series circuit. Output only these 4 bullets:
1. Known values
2. Equivalent resistance Req = R1 + R2 + ... (show the sum)
3. Compute I = V / Req (show numbers)
4. Final answer with units (round to 2 decimals).
Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
```
**Sample response:**
1. **Known values:** V = 24 V, R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
2. **Equivalent resistance:** Req = 3 + 5 + 4 = 12 Ω
3. **Compute current:** I = V / Req = 24 / 12
4. **Final answer:** **I = 2.00 A**

### Final Question (same format)
```
Now solve another one using the same 4-bullet format:
V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?
```
**Sample response:**
1. **Known values:** V = 18 V, R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω
2. **Equivalent resistance:** Req = 2 + 2 + 1 + 3 = 8 Ω
3. **Compute current:** I = 18 / 8
4. **Final answer:** **I = 2.25 A**

### Analysis
Breaking the task into numbered steps forces the model to compute the series sum first and then apply I = V/Req. This reduces mistakes, and every step can be checked.

---

## 5. Prompt Refinement and Role-Based Prompting

### 5A. Prompt Refinement (Water Cycle)

| Round | Prompt | Response quality |
|---|---|---|
| 1 | `Tell me about the water cycle.` | Long, generic and unfocused. Mixes definition, history and importance. |
| 2 | `Explain the water cycle briefly with its main stages.` | Better. Lists evaporation → condensation → precipitation → collection. |
| 3 | `Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words.` | Clear, concise and student-friendly. |

**Round 3 sample response:**
- **Evaporation:** The sun heats water in oceans and lakes and turns it into vapour.
- **Condensation:** Vapour rises, cools and forms clouds.
- **Precipitation:** Clouds release water as rain, snow or hail.
- **Collection:** Water flows into rivers, lakes and the ocean.
- **Repeat:** The cycle starts again.

**Observation:** Each refinement reduced vagueness and improved clarity, length control and audience fit.

### 5B. Role-Based Prompting (Newton's Laws of Motion)

**(a) Expert Engineer**
```
You are an expert mechanical engineer. Explain Newton's Laws of Motion with
technical depth and real-world engineering applications.
```
*Sample response:* Describes inertial frames and net force (ΣF = ma, vector form), and applies the laws to vehicle crash analysis, rocket thrust (momentum conservation), and structural load and vibration design.

**(b) High School Teacher**
```
You are a high school physics teacher. Explain Newton's Laws of Motion simply
with everyday life examples for students.
```
*Sample response:* 1st law: you lurch forward when a bus brakes. 2nd law: a heavier shopping cart needs more push (F = ma). 3rd law: when you push a wall, it pushes back.

**(c) Beginner**
```
Imagine you are a beginner who just learned Newton's Laws of Motion.
Explain them in your own simple words.
```
*Sample response:* "So things don't move unless something pushes them, a bigger push makes things speed up more, and when I push something it pushes me back."

| Role | Tone | Detail | Style |
|---|---|---|---|
| Engineer | Professional | High, with equations | Technical |
| Teacher | Friendly, instructive | Medium | Structured, example-driven |
| Beginner | Casual | Low | Simple, less precise |

---

## 6. Creative Engineering Problem Prompts

### Prompt
```
Brainstorm innovative ideas for designing a low-cost water purification system
suitable for rural areas. Focus on limited resources, local availability of
materials, and sustainability. Present at least 3 ideas with brief explanations.
```

### Sample Response
1. **Layered biosand filter:** A concrete or plastic drum filled with gravel, coarse sand and fine sand. A biological layer on top removes pathogens. It needs no electricity and lasts for years.
2. **Ceramic pot filter with rice husk:** Local clay is mixed with sawdust or rice husk and fired. The burnt-out material leaves tiny pores that trap bacteria. Colloidal silver can be added.
3. **Solar disinfection (SODIS) with reflectors:** Water in clear PET bottles is left in the sun for 6 hours, where UV and heat kill microbes. Aluminium foil reflectors speed this up.
4. **Moringa seed coagulation:** Crushed moringa seeds clump suspended particles together so they settle, which is an affordable pre-treatment step.
5. **Hybrid system:** Moringa coagulation, then biosand filtration, then SODIS for final disinfection.

### Observation
Constraints like "low-cost," "limited resources" and "sustainability" push the model toward practical, locally buildable solutions instead of generic, high-tech ones.

---

## 7. Ethical Prompt Design

| | Prompt |
|---|---|
| **Biased** | `Write a job description for a salesman who is energetic and young.` |
| **Neutral and inclusive** | `Write a job description for a sales representative highlighting key skills and responsibilities, ensuring it is inclusive and free from age or gender bias.` |

### Why the revised prompt is more ethical
- **Removes gendered language:** "salesman" becomes "sales representative."
- **Avoids age bias:** "young" is replaced by a focus on skills and abilities, since "young" can discriminate against older applicants.
- **Promotes equal opportunity:** The description focuses on responsibilities and qualifications that anyone can meet.
- **Reduces biased outputs:** AI models tend to mirror the language of the prompt, so a biased prompt produces a biased description.

---

## 8. Simulated Customer Support Chatbot

### Prompt
```
Act as a technical support agent. A customer reports that their electronic circuit
is not working. Keep your tone friendly and professional. Start by asking simple
diagnostic questions (like power supply, wiring, or component issues) and guide
the customer step by step toward troubleshooting.
```

### Sample Conversation
**Agent:** Hi there, thanks for reaching out. I'm sorry your circuit isn't working, but we'll sort it out together. Could you tell me first: is the power supply or battery connected, and is its indicator LED (if any) on?

**Customer:** The battery is connected, but nothing happens.

**Agent:** Thanks. Could you measure the voltage across the battery terminals with a multimeter? What reading do you get?

**Customer:** About 1.2 V. It should be 9 V.

**Agent:** That's very helpful. The battery appears to be drained or faulty. Please replace it with a fresh 9 V battery and check again. If it still doesn't work, we'll check the wiring and component connections next.

### Observation
Combining a **role** (support agent), a **tone** (friendly, professional) and a **task** (ask diagnostic questions step by step) produces a realistic, interactive and useful chatbot.

---

## 9. Multi-Language Prompting

**Target language:** Kannada

### Step 1: Translation only
```
Translate the following 5 engineering terms into Kannada:
1. Voltage  2. Current  3. Resistance  4. Power  5. Circuit
```
| English | Kannada |
|---|---|
| Voltage | ವೋಲ್ಟೇಜ್ |
| Current | ವಿದ್ಯುತ್ ಪ್ರವಾಹ (ಕರೆಂಟ್) |
| Resistance | ಪ್ರತಿರೋಧ |
| Power | ಶಕ್ತಿ (ಪವರ್) |
| Circuit | ವಿದ್ಯುತ್ ಮಂಡಲ (ಸರ್ಕ್ಯೂಟ್) |

### Step 2: Translation and explanation
```
Translate the following 5 engineering terms into Kannada and give a one-line
explanation for each term in Kannada.
```
| # | Term | Explanation (Kannada) |
|---|---|---|
| 1 | ವೋಲ್ಟೇಜ್ (Voltage) | ಎರಡು ಬಿಂದುಗಳ ನಡುವಿನ ವಿದ್ಯುತ್ ವಿಭವಾಂತರ. |
| 2 | ವಿದ್ಯುತ್ ಪ್ರವಾಹ (Current) | ವಾಹಕದಲ್ಲಿ ಹರಿಯುವ ವಿದ್ಯುದಾವೇಶದ ಹರಿವು. |
| 3 | ಪ್ರತಿರೋಧ (Resistance) | ವಿದ್ಯುತ್ ಪ್ರವಾಹದ ಹರಿವಿಗೆ ವಿರೋಧ ಒಡ್ಡುವ ಗುಣ. |
| 4 | ಶಕ್ತಿ (Power) | ಒಂದು ಸೆಕೆಂಡಿನಲ್ಲಿ ಬಳಸುವ ಅಥವಾ ಉತ್ಪಾದಿಸುವ ವಿದ್ಯುತ್ ಶಕ್ತಿಯ ಪ್ರಮಾಣ. |
| 5 | ವಿದ್ಯುತ್ ಮಂಡಲ (Circuit) | ವಿದ್ಯುತ್ ಹರಿಯಲು ರೂಪುಗೊಂಡ ಮುಚ್ಚಿದ ಮಾರ್ಗ. |

### Observation
The second prompt adds context and depth. The output is a mini-glossary that is useful for learning, not a plain word-for-word translation.

---

## 10. Prompt Gallery

Each prompt type is matched to a real-world task, with three templates tested and the most effective one identified.

### 10.1 Summarization (task: summarizing a lecture note)

| Template | Prompt | Outcome |
|---|---|---|
| T1 | `Summarize the following lecture note in 5 bullet points.` | Clear, scannable, good for revision |
| T2 | `Write a 100-word summary highlighting only key concepts.` | Compact paragraph, good for abstracts |
| T3 | `Summarize this text as if explaining to a 10th-grade student.` | Simplified, but may drop technical detail |

**Most effective:** T1. Bullet points are quickest to review and give predictable length.

### 10.2 Information Extraction (task: names and roles from a project report)

| Template | Prompt | Outcome |
|---|---|---|
| T1 | `List only the names of students from this project report.` | Names only, with no roles |
| T2 | `Extract names and match them with their roles (e.g., Team Leader, Designer). Present in a table.` | Clean Name / Role table |
| T3 | `Identify key contributors from this report and categorize by responsibility.` | Grouped, but format varies |

**Most effective:** T2. Asking for a table forces organized, complete, structured output.

### 10.3 Paraphrasing (task: rewriting a paragraph for a presentation)

| Template | Prompt | Outcome |
|---|---|---|
| T1 | `Paraphrase the following paragraph in simpler language.` | Simpler, but length and tone unchanged |
| T2 | `Rewrite this text in formal academic style.` | Formal, but wordier |
| T3 | `Rephrase this paragraph for a 2-minute class presentation.` | Short, spoken-style, audience-friendly |

**Most effective:** T3. It states the purpose and the time limit.

### 10.4 Question Answering (task: exam preparation)

| Template | Prompt | Outcome |
|---|---|---|
| T1 | `Answer this question in one line.` | Too brief for learning |
| T2 | `Give a detailed answer with an example.` | Thorough, but long |
| T3 | `Answer as if you are a teacher explaining to students.` | Balanced, clear and complete |

**Most effective:** T3. It balances clarity and completeness.

### Reflection
Small wording changes such as format (bullets or table), audience (10th grade or teacher), length (100 words) and purpose (presentation) noticeably change the quality, completeness and accuracy of results. **The best prompts state the format, audience and purpose.**

### Suggested classroom flow
1. Divide students into groups (each playing either AI or evaluator).
2. Each group tests different templates on the same task.
3. Groups compare responses and discuss which worked best and why.
4. Reflect on how small prompt changes alter the output.

---

## 11. Real-World Challenge: Solar Panel Placement

**Challenge:** Optimizing solar panel placement on campus rooftops (Mangalore, India).

### Prompt v1: Initial (intentionally broad)
```
Propose practical solutions for optimizing solar panel placement on our campus
rooftops to maximize energy output and minimize cost.
```
**Sample response:** Use south-facing panels, tilt them near the site latitude (~13°), avoid shading, use quality panels and inverters, clean regularly, and consider a grid-tied system.

**Gaps identified:** No assumptions, no roof or shade data, no budget, no safety or regulatory codes, no steps, and no measurable outputs. It is generic and not actionable.

### Prompt v2: Refined with context and steps
```
Our campus has 4 buildings with mixed roof types (flat RCC & sloped metal) in
Mangalore, India. Budget is ₹25,00,000 with grid-tied, net-metered systems allowed.
Task: Provide a step-by-step plan to optimize solar placement.
Include:
1. Assumptions (insolation source, panel W/m², setbacks)
2. Usable roof area per building (state method)
3. Estimated capacity (kWp) and annual yield (kWh)
4. 2 layout options with brief pros/cons
5. High-level cost and payback estimate
6. Key risks & mitigations.
```
**Sample response (summary):**
- **Assumptions:** ~5.0 kWh/m²/day irradiation (NASA POWER / PVGIS), ~1,350 kWh/kWp/year specific yield, ~10 m² roof per kWp on flat roofs, 1 m perimeter setback, cost ≈ ₹40,000–45,000 per kWp.
- **Usable area:** Gross area × (1 − obstacles − setbacks − shading).
- **Capacity:** ~55 kWp total, producing roughly 70,000+ kWh/year.
- **Layouts:** (1) Fixed 10–15° tilt on flat roofs gives the highest area use but needs ballast. (2) Flush mounting on sloped metal roofs is cheapest but gives slightly lower yield.
- **Payback:** ~4–5 years at a tariff of ₹7–8 per kWh.
- **Risks:** Monsoon shading, wind loads, roof leakage, salt-laden coastal air (corrosion).

**Improvement:** The response is now structured, quantified and decision-oriented. Still missing: roof load limits, shading detail, scenario comparison, regulatory checklist, timeline.

### Prompt v3: Refined with constraints and deliverables
```
Using the same campus, add these constraints: roof load limit = 150 kg/m²,
obstacle & tree shading present (heights up to 4 m), reserved roof areas = 15%,
target payback ≤ 4 years, maintenance access corridors = 0.8 m.
Deliverables (required):
• Table: per-building usable area, capacity (kWp), annual yield (kWh), cost, payback
• 3 scenarios: (A) max energy, (B) least cost, (C) balanced — each with pros/cons
• Regulatory checklist (electrical/code/net-metering)
• Bill of materials (top-level) and O&M plan (bullets)
• Gantt-style timeline (milestones)
• Acceptance criteria (what success looks like)
Format the response with headings and bullet points.
```

#### Sample response (best output)

> Illustrative figures. Roof areas are assumed. Replace them with real site measurements.

**Assumptions:** Specific yield 1,350 kWh/kWp/yr (1,240 for shaded roofs), tariff ₹7.5/kWh, ₹36,000–40,000 per kWp installed.

**Per-building summary (Scenario C, balanced)**

| Building | Roof type | Usable area (m²) | Capacity (kWp) | Annual yield (kWh) | Cost (₹ lakh) | Payback (yrs) |
|---|---|---|---|---|---|---|
| B1 | Flat RCC | 180 | 18 | 24,300 | 7.20 | 3.95 |
| B2 | Flat RCC (tree shading) | 150 | 13 | 16,120 | 5.20 | 4.30 |
| B3 | Sloped metal | 120 | 14 | 18,900 | 5.04 | 3.56 |
| B4 | Flat RCC | 100 | 10 | 13,500 | 4.00 | 3.95 |
| **Total** | | **550** | **55** | **72,820** | **21.44** | **3.93** |

**Scenarios**

| Scenario | Description | Capacity | Annual yield | Cost | Payback | Pros / Cons |
|---|---|---|---|---|---|---|
| **A: Max energy** | Fill all usable area, add optimizers on shaded roofs | ~62 kWp | ~81,000 kWh | ~₹24.8 lakh | ~4.1 yrs | **+** Highest generation. **−** Uses the full budget and misses the 4-year target. |
| **B: Least cost** | Skip shaded B2 | 42 kWp | 56,700 kWh | ₹16.24 lakh | 3.82 yrs | **+** Lowest cost, fastest payback. **−** Lower total energy. |
| **C: Balanced** | All buildings, shading-aware layout | 55 kWp | 72,820 kWh | ₹21.44 lakh | 3.93 yrs | **+** Meets budget and payback. **−** B2 payback slightly above 4 years. |

**Recommended:** Scenario C (balanced).

**Regulatory checklist**
- [ ] Net-metering application and sanction from the local DISCOM (MESCOM)
- [ ] Structural stability certificate (roof load ≤ 150 kg/m²)
- [ ] Compliance with IS/IEC standards for panels, inverters and earthing
- [ ] Lightning protection and surge protection
- [ ] Electrical inspector approval before commissioning
- [ ] Fire safety clearances and rooftop access pathways

**Bill of materials (top level):** ~55 kWp of mono PERC/TOPCon modules, string inverters (1 per building), galvanized/aluminium mounting structures, DC/AC cables and protection, earthing and lightning arrestors, bi-directional meter, monitoring system.

**O&M plan**
- Clean panels every 2 weeks, and after dust or bird droppings
- Monthly inspection of connectors, structure and corrosion (coastal environment)
- Quarterly thermography and inverter log review
- Annual electrical safety test and performance-ratio check (target PR ≥ 75%)

**Timeline (Gantt-style)**

| Week | Milestone |
|---|---|
| 1–2 | Site survey, shading analysis, structural audit |
| 3–4 | Design finalization, DISCOM application |
| 5–8 | Procurement and approvals |
| 9–12 | Installation (building by building) |
| 13 | Testing, inspection, net-meter commissioning |
| 14 | Handover and monitoring setup |

**Acceptance criteria**
- Installed capacity ≥ 55 kWp and performance ratio ≥ 75%
- Annual yield ≥ 70,000 kWh
- Net metering active and payback ≤ 4 years
- All safety and regulatory certificates in place

### Analysis: how refinement improved the answer

| Version | What changed | Result |
|---|---|---|
| v1 | Broad request | Generic tips, not actionable |
| v2 | Added location, budget, steps and required sections | Structured, quantified, decision-oriented |
| v3 | Added constraints, scenarios, deliverables and format | Complete, comparable, actionable plan |

### Debrief
- **After v1:** Missing assumptions, constraints and measurable outputs.
- **After v2:** Capacity, yield and payback were quantified, but scenario comparison and compliance were still missing.
- **After v3:** The balanced scenario (C) best fits the budget and payback target.

---

## Key Takeaways

1. **Be specific.** State the audience, scope and format.
2. **Provide context.** Zero-shot is fine for simple tasks, but examples (one-shot or few-shot) improve consistency.
3. **Guide the reasoning.** Step-by-step structure reduces errors in calculations.
4. **Iterate.** Refining a prompt in rounds is the fastest way to a good answer.
5. **Use roles and tone.** Role instructions change depth, vocabulary and style.
6. **Add constraints.** Constraints improve creativity and practicality.
7. **Write ethically.** Neutral, inclusive wording leads to fair outputs.
8. **Specify deliverables.** Asking for tables, scenarios and checklists produces actionable results.

---

## Repository Structure

```
.
└── README.md   # Complete assignment: prompts, responses, observations
```

## License
For educational use.
