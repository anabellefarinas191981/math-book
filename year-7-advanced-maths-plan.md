# studyCave Y7 Advanced Mathematics — Booklet Production Pipeline Spec

*A lean specification for AI-driven booklet generation. This document describes what the pipeline needs to know to produce weekly 90-minute lesson booklets aligned to the NSW Mathematics 7–10 Syllabus (2022), Stage 4 with occasional Stage 5 preview built in per Matrix Y7 Acceleration flow. Individual questions and specific worked-example numbers are left to the pipeline to generate from the pedagogical direction given per lesson.*

---

## Part 1 — Course Context

**Cohort:** Year 7 students on the studyCave Advanced tier — high-performing selective-school-track students who benefit from early exposure to Stage 4 core content and some Stage 5 preview. Delivered in the ahead-by-one-term model so that Y6 T4 content covers what Matrix and most acceleration providers formally start at Y7 T1.

**Terms and weeks:**
- **Y6 Term 4 (Wk 31–40)** — Directed Numbers + Factors & Multiples + Fractions + Decimals + Percentages
- **Y7 Term 1 (Wk 1–10)** — Algebraic Techniques + Algebraic Equations + Ratios
- **Y7 Term 2 (Wk 11–20)** — Angle Relationships + Geometric Figures + Pythagoras + Financial Mathematics
- **Y7 Term 3 (Wk 21–30)** — Length + Area + Linear Relationships

Each term = 8 content lessons + 1 revision lesson + 1 in-class test = 10 booklets. Total across sequence: 40 booklets.

**Ordering rationale:** Mirrors the Matrix Education Y7 Maths Acceleration schedule — the widely-adopted competitor benchmark for selective-track Y7 students in Sydney. Y6 T4 = Matrix Y7 T1 (number foundations); Y7 T1 = Matrix Y7 T2 (algebra + ratios); Y7 T2 = Matrix Y7 T3 (angles, geometry, Pythagoras, financial); Y7 T3 = Matrix Y7 T4 (measurement + linear relationships).

**Booklet philosophy:**
1. Student-facing booklets contain content, worked examples, practice, and homework — NOT the solutions. A separate Tutor Solutions Manual is generated alongside every student booklet.
2. Every lesson is a 90-minute session with a standard 4-phase structure (see Part 3).
3. Content progression prioritises conceptual foundations before procedural fluency; each Section builds a distinct skill.
4. Retrieval practice via short question sets at lesson start (all from the previous lesson — there are no standalone revision weeks in the content sequence).
5. Deliberate Stage 5 previews are permitted where they serve a Y7 topic naturally, though these are rarer at Y7 than Y8 (see Part 7). Stage 6 (Y11–12) content is excluded entirely.

---

## Part 2 — Diagram Style Standards

**Aesthetic principles:**
- Clean, high-contrast, monochrome or low-colour (2–3 colours maximum, functional not decorative)
- Consistent labelling font and size throughout the booklet
- Diagrams appear directly next to the text they support, not clustered
- Every diagram is labelled with a purpose (illustrative, worked_example, task, reference)

**Callout format (used throughout Part 5):**
```
[DIAG: <type> | shows=<what appears> | labels=<labels applied> | purpose=<why> | placement=<where in section>]
```

**Diagram type taxonomy:**

*Number & algebra:* number_line, integer_operations, fraction_bar, decimal_place_value, percent_bar, algebra_derivation, area_model, factor_grid

*Geometry:* angle_diagram, parallel_lines, general_triangle, quadrilateral, right_triangle, exact_value_triangle

*Coordinate & functions:* coordinate_grid, linear_graph, distance_time_graph

*Measurement:* perimeter_shape, area_shape, composite_shape

*Applied:* applied_context (scene-specific for word problems and financial contexts)

**Labelling conventions:**
- Angles: Greek letters (α, β, γ, θ, φ) except where a specific numeric value is being shown
- Sides in triangles: lowercase Roman, opposite the corresponding uppercase-Roman angle
- Points: capital Roman
- Coordinates: (x, y)
- Right angles: small square at the vertex
- Equal segments or equal angles: tick marks
- Directed numbers: shown on number line with clear origin at 0
- Financial figures: use $ prefix and comma separators for thousands ($1,500 not 1500)

---

## Part 3 — Standard Lesson Routine (90 min)

Every content lesson follows this structure:

| Phase | Duration | Purpose |
|-------|----------|---------|
| Revision/Recap | 15 min | Retrieval-practice warm-up: 5 questions all drawn from the previous lesson's content |
| Section 1 | 15 min | First conceptual skill of the lesson |
| Section 2 | 15 min | Second skill, building on Section 1 |
| Section 3 | 15 min | Third skill, most advanced within the lesson |
| Structured Problem Solving | 10 min | Multi-step task combining skills from all three sections |
| Homework (in-class) | 20 min | 12 questions mirroring the section practice with different numerical values |

Each Section is delivered as: Objective → Key concept → Content teaching → Worked examples (3, progressive) → Concept check (3 Qs, teacher-led) → Independent practice (6 Qs, progressive) → Common pitfalls callback.

**Revision lesson (Wk 9 of each term — Wk 39, Wk 9, Wk 19, Wk 29):**
The Wk 9 lesson in each term is a revision session, not a content lesson. Modified 90-minute structure: (10 min) rapid-fire warm-up recap covering the term's key concepts; (25 min each) three consolidation sections, one per major topic area of the term, each containing 10 progressive mixed-practice questions with common-pitfall reminders. No new worked examples; no Structured Problem Solving section. Take-home practice is a full-length practice test to be completed under exam conditions before the term test in Wk 10.

**Test format (Wk 40, Wk 10, Wk 20, Wk 30):**
Every term-end test is 90 minutes, calculators permitted, **100 marks total**:
- **Section A** — MCQ (20 marks). 10 questions × 2 marks each. Covers fluency across the term's topics.
- **Section B** — Short answer (50 marks). Standard application questions with intermediate difficulty.
- **Section C** — Tiered difficulty (30 marks). Extended-response questions with the final question at Challenge tier.

---

## Part 4 — Per-Lesson Booklet Structure

**Student booklet (delivered per lesson):**
1. **Cover** — Lesson title, week number, term, syllabus code(s), learning intentions
2. **Revision/Recap** — 5 retrieval questions from the previous lesson
3. **Section 1** — Content teaching, 3 worked examples, 3 concept check questions, 6 independent practice questions
4. **Section 2** — Same structure
5. **Section 3** — Same structure
6. **Structured Problem Solving** — 1 multi-step problem
7. **Homework** — 12 questions

Student booklets contain NO worked solutions.

**Tutor Solutions Manual (parallel document, generated per lesson alongside the student booklet):**

Contains full worked solutions for every question in the student booklet — retrieval Qs, concept checks, independent practice, structured problem solving, homework. Formatted to allow the tutor to explain to the student where needed. Uses the same question numbering as the student booklet for one-to-one lookup.

**Pipeline note:** For each lesson, the pipeline generates BOTH the student booklet AND the tutor solutions manual as a matched pair. Question wording must be identical between the two.

---

## Part 5 — Lesson Specifications

Each lesson specification below is a pipeline brief. The pipeline generates the actual questions and specific worked-example numbers based on the pedagogical direction given.

**Template per lesson:**
- **Syllabus** — NESA outcome codes
- **Learning intentions** — 2–4 concrete goals
- **Prerequisite** — Prior lesson(s) and topic anchors, semicolon-separated
- **Revision/Recap** — Focus + 5 retrieval questions from the previous lesson (topic areas only; specific questions generated by pipeline)
- **Section 1/2/3** — For each: Objective, Key concept, Content, Diagram callouts, Worked example types (3 progressive, described by scenario and teaching point), Practice sequence description, Common pitfalls
- **Structured Problem Solving** — Task description + diagram callouts
- **Homework** — Follows the mirroring rule: 12 Qs, 4 per section, matching each section's practice sequence progression with different numerical values

---

### YEAR 6 TERM 4 (Wk 31–40) — Directed Numbers, Factors & Multiples, Fractions, Decimals, Percentages [Y7 PREVIEW]

*This batch delivers Y7 Term 1 content to Y6 students in their Term 4, following the ahead-by-one-term Advanced model. All content in this term is Stage 4 Core (MA4-*-C-01).*

---

#### Wk 31 · Directed Numbers 1: Introduction, Addition & Subtraction

**Syllabus:** MA4-INT-C-01
**Learning intentions:**
- Understand directed numbers (positive and negative integers) and their position on the number line
- Compare and order directed numbers
- Add integers using the number line and the rules for same/different signs
- Subtract integers using the "subtracting is adding the opposite" rule

**Prerequisite:** Y6 T3 (end of Y6 T3 content); primary school arithmetic with whole numbers; number line familiarity.

##### Revision/Recap (15 min)
- **Focus:** Introduce directed numbers as an extension of the counting numbers used in primary school. Reactivate arithmetic fluency and number line intuition.
- **Retrieval Qs:** 5 questions from Y6 T3 (end of Y6 term test or last content lesson) — standard-form arithmetic, whole number problem, simple fraction addition, place value question, word problem with basic operations.

##### Section 1: Understanding Directed Numbers (15 min)
- **Objective:** Represent directed numbers on a number line; compare and order them.
- **Key concept:** Directed numbers (also called **integers**) extend the natural numbers to include negatives. On a number line, positive numbers are to the right of zero, negative numbers to the left. The further right, the larger. Compare using the less-than (<) and greater-than (>) symbols: for example, −3 < 2 (read as "negative three is less than two") and 5 > −7.
- **Content:** Introduce the number line with zero, positive, and negative integers. Use "integer" and "directed number" interchangeably — both terms are standard. Include contexts: temperature (below/above zero), elevation (below sea level), money (debt/credit). Show how to compare directed numbers using the < and > symbols (a > b if a is to the right of b on the number line).
- **Diagrams:**
  - [DIAG: number_line | shows=horizontal number line from −5 to +5 with equally spaced ticks | labels=positive, negative, zero | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Place given integers on a number line and identify which is greater. Teaching: reading position on the line.
  2. Order a set of integers from smallest to largest. Teaching: ordering with mixed signs.
  3. Applied context: order temperatures (e.g., −5°C, +2°C, −10°C, +8°C). Teaching: real-world ordering.
- **Practice sequence:**
  - Concept check (3): Simple placement, and comparison using < and > symbols (e.g., "insert < or > between −4 and −9").
  - Independent practice (6, progressive): Q1 place on number line; Q2 insert < or > between pairs of integers (including negative-negative pairs); Q3–4 order sets of integers; Q5 applied contexts (temperature, elevation) — write ordering with < symbols; Q6 challenging comparison including large and small negatives using < and > notation.
- **Common pitfalls:**
  - Assuming −5 > −2 (larger absolute value ≠ greater value)
  - Reversed ordering in a set of mixed positives and negatives
  - Confusing minus sign (indicating negative number) with subtraction operation

##### Section 2: Addition of Directed Numbers (15 min)
- **Objective:** Add directed numbers using both the number line method and the same-sign/different-sign rules.
- **Key concept:** Adding a positive number moves right; adding a negative number moves left. Same signs: add magnitudes, keep sign. Different signs: subtract magnitudes, keep sign of the larger.
- **Content:** Introduce addition via number line movement. Show worked examples with same signs, then different signs. Include applied contexts (temperature change, banking).
- **Diagrams:**
  - [DIAG: number_line | shows=addition on number line: starting at 3, moving 4 to the left (adding −4) to end at −1 | labels=start, move, end | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Add two positives (e.g., 3 + 5 = 8) via number line. Teaching: baseline case.
  2. Add same signs — both negative (e.g., −3 + (−5) = −8). Teaching: same-sign rule.
  3. Add different signs (e.g., −7 + 3 = −4). Teaching: different-sign rule.
- **Practice sequence:**
  - Concept check (3): Direct addition using both methods.
  - Independent practice (6, progressive): Q1–2 both positive or both negative; Q3–4 different signs; Q5 three-integer sum with mixed signs; Q6 write a directed number sentence for an applied scenario (e.g., "The temperature was 3°C and dropped by 8°C — write and evaluate the number sentence") and calculate the result.
- **Common pitfalls:**
  - Sign errors in the different-sign case
  - Forgetting to keep sign of the larger magnitude
  - Direction confusion on the number line

##### Section 3: Subtraction of Directed Numbers (15 min)
- **Objective:** Subtract directed numbers by rewriting subtraction as addition of the opposite.
- **Key concept:** a − b = a + (−b). Subtraction is equivalent to adding the opposite of the second number. Then apply the addition rules from Section 2.
- **Content:** Introduce the "keep-change-change" or "subtract = add opposite" transformation. Apply to all sign combinations. Reinforce with number line where helpful.
- **Diagrams:**
  - [DIAG: number_line | shows=subtraction shown as addition of opposite: 3 − (−5) = 3 + 5 = 8 | labels=transformation | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Positive minus positive giving positive result (e.g., 8 − 3 = 5). Teaching: baseline case.
  2. Subtracting a negative (e.g., 5 − (−3) = 5 + 3 = 8). Teaching: "subtracting a negative is adding a positive."
  3. Negative minus positive (e.g., −4 − 7 = −4 + (−7) = −11). Teaching: apply the transformation systematically.
- **Practice sequence:**
  - Concept check (3): Basic subtraction of directed numbers.
  - Independent practice (6, progressive): Q1–2 positive minus positive; Q3–4 subtracting a negative; Q5 negative minus positive; Q6 combined problem with multiple additions and subtractions.
- **Common pitfalls:**
  - Not applying the transformation (leaving "− (−)" unchanged)
  - Sign errors when the result should be negative
  - Confusing subtraction with negative number notation

##### Structured Problem Solving (10 min)
- **Task:** The temperature in a city was 6°C at midday. By evening it had dropped by 9°C, and overnight it dropped a further 4°C. Students calculate the overnight low, then find the total temperature change from midday to overnight low, showing all working on a number line.
- **Diagrams:** [DIAG: number_line | shows=temperature changes on a vertical number line | labels=midday, evening, overnight | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (ordering and comparison)
- 4 Qs mirroring Section 2 practice sequence (addition)
- 4 Qs mirroring Section 3 practice sequence (subtraction)

---

#### Wk 32 · Directed Numbers 2: Multiplication, Division & Order of Operations

**Syllabus:** MA4-INT-C-01
**Learning intentions:**
- Multiply directed numbers using the sign rules (same sign → positive, different signs → negative)
- Divide directed numbers using the same sign rules
- Apply BODMAS/BIDMAS to expressions with directed numbers
- Solve applied problems requiring multiple operations

**Prerequisite:** Wk 31 addition and subtraction of directed numbers; primary school multiplication and division facts.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 31 addition and subtraction; extend to multiplication and division to complete the arithmetic operations on directed numbers.
- **Retrieval Qs:** 5 questions from Wk 31 — order a set of integers, add two negatives, add with different signs, subtract a negative, applied temperature problem.

##### Section 1: Multiplication of Directed Numbers (15 min)
- **Objective:** Multiply directed numbers, applying the sign rules.
- **Key concept:** Positive × positive = positive. Negative × negative = positive. Positive × negative (either order) = negative. Rule of thumb: same signs → positive; different signs → negative.
- **Content:** Motivate the rules (repeated addition for positive multiplier, then extend to negative). Show a table of sign combinations. Apply to numerical examples.
- **Diagrams:**
  - [DIAG: integer_operations | shows=sign rule table for multiplication with all four combinations | labels=each combination and result | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Build the sign rule from repeated addition: (−3) × 4 means adding −3 four times, so (−3) × 4 = (−3) + (−3) + (−3) + (−3) = −12. Confirm the rule "negative × positive = negative" from this concrete grounding. Teaching: derive the sign rule from repeated addition, then extend the pattern to negative × negative by continuing the sequence (−3) × 3 = −9, (−3) × 2 = −6, (−3) × 1 = −3, (−3) × 0 = 0, (−3) × (−1) = 3, (−3) × (−2) = 6, showing that (−3) × (−n) must be positive.
  2. Negative × positive (e.g., −4 × 5 = −20) and positive × negative (e.g., 5 × (−4) = −20). Teaching: different-sign case in both orders.
  3. Negative × negative (e.g., −4 × (−5) = 20). Teaching: same-sign negatives.
- **Practice sequence:**
  - Concept check (3): Direct multiplication.
  - Independent practice (6, progressive): Q1–2 same-sign multiplication; Q3–4 different-sign; Q5 three-factor product with mixed signs; Q6 applied problem.
- **Common pitfalls:**
  - Wrong sign in negative × negative case
  - Missing signs in a three-factor product
  - Confusing multiplication with addition of directed numbers

##### Section 2: Division of Directed Numbers (15 min)
- **Objective:** Divide directed numbers, applying the same sign rules as multiplication.
- **Key concept:** Same sign rules as multiplication: same signs → positive, different signs → negative.
- **Content:** Show sign rules for division. Apply to numerical examples. Include remainders and fraction-form quotients when they arise naturally.
- **Diagrams:**
  - [DIAG: integer_operations | shows=sign rule table for division | labels=each combination and result | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Positive ÷ positive (e.g., 24 ÷ 6 = 4). Teaching: baseline case.
  2. Different signs (e.g., −24 ÷ 6 = −4 and 24 ÷ (−6) = −4). Teaching: different-sign case.
  3. Negative ÷ negative (e.g., −24 ÷ (−6) = 4). Teaching: same-sign case.
- **Practice sequence:**
  - Concept check (3): Direct division.
  - Independent practice (6, progressive): Q1–2 same-sign division; Q3–4 different-sign; Q5 combined multiplication and division; Q6 applied problem.
- **Common pitfalls:**
  - Sign errors in the result
  - Wrong operation (multiplying instead of dividing)
  - Arithmetic errors carried through from mental math

##### Section 3: Order of Operations (BODMAS) with Directed Numbers (15 min)
- **Objective:** Apply the order of operations (Brackets, Orders, Division/Multiplication, Addition/Subtraction) to expressions containing directed numbers.
- **Key concept:** BODMAS applies the same way, but sign management is critical throughout. Brackets first, then powers, then division and multiplication (left to right), finally addition and subtraction (left to right).
- **Content:** Show worked examples of increasing complexity. Include expressions with brackets, powers (squares), and multiple operations.
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=−3 × (−2)² + 8 ÷ (−4) evaluated step-by-step following BODMAS | labels=each step | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Simple: −4 + 3 × (−2). Teaching: multiplication before addition, sign management.
  2. With brackets: (−3 + 5) × (−4). Teaching: brackets first.
  3. Combined with power: −3² vs (−3)² and full BODMAS expression. Teaching: distinguish operator precedence, note −3² = −9 but (−3)² = 9.
- **Practice sequence:**
  - Concept check (3): Basic BODMAS with directed numbers.
  - Independent practice (6, progressive): Q1–2 mixed operations without brackets; Q3–4 with brackets; Q5 with squared negatives; Q6 combined multi-step.
- **Common pitfalls:**
  - Ignoring BODMAS and evaluating left-to-right
  - Confusing −3² with (−3)²
  - Sign errors during complex multi-step calculations

##### Structured Problem Solving (10 min)
- **Task:** Evaluate the expression (−4)² − 2 × (−5) + 12 ÷ (−3). Students apply BODMAS carefully, showing each step and tracking signs.
- **Diagrams:** [DIAG: algebra_derivation | shows=blank workflow layout | labels=each BODMAS step | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (multiplication)
- 4 Qs mirroring Section 2 practice sequence (division)
- 4 Qs mirroring Section 3 practice sequence (BODMAS)

---

#### Wk 33 · Factors, Multiples, HCF & LCM

**Syllabus:** MA4-INT-C-01
**Learning intentions:**
- Find factors and multiples of whole numbers
- Apply divisibility rules for 2, 3, 4, 5, 6, 9, 10
- Identify prime and composite numbers; write a number as a product of primes
- Find the Highest Common Factor (HCF) and Lowest Common Multiple (LCM) of two or more numbers

**Prerequisite:** Wk 32 directed numbers (arithmetic fluency); primary school multiplication tables.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 32 multiplication and division; extend to the structure of whole numbers via factors and multiples.
- **Retrieval Qs:** 5 questions from Wk 32 — multiply two negatives, divide different signs, apply BODMAS, evaluate expression with brackets, distinguish −3² from (−3)².

##### Section 1: Factors, Multiples & Divisibility (15 min)
- **Objective:** Find all factors and the first several multiples of a whole number; apply divisibility rules.
- **Key concept:** Factor = a number that divides evenly into another. Multiple = a number obtained by multiplying by an integer. Divisibility rules give quick tests: divisible by 2 if ends in even digit; by 3 if digit sum is divisible by 3; by 5 if ends in 0 or 5; etc.
- **Content:** Introduce definitions. Present divisibility rules for 2, 3, 4, 5, 6, 9, 10. Apply rules to test whether a number is divisible.
- **Diagrams:**
  - [DIAG: factor_grid | shows=factors of 24 listed with pairs (1×24, 2×12, 3×8, 4×6) | labels=each pair | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. List all factors of 24. Teaching: systematic pair-finding.
  2. List the first 5 multiples of 7. Teaching: multiplication by successive integers.
  3. Test whether 348 is divisible by 3, 4, and 6 using divisibility rules. Teaching: applying multiple rules.
- **Practice sequence:**
  - Concept check (3): Direct factor/multiple listing.
  - Independent practice (6, progressive): Q1–2 list factors; Q3–4 list multiples; Q5 apply divisibility rules; Q6 combined problem.
- **Common pitfalls:**
  - Missing 1 or the number itself as a factor
  - Confusing factors and multiples
  - Wrong divisibility rule for 4 (last two digits, not sum)

##### Section 2: Prime Numbers & Prime Factorisation (15 min)
- **Objective:** Identify prime and composite numbers; write a number as a product of primes.
- **Key concept:** Prime number: exactly two factors — 1 and itself. Composite number: more than two factors. Every whole number > 1 can be uniquely factored into primes (Fundamental Theorem of Arithmetic).
- **Content:** Define prime and composite. Introduce prime factorisation using factor trees or repeated division. Note that 1 is neither prime nor composite. Standard form uses index notation (e.g., 60 = 2² × 3 × 5).
- **Diagrams:**
  - [DIAG: factor_grid | shows=factor tree of 60 splitting into 2 × 30, 30 into 2 × 15, 15 into 3 × 5, leading to 60 = 2² × 3 × 5 | labels=each branch | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Identify whether a given list of numbers are prime or composite. Teaching: definition-based recognition.
  2. Prime factorise 60 using a factor tree. Teaching: standard workflow.
  3. Prime factorise a larger number (e.g., 180) writing in index form. Teaching: use of index notation.
- **Practice sequence:**
  - Concept check (3): Prime identification.
  - Independent practice (6, progressive): Q1–2 identify primes; Q3–4 prime factorise using factor tree; Q5 write in index form; Q6 prime factorise a large number.
- **Common pitfalls:**
  - Classifying 1 as prime
  - Missing that 2 is the only even prime
  - Errors in factor tree branches

##### Section 3: HCF & LCM (15 min)
- **Objective:** Find the Highest Common Factor (HCF) and Lowest Common Multiple (LCM) of two or more numbers using both listing and prime factorisation methods.
- **Key concept:** HCF = largest number that divides all given numbers evenly. LCM = smallest number that all given numbers divide into. Prime factorisation approach: HCF uses minimum power of each shared prime; LCM uses maximum power of each prime present.
- **Content:** Show both methods: (1) listing factors/multiples then picking; (2) prime factorisation. Second method is more efficient for larger numbers.
- **Diagrams:**
  - [DIAG: factor_grid | shows=prime factorisation of 12 and 18 with HCF and LCM extracted from shared primes | labels=12 = 2²×3, 18 = 2×3², HCF, LCM | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. HCF of 12 and 18 by listing factors. Teaching: intersection of factor lists.
  2. LCM of 6 and 8 by listing multiples. Teaching: first common multiple.
  3. HCF and LCM of 24 and 36 using prime factorisation. Teaching: efficient method.
- **Practice sequence:**
  - Concept check (3): Direct HCF/LCM.
  - Independent practice (6, progressive): Q1–2 HCF by listing; Q3–4 LCM by listing; Q5 HCF/LCM via prime factorisation; Q6 applied word problem (e.g., "when do two events coincide?").
- **Common pitfalls:**
  - Confusing HCF with LCM
  - Using wrong power in prime factorisation method
  - Missing a shared factor

##### Structured Problem Solving (10 min)
- **Task:** Two bells ring simultaneously at 8:00 AM. One rings every 12 minutes; the other every 18 minutes. Students find when they will next ring together by calculating the LCM of 12 and 18.
- **Diagrams:** [DIAG: number_line | shows=timeline with bell rings marked | labels=8:00 AM, next together | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (factors, multiples, divisibility)
- 4 Qs mirroring Section 2 practice sequence (primes, prime factorisation)
- 4 Qs mirroring Section 3 practice sequence (HCF and LCM)

---

#### Wk 34 · Fractions 1: Equivalent Fractions, Addition & Subtraction

**Syllabus:** MA4-FRC-C-01
**Learning intentions:**
- Understand equivalent fractions and simplify to lowest terms
- Convert between mixed numbers and improper fractions
- Add fractions with the same denominator
- Add and subtract fractions with different denominators using the LCM

**Prerequisite:** Wk 33 HCF and LCM (needed for fraction simplification and LCD); primary school fraction basics.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 33 HCF and LCM as the tools needed for fraction manipulation.
- **Retrieval Qs:** 5 questions from Wk 33 — list factors, apply divisibility rule, prime factorise a number, find HCF, find LCM.

##### Section 1: Equivalent Fractions & Simplification (15 min)
- **Objective:** Recognise equivalent fractions; simplify fractions to lowest terms using the HCF.
- **Key concept:** Two fractions are equivalent if they represent the same portion of a whole. Simplification: divide numerator and denominator by their HCF to reach lowest terms.
- **Content:** Show equivalent fractions with visual model (fraction bars or circles). Introduce simplification using HCF. Include conversion between mixed numbers and improper fractions.
- **Diagrams:**
  - [DIAG: fraction_bar | shows=fraction bars showing 1/2 = 2/4 = 3/6 = 4/8 | labels=each equivalent form | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. Simplify 12/18 by dividing by HCF 6. Teaching: use HCF to simplify.
  2. Convert improper fraction 17/5 to mixed number 3 2/5. Teaching: division with remainder.
  3. Convert mixed number 4 3/7 to improper fraction 31/7. Teaching: (whole × denominator) + numerator over denominator.
  4. Order three fractions with unlike denominators from smallest to largest: 2/3, 3/5, 7/10. Rewrite each with common denominator 30: 20/30, 18/30, 21/30, giving order 3/5 < 2/3 < 7/10. Teaching: compare and order fractions with unlike denominators using a common denominator.
- **Practice sequence:**
  - Concept check (3): Basic simplification and conversion.
  - Independent practice (6, progressive): Q1–2 simplify fractions; Q3 improper to mixed; Q4 mixed to improper; Q5 order three fractions with unlike denominators using a common denominator; Q6 combined problem including ordering.
- **Common pitfalls:**
  - Not fully simplifying (leaving a common factor)
  - Errors in improper/mixed conversion
  - Dividing only numerator or only denominator

##### Section 2: Adding Fractions with the Same Denominator (15 min)
- **Objective:** Add fractions with the same denominator; simplify the result.
- **Key concept:** With the same denominator, add numerators directly and keep the denominator. Simplify the result if possible.
- **Content:** Show basic addition. Include cases where result is improper (convert to mixed). Include mixed number addition (add whole parts + fraction parts, then simplify).
- **Diagrams:**
  - [DIAG: fraction_bar | shows=fraction bars showing 2/5 + 1/5 = 3/5 visually | labels=each fraction | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Add 2/7 + 3/7 = 5/7. Teaching: same-denominator addition.
  2. Add 4/9 + 8/9 = 12/9 = 1 3/9 = 1 1/3. Teaching: result is improper; convert and simplify.
  3. Add mixed numbers: 2 1/4 + 1 3/4 = 3 4/4 = 4. Teaching: mixed number addition.
- **Practice sequence:**
  - Concept check (3): Direct addition.
  - Independent practice (6, progressive): Q1–2 basic same-denominator; Q3–4 result requires simplification or conversion; Q5 mixed number addition; Q6 combined applied.
- **Common pitfalls:**
  - Adding denominators as well as numerators (invalid)
  - Not simplifying the result
  - Errors in mixed number conversion

##### Section 3: Adding & Subtracting Fractions with Different Denominators (15 min)
- **Objective:** Add and subtract fractions with different denominators using the LCM (lowest common denominator, LCD).
- **Key concept:** Find the LCD (which is the LCM of the denominators). Convert each fraction to an equivalent form with LCD. Then add/subtract numerators as in Section 2.
- **Content:** Show workflow: find LCD, convert each fraction, add/subtract. Include mixed number cases and subtraction (with borrowing).
- **Diagrams:**
  - [DIAG: fraction_bar | shows=1/3 and 1/4 converted to 4/12 and 3/12 for addition to 7/12 | labels=each conversion step | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Add 1/3 + 1/4 by finding LCD 12: 4/12 + 3/12 = 7/12. Teaching: LCD workflow.
  2. Subtract 5/6 − 1/4 by finding LCD 12: 10/12 − 3/12 = 7/12. Teaching: subtraction with LCD.
  3. Add mixed numbers 2 1/3 + 1 3/4: convert to improper or handle whole parts separately. Teaching: mixed number addition with different denominators.
  4. Subtract a fraction from a whole number: 5 − 2/3. Rewrite 5 as 15/3, then 15/3 − 2/3 = 13/3 = 4 1/3. Teaching: subtracting a fraction from a whole number by rewriting the whole as a fraction with the required denominator.
- **Practice sequence:**
  - Concept check (3): Direct addition/subtraction with LCD, including one "whole minus fraction" case.
  - Independent practice (6, progressive): Q1–2 addition with LCD; Q3 subtraction with LCD; Q4 subtracting a fraction from a whole number; Q5 mixed number cases; Q6 challenging with three fractions.
- **Common pitfalls:**
  - Wrong LCD (using the product instead of LCM)
  - Not converting BOTH fractions before adding/subtracting
  - Sign errors in subtraction

##### Structured Problem Solving (10 min)
- **Task:** A recipe requires 2 1/3 cups of flour and 3/4 cup of sugar. Students calculate the total amount of dry ingredients (flour + sugar), and separately find how much more flour than sugar is needed. Answers should be in mixed number form, simplified.
- **Diagrams:** [DIAG: fraction_bar | shows=fraction representation of the two amounts | labels=flour, sugar | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (equivalent fractions and conversion)
- 4 Qs mirroring Section 2 practice sequence (same denominator)
- 4 Qs mirroring Section 3 practice sequence (different denominators)

---

#### Wk 35 · Fractions 2: Multiplication & Division

**Syllabus:** MA4-FRC-C-01
**Learning intentions:**
- Multiply fractions and mixed numbers
- Divide fractions using the reciprocal (multiply by the reciprocal)
- Simplify before multiplying (cross-cancellation) for efficiency
- Solve applied word problems using multiplication and division of fractions

**Prerequisite:** Wk 34 equivalent fractions, mixed number conversion, addition/subtraction; Wk 33 HCF for simplification.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 34 addition and subtraction; extend to multiplication and division of fractions.
- **Retrieval Qs:** 5 questions from Wk 34 — simplify a fraction, convert improper to mixed, add same denominator, add different denominators using LCD, subtract with LCD.

##### Section 1: Multiplication of Fractions (15 min)
- **Objective:** Multiply fractions by multiplying numerators together and denominators together; simplify result.
- **Key concept:** (a/b) × (c/d) = (ac)/(bd). No common denominator needed. Simplify before or after multiplying.
- **Content:** Show multiplication with visual model where possible. Introduce cross-cancellation (simplify by dividing numerator of one fraction and denominator of another by their common factor before multiplying).
- **Diagrams:**
  - [DIAG: area_model | shows=area model of 2/3 × 3/4 as a rectangle divided into thirds and quarters, shaded portion equal to 6/12 = 1/2 | labels=each factor | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Multiply 2/5 × 3/7 = 6/35. Teaching: direct multiplication.
  2. Multiply 4/9 × 3/8 with cross-cancellation: 4/8 × 3/9 = 1/2 × 1/3 = 1/6. Teaching: simplify before multiplying.
  3. Multiply mixed numbers 2 1/3 × 1 1/2 by converting to improper first: 7/3 × 3/2 = 21/6 = 7/2 = 3 1/2. Teaching: mixed number multiplication.
- **Practice sequence:**
  - Concept check (3): Direct multiplication.
  - Independent practice (6, progressive): Q1–2 basic fraction × fraction; Q3–4 with cross-cancellation; Q5 mixed numbers; Q6 applied problem.
- **Common pitfalls:**
  - Attempting to find LCD (unnecessary — only for addition/subtraction)
  - Forgetting to convert mixed numbers before multiplying
  - Not simplifying the result

##### Section 2: Division of Fractions (15 min)
- **Objective:** Divide fractions by multiplying by the reciprocal.
- **Key concept:** (a/b) ÷ (c/d) = (a/b) × (d/c) — divide is same as multiplying by reciprocal ("keep-change-flip").
- **Content:** Show workflow: keep first fraction, change division to multiplication, flip the second fraction. Then apply Section 1 multiplication. Include mixed number division.
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=2/3 ÷ 4/5 = 2/3 × 5/4 = 10/12 = 5/6 | labels=keep-change-flip | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Divide 2/5 ÷ 3/7 = 2/5 × 7/3 = 14/15. Teaching: keep-change-flip.
  2. Divide 4/9 ÷ 8/3 with simplification: 4/9 × 3/8 = 12/72 = 1/6. Teaching: reciprocal then simplify.
  3. Divide mixed numbers 2 1/2 ÷ 1 1/4 by converting to improper: 5/2 ÷ 5/4 = 5/2 × 4/5 = 20/10 = 2. Teaching: mixed number division.
- **Practice sequence:**
  - Concept check (3): Direct division.
  - Independent practice (6, progressive): Q1–2 basic fraction ÷ fraction; Q3–4 with simplification; Q5 mixed numbers; Q6 applied problem.
- **Common pitfalls:**
  - Flipping the first fraction instead of the second
  - Not converting division to multiplication before flipping
  - Errors in mixed number conversion
  - **Counter-intuition warning: when the divisor is between 0 and 1, division makes the result LARGER** (e.g., 6 ÷ 1/2 = 12), and multiplication by a value between 0 and 1 makes the result SMALLER (e.g., 6 × 1/2 = 3). Always estimate before calculating: is the answer expected to be bigger or smaller than the starting number?

##### Section 3: Applied Word Problems with Fractions (15 min)
- **Objective:** Solve real-world problems requiring multiplication or division of fractions.
- **Key concept:** "Of" typically means multiplication (e.g., "1/3 of 24" = 1/3 × 24). Division arises when comparing or splitting (e.g., "how many 1/4 cups in 3 1/2 cups?" = 3 1/2 ÷ 1/4).
- **Content:** Show contexts: cooking (scaling recipes), area, comparison, unit conversion. Emphasise recognising which operation to use.
- **Diagrams:**
  - [DIAG: applied_context | shows=recipe scaling scenario with fraction amounts | labels=quantities, scaling factor | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Multiplication context: "Find 2/3 of 4 1/2 kg." Teaching: "of" = multiplication.
  2. Division context: "How many 1/4-cup servings from 3 cups?" Teaching: division into equal parts.
  3. Combined: recipe scaling problem requiring both operations. Teaching: multi-step applied.
- **Practice sequence:**
  - Concept check (3): Basic word problems.
  - Independent practice (6, progressive): Q1–2 multiplication word problems; Q3–4 division word problems; Q5 comparison problems; Q6 combined multi-step.
- **Common pitfalls:**
  - Using wrong operation (division instead of multiplication or vice versa)
  - Misinterpreting the "of" keyword
  - Not simplifying the final answer

##### Structured Problem Solving (10 min)
- **Task:** A recipe makes 12 cookies and requires 2 1/4 cups of flour. Students calculate (a) how much flour is needed for 30 cookies, and (b) how many cookies can be made with 6 cups of flour.
- **Diagrams:** [DIAG: applied_context | shows=recipe scaling with cookies and flour amounts | labels=original recipe, scaled versions | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (multiplication)
- 4 Qs mirroring Section 2 practice sequence (division)
- 4 Qs mirroring Section 3 practice sequence (word problems)

---

#### Wk 36 · Decimals: Notation, Rounding, Classification & Operations

**Syllabus:** MA4-FRC-C-01
**Learning intentions:**
- Understand decimal notation and place value; compare and order decimals
- Round decimals to a specified number of decimal places using the ≈ symbol; reason about when approximations are appropriate
- Identify terminating and recurring decimals using dot or vinculum notation
- Define rational numbers (a/b, b ≠ 0) and classify fractions, terminating decimals, recurring decimals and percentages as rational
- Introduce irrational numbers with √2 as canonical example; locate irrationals approximately on a number line
- Convert between fractions and decimals; add, subtract, multiply and divide decimals

**Prerequisite:** Wk 35 fraction operations; primary school decimal basics.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 35 fraction multiplication and division; extend from fractions to decimals as another way of representing rational numbers. Introduce the number-classification framework students will use throughout Y7–Y10.
- **Retrieval Qs:** 5 questions from Wk 35 — multiply two fractions, divide fraction ÷ fraction, apply cross-cancellation, applied "of" word problem, applied division word problem.

##### Section 1: Decimal Notation, Place Value, Ordering & Rounding (15 min)
- **Objective:** Read and write decimals with correct place value; compare and order decimals; round decimals to a specified number of decimal places using ≈ notation; judge when approximation is appropriate.
- **Key concept:** Decimals extend place value to the right of the decimal point: tenths, hundredths, thousandths, etc. Compare by aligning decimal points and comparing digit-by-digit from left to right. Rounding: identify the target place, look at the next digit; if 5 or above, round up; if 4 or below, round down. Use the ≈ symbol for "approximately equal to" (e.g., 3.14159 ≈ 3.14 to 2 decimal places). Exact values are used when precision matters (money to cents, physics constants); approximations are used when quick estimation or reporting to a fixed precision is more useful.
- **Content:** Introduce decimal place value chart. Compare decimals by aligning decimal points. Introduce rounding rules and the ≈ symbol. Discuss when to use exact values vs approximations (banking uses exact, weather report uses rounded).
- **Diagrams:**
  - [DIAG: number_line | shows=number line from 0 to 1 with decimals 0.25, 0.5, 0.75 marked, then a second number line showing 3.14159 with tick at 3.14 (rounded to 2 dp) | labels=each value, rounding | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Order these decimals from smallest to largest: 0.7, 0.65, 0.702, 0.6. Align decimal points and compare digit-by-digit → 0.6 < 0.65 < 0.7 < 0.702. Teaching: place-value comparison.
  2. Round 3.7482 to (a) 1 decimal place: 3.7 (next digit 4, round down); (b) 2 decimal places: 3.75 (next digit 8, round up); (c) 3 decimal places: 3.748 (next digit 2, round down). Write each using ≈: 3.7482 ≈ 3.7 ≈ 3.75 ≈ 3.748. Teaching: rounding to varied precision with ≈ notation.
  3. Reason about when to approximate: for a supermarket receipt, would you round the total to the nearest dollar or keep it exact to the cent? (Exact — money precision matters.) For quoting the population of Sydney at a party, would you say 5,472,183 or ≈ 5.5 million? (Approximate — the exact figure is unhelpful casually.) Teaching: judgment about approximation.
- **Practice sequence:**
  - Concept check (3): Basic ordering and rounding.
  - Independent practice (6, progressive): Q1–2 order sets of decimals; Q3–4 round to specified decimal places using ≈; Q5 identify when approximation vs exact is more appropriate for a given context; Q6 combined ordering-and-rounding problem.
- **Common pitfalls:**
  - Comparing decimals by counting digits (0.65 vs 0.7 — 0.65 has more digits but is smaller)
  - Rounding by looking at the wrong digit (must look at the digit AFTER the target place)
  - Using = instead of ≈ after rounding (loses accuracy information)

##### Section 2: Terminating vs Recurring Decimals; Rational & Irrational Numbers (15 min)
- **Objective:** Classify decimals as terminating or recurring; use dot or vinculum notation for recurring decimals. Define rational numbers (a/b, b ≠ 0) and classify fractions, terminating decimals, recurring decimals and percentages as rational. Introduce irrational numbers with √2 as canonical example; locate approximately on a number line.
- **Key concept:** A **terminating decimal** ends (e.g., 0.25, 0.75). A **recurring decimal** has a digit or block of digits that repeats forever. Notation: dot above the first (or first and last) repeating digit, OR vinculum (horizontal line) over the repeating block. Example: 1/3 = 0.333... = 0.3̇ (dot notation) = 0.3̄ (vinculum). A **rational number** is one that can be written as a fraction a/b where a and b are integers and b ≠ 0. All fractions, all terminating decimals, all recurring decimals, and all percentages are rational numbers. An **irrational number** CANNOT be written as such a fraction — its decimal expansion is non-terminating and non-recurring. The most famous examples are √2 ≈ 1.41421..., π ≈ 3.14159..., and √3 ≈ 1.73205...
- **Content:** Introduce terminating vs recurring with worked examples. Show dot and vinculum notation. Define rational numbers formally. Classify examples. Introduce irrational numbers as the "other kind" of decimal expansion; give √2 and π as canonical examples. Show approximate location of √2 between 1.4 and 1.5 on a number line.
- **Diagrams:**
  - [DIAG: number_line | shows=number line 1 to 2 with √2 ≈ 1.414 marked; π ≈ 3.14 shown on a second number line 3 to 4 | labels=each irrational, approximate location | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Classify each decimal as terminating or recurring, and write recurring ones using dot notation: 0.5 (terminating); 0.6666... (recurring, 0.6̇); 0.142857142857... (recurring, 0.1̇42857̇ or with vinculum over 142857). Teaching: identify recurring pattern and use notation.
  2. Explain why 1/4 = 0.25 is rational (a = 1, b = 4, both integers, b ≠ 0). Explain why 0.6̇ is rational (equal to 2/3). Explain why 25% is rational (equal to 1/4). Teaching: connect notation to rational-number definition.
  3. Introduce √2 as irrational. Show that (1.4)² = 1.96 and (1.5)² = 2.25, so √2 lies between 1.4 and 1.5. Refine: (1.41)² = 1.9881 and (1.42)² = 2.0164, so √2 is between 1.41 and 1.42. Digital tool gives √2 ≈ 1.41421356... — decimal expansion never terminates and never recurs. Locate √2 approximately at 1.414 on a number line. Teaching: introduce irrational number with concrete approximation approach.
- **Practice sequence:**
  - Concept check (3): Classify decimals as terminating or recurring; identify a rational number from a set.
  - Independent practice (6, progressive): Q1–2 classify decimals + write recurring ones with dot notation; Q3–4 explain whether a given number is rational and why (fractions, percentages, terminating decimals); Q5 use digital tool to approximate an irrational number (√3, √5, or π) and locate on a number line; Q6 identify from a mixed set which numbers are rational and which are irrational.
- **Common pitfalls:**
  - Forgetting dot/vinculum notation and writing the recurring decimal as if terminated (0.333 vs 0.3̇)
  - Confusing "irrational" with "unreasonable" — the mathematical meaning is specifically "cannot be written as a ratio"
  - Assuming that any long decimal is irrational (0.142857142857... is rational because it recurs)

##### Section 3: Fraction-Decimal Conversion & Operations with Decimals (15 min)
- **Objective:** Convert fluently between fractions (including improper and mixed) and decimals; add, subtract, multiply and divide decimals accurately.
- **Key concept:** Fraction → decimal: divide numerator by denominator. Decimal → fraction: read the decimal's place value and simplify (e.g., 0.75 = 75/100 = 3/4). Adding/subtracting decimals: align decimal points and compute column by column. Multiplying decimals: multiply as integers and count total decimal places. Dividing by powers of 10: shift decimal point (e.g., 3.4 × 100 = 340).
- **Content:** Show conversion workflow both ways. Show operations with decimals using place-value alignment (add/subtract) and integer-first-then-adjust (multiply). Include multiplication/division by powers of 10.
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=conversion 3/8 → 0.375 by long division; separately 0.6 → 6/10 = 3/5 by place-value reading | labels=each step | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Convert 3/8 to a decimal: divide 3 ÷ 8 = 0.375 (terminating). Then convert 0.16 to a fraction: 16/100 = 4/25 (simplified). Teaching: bidirectional conversion.
  2. Add and subtract with decimal alignment: 12.5 + 3.28 − 1.4 (align decimal points, compute step by step). Teaching: place-value alignment.
  3. Multiply and divide: 2.5 × 3.6 (compute 25 × 36 = 900, adjust for 2 decimal places total → 9.00 = 9.0); then 14.4 ÷ 100 (shift decimal two places left → 0.144). Teaching: multiplication with decimal-place count, division by powers of 10.
- **Practice sequence:**
  - Concept check (3): Basic conversions and operations.
  - Independent practice (6, progressive): Q1 convert fractions to decimals (mix of terminating and recurring); Q2 convert decimals to simplified fractions; Q3–4 add/subtract decimals; Q5 multiply decimals with decimal-place accounting; Q6 combined multi-step problem including a conversion, an operation, and a rounded final answer.
- **Common pitfalls:**
  - Losing track of decimal places when multiplying
  - Not aligning decimal points when adding or subtracting
  - Shifting decimal point in the wrong direction for powers of 10

##### Structured Problem Solving (10 min)
- **Task:** Given the numbers 0.375, √2, 0.6̇, 3/4, and π, students (a) classify each as rational or irrational, (b) for the rationals, write each as both a fraction and a decimal (with notation for recurring), (c) round √2 and π each to 3 decimal places using ≈ notation, and (d) order all five values from smallest to largest.
- **Diagrams:** [DIAG: number_line | shows=blank number line for ordering the five values | labels=to be filled | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (ordering, rounding with ≈, judgment about approximation)
- 4 Qs mirroring Section 2 practice sequence (terminating/recurring classification, rational-number reasoning, locating an irrational on a number line)
- 4 Qs mirroring Section 3 practice sequence (fraction-decimal conversion + decimal operations)

---

#### Wk 37 · Percentages 1: Conversions & Percentage of a Quantity

**Syllabus:** MA4-FRC-C-01
**Learning intentions:**
- Convert between percentages, fractions, and decimals
- Calculate a percentage of a quantity
- Express one quantity as a percentage of another
- Solve applied problems involving basic percentages

**Prerequisite:** Wk 36 decimals and fraction-decimal conversion; Wk 34–35 fraction operations.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 36 decimals and conversions; introduce percentages as a third representation of the same underlying number.
- **Retrieval Qs:** 5 questions from Wk 36 — compare decimals, convert fraction to decimal, convert decimal to fraction, decimal addition, decimal multiplication.

##### Section 1: Percentage-Fraction-Decimal Conversions (15 min)
- **Objective:** Convert fluently between percentages, fractions, and decimals.
- **Key concept:** Percentage means "per hundred": 75% = 75/100 = 3/4 = 0.75. Since every percentage can be written as a fraction with denominator 100, **every percentage is a rational number** (as introduced in Wk 36 Section 2). Convert percent to decimal: divide by 100 (or shift decimal 2 places left). Convert decimal to percent: multiply by 100 (or shift 2 places right).
- **Content:** Show conversion in all three directions with a triangle diagram (fraction ↔ decimal ↔ percentage). Reinforce classification: fractions, terminating decimals, recurring decimals and percentages are all rational — they are just different notations for the same underlying numbers. Include common benchmarks (10% = 1/10, 25% = 1/4, 50% = 1/2, 75% = 3/4).
- **Diagrams:**
  - [DIAG: percent_bar | shows=percent bar showing 75% = 3/4 = 0.75 visually | labels=each form | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Convert 60% to a simplified fraction (3/5) and a decimal (0.6). Teaching: three-way conversion.
  2. Convert 0.35 to a percentage (35%) and a fraction (7/20). Teaching: reverse direction.
  3. Convert 3/8 to a decimal (0.375) and a percentage (37.5%). Teaching: non-terminating cases.
- **Practice sequence:**
  - Concept check (3): Direct conversion.
  - Independent practice (6, progressive): Q1–2 percent to fraction/decimal; Q3–4 decimal/fraction to percent; Q5 mixed conversions; Q6 order a set from smallest to largest given in mixed forms.
- **Common pitfalls:**
  - Wrong direction of decimal shift (× 10 instead of × 100)
  - Not simplifying the fraction form
  - Confusing 0.5 with 5% (should be 50%)

##### Section 2: Percentage of a Quantity (15 min)
- **Objective:** Calculate a percentage of a given quantity.
- **Key concept:** X% of Y = (X/100) × Y. Or equivalently: X × Y ÷ 100.
- **Content:** Show workflow. Include mental math tricks (e.g., 10% = divide by 10; 5% = half of 10%; 25% = divide by 4). Applied contexts.
- **Diagrams:**
  - [DIAG: percent_bar | shows=percent bar model for 30% of 80 = 24 | labels=whole, percentage portion | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Find 20% of 150. Teaching: 20/100 × 150 = 30.
  2. Find 12.5% of 80. Teaching: work with non-round percentages.
  3. Find 6% of $85 in an applied context (tip on a bill). Teaching: real-world.
- **Practice sequence:**
  - Concept check (3): Direct percentage of quantity.
  - Independent practice (6, progressive): Q1–2 round percentages; Q3–4 non-round percentages; Q5 applied money contexts; Q6 combined multi-step.
- **Common pitfalls:**
  - Forgetting to divide by 100
  - Arithmetic errors in the multiplication
  - Missing units in the answer (dollars, kg, etc.)

##### Section 3: Expressing One Quantity as a Percentage of Another (15 min)
- **Objective:** Express one quantity as a percentage of another (percentage composition).
- **Key concept:** (part / whole) × 100% = percentage. E.g., 15 out of 60 = (15/60) × 100% = 25%.
- **Content:** Show workflow. Applied contexts: exam scores (percent correct), composition (percent of budget), success rates.
- **Diagrams:**
  - [DIAG: percent_bar | shows=percent bar showing 15 out of 60 = 25% | labels=part, whole | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Express 15 out of 60 as a percentage: 25%. Teaching: (part/whole) × 100%.
  2. Express 42 out of 56 as a percentage: 75%. Teaching: simplification before percent.
  3. Applied: a student scored 68 out of 80 on a test; express as a percentage. Teaching: real-world.
- **Practice sequence:**
  - Concept check (3): Direct expression as percentage.
  - Independent practice (6, progressive): Q1–2 simple ratios to percent; Q3–4 requiring simplification; Q5 test-score applications; Q6 combined multi-step.
- **Common pitfalls:**
  - Wrong denominator (using part instead of whole)
  - Forgetting the × 100%
  - Missing the % sign in the final answer

##### Structured Problem Solving (10 min)
- **Task:** A student scored 68 out of 80 in Maths and 42 out of 60 in Science. Students (a) express each score as a percentage, and (b) determine which subject the student performed better in.
- **Diagrams:** [DIAG: percent_bar | shows=two percent bars comparing the two subjects | labels=Maths, Science | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (conversions)
- 4 Qs mirroring Section 2 practice sequence (percentage of a quantity)
- 4 Qs mirroring Section 3 practice sequence (expressing as a percentage)

---

#### Wk 38 · Percentages 2: Increase, Decrease & Financial Applications

**Syllabus:** MA4-FRC-C-01
**Learning intentions:**
- Calculate percentage increase and decrease
- Apply percentages to discounts and sale prices
- Apply percentages to Goods and Services Tax (GST) at the current NSW/Australian rate
- Solve applied problems combining multiple percentage adjustments

**Prerequisite:** Wk 37 percentages basics (conversions, percent of a quantity, expressing as percent).

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 37 basic percentages; extend to real-world financial applications.
- **Retrieval Qs:** 5 questions from Wk 37 — convert 60% to fraction, find 20% of 150, express 15 out of 60 as %, convert 0.35 to %, apply percent to money context.

##### Section 1: Percentage Increase & Decrease (15 min)
- **Objective:** Calculate a new value after a percentage increase or decrease.
- **Key concept:** Increase: new = original × (1 + percent/100) = original × (100 + percent)%. Decrease: new = original × (1 − percent/100) = original × (100 − percent)%.
- **Content:** Show both workflows. Prefer the "multiplier" approach for efficiency (multiply by 1.15 for a 15% increase, 0.85 for a 15% decrease). Include applied contexts.
- **Diagrams:**
  - [DIAG: percent_bar | shows=percent bar illustrating a 20% increase from $80 to $96 | labels=original, increase, new value | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Increase $80 by 20%: 80 × 1.20 = 96. Teaching: increase multiplier.
  2. Decrease $150 by 15%: 150 × 0.85 = 127.50. Teaching: decrease multiplier.
  3. Compound increase: increase $100 by 10% then by another 20%. Teaching: successive multipliers.
- **Practice sequence:**
  - Concept check (3): Direct increase and decrease.
  - Independent practice (6, progressive): Q1–2 percentage increase; Q3–4 percentage decrease; Q5 successive changes; Q6 applied combined.
- **Common pitfalls:**
  - Adding the percentage as a raw number to the original (invalid — must convert)
  - Using wrong multiplier direction
  - Averaging percentages incorrectly for successive changes

##### Section 2: Discounts, Sale Prices & GST (15 min)
- **Objective:** Apply percentages to discount and sale price calculations, and to GST (Goods and Services Tax).
- **Key concept:** Discount: price × (1 − discount%/100). GST: price × 1.10 (adds 10% GST at the current Australian rate) or price × (1 + GST/100). Reverse: to find pre-GST price, divide by 1.10.
- **Content:** Show discount workflow (marked-down price = original × (1 − discount%)). Show GST addition (final price = pre-GST × 1.10). Include applied contexts.
- **Diagrams:**
  - [DIAG: applied_context | shows=receipt-style layout showing original price, discount amount, sale price, and GST | labels=each line item | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Calculate sale price after 25% discount on $240. Teaching: sale price = 240 × 0.75 = $180.
  2. Add 10% GST to a pre-GST price of $60. Teaching: final = 60 × 1.10 = $66.
  3. Reverse: given a GST-inclusive price of $77, find the pre-GST price. Teaching: 77 / 1.10 = $70.
- **Practice sequence:**
  - Concept check (3): Direct discount and GST.
  - Independent practice (6, progressive): Q1–2 discount calculations; Q3–4 GST addition; Q5 reverse GST; Q6 combined applied.
- **Common pitfalls:**
  - Subtracting GST from GST-inclusive price directly (should divide by 1.10 for reverse)
  - Applying discount as an addition
  - Using wrong GST rate (must be current Australian rate — pipeline notes current rate)

##### Section 3: Combined Percentage Applications (15 min)
- **Objective:** Solve multi-step problems combining discount, GST, and other percentage adjustments.
- **Key concept:** Multiple percentage adjustments applied sequentially. Order matters when applying to different bases.
- **Content:** Show sequenced applications. Applied contexts: shopping with discount then GST, retail markup then discount, wholesale to retail chains.
- **Diagrams:**
  - [DIAG: applied_context | shows=multi-step discount-then-GST scenario | labels=each stage of the calculation | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Apply 20% discount then 10% GST to $200. Teaching: sequential application.
  2. Compare "20% off then GST" vs "GST then 20% off" — verify they give the same result. Teaching: order equivalence for multiplicative operations.
  3. Complex applied: retailer markup + discount + GST. Teaching: multi-stage business context.
- **Practice sequence:**
  - Concept check (3): Basic combined applications.
  - Independent practice (6, progressive): Q1–2 discount then GST; Q3–4 markup then discount; Q5 reverse problems; Q6 challenging multi-stage.
- **Common pitfalls:**
  - Adding percentages instead of applying sequentially
  - Wrong order of operations in specific contexts (some legally must be one order)
  - Rounding errors compounding across stages

##### Structured Problem Solving (10 min)
- **Task:** A jacket has a list price of $180. It is on sale with a 30% discount. Students calculate (a) the sale price, and (b) the total including GST at 10%.
- **Diagrams:** [DIAG: applied_context | shows=jacket price tag with markup and discount | labels=list price, discount, sale price, GST, total | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (increase/decrease)
- 4 Qs mirroring Section 2 practice sequence (discount and GST)
- 4 Qs mirroring Section 3 practice sequence (combined)

---

#### Wk 39 · REVISION — Y6 T4 (Y7 Preview Content)

**Syllabus:** MA4-INT-C-01, MA4-FRC-C-01
**Learning intentions:**
- Consolidate content from Wk 31–38 across Directed Numbers, Factors/Multiples, Fractions, Decimals, and Percentages
- Practise mixed-topic questions matching the test format (MCQ, short answer, extended-response)
- Identify individual weaknesses and rehearse test technique under time pressure
- Address common pitfalls flagged across the term's lessons

**Prerequisite:** All Wk 31–38 content.

**Note:** Revision lesson — no new content. Pure consolidation, mixed practice, and test-format rehearsal. Modified 90-minute structure (10-min warm-up + 3 × 25-min consolidation sections). No Structured Problem Solving section; take-home is a full-length practice test.

##### Warm-up Recap (10 min)
Rapid-fire questions spanning the term — 8–10 short items each answerable in 30–60 seconds. Coverage: order directed numbers using < and >, add/subtract directed numbers, multiply directed numbers, apply BODMAS with signs, find HCF, find LCM, simplify a fraction, add fractions with LCD, multiply fractions, convert fraction to decimal, round a decimal to a given number of decimal places using ≈, classify a decimal as terminating or recurring, identify whether a given number is rational or irrational, apply percentage to a quantity, calculate discount. No worked solutions during warm-up — quick check-and-move.

##### Section 1: Directed Numbers, Factors & Multiples Consolidation (25 min)
- **Focus:** Wk 31–33 content — directed numbers arithmetic (all four operations + BODMAS), factors, multiples, HCF, LCM.
- **Practice set (10 Qs, progressive):**
  - Q1–2: Directed number addition and subtraction
  - Q3–4: Directed number multiplication and division
  - Q5–6: BODMAS with directed numbers
  - Q7–8: Factors, multiples, divisibility rules
  - Q9: HCF and LCM using prime factorisation
  - Q10: Challenge — multi-step problem crossing directed numbers and HCF/LCM
- **Reminders (common pitfalls callback):** sign rules for multiplication and division; BODMAS order; distinguish factors and multiples; use LCM for LCD.

##### Section 2: Fractions, Decimals & Number Classification Consolidation (25 min)
- **Focus:** Wk 34–36 content — equivalent fractions, mixed numbers, addition/subtraction/multiplication/division of fractions, decimal notation and operations, fraction-decimal conversion, rounding with ≈ notation, terminating vs recurring decimals, rational and irrational numbers.
- **Practice set (12 Qs, progressive):**
  - Q1–2: Simplify fractions and convert between mixed/improper; order three fractions with unlike denominators
  - Q3–4: Add/subtract fractions with LCD, including subtracting a fraction from a whole number
  - Q5–6: Multiply/divide fractions (including mixed numbers) with the counter-intuition check (multiplying by a value between 0 and 1 makes result smaller)
  - Q7: Decimal operations (mix of add/subtract/multiply/divide)
  - Q8: Round decimals to specified decimal places using ≈ notation, and judge when approximation is appropriate for a given context
  - Q9: Classify decimals as terminating or recurring; write recurring decimals using dot or vinculum notation
  - Q10: Identify whether each number in a mixed set (fractions, decimals, percentages, √2, π) is rational or irrational, and justify
  - Q11: Fraction-decimal conversion (including recurring)
  - Q12: Challenge — applied problem crossing fractions, decimals, rounding, and classification
- **Reminders (common pitfalls callback):** simplify to lowest terms; find LCD before add/subtract; keep-change-flip for division; align decimal points for addition/subtraction; use ≈ (not =) after rounding; recurring decimals are still rational; √2 and π are irrational (their decimal expansions never terminate and never recur).

##### Section 3: Percentages Consolidation (25 min)
- **Focus:** Wk 37–38 content — percentage/fraction/decimal conversions, percent of a quantity, expressing as a percentage, increase/decrease, discount, GST, combined applications.
- **Practice set (10 Qs, progressive):**
  - Q1–2: Three-way conversions (percent/fraction/decimal)
  - Q3–4: Percent of a quantity, expressing as a percentage
  - Q5–6: Percentage increase and decrease
  - Q7–8: Discount and GST application
  - Q9: Reverse GST or reverse discount problem
  - Q10: Challenge — multi-stage financial problem
- **Reminders (common pitfalls callback):** divide by 100 for percent conversion; multiplier method for increase/decrease; use current GST rate; divide (not subtract) for reverse GST.

##### Take-home Practice (assigned as homework, completed before Wk 40)
Full practice test — 100 marks, 90 minutes, A/B/C format matching the Wk 40 test structure. Students complete under timed exam conditions and mark using provided solutions before attending Wk 40.

---

#### Wk 40 · TEST — Y6 T4 (Y7 Preview)

**Syllabus:** MA4-INT-C-01, MA4-FRC-C-01
**Format:** 90-minute in-class test, 100 marks total, calculators permitted throughout.

##### Pre-test Revision (~10 min before test starts)
Final quick recall — key rules (sign rules for directed numbers, BODMAS, divisibility, HCF/LCM prime factorisation, fraction operations, decimal alignment, rounding with ≈, terminating vs recurring notation, rational vs irrational definition, percent formulas, GST multiplier), and test technique reminders (show working, check signs, verify reasonableness, use ≈ not = after rounding).

##### Section A — MCQ (20 marks, ~15 min)
- **Content coverage:** Fluency across the term — order directed numbers using < or >, add/subtract/multiply/divide with signs, apply BODMAS, identify factors and multiples, calculate HCF/LCM, simplify a fraction, add/subtract fractions with LCD, multiply/divide fractions, decimal operations, fraction-decimal conversion, round a decimal to a specified number of decimal places using ≈, classify a decimal as terminating or recurring, identify a rational vs irrational number, percentage conversions, percent of a quantity, discount, GST.
- **Question count:** 10 questions × 2 marks each.
- **Diagrams provided:** Number lines, small figures for fraction/percent contexts.

##### Section B — Short Answer (50 marks, ~40 min)
- **Content coverage:** Standard application questions — evaluate BODMAS expression with directed numbers; find HCF/LCM using prime factorisation; order three fractions with unlike denominators; add/subtract fractions with different denominators (including subtracting a fraction from a whole number); multiply/divide fractions (including mixed); decimal arithmetic; round decimals to a specified precision using ≈; classify given decimals as terminating or recurring with dot/vinculum notation; classify a mixed set of numbers as rational or irrational with brief justification; convert between fractions, decimals, and percentages; calculate percent of a quantity; percent increase/decrease; sale price with discount; add GST to a pre-GST price.
- **Question count:** 8–10 multi-step questions.
- **Diagrams provided:** Percent bars, fraction bars for supporting visualisations.

##### Section C — Tiered Difficulty (30 marks, ~35 min)
- **Content coverage:** Extended-response questions — real-world problem requiring directed numbers arithmetic (e.g., temperature or banking); recipe scaling using fractions; multi-item receipt with GST; multi-stage percentage problem (discount then GST, or reverse GST); LCM/HCF applied context.
- **Question count:** 3–5 extended-response questions, with the final question at Challenge tier.
- **Diagrams provided:** Applied context figures, number lines, receipt layouts.

---

### YEAR 7 TERM 1 (Wk 1–10) — Algebraic Techniques, Algebraic Equations & Ratios

---

#### Wk 1 · Algebraic Techniques 1: Pronumerals, Variables & Expressions

**Syllabus:** MA4-ALG-C-01
**Learning intentions:**
- Understand pronumerals (variables) as symbols standing for unknown or changing numbers
- Translate word phrases into algebraic expressions
- Substitute given values into algebraic expressions and evaluate
- Distinguish algebraic expressions from equations

**Prerequisite:** Y6 T4 Wk 40 (Y6 T4 term test); Wk 31–32 directed numbers (arithmetic fluency needed for substitution).

##### Revision/Recap (15 min)
- **Focus:** Introduce algebra as the natural extension of arithmetic. Reactivate directed number arithmetic (for substitution with negatives) and BODMAS from Y6 T4.
- **Retrieval Qs:** 5 questions from Y6 T4 Wk 40 (term test) — evaluate a BODMAS expression with directed numbers, find HCF, add fractions with LCD, calculate percent of a quantity, apply GST.

##### Section 1: Pronumerals and Variables (15 min)
- **Objective:** Understand that a pronumeral is a letter symbol used to represent an unknown or variable number; use appropriate notation.
- **Key concept:** Pronumeral (or variable) = a letter that stands for a number. Conventionally lowercase (n, x, y). Same pronumeral used twice in one expression represents the same value. Different pronumerals may represent different values. **Standard algebraic notation conventions:** (i) the multiplication sign is omitted between a number and a pronumeral or between two pronumerals — 2 × n is written 2n, and a × b is written ab; (ii) repeated multiplication is written using index notation — n × n = n² and n × n × n = n³; (iii) division is written as a fraction — n ÷ 2 is written n/2; (iv) the coefficient (number multiplied) is written before the pronumeral(s) — 2n, not n2.
- **Content:** Introduce pronumerals through concrete contexts: "if x is a person's age," "if n is the number of items in a bag." Present each of the four notation conventions with side-by-side arithmetic and algebraic forms. Distinguish pronumerals from constants.
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=word phrase "3 times a number" alongside the algebraic expression 3n with n labelled as the pronumeral | labels=word form, algebraic form, pronumeral | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Assign a pronumeral to an unknown quantity in a word context. Teaching: choosing meaningful letters and defining the pronumeral clearly.
  2. Interpret algebraic notation: what does 3n mean? What does 5x + 2 mean? Teaching: reading algebra as compact arithmetic.
  3. Recognise that repeated use of a pronumeral means the same value (e.g., 2n + n = 3n). Teaching: consistent-value principle.
- **Practice sequence:**
  - Concept check (3): Basic pronumeral identification.
  - Independent practice (6, progressive): Q1–2 assign pronumerals; Q3–4 interpret algebraic notation; Q5 identify same-value repetition; Q6 combined problem.
- **Common pitfalls:**
  - Thinking a pronumeral represents a specific fixed number rather than a variable
  - Missing the multiplication convention (3n means 3 × n)
  - Treating different pronumerals as equal by default

##### Section 2: Writing Algebraic Expressions (15 min)
- **Objective:** Translate word phrases into algebraic expressions using standard operation keywords.
- **Key concept:** Common word phrases map to operations: "sum/plus/total" → +; "difference/less than" → − (careful with order); "product/times/of" → ×; "quotient/divided by" → ÷. Multi-part phrases combine these.
- **Content:** Show translation of common phrases. Emphasise order-sensitivity with "less than" (5 less than x is x − 5, not 5 − x). Include multi-step expressions with brackets.
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=common word phrases in one column translated to algebra in the other | labels=phrase, expression | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Word → algebra: "Five more than a number" → n + 5. Teaching: "more than" order.
  2. Word → algebra: "Three times the sum of x and 2" → 3(x + 2). Teaching: brackets for grouped operations.
  3. Algebra → word (reverse direction): given the expression 4y − 7, describe it in words as "seven less than four times a number y" or "four times y, minus seven." Teaching: reverse translation — read the expression aloud and check that the words match the algebra.
- **Practice sequence:**
  - Concept check (3): Direct translation, including one algebra-to-words item.
  - Independent practice (6, progressive): Q1–2 simple phrases word→algebra; Q3 "less than" and order-sensitive; Q4 write a word description for a given algebraic expression (algebra→word); Q5 phrases requiring brackets; Q6 applied real-world context.
- **Common pitfalls:**
  - Order reversal on "less than" (writing 5 − x instead of x − 5)
  - Missing brackets where they change meaning
  - Confusing "and" (add) with "of" (multiply)

##### Section 3: Substituting Values into Expressions (15 min)
- **Objective:** Substitute given numerical values for pronumerals and evaluate the resulting expression.
- **Key concept:** Substitution: replace each pronumeral with its given value (using brackets around negatives), then evaluate using BODMAS.
- **Content:** Show substitution workflow with attention to signs. Include multi-variable expressions and negative values. Emphasise brackets around substituted negatives (e.g., substitute x = −3 into x² gives (−3)² = 9, not −9).
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=substitution x² + 2x when x = −3 as (−3)² + 2(−3) = 9 − 6 = 3 | labels=each substitution step | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Evaluate 3n + 5 when n = 4. Teaching: direct substitution.
  2. Evaluate 2a − b when a = 3 and b = 7. Teaching: two-variable substitution.
  3. Evaluate x² + 2x when x = −3 using brackets. Teaching: brackets around negative substitutions.
- **Practice sequence:**
  - Concept check (3): Direct evaluation.
  - Independent practice (6, progressive): Q1–2 single variable with positive; Q3–4 multi-variable; Q5 with negative values (using brackets); Q6 combined applied context.
- **Common pitfalls:**
  - Missing brackets when substituting negative values (leads to wrong sign)
  - Wrong BODMAS order after substitution
  - Confusing x² (squared) with 2x (doubled)

##### Structured Problem Solving (10 min)
- **Task:** A phone plan charges a $30 monthly fee plus $0.15 per minute of calls. Students (a) write an algebraic expression for the total monthly cost when m minutes are used, and (b) evaluate the cost for m = 100 and m = 250 minutes.
- **Diagrams:** [DIAG: applied_context | shows=phone plan cost structure with fixed and variable components | labels=fixed fee, per-minute rate, minutes used | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (pronumerals and variables)
- 4 Qs mirroring Section 2 practice sequence (writing expressions)
- 4 Qs mirroring Section 3 practice sequence (substitution)

---

#### Wk 2 · Algebraic Techniques 2: Operations, Like Terms & BODMAS

**Syllabus:** MA4-ALG-C-01
**Learning intentions:**
- Identify like terms and combine them by addition/subtraction
- Multiply and divide algebraic terms, including with coefficients and simple powers
- Apply BODMAS to simplify algebraic expressions
- Simplify multi-step expressions systematically

**Prerequisite:** Wk 1 pronumerals, expressions, and substitution; Y6 T4 BODMAS with directed numbers.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 1 expression writing and substitution; extend to formal operations on algebraic terms.
- **Retrieval Qs:** 5 questions from Wk 1 — assign pronumerals to a word problem, translate "5 less than a number", substitute positive value into an expression, substitute negative value, interpret 3n × 2.

##### Section 1: Like Terms — Addition and Subtraction (15 min)
- **Objective:** Identify like terms; combine them by adding or subtracting coefficients.
- **Key concept:** Like terms have the same variable(s) raised to the same power(s). Only like terms can be combined. Different variables or different powers cannot be combined. **The associative and commutative properties of arithmetic extend to algebra:** addition and multiplication of algebraic terms can be done in any order and grouped in any way (e.g., 3x + 5y − 2x = 3x − 2x + 5y = x + 5y — commutative reordering to group like terms; and 2 × (3x × 4) = (2 × 3) × 4x — associative regrouping).
- **Content:** Show identification of like terms (3x and 5x are like; 3x and 3x² are not; 3xy and 5xy are like). Include multi-variable expressions. Emphasise sign handling when combining.
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=expression 3x + 5y − 2x + y simplified to x + 6y with like terms grouped | labels=like terms grouped | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Combine like terms: 3x + 5x = 8x. Teaching: direct addition.
  2. Combine with mixed signs: 5x − 3x + 2x = 4x. Teaching: sign management.
  3. Multi-variable expression: 3x + 5y − 2x + y. Teaching: group by variable, then combine.
- **Practice sequence:**
  - Concept check (3): Direct like-term identification.
  - Independent practice (6, progressive): Q1–2 single variable; Q3–4 multi-variable; Q5 with mixed signs and powers; Q6 challenging with multiple variable types.
- **Common pitfalls:**
  - Combining unlike terms (e.g., 3x + 3x² incorrectly)
  - Sign errors when combining
  - Missing that a and 1a are the same

##### Section 2: Multiplication and Division of Terms (15 min)
- **Objective:** Multiply and divide algebraic terms including coefficients and simple index products.
- **Key concept:** For multiplication: multiply coefficients, multiply variables (same base → use index law aᵐ × aⁿ = aᵐ⁺ⁿ). For division: divide coefficients, divide variables using aᵐ ÷ aⁿ = aᵐ⁻ⁿ.
- **Content:** Show workflow. Include index products at introductory level. Note that different variables stay separate (2x × 3y = 6xy, not 6z).
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=2x³ × 3x² = 6x⁵ using multiplication of coefficients and index law | labels=each step | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. Multiply 3x × 4y = 12xy. Teaching: coefficient multiplication, keep different variables.
  2. Multiply 2x³ × 3x² = 6x⁵. Teaching: coefficients + index law.
  3. Divide 12x⁵ ÷ 4x²= 3x³. Teaching: coefficient division + subtracting exponents.
  4. Simplify the algebraic fraction (6x²y)/(9xy) by cancelling common factors: 6/9 simplifies to 2/3; x²/x = x; y/y = 1; result = 2x/3. Teaching: algebraic fractions simplified by treating numerator and denominator as products and cancelling common numerical and variable factors.
- **Practice sequence:**
  - Concept check (3): Direct multiplication and division, including one algebraic fraction.
  - Independent practice (6, progressive): Q1–2 different variables (no index law needed); Q3 same variable with index law; Q4 division; Q5 simplify an algebraic fraction; Q6 combined multi-factor including a fraction form.
- **Common pitfalls:**
  - Adding exponents in division (should subtract)
  - Combining different variables into one
  - Coefficient errors

##### Section 3: BODMAS with Algebraic Expressions (15 min)
- **Objective:** Apply BODMAS to simplify complex algebraic expressions combining multiple operations.
- **Key concept:** BODMAS applies to algebra the same way as arithmetic. Brackets first, then powers, then multiplication and division (left to right), then addition and subtraction (left to right).
- **Content:** Show multi-step simplification with careful order. Include expressions with brackets, powers, and mixed operations.
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=2x² + 3x × 4 − 5 simplified step-by-step using BODMAS | labels=each BODMAS step | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Simple: 3x × 2 + 4x. Teaching: multiplication before addition.
  2. With brackets: 2(x + 3) + 4x. Teaching: brackets first via distributive.
  3. Combined: 3x² − x × 5 + 2. Teaching: full BODMAS with algebraic terms.
- **Practice sequence:**
  - Concept check (3): Basic BODMAS.
  - Independent practice (6, progressive): Q1–2 mixed operations no brackets; Q3–4 with brackets; Q5 with powers; Q6 combined multi-step.
- **Common pitfalls:**
  - Ignoring BODMAS and evaluating left-to-right
  - Missing brackets in complex expressions
  - Confusing 3x² with (3x)²

##### Structured Problem Solving (10 min)
- **Task:** Simplify the expression 4(x + 2) − 3x + 2x² − x × 5. Students apply BODMAS carefully, expanding the bracket, combining like terms, and showing all working.
- **Diagrams:** [DIAG: algebra_derivation | shows=blank workflow layout | labels=each step | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (like terms)
- 4 Qs mirroring Section 2 practice sequence (multiplication and division)
- 4 Qs mirroring Section 3 practice sequence (BODMAS)

---

#### Wk 3 · Algebraic Techniques 3: Distributive Law & Word Problems

**Syllabus:** MA4-ALG-C-01
**Learning intentions:**
- Apply the distributive law a(b + c) = ab + ac to expand single brackets
- Expand and simplify expressions with multiple brackets
- Translate multi-step word problems into algebraic expressions
- Combine expansion and word-problem skills in applied contexts

**Prerequisite:** Wk 2 like terms, multiplication of algebraic terms, BODMAS.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 2 operations on algebraic terms; extend to formal expansion via distributive law.
- **Retrieval Qs:** 5 questions from Wk 2 — combine like terms, multiply algebraic terms with same base, divide algebraic terms, simplify BODMAS expression, simplify expression with mixed signs.

##### Section 1: Distributive Law — Single Bracket (15 min)
- **Objective:** Apply a(b + c) = ab + ac to expand single brackets, including with negative multipliers and variable factors.
- **Key concept:** **Grouping symbols (brackets) enclose an expression that must be treated as a single quantity — the operation outside the brackets applies to everything inside.** The distributive law makes this explicit for multiplication: a(b + c) means "a times the whole quantity (b + c)", which equals ab + ac. Multiply the factor outside the bracket by every term inside, keeping signs consistent throughout.
- **Content:** Show distribution via area model as intuitive justification. Apply with positive, negative, and variable multipliers. Emphasise applying the sign consistently to every term.
- **Diagrams:**
  - [DIAG: area_model | shows=area model of 3(x + 5) = 3x + 15 with rectangle split | labels=each part | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Expand 3(x + 4) = 3x + 12. Teaching: standard distribution.
  2. Expand −2(x − 3) = −2x + 6. Teaching: negative multiplier — attend to signs.
  3. Expand 5x(2x + 3) = 10x² + 15x. Teaching: variable multiplier requiring index law.
- **Practice sequence:**
  - Concept check (3): Basic distribution.
  - Independent practice (6, progressive): Q1–2 positive multiplier; Q3–4 negative multiplier; Q5 variable multiplier; Q6 combined with numerical simplification.
- **Common pitfalls:**
  - Missing the sign on the second term inside the bracket
  - Not applying the multiplier to every term
  - Sign errors from careless bracketing

##### Section 2: Multiple Brackets & Combining Like Terms (15 min)
- **Objective:** Expand multi-bracket expressions and simplify by combining like terms.
- **Key concept:** Expand each bracket using distributive law, then combine like terms across the full expression.
- **Content:** Show workflow for two- and three-bracket expressions. Include subtraction between brackets (which requires careful sign management).
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=3(x + 2) − 2(x − 5) expanded to 3x + 6 − 2x + 10 then simplified to x + 16 | labels=each stage | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Expand and simplify 3(x + 2) + 4(x − 1). Teaching: two brackets, both positive multipliers.
  2. Expand and simplify 3(x + 2) − 2(x − 5). Teaching: subtraction between brackets, sign management.
  3. Three-bracket expression: 2(x + 3) + 3(2x − 1) − (x + 4). Teaching: multiple brackets combined.
- **Practice sequence:**
  - Concept check (3): Basic multi-bracket.
  - Independent practice (6, progressive): Q1–2 two positive multipliers; Q3–4 with subtraction between; Q5 three brackets; Q6 challenging multi-step.
- **Common pitfalls:**
  - Missing the sign flip when subtracting a bracket
  - Not simplifying by combining like terms after expansion
  - Errors in the arithmetic combination

##### Section 3: Word Problems — Setting Up Expressions (15 min)
- **Objective:** Translate multi-step word problems into algebraic expressions, defining pronumerals and building expressions.
- **Key concept:** (1) Define the variable clearly. (2) Express other quantities in terms of the variable. (3) Build the required expression using appropriate operations.
- **Content:** Show workflow. Include contexts: age problems (my sister is 3 years younger), cost problems (total cost of items), geometry (perimeter and area expressions), and mixture-type contexts.
- **Diagrams:**
  - [DIAG: applied_context | shows=word problem context with pronumeral assignment and expression building | labels=variable definition, related quantities | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Age problem: "If my sister is 5 years younger than me, and I am n years old, write an expression for my sister's age" → n − 5. Teaching: single-variable age.
  2. Cost problem: "Write an expression for the total cost of x pens at $2 each and y books at $8 each" → 2x + 8y. Teaching: multi-variable cost.
  3. Geometry: "Write an expression for the perimeter of a rectangle with length (2x + 3) cm and width x cm" → 2(2x + 3) + 2x = 6x + 6. Teaching: geometric expression.
- **Practice sequence:**
  - Concept check (3): Direct word-to-expression translation.
  - Independent practice (6, progressive): Q1–2 age/relationship problems; Q3–4 cost problems; Q5 geometry perimeter/area; Q6 combined multi-part.
- **Common pitfalls:**
  - Wrong pronumeral assignment
  - Missing units or units confusion
  - Not simplifying the final expression

##### Structured Problem Solving (10 min)
- **Task:** A rectangle has length (3x + 2) cm and width (x + 1) cm. Students (a) write an expression for its perimeter, (b) simplify the expression, and (c) evaluate the perimeter when x = 4.
- **Diagrams:** [DIAG: applied_context | shows=rectangle with labelled sides | labels=length (3x+2), width (x+1) | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (distributive law)
- 4 Qs mirroring Section 2 practice sequence (multiple brackets)
- 4 Qs mirroring Section 3 practice sequence (word problems)

---

#### Wk 4 · Algebraic Equations 1: Solving Equations & Unknowns on Both Sides

**Syllabus:** MA4-EQU-C-01
**Learning intentions:**
- Understand the balance principle: do the same to both sides
- Solve one-step and two-step linear equations
- Solve equations with the pronumeral on both sides
- Verify solutions by substituting back into the original equation

**Prerequisite:** Wk 3 distributive law and algebraic manipulation; Wk 1 substitution.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 3 expansion and word-problem setup; extend to solving equations that arise from these expressions.
- **Retrieval Qs:** 5 questions from Wk 3 — expand a single bracket, expand with negative multiplier, expand and simplify two brackets with subtraction, write an expression for a cost problem, evaluate a perimeter expression.

##### Section 1: Balance Principle & One/Two-Step Equations (15 min)
- **Objective:** Solve equations using the balance principle — whatever is done to one side must be done to the other.
- **Key concept:** Solve to find the pronumeral value that makes the equation true. Apply reverse (inverse) operations to isolate the pronumeral, keeping both sides balanced.
- **Content:** Introduce the balance analogy (scales). Show one-step (a single operation to reverse) then two-step (two reverses). Progress to equations requiring both add/subtract and multiply/divide steps.
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=2x + 5 = 13 solved by subtracting 5 then dividing by 2, arriving at x = 4 | labels=each step, balance kept | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. One-step: x + 7 = 12 → x = 5. Teaching: single reverse operation.
  2. Two-step: 2x + 5 = 13 → x = 4. Teaching: reverse in correct order (subtract before divide).
  3. Two-step with negative coefficient: −3x + 8 = 2 → x = 2. Teaching: sign management with negative coefficient.
- **Practice sequence:**
  - Concept check (3): Direct solving.
  - Independent practice (6, progressive): Q1–2 one-step; Q3–4 two-step positive coefficient; Q5 negative coefficient; Q6 combined applied.
- **Common pitfalls:**
  - Wrong order of reverse operations
  - Sign errors when transposing
  - Applying an operation to only one side

##### Section 2: Equations with Unknowns on Both Sides (15 min)
- **Objective:** Solve equations where the pronumeral appears on both sides by first collecting variables to one side.
- **Key concept:** Move all variable terms to one side, constants to the other, then apply Section 1 techniques to solve.
- **Content:** Show workflow: identify variable-containing terms, move to one side (usually the side with the larger coefficient), then solve. Include cases where result is a fraction or negative.
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=5x − 3 = 2x + 6 with 2x moved from right to left giving 3x − 3 = 6, then solved | labels=each step | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Solve 5x − 3 = 2x + 6. Teaching: collect variables on the side with the larger coefficient.
  2. Solve 4x + 5 = 7x − 4. Teaching: variables on the right initially, move left.
  3. Solve equation resulting in a fractional or negative solution. Teaching: handle non-integer solutions.
- **Practice sequence:**
  - Concept check (3): Direct both-sides solving.
  - Independent practice (6, progressive): Q1–2 basic both-sides; Q3–4 with larger coefficient on right; Q5 fractional solutions; Q6 combined multi-step.
- **Common pitfalls:**
  - Sign errors when transposing across the equals sign
  - Missing that constants must also transpose to the appropriate side
  - Not simplifying the coefficient after collection

##### Section 3: Verification & Simple Applications (15 min)
- **Objective:** Verify solutions by substitution; solve simple word-problem equations.
- **Key concept:** Verification confirms the solution: substitute back into the original equation to check both sides equal. For word problems, translate the situation to an equation, solve, then interpret.
- **Content:** Show verification workflow. Introduce simple word problems that lead to two-step equations. Emphasise the reasoning check against the original problem context.
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=solution x = 4 verified by substituting into 2x + 5 = 13: 2(4) + 5 = 13 ✓ | labels=substitute, verify | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Verify a given solution by substitution. Teaching: substitution check.
  2. Word problem: "I think of a number, double it and add 3. The result is 17. Find the number." Set up 2x + 3 = 17, solve. Teaching: setup + solve + verify.
  3. Word problem with variables on both sides: "Twice a number plus 5 equals three times the number minus 2." Set up 2x + 5 = 3x − 2, solve. Teaching: two-sides applied.
- **Practice sequence:**
  - Concept check (3): Verification.
  - Independent practice (6, progressive): Q1–2 verify given solutions; Q3–4 simple word problems; Q5 word problems with both sides; Q6 combined applied.
- **Common pitfalls:**
  - Skipping verification
  - Wrong equation setup from word problem
  - Not interpreting the numerical answer back in words

##### Structured Problem Solving (10 min)
- **Task:** Solve the equation 3(x + 2) = 2x + 15. Students expand the bracket first, collect variables on one side, solve for x, and then verify by substituting the solution back into the original equation.
- **Diagrams:** [DIAG: algebra_derivation | shows=blank workflow for expand, collect, solve, verify | labels=each stage | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (one/two-step)
- 4 Qs mirroring Section 2 practice sequence (unknowns on both sides)
- 4 Qs mirroring Section 3 practice sequence (verification and applications)

---

#### Wk 5 · Algebraic Equations 2: Equations with Grouping Symbols

**Syllabus:** MA4-EQU-C-01
**Learning intentions:**
- Solve equations containing brackets by expanding first
- Solve equations containing fractions by multiplying through by the LCD
- Solve multi-step equations combining brackets and fractions
- Verify solutions carefully

**Prerequisite:** Wk 4 solving one- and two-step equations, unknowns on both sides; Wk 3 distributive law; Y6 T4 fraction operations.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 4 equation-solving; extend to equations containing grouping symbols (brackets and fractions).
- **Retrieval Qs:** 5 questions from Wk 4 — solve two-step equation, solve equation with unknowns on both sides, verify a solution, set up equation from word problem, solve equation with fractional solution.

##### Section 1: Equations with Brackets (15 min)
- **Objective:** Solve equations containing brackets by expanding first (distributive law), then applying Wk 4 techniques.
- **Key concept:** Expand any brackets first using distributive law, then collect like terms, then solve using Wk 4 workflow.
- **Content:** Show workflow. Include equations with brackets on one side, on both sides, and with negative multipliers.
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=3(x + 4) = 2x + 15 expanded to 3x + 12 = 2x + 15, then solved | labels=each step | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Solve 3(x + 4) = 21. Teaching: expand first, then two-step solving.
  2. Solve 2(x + 3) = 3x + 4. Teaching: expand then unknowns-on-both-sides.
  3. Solve −3(x − 2) = 2(x + 5). Teaching: brackets on both sides with negative multiplier.
- **Practice sequence:**
  - Concept check (3): Basic bracket solving.
  - Independent practice (6, progressive): Q1–2 bracket on one side; Q3–4 bracket + unknowns both sides; Q5 negative multiplier; Q6 combined multi-bracket.
- **Common pitfalls:**
  - Not fully expanding before solving
  - Sign errors with negative multipliers
  - Missing a term when combining after expansion

##### Section 2: Equations with Fractions (15 min)
- **Objective:** Solve equations containing algebraic fractions by multiplying both sides by the lowest common denominator (LCD).
- **Key concept:** Multiplying both sides by the LCD clears all fractions, converting the equation to a linear equation without denominators. Then apply Wk 4 techniques.
- **Content:** Show workflow: identify the LCD from denominators, multiply both sides, simplify, solve. Include equations with numerical and algebraic denominators.
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=x/2 + x/3 = 5 with LCD 6 → 3x + 2x = 30 → 5x = 30 → x = 6 | labels=each step | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Solve x/2 + x/3 = 5 by multiplying by LCD 6. Teaching: numerical LCD workflow.
  2. Solve (x + 1)/3 = (x − 4)/2 by cross-multiplying or using LCD 6. Teaching: fractions on both sides.
  3. Solve 2x/3 + 5 = x/4 + 8 with LCD 12. Teaching: fractions plus constants.
- **Practice sequence:**
  - Concept check (3): Basic fraction-clearing.
  - Independent practice (6, progressive): Q1–2 single fraction; Q3–4 fractions on both sides; Q5 with constants; Q6 challenging with three fractions.
- **Common pitfalls:**
  - Multiplying only one side by the LCD
  - Wrong LCD (using product instead of LCM)
  - Forgetting to multiply constants by the LCD

##### Section 3: Combined Complex Equations (15 min)
- **Objective:** Solve equations combining brackets, fractions, and variables on both sides.
- **Key concept:** Apply techniques systematically: (1) clear fractions using LCD; (2) expand brackets; (3) collect like terms; (4) solve; (5) verify.
- **Content:** Show workflow for combined equations. Emphasise the strategic order (usually clear fractions first, then expand).
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=(x+1)/2 + 3(x-2) = 10 with LCD 2 applied then expansion, solving | labels=each stage | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Solve equation combining a bracket and a fraction. Teaching: clear fractions first, then expand.
  2. Solve equation with brackets on both sides and a fraction on one. Teaching: systematic approach.
  3. Applied context: an equation arising from a word problem combining multiple elements. Teaching: complex applied.
- **Practice sequence:**
  - Concept check (3): Basic combined equations.
  - Independent practice (6, progressive): Q1–2 bracket + fraction; Q3–4 with variables both sides; Q5 multi-step complex; Q6 applied word problem.
- **Common pitfalls:**
  - Wrong order of operations (expanding before clearing fractions can create more work)
  - Missing verification of the final answer
  - Sign errors compounding through the multi-step workflow

##### Structured Problem Solving (10 min)
- **Task:** Solve the equation 2(x + 3)/3 = (x − 1)/2. Students clear fractions using LCD 6, expand the resulting brackets, collect variables and constants, solve for x, and verify by substitution.
- **Diagrams:** [DIAG: algebra_derivation | shows=blank workflow for the multi-stage solution | labels=each step | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (equations with brackets)
- 4 Qs mirroring Section 2 practice sequence (equations with fractions)
- 4 Qs mirroring Section 3 practice sequence (combined complex)

---

#### Wk 6 · Algebraic Equations 3: Word Problems & Problem Solving

**Syllabus:** MA4-EQU-C-01
**Learning intentions:**
- Set up equations from real-world word problems
- Solve equations arising from applied contexts
- Verify solutions against both the equation and the original context
- Interpret numerical solutions meaningfully in the applied context

**Prerequisite:** Wk 4–5 all equation-solving techniques (one-step through combined brackets and fractions); Wk 3 word-problem expression setup.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 5 combined equation-solving; focus fully on the word-problem-to-equation setup as the key skill.
- **Retrieval Qs:** 5 questions from Wk 5 — solve equation with brackets, solve equation with fractions (numerical LCD), solve with variables on both sides + brackets, solve combined equation, verify solution.

##### Section 1: Setting Up Equations from Words (15 min)
- **Objective:** Translate real-world scenarios into algebraic equations by defining a variable and building the relationship.
- **Key concept:** (1) Read carefully. (2) Define the variable (usually the unknown). (3) Express other quantities in terms of the variable. (4) Write the equation from the given relationship. (5) Solve.
- **Content:** Show workflow. Common contexts: age problems, consecutive integers, geometry (perimeter, area), mixture problems, money problems.
- **Diagrams:**
  - [DIAG: applied_context | shows=word problem structure: define variable, express others, write equation | labels=each step | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Consecutive integers summing to 60: define n, express next two as n+1 and n+2, write equation, solve. Teaching: consecutive-integer setup.
  2. Age problem: father is 4 times son's age; in 8 years he will be 3 times son's age. Find current ages. Teaching: age problem structure.
  3. Perimeter problem: rectangle with length 3 more than twice the width; perimeter is 42 cm. Find dimensions. Teaching: geometry setup.
- **Practice sequence:**
  - Concept check (3): Direct word-problem setup.
  - Independent practice (6, progressive): Q1–2 consecutive integers or simple age; Q3–4 age problems with time change; Q5 geometry perimeter/area; Q6 combined multi-part.
- **Common pitfalls:**
  - Wrong variable definition (using the wrong unknown)
  - Missing constraints from the context
  - Errors setting up the relational equation

##### Section 2: Solving Applied Equations (15 min)
- **Objective:** Solve equations arising from word problems using techniques from Wk 4–5.
- **Key concept:** Once the equation is set up, apply the appropriate solving techniques. Simple equations may be one/two-step; complex may involve brackets and fractions.
- **Content:** Show worked applied problems end-to-end (setup + solve). Include varying complexity to match Wk 4–5 progression.
- **Diagrams:**
  - [DIAG: applied_context | shows=word problem and corresponding equation being solved | labels=setup, solve | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. Simple applied: number problems solving to a one-step equation. Teaching: end-to-end simple applied.
  2. Complex applied: geometry problem solving to an equation with brackets. Teaching: end-to-end complex applied.
  3. Mixture-type problem: two quantities combined to give a total. Teaching: applied algebra with fractions.
  4. Formula substitution and rearrangement: given the perimeter formula P = 2(l + w) and the values P = 30 cm and w = 4 cm, substitute to get 30 = 2(l + 4), then solve for l = 11 cm. Teaching: apply equation-solving techniques to formulas from other topics (perimeter, area, distance = speed × time) — substitute the known values and treat the unknown as the variable to solve for.
- **Practice sequence:**
  - Concept check (3): Direct applied solving.
  - Independent practice (6, progressive): Q1–2 simple applied; Q3–4 with brackets; Q5 with fractions; Q6 combined applied.
- **Common pitfalls:**
  - Using wrong equation-solving technique for the given equation
  - Arithmetic errors in complex multi-step problems
  - Missing verification against the equation

##### Section 3: Interpreting Solutions in Context (15 min)
- **Objective:** Verify solutions against the original word problem context and interpret meaningfully; reject solutions that violate contextual constraints.
- **Key concept:** The algebraic solution must satisfy both (a) the original equation and (b) the real-world context (positive age, integer count, etc.). Reject invalid solutions and communicate the final answer in words.
- **Content:** Show workflow: substitute algebraic solution back into the word context; check against constraints; state the final answer in the language of the problem.
- **Diagrams:**
  - [DIAG: applied_context | shows=algebraic solution being checked against word-problem constraints | labels=verify, interpret | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Verify an algebraic solution against a word-problem context. Teaching: end-to-end verification.
  2. Reject an algebraic solution that fails a contextual constraint (e.g., negative age). Teaching: contextual rejection.
  3. Multi-part word problem requiring all solutions to be interpreted. Teaching: multi-constraint check.
- **Practice sequence:**
  - Concept check (3): Direct verification.
  - Independent practice (6, progressive): Q1–2 straightforward verification; Q3–4 identifying invalid contextual solutions; Q5 multi-part interpretations; Q6 combined applied end-to-end.
- **Common pitfalls:**
  - Accepting negative answers that don't fit context
  - Failing to communicate the answer in words
  - Skipping the reasonableness check

##### Structured Problem Solving (10 min)
- **Task:** John is 5 years older than his sister Mary. In 3 years, their combined ages will be 39. Students define pronumerals, write and solve an equation, and interpret the solution to find each person's current age.
- **Diagrams:** [DIAG: applied_context | shows=age relationship with current and future | labels=Mary's age, John's age, sum in future | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (setting up equations)
- 4 Qs mirroring Section 2 practice sequence (solving applied)
- 4 Qs mirroring Section 3 practice sequence (verification and interpretation)

---

#### Wk 7 · Ratios 1: Introduction to Ratios

**Syllabus:** MA4-RAT-C-01
**Learning intentions:**
- Understand ratio as a comparison of two or more quantities with the same units
- Write ratios in the forms a:b, a to b, and a/b
- Simplify ratios to lowest terms using the HCF
- Recognise and construct equivalent ratios

**Prerequisite:** Y6 T4 Wk 33 HCF (for simplification); Y6 T4 Wk 34–36 fractions and decimals; Y7 T1 basic algebra fluency.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 6 word problems and algebra; shift focus to ratios as a way of comparing quantities. Reactivate HCF from Y6 T4.
- **Retrieval Qs:** 5 questions from Wk 6 — set up equation from age problem, solve consecutive-integer problem, solve applied problem with brackets, verify a word-problem solution algebraically, interpret solution in context.

##### Section 1: What is a Ratio? (15 min)
- **Objective:** Understand ratio as a comparison of two (or more) quantities with the same units; write ratios in standard forms.
- **Key concept:** Ratio compares quantities with the same units. Written as a:b (colon), "a to b", or a/b (fraction form). Ratios express relative size, not absolute values.
- **Content:** Introduce ratio via concrete contexts: mixing paint (2 parts blue to 3 parts white), classroom composition (girls to boys), recipe scaling. Distinguish ratio (same units) from rate (different units — coming in Y8).
- **Diagrams:**
  - [DIAG: applied_context | shows=coloured tiles or bars in ratios 2:3 and 3:5 | labels=each ratio | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. Express a comparison as a ratio: "12 girls and 15 boys in a class" → 12:15 (or simplified 4:5). Teaching: writing ratios from context.
  2. Express in three forms: 2:3 = 2 to 3 = 2/3. Teaching: equivalent notations.
  3. Applied context: express the ratio of red to blue tiles in a pattern. Teaching: real-world.
  4. **Express one part as a fraction of the whole:** in a class of 30 students, the ratio of girls to boys is 2:3. The whole is 2 + 3 = 5 parts. Girls form 2/5 of the class (2 out of every 5 students), so 2/5 × 30 = 12 girls; boys form 3/5, so 3/5 × 30 = 18 boys. Teaching: converting a ratio-part into a fraction-of-the-whole — a key move for solving many ratio problems.
- **Practice sequence:**
  - Concept check (3): Direct ratio writing, including one "what fraction of the whole is each part" item.
  - Independent practice (6, progressive): Q1–2 write ratios from contexts; Q3 convert between forms; Q4 express each part of a two- or three-part ratio as a fraction of the whole; Q5 identify order of quantities; Q6 applied real-world.
- **Common pitfalls:**
  - Confusing ratio (same units) with rate (different units)
  - Wrong order of quantities in the ratio
  - Missing that ratios need the same units before comparison

##### Section 2: Simplifying Ratios (15 min)
- **Objective:** Simplify ratios to lowest terms by dividing all parts by the HCF.
- **Key concept:** Divide every part of the ratio by their HCF to reach lowest terms. Analogous to simplifying a fraction.
- **Content:** Show simplification workflow. Include ratios with three or more parts. Include ratios requiring unit conversion first (e.g., 30 minutes : 2 hours needs conversion to same unit first).
- **Diagrams:**
  - [DIAG: algebra_derivation | shows=12:18 divided by HCF 6 to give 2:3 | labels=HCF, simplified | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Simplify 12:18 by dividing both parts by HCF 6 → 2:3. Teaching: standard workflow.
  2. Simplify 24:36:48 with HCF 12 → 2:3:4. Teaching: three-part ratio.
  3. Simplify a ratio requiring unit conversion first: 30 min : 2 hr → 30:120 → 1:4. Teaching: unit consistency before simplification.
- **Practice sequence:**
  - Concept check (3): Direct simplification.
  - Independent practice (6, progressive): Q1–2 two-part ratios; Q3–4 three-part ratios; Q5 requiring unit conversion; Q6 combined applied.
- **Common pitfalls:**
  - Not fully simplifying (missing part of the HCF)
  - Failing to convert to same units first
  - Dividing only some parts

##### Section 3: Equivalent Ratios & Comparison (15 min)
- **Objective:** Construct equivalent ratios by multiplying/dividing all parts by the same factor; compare ratios.
- **Key concept:** Equivalent ratios have the same relative size. Multiply or divide all parts by the same non-zero factor to construct equivalents. To compare two ratios, convert both to the same form (either lowest terms or common first part).
- **Content:** Show equivalence construction. Introduce comparison workflow (convert both ratios to lowest terms; if equal, ratios are equivalent).
- **Diagrams:**
  - [DIAG: applied_context | shows=equivalent ratios 2:3 = 4:6 = 6:9 shown with visual tiles | labels=each equivalent | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Find three equivalent ratios to 2:3 by multiplying by 2, 3, 4. Teaching: equivalence construction.
  2. Determine whether 4:6 and 6:9 are equivalent. Teaching: simplification-based comparison.
  3. Applied context: two paint mixes with ratios 3:5 and 6:10 — determine if they will look the same. Teaching: applied comparison.
- **Practice sequence:**
  - Concept check (3): Direct equivalence.
  - Independent practice (6, progressive): Q1–2 construct equivalent; Q3–4 identify equivalent pairs; Q5 comparison of two ratios; Q6 combined applied.
- **Common pitfalls:**
  - Multiplying/dividing only some parts (violates equivalence)
  - Not simplifying before comparing
  - Confusing equal ratios with equal numerical values

##### Structured Problem Solving (10 min)
- **Task:** In a school orchestra, the ratio of string players to wind players to percussion players is 12:8:4. Students (a) simplify this ratio, (b) determine an equivalent ratio if the numbers were tripled, and (c) state whether the ratio 6:4:2 is equivalent.
- **Diagrams:** [DIAG: applied_context | shows=orchestra sections with player counts | labels=strings, winds, percussion | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (ratio writing)
- 4 Qs mirroring Section 2 practice sequence (simplifying)
- 4 Qs mirroring Section 3 practice sequence (equivalent ratios and comparison)

---

#### Wk 8 · Ratios 2: Dividing in a Ratio, Scale Drawings & Applications

**Syllabus:** MA4-RAT-C-01
**Learning intentions:**
- Divide a given quantity into two or more parts in a specified ratio
- Read and use scale drawings and maps to determine actual distances
- Construct scale drawings from real-world dimensions
- Solve applied ratio problems

**Prerequisite:** Wk 7 ratio definition, simplification, equivalent ratios.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 7 ratio basics; extend to applied contexts requiring division of quantities and scale interpretation.
- **Retrieval Qs:** 5 questions from Wk 7 — write ratio from context, simplify a ratio, construct equivalent ratio, determine whether two ratios are equivalent, comparison of ratios.

##### Section 1: Dividing a Quantity in a Given Ratio (15 min)
- **Objective:** Divide a total quantity into parts in a specified ratio.
- **Key concept:** **This is the unitary method for ratio problems:** find the value of ONE share, then multiply to find the value of each part. Steps: (1) sum the parts of the ratio to get the total number of shares; (2) find the value of one share by dividing the total quantity by the total shares; (3) multiply each ratio part by the value of one share to get individual amounts. The unitary method also solves the reverse problem: given the value of one part, find the value of another part or the whole.
- **Content:** Show workflow: identify total shares, divide total quantity by shares, multiply by each ratio part. Include two-part and three-part divisions.
- **Diagrams:**
  - [DIAG: applied_context | shows=$60 divided in ratio 2:3 by calculating 5 shares then allocating 24 and 36 | labels=total, shares, allocation | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Divide $60 in the ratio 2:3. Teaching: standard two-part workflow.
  2. Divide 240 marbles in the ratio 3:5:4. Teaching: three-part division.
  3. Applied: three friends share a prize in the ratio 2:3:5; the total prize is $100. Find each friend's share. Teaching: real-world application.
- **Practice sequence:**
  - Concept check (3): Basic division.
  - Independent practice (6, progressive): Q1–2 two-part; Q3–4 three-part; Q5 applied money contexts; Q6 combined multi-step problem.
- **Common pitfalls:**
  - Wrong total shares (missing a part)
  - Dividing by number of parts instead of sum of shares
  - Arithmetic errors in the multiplication

##### Section 2: Scale Drawings & Maps (15 min)
- **Objective:** Read and construct scale drawings; use scale to determine actual distances from map or drawing measurements.
- **Key concept:** Scale = ratio of drawing dimension to actual dimension. Scale 1:100 means 1 cm on the drawing represents 100 cm in reality. Same units on both sides typically.
- **Content:** Introduce scale as a ratio. Show workflow both directions: (a) given actual dimension and scale, find drawing dimension; (b) given drawing dimension and scale, find actual dimension. Include map scales (1:1000, 1:100000).
- **Diagrams:**
  - [DIAG: applied_context | shows=scale drawing of a room with scale 1:50 | labels=drawing dimensions, scale, actual dimensions | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. On a map with scale 1:100000, two towns are 5 cm apart. Find the actual distance. Teaching: forward from drawing to actual.
  2. A room is 8 m long. Draw it on paper at scale 1:50. What length on paper? Teaching: reverse from actual to drawing.
  3. Applied: architect's plan of a house given at 1:100. Determine the actual dimensions of a room shown as 4 cm × 5 cm on the plan. Teaching: dimensional applied.
- **Practice sequence:**
  - Concept check (3): Basic scale application.
  - Independent practice (6, progressive): Q1–2 map/drawing to actual; Q3–4 actual to drawing; Q5 architectural applied; Q6 combined multi-step with unit conversion.
- **Common pitfalls:**
  - Wrong scale interpretation (1:100 as "hundred times" instead of "one-to-hundred")
  - Missing unit conversion
  - Confusing scale direction (drawing vs actual)

##### Section 3: Applied Ratio Problems (15 min)
- **Objective:** Solve real-world problems involving ratios: recipe scaling, mixtures, comparison of concentrations, and combined ratio scenarios.
- **Key concept:** Applied ratio problems combine simplification, division in ratio, and equivalence. Careful reading and setup are key.
- **Content:** Applied contexts — recipe scaling (making twice the batch), paint mixing (adding more of one colour), concentration (ratio of solute to solvent). Include multi-stage problems.
- **Diagrams:**
  - [DIAG: applied_context | shows=recipe with ingredients in ratio being scaled | labels=original quantities, scaling factor, new quantities | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Recipe: 2 cups flour : 3 eggs. Scale to use 6 eggs. Teaching: equivalent-ratio application.
  2. Paint mix: 2 parts blue to 5 parts white. Adding more blue to reach 4:5 — how much blue must be added to a 21-litre mix? Teaching: multi-stage.
  3. Concentration: 30 mL of concentrate mixed with 270 mL water gives ratio 1:9. Adjust to 1:5. Teaching: dilution/concentration.
- **Practice sequence:**
  - Concept check (3): Basic applied.
  - Independent practice (6, progressive): Q1–2 recipe scaling; Q3–4 mixture problems; Q5 concentration; Q6 combined multi-step.
- **Common pitfalls:**
  - Wrong scaling factor
  - Missing units in the answer
  - Confusing "adding to reach" with "replacing to reach"

##### Structured Problem Solving (10 min)
- **Task:** A cake recipe uses flour, sugar, and butter in the ratio 4:2:1. To make a larger cake using 800 g of flour in total, students calculate (a) the amounts of sugar and butter needed, and (b) the total mass of all three ingredients combined.
- **Diagrams:** [DIAG: applied_context | shows=recipe ingredients scaled | labels=flour, sugar, butter | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (dividing in a ratio)
- 4 Qs mirroring Section 2 practice sequence (scale drawings)
- 4 Qs mirroring Section 3 practice sequence (applied ratio)

---

#### Wk 9 · REVISION — Y7 T1

**Syllabus:** MA4-ALG-C-01, MA4-EQU-C-01, MA4-RAT-C-01
**Learning intentions:**
- Consolidate content from Wk 1–8 across Algebraic Techniques, Algebraic Equations, and Ratios
- Practise mixed-topic questions matching the test format (MCQ, short answer, extended-response)
- Identify individual weaknesses and rehearse test technique under time pressure
- Address common pitfalls flagged across the term's lessons

**Prerequisite:** All Wk 1–8 content.

**Note:** Revision lesson — no new content. Pure consolidation, mixed practice, and test-format rehearsal. Modified 90-minute structure (10-min warm-up + 3 × 25-min consolidation sections). No Structured Problem Solving section; take-home is a full-length practice test.

##### Warm-up Recap (10 min)
Rapid-fire questions spanning the term — 8–10 short items each answerable in 30–60 seconds. Coverage: assign a pronumeral to a word context, substitute a value into an expression, combine like terms, expand a single bracket, solve a two-step equation, solve equation with brackets, solve equation with variables on both sides, write a ratio, simplify a ratio, divide a quantity in a ratio, apply scale to a map problem. No worked solutions during warm-up — quick check-and-move.

##### Section 1: Algebraic Techniques Consolidation (25 min)
- **Focus:** Wk 1–3 content — pronumerals, writing expressions, substitution, like terms, multiplication/division of terms, BODMAS, distributive law, multiple brackets, word-problem expression setup.
- **Practice set (10 Qs, progressive):**
  - Q1–2: Write algebraic expressions from word phrases
  - Q3–4: Substitute values (including negative) into expressions
  - Q5–6: Simplify expressions by combining like terms
  - Q7–8: Expand and simplify multi-bracket expressions
  - Q9: Write an expression for a geometry perimeter/area context
  - Q10: Challenge — combined multi-step algebraic simplification
- **Reminders (common pitfalls callback):** brackets around negative substitutions; only like terms combine; expand every term of each bracket; sign flip when subtracting a bracket.

##### Section 2: Algebraic Equations Consolidation (25 min)
- **Focus:** Wk 4–6 content — solving equations from one/two-step through complex with brackets, fractions, and unknowns on both sides; word-problem-to-equation setup; verification and interpretation.
- **Practice set (10 Qs, progressive):**
  - Q1–2: Solve one/two-step equations
  - Q3–4: Solve equations with unknowns on both sides
  - Q5–6: Solve equations with brackets or fractions
  - Q7–8: Set up equation from a word problem
  - Q9: Solve applied problem end-to-end (setup + solve + interpret)
  - Q10: Challenge — complex applied problem combining brackets and fractions
- **Reminders (common pitfalls callback):** balance principle (both sides); expand brackets first; multiply through by LCD for fractions; verify against context.

##### Section 3: Ratios Consolidation (25 min)
- **Focus:** Wk 7–8 content — ratio definition, simplification, equivalence, dividing in a ratio, scale drawings, applied problems.
- **Practice set (10 Qs, progressive):**
  - Q1–2: Write and simplify a ratio
  - Q3–4: Construct and identify equivalent ratios
  - Q5–6: Divide a quantity in a given ratio
  - Q7–8: Apply scale to map/drawing problems
  - Q9: Recipe or mixture applied problem
  - Q10: Challenge — multi-stage ratio problem with scaling
- **Reminders (common pitfalls callback):** same units before comparing; sum all shares before dividing; check scale direction; multiply all parts by scaling factor consistently.

##### Take-home Practice (assigned as homework, completed before Wk 10)
Full practice test — 100 marks, 90 minutes, A/B/C format matching the Wk 10 test structure. Students complete under timed exam conditions and mark using provided solutions before attending Wk 10.

---

#### Wk 10 · TEST — Y7 T1

**Syllabus:** MA4-ALG-C-01, MA4-EQU-C-01, MA4-RAT-C-01
**Format:** 90-minute in-class test, 100 marks total, calculators permitted throughout.

##### Pre-test Revision (~10 min before test starts)
Final quick recall — key techniques (translation from words, distributive law expansion, balance principle for solving, LCD-clearing for fractional equations, dividing in a ratio, scale application), and test technique reminders (show working, verify by substitution, interpret solutions in context).

##### Section A — MCQ (20 marks, ~15 min)
- **Content coverage:** Fluency across the term — translate a word phrase to expression, substitute a value into an expression, combine like terms, expand a single bracket, solve a two-step equation, identify the correct setup for a word problem, simplify a ratio, identify equivalent ratios, apply scale, divide in a ratio.
- **Question count:** 10 questions × 2 marks each.
- **Diagrams provided:** Sample contexts for word problems, scale drawings.

##### Section B — Short Answer (50 marks, ~40 min)
- **Content coverage:** Standard application questions — write and simplify an algebraic expression; substitute and evaluate with negative values; expand and simplify a multi-bracket expression; solve a linear equation with brackets or unknowns on both sides; solve equation with fractions; set up equation from a word problem and solve; simplify and use a ratio; divide a quantity in a ratio; apply scale to find actual distance.
- **Question count:** 8–10 multi-step questions.
- **Diagrams provided:** Rectangles for algebraic-perimeter context, scale drawings for ratio context.

##### Section C — Tiered Difficulty (30 marks, ~35 min)
- **Content coverage:** Extended-response questions — complex algebraic simplification with multiple brackets and fractions; word-problem-to-equation with brackets and unknowns on both sides, including interpretation; multi-stage ratio problem combining division in a ratio with scale drawing; recipe or concentration applied problem requiring equivalent ratios and scaling.
- **Question count:** 3–5 extended-response questions, with the final question at Challenge tier.
- **Diagrams provided:** Applied context figures, scale drawings, geometric figures for algebraic-expression contexts.

---

### YEAR 7 TERM 2 (Wk 11–20) — Angle Relationships, Geometric Figures, Pythagoras & Financial Mathematics

---

#### Wk 11 · Angle Relationships 1: Angles at a Point & Angles on a Line

**Syllabus:** MA4-ANG-C-01
**Learning intentions:**
- Classify angles as acute, right, obtuse, straight, reflex, or full
- Name angles using standard notation (∠ABC or ∠B)
- Apply the fact that angles at a point sum to 360° and angles on a straight line sum to 180°
- Apply complementary (sum to 90°), supplementary (sum to 180°), and vertically opposite angle facts

**Prerequisite:** Y7 T1 Wk 10 (Y7 T1 term test); Y6 basic angle recognition.

##### Revision/Recap (15 min)
- **Focus:** Introduce formal angle relationships. Reactivate protractor use and basic angle recognition from Y6.
- **Retrieval Qs:** 5 questions from Y7 T1 Wk 10 (term test) — expand a bracket, solve a two-step equation, solve equation with unknowns on both sides, simplify a ratio, divide a quantity in a ratio.

##### Section 1: Classifying & Naming Angles (15 min)
- **Objective:** Classify angles by size; name angles using standard notation.
- **Key concept:** Acute (0°–90°), right (exactly 90°), obtuse (90°–180°), straight (exactly 180°), reflex (180°–360°), revolution (360°). Angle notation: ∠ABC where B is the vertex. **Adjacent angles** share a common vertex and a common arm (they sit next to each other and touch along one ray). Adjacent angles come up throughout this term — for example, the two angles on either side of a straight line that share the common ray are adjacent, and their sizes add to 180°.
- **Content:** Introduce classification with visual examples and precise definitions. Explain angle notation: three-letter (∠ABC), single-letter at vertex (∠B), or Greek letter (θ). Emphasise reading three-letter notation with middle letter as the vertex.
- **Diagrams:**
  - [DIAG: angle_diagram | shows=six angles illustrating each classification (acute, right, obtuse, straight, reflex, revolution) | labels=each type and size | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Classify given angles by size (e.g., 45°, 90°, 130°, 200°). Teaching: matching size to category.
  2. Name an angle in three-letter notation given a diagram with labelled vertices. Teaching: vertex-in-middle convention.
  3. Estimate the size of an angle without a protractor (e.g., "is this angle closer to 60° or 120°?"). Teaching: visual estimation skill.
- **Practice sequence:**
  - Concept check (3): Direct classification and naming.
  - Independent practice (6, progressive): Q1–2 classify by size; Q3–4 name from a diagram; Q5 estimate angle sizes; Q6 combined problem with multiple angles.
- **Common pitfalls:**
  - Confusing acute (<90°) with obtuse (>90°)
  - Wrong vertex identification in three-letter notation
  - Missing that a straight angle is exactly 180°

##### Section 2: Angles at a Point (15 min)
- **Objective:** Apply the fact that angles at a point sum to 360°; solve for unknown angles.
- **Key concept:** All angles around a single point add to 360° (a full revolution). If some angles are given, subtract from 360° to find the unknown.
- **Content:** Show workflow. Include complementary angles (sum to 90°) as a special case for right-angle contexts. Apply to find unknown angles from given values.
- **Diagrams:**
  - [DIAG: angle_diagram | shows=three angles at a point (120°, 90°, x°) summing to 360°, giving x = 150° | labels=each angle, sum equation | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Two angles at a point given (150° and 130°); find the third. Teaching: subtract sum from 360°.
  2. Three angles at a point with two given; find the third. Teaching: sum-to-360° with more angles.
  3. Complementary angles context: given one angle in a right-angle diagram, find the complement. Teaching: sum-to-90°.
- **Practice sequence:**
  - Concept check (3): Direct angle at a point.
  - Independent practice (6, progressive): Q1–2 two-angle situations; Q3–4 three-or-more angles at a point; Q5 complementary angles at a right angle; Q6 combined problem.
- **Common pitfalls:**
  - Using 180° instead of 360° for angles at a point
  - Missing an angle in the sum
  - Confusing complementary (sum to 90°) with supplementary (sum to 180°)

##### Section 3: Angles on a Line & Vertically Opposite Angles (15 min)
- **Objective:** Apply the fact that angles on a straight line sum to 180° (supplementary); apply that vertically opposite angles are equal.
- **Key concept:** Supplementary angles: sum to 180° (angles on a straight line). Vertically opposite angles (formed at the intersection of two lines): always equal.
- **Content:** Show workflow for both. Include two-step problems where multiple facts are combined. Emphasise identifying vertically opposite pairs correctly.
- **Diagrams:**
  - [DIAG: angle_diagram | shows=two lines crossing forming four angles; opposite pairs equal; adjacent pairs supplementary | labels=each angle relationship | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Given an angle on a straight line, find the supplementary partner (180° − given). Teaching: supplementary computation.
  2. Given a vertically opposite pair with one angle labelled, find the other. Teaching: vertically opposite equal.
  3. Combined: X marks intersection of two lines; given one angle, find the other three. Teaching: using both facts together.
- **Practice sequence:**
  - Concept check (3): Direct supplementary and vertically opposite.
  - Independent practice (6, progressive): Q1–2 supplementary angles; Q3–4 vertically opposite; Q5 combined intersection problem; Q6 multi-step reasoning.
- **Common pitfalls:**
  - Confusing supplementary (180°) with complementary (90°)
  - Wrong identification of vertically opposite pairs (must be opposite across the intersection, not adjacent)
  - Missing that vertically opposite angles are ALWAYS equal, regardless of size

##### Structured Problem Solving (10 min)
- **Task:** Two straight lines intersect. One of the four angles formed is 65°. Students find the sizes of the other three angles, stating the reason for each (vertically opposite or supplementary).
- **Diagrams:** [DIAG: angle_diagram | shows=two crossing lines with one angle marked 65° | labels=65°, three unknown angles | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (classification and naming)
- 4 Qs mirroring Section 2 practice sequence (angles at a point)
- 4 Qs mirroring Section 3 practice sequence (angles on a line and vertically opposite)

---

#### Wk 12 · Angle Relationships 2: Angles on Parallel Lines

**Syllabus:** MA4-ANG-C-01
**Learning intentions:**
- Identify parallel lines and transversals
- Identify and apply corresponding angles on parallel lines (F-pattern)
- Identify and apply alternate angles on parallel lines (Z-pattern)
- Identify and apply co-interior angles on parallel lines (C-pattern, sum to 180°)

**Prerequisite:** Wk 11 angle relationships at a point, on a line, vertically opposite.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 11 basic angle facts; extend to angles formed when a transversal crosses parallel lines.
- **Retrieval Qs:** 5 questions from Wk 11 — classify angle by size, find angle at a point, find supplementary angle, apply vertically opposite equality, combined problem with two angle facts.

##### Section 1: Corresponding Angles (F-pattern) (15 min)
- **Objective:** Identify corresponding angles when a transversal crosses two parallel lines; apply that corresponding angles are equal.
- **Key concept:** Corresponding angles occupy the same relative position at each intersection. On parallel lines, corresponding angles are equal. Visual mnemonic: "F-pattern". **Geometry notation for this section:** parallel lines are marked with matching arrowheads on each line and the symbol ∥ (read "is parallel to"), so AB ∥ CD means "AB is parallel to CD". Perpendicular lines are marked with a small square at the intersection and the symbol ⊥ (read "is perpendicular to"), so AB ⊥ CD means "AB is perpendicular to CD" — that is, they meet at 90°.
- **Content:** Introduce parallel lines, transversal, and intersection points. Show F-pattern visually. Apply to find unknown angles.
- **Diagrams:**
  - [DIAG: parallel_lines | shows=two parallel lines cut by a transversal, corresponding angles marked and labelled equal | labels=corresponding pairs, F-pattern | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Given a corresponding angle marked, identify its equal partner. Teaching: recognising F-pattern.
  2. Given one angle at one intersection, find the corresponding angle at the other. Teaching: forward computation.
  3. Applied: use corresponding angles to find a labelled angle in a multi-line diagram. Teaching: combined reasoning.
- **Practice sequence:**
  - Concept check (3): Direct identification.
  - Independent practice (6, progressive): Q1–2 identify corresponding pairs; Q3–4 find angle using corresponding; Q5 with multiple corresponding pairs; Q6 combined multi-line diagram.
- **Common pitfalls:**
  - Confusing corresponding with alternate
  - Wrong pair identification (not in same relative position)
  - Applying to non-parallel lines (relationship only holds for parallel)

##### Section 2: Alternate Angles (Z-pattern) (15 min)
- **Objective:** Identify alternate angles on parallel lines; apply that alternate angles are equal.
- **Key concept:** Alternate angles lie on opposite sides of the transversal, between the two parallel lines. On parallel lines, alternate angles are equal. Visual mnemonic: "Z-pattern".
- **Content:** Show Z-pattern visually. Distinguish alternate interior from alternate exterior (both types work). Apply to find unknown angles.
- **Diagrams:**
  - [DIAG: parallel_lines | shows=two parallel lines cut by transversal with alternate angles marked equal | labels=alternate pairs, Z-pattern | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Given one alternate angle, find the other. Teaching: direct alternate application.
  2. Combined with corresponding: use both to find a third angle. Teaching: combined reasoning.
  3. Applied problem: parallel roads crossed by a diagonal, find angles. Teaching: real-world application.
- **Practice sequence:**
  - Concept check (3): Direct identification.
  - Independent practice (6, progressive): Q1–2 identify alternate pairs; Q3–4 find angle using alternate; Q5 combined with corresponding; Q6 applied.
- **Common pitfalls:**
  - Confusing alternate with corresponding (different position rules)
  - Wrong side identification (alternate = opposite sides of transversal)
  - Applying without confirming parallel lines

##### Section 3: Co-interior Angles (C-pattern) (15 min)
- **Objective:** Identify co-interior (or allied) angles on parallel lines; apply that co-interior angles sum to 180° (supplementary).
- **Key concept:** Co-interior angles lie on the same side of the transversal, between the two parallel lines. On parallel lines, co-interior angles are supplementary (sum to 180°). Visual mnemonic: "C-pattern".
- **Content:** Show C-pattern. Distinguish from alternate (same-side vs opposite-side). Apply to find unknown angles.
- **Diagrams:**
  - [DIAG: parallel_lines | shows=two parallel lines cut by transversal with co-interior angles marked summing to 180° | labels=co-interior pair, sum | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. Given one co-interior angle, find the other. Teaching: subtract from 180°.
  2. Combined problem: use co-interior along with corresponding or alternate to solve multi-angle diagram. Teaching: combined reasoning.
  3. Applied: determine whether two lines are parallel by testing co-interior angles for supplementarity. Teaching: reverse test.
  4. **Converse reasoning — justify that two lines are parallel:** given a diagram where two lines are cut by a transversal and marked angles satisfy one of the parallel-line properties (corresponding equal, OR alternate equal, OR co-interior supplementary), conclude the lines ARE parallel and state the reason. Example: "∠ABC = ∠BCD = 55° (given). These are alternate angles between lines AB and CD cut by transversal BC. Since alternate angles are equal, AB ∥ CD." Teaching: converse direction — the parallel-line angle facts work BOTH ways: from parallel to angle equality, and from angle equality back to parallel.
- **Practice sequence:**
  - Concept check (3): Direct co-interior application, including one "are these lines parallel?" item.
  - Independent practice (6, progressive): Q1–2 basic co-interior; Q3 combined with other angle facts; Q4 test whether two lines are parallel using corresponding or alternate; Q5 test using co-interior; Q6 comprehensive multi-line problem including a converse justification with reasons.
- **Common pitfalls:**
  - Setting co-interior angles equal instead of supplementary
  - Confusing co-interior with alternate
  - Missing the "same-side" positioning requirement

##### Structured Problem Solving (10 min)
- **Task:** Two parallel lines are cut by a transversal. One angle formed at the first intersection is 65°. Students find the sizes of ALL eight angles formed at both intersections, stating the reason (corresponding, alternate, co-interior, vertically opposite, or supplementary) for each deduction.
- **Diagrams:** [DIAG: parallel_lines | shows=two parallel lines cut by transversal with all eight angle positions | labels=one angle marked 65°, others to be found | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (corresponding angles)
- 4 Qs mirroring Section 2 practice sequence (alternate angles)
- 4 Qs mirroring Section 3 practice sequence (co-interior angles)

---

#### Wk 13 · Geometric Figures 1: Properties of Triangles

**Syllabus:** MA4-GEO-C-01
**Learning intentions:**
- Classify triangles by side lengths (scalene, isoceles, equilateral)
- Classify triangles by angle sizes (acute, right, obtuse)
- Apply the angle sum of a triangle (180°)
- Apply the exterior angle rule (equals sum of two interior opposite angles)

**Prerequisite:** Wk 12 angle relationships on parallel lines; Wk 11 basic angle facts.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 12 parallel line angle relationships (needed to prove triangle angle sum); extend to triangle properties.
- **Retrieval Qs:** 5 questions from Wk 12 — apply corresponding angles, apply alternate angles, apply co-interior angles, find angle using two parallel-line facts combined, test whether lines are parallel.

##### Section 1: Classifying Triangles (15 min)
- **Objective:** Classify triangles by side lengths and by angle sizes.
- **Key concept:** By sides: scalene (all sides different), isoceles (two sides equal), equilateral (all three equal). By angles: acute (all <90°), right (one exactly 90°), obtuse (one >90°). Every triangle has both a side-classification and an angle-classification.
- **Content:** Introduce both classification systems. Show that classifications can combine (right isoceles, obtuse scalene, etc.). Include equilateral triangle's special property (all angles = 60°) and isoceles triangle's property (base angles equal).
- **Diagrams:**
  - [DIAG: general_triangle | shows=three triangles: scalene, isoceles with tick marks, equilateral with all sides marked | labels=each classification | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Classify a triangle given side lengths. Teaching: side-based classification.
  2. Classify a triangle given angle sizes. Teaching: angle-based classification.
  3. Combined classification (e.g., an isoceles right triangle). Teaching: dual classification.
- **Practice sequence:**
  - Concept check (3): Direct classification.
  - Independent practice (6, progressive): Q1–2 side-based; Q3–4 angle-based; Q5 dual classification; Q6 identify from a diagram with tick marks.
- **Common pitfalls:**
  - Confusing isoceles with equilateral
  - Missing that equilateral triangles are also isoceles
  - Wrong angle-based classification (misjudging right vs obtuse)

##### Section 2: Angle Sum of a Triangle (15 min)
- **Objective:** Apply the angle sum of a triangle (180°) to find unknown angles.
- **Key concept:** In any triangle, the three interior angles sum to 180°. This can be justified using parallel lines (draw a line parallel to one side through the opposite vertex, then use alternate angles).
- **Content:** State the rule and briefly show the parallel-line proof for interest. Apply to find unknown angles in various triangles. Include isoceles triangles (equal base angles) as a case where the rule interacts with side classifications.
- **Diagrams:**
  - [DIAG: general_triangle | shows=triangle with three angles summing to 180° | labels=each angle, sum | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. **Proof of the angle sum of a triangle.** Given any triangle ABC, draw a line through vertex A parallel to side BC. Label the two new angles on either side of ∠A as ∠1 and ∠2. Because the drawn line is parallel to BC and AB is a transversal, ∠1 = ∠B (alternate angles between parallel lines). Similarly, ∠2 = ∠C (alternate angles). The three angles ∠1, ∠A, ∠2 lie on a straight line through A, so ∠1 + ∠A + ∠2 = 180°. Substituting: ∠B + ∠A + ∠C = 180°. Therefore the angle sum of any triangle is 180°. Teaching: prove the rule using the parallel-line construction — this is the standard Stage 4 geometric proof and connects Wk 12 alternate-angle facts to the triangle angle sum.
  2. Two angles given (e.g., 50° and 70°); find the third by subtracting from 180°. Teaching: apply the rule.
  3. Isoceles triangle with apex angle given; find the equal base angles. Teaching: use isoceles property with angle sum.
  4. Right triangle with one non-right angle given; find the other. Teaching: use 90° + sum property.
- **Practice sequence:**
  - Concept check (3): Direct angle sum application; one item asks students to briefly restate the proof.
  - Independent practice (6, progressive): Q1–2 two-angle-given triangles; Q3–4 isoceles; Q5 right triangles; Q6 combined applied problem including one item that references "why does angle sum = 180°" for reasoning.
- **Common pitfalls:**
  - Using 360° instead of 180°
  - Missing that isoceles base angles are equal
  - Sign errors in the arithmetic

##### Section 3: Exterior Angle of a Triangle (15 min)
- **Objective:** Apply the exterior angle rule: the exterior angle of a triangle equals the sum of the two interior opposite angles.
- **Key concept:** When one side of a triangle is extended, the resulting exterior angle equals the sum of the two interior angles NOT adjacent to it. Derives from the angle sum (interior angle sums to 180° with exterior angle, and to 180° with two other interior angles).
- **Content:** Show the rule with a diagram. Apply to find unknown angles in various contexts. Emphasise identifying the two "opposite" interior angles correctly.
- **Diagrams:**
  - [DIAG: general_triangle | shows=triangle with side extended, exterior angle = sum of two opposite interior angles | labels=exterior angle, opposite interior pair | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. **Derive the exterior angle rule from the angle sum.** In triangle ABC, extend side BC to point D so that ∠ACD is the exterior angle at C. Along the straight line BCD, the interior angle ∠ACB and the exterior angle ∠ACD are supplementary, so ∠ACB + ∠ACD = 180°. Also, from Wk 13 §2 (proved), the angle sum ∠A + ∠B + ∠ACB = 180°. Setting these equal: ∠ACB + ∠ACD = ∠A + ∠B + ∠ACB, so ∠ACD = ∠A + ∠B. Therefore the exterior angle at any vertex equals the sum of the two interior opposite angles. Teaching: derive the exterior angle rule from the triangle angle sum + supplementary angles — the exterior rule is not an independent fact but follows from the angle sum.
  2. Given two interior angles (not adjacent to the exterior), find the exterior angle by addition. Teaching: apply the derived rule.
  3. Given the exterior angle and one interior opposite, find the other interior opposite. Teaching: reverse.
  4. Combined problem: multi-triangle diagram requiring both angle sum and exterior angle. Teaching: combined reasoning.
- **Practice sequence:**
  - Concept check (3): Direct exterior angle application, including one item asking students to briefly explain WHY the rule holds.
  - Independent practice (6, progressive): Q1–2 direct forward; Q3 reverse (find interior from exterior); Q4 combined with angle sum; Q5 applied; Q6 comprehensive with a reasoning-with-reasons layout.
- **Common pitfalls:**
  - Adding all three interior angles instead of just two opposite
  - Using an adjacent interior angle instead of opposite
  - Confusing exterior angle with supplementary interior

##### Structured Problem Solving (10 min)
- **Task:** In triangle ABC, ∠A = 40° and ∠B = 60°. The side BC is extended to point D. Students find (a) ∠C, (b) the exterior angle ∠ACD, and verify the exterior angle rule.
- **Diagrams:** [DIAG: general_triangle | shows=triangle ABC with side BC extended to D | labels=∠A = 40°, ∠B = 60°, ∠C, exterior ∠ACD | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (classifying triangles)
- 4 Qs mirroring Section 2 practice sequence (angle sum)
- 4 Qs mirroring Section 3 practice sequence (exterior angle)

---

#### Wk 14 · Geometric Figures 2: Properties of Quadrilaterals

**Syllabus:** MA4-GEO-C-01
**Learning intentions:**
- Identify and classify quadrilaterals (parallelogram, rectangle, rhombus, square, trapezium, kite)
- Apply the angle sum of a quadrilateral (360°)
- Apply properties of parallelograms, rectangles, rhombuses, squares (sides, angles, diagonals)
- Recognise the hierarchy of quadrilaterals (a square is a rectangle is a parallelogram, etc.)

**Prerequisite:** Wk 13 triangle properties (including angle sum); Y6 basic quadrilateral recognition.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 13 triangle properties; extend classification and angle-sum reasoning to quadrilaterals.
- **Retrieval Qs:** 5 questions from Wk 13 — classify a triangle by sides, apply angle sum to find missing angle, apply isoceles property, apply exterior angle rule, combined triangle reasoning.

##### Section 1: Types of Quadrilaterals (15 min)
- **Objective:** Identify and name the six main types of quadrilateral by their defining properties.
- **Key concept:** Parallelogram (2 pairs parallel sides), rectangle (parallelogram with all right angles), rhombus (parallelogram with all sides equal), square (rectangle AND rhombus), trapezium (exactly 1 pair parallel sides), kite (2 pairs of adjacent equal sides). Hierarchy: square ⊂ rectangle ⊂ parallelogram; square ⊂ rhombus ⊂ parallelogram. **Convex vs non-convex:** a quadrilateral is **convex** if all its interior angles are less than 180° — every diagonal lies inside the shape. A quadrilateral is **non-convex** (or concave) if one interior angle is greater than 180° (a "reflex" angle) — one diagonal goes outside the shape. Most quadrilaterals encountered at Y7 are convex; the six named types above are all convex. A dart (arrow-shaped) is a common example of a non-convex quadrilateral.
- **Content:** Introduce each type with defining property. Show the hierarchy visually. Emphasise that classifications can be nested (a square IS also a rectangle, rhombus, and parallelogram).
- **Diagrams:**
  - [DIAG: quadrilateral | shows=six quadrilateral types with defining properties marked (parallel sides, equal sides, right angles) | labels=each type | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Identify a quadrilateral from a diagram with tick marks and angle markers. Teaching: property-based identification.
  2. Given a set of properties, name the most specific matching quadrilateral. Teaching: hierarchy — most specific classification.
  3. Determine which properties a given quadrilateral has (e.g., is a rhombus also a parallelogram? Yes). Teaching: hierarchy relationships.
- **Practice sequence:**
  - Concept check (3): Direct identification.
  - Independent practice (6, progressive): Q1–2 identify from diagram; Q3–4 identify from properties; Q5 hierarchy questions; Q6 combined identification.
- **Common pitfalls:**
  - Confusing rhombus with square (rhombus needn't have right angles)
  - Missing that a square is a special rectangle AND special rhombus
  - Confusing trapezium (1 pair parallel) with parallelogram (2 pairs)

##### Section 2: Angle Sum of a Quadrilateral (15 min)
- **Objective:** Apply the angle sum of a quadrilateral (360°) to find unknown angles.
- **Key concept:** Any quadrilateral has interior angle sum = 360°. Derives from splitting the quadrilateral into two triangles (each 180°, sum to 360°).
- **Content:** State and justify the rule. Apply to find unknown angles in various quadrilaterals. Include cases where the quadrilateral has specific type constraints (e.g., parallelogram with opposite angles equal).
- **Diagrams:**
  - [DIAG: quadrilateral | shows=quadrilateral split into two triangles showing angle sum = 360° | labels=each angle, triangles | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. **Derive the quadrilateral angle sum of 360°.** Given any convex quadrilateral ABCD, draw diagonal AC. This splits the quadrilateral into two triangles: △ABC and △ACD. By the triangle angle sum (Wk 13 §2 proof), each triangle's interior angles sum to 180°. Therefore the total of ALL interior angles across both triangles is 180° + 180° = 360°. These interior angles are exactly the four interior angles of the quadrilateral (with the two angles at A and the two at C combining to form the full ∠A and ∠C of the quadrilateral). Therefore the interior angle sum of any convex quadrilateral is 360°. Teaching: derive the 360° angle sum from the triangle angle sum by decomposing the quadrilateral into two triangles — this is the standard Stage 4 derivation.
  2. Three angles given (e.g., 90°, 110°, 85°); find the fourth by subtracting from 360°. Teaching: apply the rule.
  3. Parallelogram with one angle given; find the other three (opposite equal, adjacent supplementary). Teaching: parallelogram property.
  4. Trapezium with two co-interior angles; find remaining angles using parallel-side property. Teaching: applying angle facts within quadrilateral.
- **Practice sequence:**
  - Concept check (3): Direct angle sum application, including one item asking students to justify why quadrilateral angle sum = 360°.
  - Independent practice (6, progressive): Q1–2 three-angles-given; Q3–4 parallelogram; Q5 trapezium; Q6 combined applied with reasons.
- **Common pitfalls:**
  - Using 180° (triangle sum) instead of 360°
  - Missing the opposite-angles-equal property in parallelograms
  - Errors in subtracting from 360°

##### Section 3: Properties of Specific Quadrilaterals (Sides, Angles, Diagonals) (15 min)
- **Objective:** State and apply the specific properties of parallelograms, rectangles, rhombuses, squares (sides, angles, diagonals).
- **Key concept:** Each type has distinctive properties: parallelogram (opposite sides parallel and equal, opposite angles equal, diagonals bisect each other); rectangle (all above + all right angles + diagonals equal); rhombus (all above + all sides equal + diagonals perpendicular); square (all above + diagonals equal AND perpendicular).
- **Content:** Present properties in a table. Apply to problems requiring diagonal reasoning, side length computation, or angle determination.
- **Diagrams:**
  - [DIAG: quadrilateral | shows=rectangle with diagonals bisecting and equal; rhombus with diagonals perpendicular; square with both | labels=each diagonal property | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Parallelogram problem: given side lengths and one angle, find missing sides and angles. Teaching: parallelogram properties.
  2. Rectangle diagonals: given one diagonal length, state the other. Teaching: equal-diagonals property.
  3. Rhombus with perpendicular diagonals: use property to find a side length via Pythagoras. Teaching: preview of Pythagoras application (formal Pythagoras in Wk 15).
- **Practice sequence:**
  - Concept check (3): Property identification.
  - Independent practice (6, progressive): Q1–2 parallelogram side/angle problems; Q3–4 rectangle diagonal problems; Q5 rhombus properties; Q6 combined applied.
- **Common pitfalls:**
  - Assuming all parallelograms have equal diagonals (only rectangles do)
  - Missing that rhombus diagonals are perpendicular
  - Confusing "diagonals bisect each other" with "diagonals equal"

##### Structured Problem Solving (10 min)
- **Task:** A parallelogram has an angle of 65°. Students find the other three angles using the properties of a parallelogram (opposite angles equal, adjacent angles supplementary), and state the type of quadrilateral formed if the diagonals were additionally perpendicular.
- **Diagrams:** [DIAG: quadrilateral | shows=parallelogram with one angle marked 65° | labels=given angle, three unknowns | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (types of quadrilaterals)
- 4 Qs mirroring Section 2 practice sequence (angle sum)
- 4 Qs mirroring Section 3 practice sequence (properties)

---

#### Wk 15 · Pythagoras' Theorem

**Syllabus:** MA4-PYT-C-01
**Learning intentions:**
- State and understand Pythagoras' theorem: a² + b² = c² in a right-angled triangle
- Apply Pythagoras to find the hypotenuse
- Apply Pythagoras (rearranged) to find a shorter side
- Solve applied problems using Pythagoras' theorem

**Prerequisite:** Wk 14 quadrilaterals (including diagonals in rectangles/rhombuses); Wk 13 triangle classification (right triangle recognition); Y6 T4 Wk 32 BODMAS with squares.

##### Revision/Recap (15 min)
- **Focus:** Introduce Pythagoras' theorem as a foundational geometry result. Reactivate squaring and square roots.
- **Retrieval Qs:** 5 questions from Wk 14 — identify a quadrilateral, apply angle sum, parallelogram property, rectangle diagonal property, combined quadrilateral problem.

##### Section 1: Understanding Pythagoras' Theorem (15 min)
- **Objective:** State Pythagoras' theorem; identify the hypotenuse; understand the geometric meaning.
- **Key concept:** In a right-angled triangle with sides a, b (the two shorter sides — the legs) and c (the hypotenuse — the longest side, opposite the right angle): a² + b² = c². The hypotenuse is always opposite the right angle.
- **Content:** State the theorem. Show the geometric visualisation (squares on each side; area of square on hypotenuse = sum of areas of squares on the legs). Emphasise identifying the hypotenuse before applying.
- **Diagrams:**
  - [DIAG: right_triangle | shows=right-angled triangle with squares drawn on each side, illustrating a² + b² = c² | labels=a, b, c, right angle | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Identify the hypotenuse in various right triangles. Teaching: hypotenuse is opposite the right angle.
  2. State the equation a² + b² = c² for a specific labelled triangle. Teaching: applying theorem to labelled diagram.
  3. Verify Pythagoras for the 3-4-5 triangle: 3² + 4² = 25 = 5². Teaching: numerical verification of a Pythagorean triple.
- **Practice sequence:**
  - Concept check (3): Direct hypotenuse identification.
  - Independent practice (6, progressive): Q1–2 identify hypotenuse; Q3–4 write the equation for labelled triangles; Q5 verify Pythagoras for a triple; Q6 identify Pythagorean triples from given side lengths.
- **Common pitfalls:**
  - Confusing hypotenuse (longest) with any other side
  - Applying Pythagoras to non-right triangles (invalid)
  - Wrong equation (e.g., a + b = c instead of a² + b² = c²)

##### Section 2: Finding the Hypotenuse (15 min)
- **Objective:** Apply Pythagoras' theorem to find the hypotenuse when the two shorter sides are known.
- **Key concept:** c² = a² + b², so c = √(a² + b²). Standard workflow: square both shorter sides, add, then take square root. For non-perfect squares, round to 1 or 2 decimal places using a calculator.
- **Content:** Show workflow. Include Pythagorean triples (3-4-5, 5-12-13, 8-15-17) for exact-answer practice. Include non-triple cases with calculator-rounded answers. Emphasise units.
- **Diagrams:**
  - [DIAG: right_triangle | shows=triangle with two shorter sides 6 and 8 labelled, hypotenuse c unknown, calculation to c = 10 | labels=a, b, c | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Right triangle with legs 3 and 4; find hypotenuse (= 5). Teaching: classic 3-4-5.
  2. Right triangle with legs 5 and 12; find hypotenuse (= 13). Teaching: 5-12-13 triple.
  3. Non-triple: legs 4 and 7; find hypotenuse (√65 ≈ 8.06). Teaching: calculator use, rounding.
- **Practice sequence:**
  - Concept check (3): Direct hypotenuse calculation.
  - Independent practice (6, progressive): Q1–2 Pythagorean triples (exact answers); Q3–4 non-triple (rounded answers); Q5 applied context (ladder, ramp, path); Q6 combined multi-step.
- **Common pitfalls:**
  - Not squaring the shorter sides before adding
  - Forgetting the square root at the end
  - Rounding too aggressively (should be at least 2 decimal places)

##### Section 3: Finding a Shorter Side, Converse, & Pythagorean Triads (15 min)
- **Objective:** Rearrange Pythagoras' theorem to find a shorter side when the hypotenuse and one shorter side are known; apply the converse of Pythagoras to test whether a triangle is right-angled; verify Pythagorean triads; solve applied problems.
- **Key concept:** From a² + b² = c², rearrange: a² = c² − b², so a = √(c² − b²). Subtract, not add, when finding a shorter side. **A note on square roots:** the equation x² = k (for k > 0) has TWO solutions, x = √k and x = −√k (written together as x = ±√k), because both a positive and a negative number square to give k. When applying Pythagoras to find a side length, we take ONLY the positive square root — side lengths cannot be negative — and we express answers in exact form (as √k when k is not a perfect square) or as a decimal approximation. **The converse of Pythagoras:** if a triangle has sides a, b, c (with c the longest) and a² + b² = c², then the triangle IS right-angled (with the right angle opposite the longest side c). This gives a test: compute a² + b² and c², and check equality. **Pythagorean triads (or triples):** sets of three positive integers (a, b, c) satisfying a² + b² = c² — for example (3, 4, 5), (5, 12, 13), (8, 15, 17), (7, 24, 25). These triads always give right-angled triangles with whole-number side lengths.
- **Content:** Show rearrangement for finding a shorter side. Apply the converse to test given triangles for right-angledness. Verify Pythagorean triads by squaring and comparing. Include applied problems: ladder leaning on wall, diagonal of a rectangle, straight-line distance between two points.
- **Diagrams:**
  - [DIAG: right_triangle | shows=triangle with hypotenuse 13 and one leg 5; find the other leg (= 12) | labels=known sides, unknown side | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. Find shorter side using triple: hypotenuse 13, one leg 5, find other (= 12). Note that solving 5² + b² = 13² gives b² = 144, so b = ±12; take b = 12 as the positive side length. Teaching: rearranged formula with triples + the ± reasoning.
  2. Applied: ladder 10 m long leaning on wall reaches height 8 m; find distance from wall. Solve 8² + d² = 10², d² = 36, d = 6 m (rejecting −6). Teaching: real-world context with reasoning for positive-only.
  3. **Converse test:** does the triangle with sides 6, 8, 10 have a right angle? Compute 6² + 8² = 36 + 64 = 100 and 10² = 100. Equal, so YES — the triangle is right-angled with the right angle opposite the side of length 10. Compare with sides 5, 6, 8: compute 5² + 6² = 61 and 8² = 64; NOT equal, so this triangle is NOT right-angled. Teaching: apply the converse of Pythagoras to identify right-angled triangles.
  4. **Verify Pythagorean triads:** show that (5, 12, 13), (8, 15, 17), and (7, 24, 25) are Pythagorean triads by squaring and checking a² + b² = c². Also generate a new triad by scaling: (3, 4, 5) doubled gives (6, 8, 10), also a triad. Teaching: verify and generate Pythagorean triads; scaling a triad by any positive integer produces another triad.
- **Practice sequence:**
  - Concept check (3): One direct shorter-side calculation; one converse test; one triad verification.
  - Independent practice (6, progressive): Q1 rearranged formula with a triple; Q2 with non-triple (rounded answer); Q3 converse test with a Pythagorean triad set; Q4 converse test with a non-Pythagorean set; Q5 identify or generate a Pythagorean triad; Q6 applied problem (ladder, diagonal of rectangle) requiring the ± reasoning stated explicitly.
- **Common pitfalls:**
  - Adding instead of subtracting (c² − b², not c² + b²)
  - Confusing hypotenuse with a shorter side in the setup
  - Sign errors when the answer would be negative (indicates setup error)
  - Missing to identify the LONGEST side as the candidate hypotenuse when testing the converse
  - Assuming any triangle satisfies Pythagoras (only right-angled ones do)

##### Structured Problem Solving (10 min)
- **Task:** A rectangular field measures 60 m by 80 m. Students calculate (a) the diagonal length using Pythagoras, and (b) how much distance is saved by walking diagonally across the field instead of around two sides.
- **Diagrams:** [DIAG: right_triangle | shows=rectangle 60 × 80 with diagonal drawn | labels=length, width, diagonal | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (understanding theorem)
- 4 Qs mirroring Section 2 practice sequence (finding hypotenuse)
- 4 Qs mirroring Section 3 practice sequence (shorter side and applications)

---

#### Wk 16 · Percentages: Unitary Method & Reverse Percentages

**Syllabus:** MA4-FRC-C-01
**Learning intentions:**
- Understand the unitary method (find 1% first, then scale up)
- Apply the unitary method to find a percentage of a quantity
- Apply the unitary method in reverse to find the original quantity from a percentage
- Solve applied problems involving reverse percentage calculations

**Prerequisite:** Wk 15 Pythagoras (change of topic; no direct prerequisite); Y6 T4 Wk 37–38 percentages basics (percent of a quantity, expressing as a percentage, increase/decrease, GST).

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 15 Pythagoras (test-only overlap since we shift topics); reactivate Y6 T4 percentage basics for extension to unitary method.
- **Retrieval Qs:** 5 questions from Wk 15 — identify hypotenuse, apply Pythagoras to find hypotenuse (triple), apply Pythagoras to find shorter side, ladder applied problem, diagonal of a rectangle.

##### Section 1: The Unitary Method — Finding 1% (15 min)
- **Objective:** Understand the unitary method: to find x% of a quantity, first find 1% (divide by 100), then multiply by x.
- **Key concept:** Unitary method: work through the value of one unit (1%), then scale to the required percentage. Useful when direct percentage calculation is awkward, or for reverse problems.
- **Content:** Introduce the method with concrete examples. Compare to the direct percent-of-a-quantity method from Y6 T4. Emphasise its power for non-round percentages.
- **Diagrams:**
  - [DIAG: percent_bar | shows=percent bar broken into 100 units, with 1% = one unit highlighted | labels=each unit represents 1% | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Find 1% of $80 = $0.80, then 15% = 15 × $0.80 = $12. Teaching: two-step unitary.
  2. Find 1% of 250 kg, then 45% = 45 × 2.5 = 112.5 kg. Teaching: unitary with non-round percentage.
  3. Compare unitary method vs direct method for finding 12.5% of $80. Teaching: methods equivalent, choose based on convenience.
- **Practice sequence:**
  - Concept check (3): Direct unitary application.
  - Independent practice (6, progressive): Q1–2 basic unitary (round percentages); Q3–4 with non-round percentages; Q5 compare methods; Q6 applied real-world.
- **Common pitfalls:**
  - Forgetting to divide by 100 to find 1% first
  - Arithmetic errors in the multiplication step
  - Missing that unitary gives same answer as direct method

##### Section 2: Reverse Percentages — Finding the Original (15 min)
- **Objective:** Apply the unitary method in reverse: given a percentage and the value it represents, find the original 100% quantity.
- **Key concept:** If x% of a quantity = value V, then 1% = V/x, and 100% = V/x × 100. This "backwards" application is the reverse percentage problem.
- **Content:** Show reverse workflow. Include contexts: given "40% of a class is 12 students," find the total class size; given "35% of a bill is $52.50," find the total bill.
- **Diagrams:**
  - [DIAG: percent_bar | shows=percent bar with 40% marked as 12 units, and full 100% unknown | labels=40% = 12, find 100% | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. If 40% of a class is 12 students, find the total number: 1% = 12/40 = 0.3, so 100% = 30. Teaching: standard reverse workflow.
  2. If 35% of a bill is $52.50, find the total: 1% = $52.50/35 = $1.50, so 100% = $150. Teaching: money context.
  3. Applied: 15% of profits equal $9,000. Find total profits. Teaching: applied reverse.
- **Practice sequence:**
  - Concept check (3): Basic reverse calculation.
  - Independent practice (6, progressive): Q1–2 simple reverse (round percentages); Q3–4 non-round percentages; Q5 money applied contexts; Q6 combined multi-step.
- **Common pitfalls:**
  - Forgetting to divide first (dividing by x/100 vs by x)
  - Wrong interpretation of "of" in the problem
  - Not scaling back to 100%

##### Section 3: Reverse Percentage Increase & Decrease (15 min)
- **Objective:** Apply reverse percentages to find the original quantity when only the post-change value is given.
- **Key concept:** If a price INCREASED by x%, the new price = original × (1 + x/100). Reverse: original = new / (1 + x/100). Same principle for decrease: original = new / (1 − x/100).
- **Content:** Show workflow. Include contexts: given the GST-inclusive price, find pre-GST; given the sale price after a discount, find the original.
- **Diagrams:**
  - [DIAG: percent_bar | shows=original 100% grown to 110% by 10% GST; reverse: divide by 1.10 | labels=each stage | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. GST-inclusive price is $99; find the pre-GST price: 99 / 1.10 = $90. Teaching: reverse GST.
  2. Sale price after 25% discount is $60; find original: 60 / 0.75 = $80. Teaching: reverse discount.
  3. Applied: a shop sold an item for $77 after 10% GST and 20% discount was applied. Find original price. Teaching: multi-stage reverse.
- **Practice sequence:**
  - Concept check (3): Basic reverse percentage change.
  - Independent practice (6, progressive): Q1–2 reverse GST; Q3–4 reverse discount; Q5 reverse increase; Q6 multi-stage reverse.
- **Common pitfalls:**
  - Subtracting or adding the percentage back directly (must divide by the multiplier)
  - Wrong multiplier direction (using 1.10 for decrease)
  - Applying reverse to wrong stage in multi-stage problems

##### Structured Problem Solving (10 min)
- **Task:** A jumper is priced with 10% GST included at $77. During a sale it was discounted by 20%. Students calculate (a) the pre-GST price, (b) the original pre-sale price before discount, showing all steps clearly.
- **Diagrams:** [DIAG: applied_context | shows=jumper price stages: original → sale → +GST | labels=each stage | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (unitary method)
- 4 Qs mirroring Section 2 practice sequence (reverse percentage)
- 4 Qs mirroring Section 3 practice sequence (reverse increase/decrease)

---

#### Wk 17 · Financial Mathematics 1: Best Buys & Unit Pricing

**Syllabus:** MA4-FRC-C-01, MA5-FIN-C-01 (light preview)
**Learning intentions:**
- Calculate unit prices from bulk prices
- Compare products to identify the best buy based on unit price
- Adjust unit price comparisons where quantity units differ (per gram, per litre)
- Solve applied best-buy problems in real-world shopping contexts

**Prerequisite:** Wk 16 percentage applications including reverse; Y6 T4 percentages and decimals; Y7 T1 Wk 6–7 ratios and unit rates concepts.

**Note (Stage 5 preview):** Formal Financial Mathematics is Stage 5 content. Delivered here as extension of percentage and ratio work — a light Advanced-tier preview.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 16 percentage applications; extend to financial applications through the lens of unit pricing.
- **Retrieval Qs:** 5 questions from Wk 16 — apply unitary method for percent of a quantity, solve reverse percentage problem, reverse GST calculation, reverse discount, multi-stage reverse.

##### Section 1: Unit Pricing (15 min)
- **Objective:** Calculate the unit price of a product from its bulk price.
- **Key concept:** Unit price = total price / total quantity. Standard units: $/kg, $/g, $/L, $/mL, $/item. Convert to a consistent unit before comparing.
- **Content:** Introduce unit pricing. Show calculation. Include per-weight (grocery), per-volume (drinks), per-item (toilet paper rolls). Emphasise consistent units.
- **Diagrams:**
  - [DIAG: applied_context | shows=product with total price and total quantity, unit price calculation shown | labels=price, quantity, unit price | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. A 2 kg pack of rice costs $8. Find the unit price ($/kg). Teaching: standard workflow.
  2. A 500 mL juice bottle costs $3.50. Find the unit price ($/L) — first convert to litres. Teaching: unit conversion.
  3. A pack of 12 muffins costs $9. Find the unit price ($/muffin). Teaching: per-item unit pricing.
- **Practice sequence:**
  - Concept check (3): Direct unit price calculation.
  - Independent practice (6, progressive): Q1–2 per-weight; Q3–4 per-volume with unit conversion; Q5 per-item; Q6 combined applied.
- **Common pitfalls:**
  - Wrong unit conversion (e.g., forgetting mL to L)
  - Dividing quantity by price (should be price by quantity)
  - Missing units in the answer

##### Section 2: Best Buy Comparison (15 min)
- **Objective:** Compare multiple products by unit price to identify the best buy.
- **Key concept:** Best buy = the option with the LOWEST unit price. Compare after standardising to the same unit.
- **Content:** Show comparison workflow: calculate unit price for each option, then compare. Include options with different sizes, brands, and promotional pricing.
- **Diagrams:**
  - [DIAG: applied_context | shows=three products at different quantities and prices with unit prices calculated for comparison | labels=each product, unit prices | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Two brands of orange juice: 1 L for $3.20 vs 2 L for $6.00. Find best buy. Teaching: unit price comparison.
  2. Three cereal box sizes: 250 g for $4.50, 500 g for $8.00, 1 kg for $14. Find best buy. Teaching: multi-option comparison.
  3. Applied: promotional deal of "3 for the price of 2" versus regular unit price. Teaching: promotional pricing analysis.
- **Practice sequence:**
  - Concept check (3): Two-option comparison.
  - Independent practice (6, progressive): Q1–2 two options; Q3–4 three or more options; Q5 promotional deals; Q6 combined multi-factor.
- **Common pitfalls:**
  - Comparing raw prices instead of unit prices
  - Failing to standardise units first
  - Not considering "how much you actually need" (biggest not always best buy)

##### Section 3: Applied Best-Buy Problems (15 min)
- **Objective:** Solve real-world shopping scenarios combining unit pricing, best-buy analysis, and total cost calculation.
- **Key concept:** Applied contexts often combine multiple products, quantities needed, and promotional discounts. Systematic analysis: compute each unit price, then required quantity × best unit price = minimum total cost.
- **Content:** Show multi-product shopping problems. Include promotional deals (buy-one-get-one-free) and quantity requirements ("I need at least 2 kg — which options work?").
- **Diagrams:**
  - [DIAG: applied_context | shows=shopping scenario with multiple items and required quantities | labels=each item, quantity needed | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Shopping list with three items, each with two options; find total minimum cost. Teaching: multi-item best-buy total.
  2. Comparing family-size vs individual portions where family-size requires more storage. Teaching: trade-off analysis.
  3. Applied problem with promotional deals affecting the choice. Teaching: applied real-world.
- **Practice sequence:**
  - Concept check (3): Basic applied comparison.
  - Independent practice (6, progressive): Q1–2 shopping list totals; Q3–4 with promotions; Q5 storage/quantity considerations; Q6 challenging multi-item.
- **Common pitfalls:**
  - Missing an item in the shopping calculation
  - Wrong promotional interpretation
  - Failing to convert units consistently across items

##### Structured Problem Solving (10 min)
- **Task:** A grocery store sells the following pack sizes of pasta: 500 g for $2.80, 1 kg for $4.90, and 2 kg for $8.60. Students find (a) the unit price of each option in $/kg, (b) identify the best buy for someone needing exactly 1.5 kg of pasta, considering both cost and any wastage.
- **Diagrams:** [DIAG: applied_context | shows=three pasta pack sizes with prices | labels=each option | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (unit pricing)
- 4 Qs mirroring Section 2 practice sequence (best buy comparison)
- 4 Qs mirroring Section 3 practice sequence (applied)

---

#### Wk 18 · Financial Mathematics 2: GST, Discount, Profit & Loss

**Syllabus:** MA4-FRC-C-01, MA5-FIN-C-01 (light preview)
**Learning intentions:**
- Apply GST (current Australian rate) to add tax to a pre-GST price and reverse
- Apply discounts and calculate sale prices
- Calculate profit and loss from cost price and selling price
- Express profit or loss as a percentage of the cost price

**Prerequisite:** Wk 17 unit pricing; Y6 T4 Wk 38 GST and discount basics; Wk 16 reverse percentage.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 17 unit pricing and best buys; extend financial applications to include tax, discount, and profit/loss analysis.
- **Retrieval Qs:** 5 questions from Wk 17 — calculate unit price, best buy from two options, best buy from three options, applied shopping problem, promotional deal analysis.

##### Section 1: GST — Adding and Reverse (15 min)
- **Objective:** Add GST to a pre-GST price (× 1.10) and reverse (÷ 1.10) at the current Australian rate.
- **Key concept:** GST is currently 10% in Australia. To add: multiply by 1.10 (or 1 + rate/100). To reverse: divide by 1.10.
- **Content:** Show both directions. Include applied contexts: retail pricing, invoicing, receipt analysis. Emphasise the multiplier method.
- **Diagrams:**
  - [DIAG: percent_bar | shows=$60 pre-GST → × 1.10 → $66 GST-inclusive | labels=each stage | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Add 10% GST to a pre-GST price of $60: 60 × 1.10 = $66. Teaching: forward GST.
  2. Reverse: GST-inclusive price is $77; find pre-GST: 77 / 1.10 = $70. Teaching: reverse GST.
  3. Calculate the GST amount separately from a $99 GST-inclusive price: pre-GST = $90, so GST = $9. Teaching: isolating GST.
- **Practice sequence:**
  - Concept check (3): Direct GST forward and reverse.
  - Independent practice (6, progressive): Q1–2 add GST; Q3–4 reverse GST; Q5 isolate GST amount; Q6 combined applied.
- **Common pitfalls:**
  - Subtracting 10% instead of dividing by 1.10 for reverse
  - Confusing pre-GST and GST-inclusive prices
  - Wrong multiplier (using 0.10 or 1.01 instead of 1.10)

##### Section 2: Discounts & Sale Prices (15 min)
- **Objective:** Apply percentage discounts to calculate sale prices; reverse to find the original price given the sale price and discount rate.
- **Key concept:** Sale price = original × (1 − discount%/100). Reverse: original = sale / (1 − discount%/100).
- **Content:** Show both directions. Include compound discount scenarios (successive discounts) at a light level. Applied contexts: retail sales, clearance items.
- **Diagrams:**
  - [DIAG: percent_bar | shows=$200 original → 25% discount → $150 sale price | labels=each stage | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Original $200, 25% off; sale price = 200 × 0.75 = $150. Teaching: forward discount.
  2. Sale price $80 after 20% off; find original: 80 / 0.80 = $100. Teaching: reverse discount.
  3. Successive discounts: 20% off, then a further 10% off the sale price. Teaching: multi-stage discount (not equivalent to a single 30% discount).
- **Practice sequence:**
  - Concept check (3): Direct discount forward and reverse.
  - Independent practice (6, progressive): Q1–2 forward discount; Q3–4 reverse discount; Q5 successive discounts; Q6 combined applied.
- **Common pitfalls:**
  - Subtracting the discount percentage from the reduced price (should apply to original)
  - Assuming successive 20% and 10% discounts equal a single 30% discount (they don't)
  - Sign errors in the multiplier

##### Section 3: Profit & Loss (15 min)
- **Objective:** Calculate profit (selling price − cost price when positive) and loss (when negative); express as percentage of cost price.
- **Key concept:** Profit = Selling Price − Cost Price (if positive). Loss = Cost Price − Selling Price (if positive). Profit percentage = (Profit / Cost Price) × 100%. Same formula for loss %.
- **Content:** Introduce cost price (CP) and selling price (SP). Show profit/loss calculation. Express as percentage of CP (standard business convention). Applied contexts: retail markup, wholesale.
- **Diagrams:**
  - [DIAG: applied_context | shows=cost price $50, selling price $65, profit $15, profit % = 30% | labels=each element | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Cost price $50, selling price $65; find profit and profit %. Teaching: standard workflow.
  2. Cost price $80, selling price $60; find loss and loss %. Teaching: loss workflow.
  3. Given cost price and profit percentage, find selling price. Teaching: reverse problem.
- **Practice sequence:**
  - Concept check (3): Direct profit/loss calculation.
  - Independent practice (6, progressive): Q1–2 profit calculations; Q3–4 loss calculations; Q5 reverse (find SP from CP and profit %); Q6 combined applied.
- **Common pitfalls:**
  - Using selling price as the base for percentage instead of cost price
  - Confusing profit with margin (different concepts in business)
  - Missing sign conventions between profit and loss

##### Structured Problem Solving (10 min)
- **Task:** A shop buys a lamp for $40 (cost price). They mark it up by 60% to set the retail price. During a 20% discount sale, students calculate (a) the retail price after markup, (b) the sale price after discount, (c) the actual profit and profit percentage compared to the cost price.
- **Diagrams:** [DIAG: applied_context | shows=lamp price flow: cost → markup → sale price → discount → final SP | labels=each stage | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (GST)
- 4 Qs mirroring Section 2 practice sequence (discounts)
- 4 Qs mirroring Section 3 practice sequence (profit and loss)

---

#### Wk 19 · REVISION — Y7 T2

**Syllabus:** MA4-ANG-C-01, MA4-GEO-C-01, MA4-PYT-C-01, MA4-FRC-C-01, MA5-FIN-C-01
**Learning intentions:**
- Consolidate content from Wk 11–18 across Angle Relationships, Geometric Figures, Pythagoras, and Financial Mathematics
- Practise mixed-topic questions matching the test format (MCQ, short answer, extended-response)
- Identify individual weaknesses and rehearse test technique under time pressure
- Address common pitfalls flagged across the term's lessons

**Prerequisite:** All Wk 11–18 content.

**Note:** Revision lesson — no new content. Pure consolidation, mixed practice, and test-format rehearsal. Modified 90-minute structure (10-min warm-up + 3 × 25-min consolidation sections). No Structured Problem Solving section; take-home is a full-length practice test.

##### Warm-up Recap (10 min)
Rapid-fire questions spanning the term — 8–10 short items each answerable in 30–60 seconds. Coverage: classify an angle by size, identify adjacent angles, find complementary angle, apply vertically opposite, apply corresponding on parallel lines, justify that two lines are parallel using the converse of an angle rule, apply triangle angle sum, apply exterior angle rule, identify a quadrilateral (convex or non-convex), apply parallelogram property, apply Pythagoras to find hypotenuse, apply converse of Pythagoras to test for right angle, verify a Pythagorean triad, apply unitary method, reverse GST, calculate profit percentage. No worked solutions during warm-up — quick check-and-move.

##### Section 1: Angle Relationships Consolidation (25 min)
- **Focus:** Wk 11–12 content — angle classification, adjacent angles, angles at a point, angles on a line, vertically opposite, angles on parallel lines (corresponding, alternate, co-interior) both forward and by converse, and geometry notation (⊥, ∥).
- **Practice set (10 Qs, progressive):**
  - Q1–2: Classify angles, identify adjacent, supplementary, and complementary; use notation ⊥ and ∥ correctly
  - Q3–4: Angles at a point and on a line
  - Q5–6: Corresponding and alternate angles on parallel lines
  - Q7: Co-interior angles and combined reasoning
  - Q8: Use the converse — justify that two lines are parallel using corresponding, alternate, or co-interior angle equality/supplementarity
  - Q9: Multi-step angle problem with multiple facts and reasons stated
  - Q10: Challenge — complex diagram requiring reasoning chain across multiple parallel-line facts, forward and converse
- **Reminders (common pitfalls callback):** angles at a point sum to 360°; angles on a line sum to 180°; corresponding equal, alternate equal, co-interior supplementary — only on parallel lines; and these facts work BOTH ways (forward gives angle values; converse establishes parallelism).

##### Section 2: Geometric Figures & Pythagoras Consolidation (25 min)
- **Focus:** Wk 13–15 content — triangle classification and angle properties, exterior angle rule (both applied and derived), quadrilateral types including convex/non-convex, quadrilateral angle sum and properties, Pythagoras' theorem, the converse of Pythagoras, and Pythagorean triads.
- **Practice set (12 Qs, progressive):**
  - Q1–2: Classify triangles by sides and angles; distinguish convex vs non-convex quadrilaterals
  - Q3: Briefly justify why the triangle angle sum is 180° (parallel-line construction) and why the quadrilateral angle sum is 360° (splitting into two triangles)
  - Q4: Apply triangle angle sum and isoceles property; apply exterior angle rule
  - Q5–6: Identify quadrilaterals and apply properties (parallelogram, rhombus, rectangle)
  - Q7–8: Apply Pythagoras to find hypotenuse and shorter side, showing the ± reasoning where a shorter side is found
  - Q9: Apply the converse of Pythagoras to test whether a given triangle is right-angled
  - Q10: Verify or generate a Pythagorean triad; scale a triad to produce a new one
  - Q11: Applied Pythagoras (ladder, diagonal, indirect measurement)
  - Q12: Challenge — combined problem crossing triangle, quadrilateral, and Pythagoras with reasons stated
- **Reminders (common pitfalls callback):** triangle angle sum 180°, quadrilateral 360° (each derivable, not just memorised); hypotenuse is longest and opposite the right angle; use rearranged Pythagoras (subtract) for shorter sides; take positive square root for a side length (though the equation x² = c has two solutions ±√c); converse tests only work with the longest side as candidate hypotenuse.

##### Section 3: Percentages & Financial Mathematics Consolidation (25 min)
- **Focus:** Wk 16–18 content — unitary method, reverse percentages, unit pricing, best buys, GST, discount, profit and loss.
- **Practice set (10 Qs, progressive):**
  - Q1–2: Apply unitary method
  - Q3–4: Reverse percentage (find original from percentage of value, or from percentage change)
  - Q5–6: Unit price calculation and best-buy comparison
  - Q7–8: GST (forward and reverse), discount
  - Q9: Profit and loss including percentage of cost price
  - Q10: Challenge — multi-stage financial scenario combining GST, discount, and profit calculation
- **Reminders (common pitfalls callback):** divide (don't subtract) for reverse percentage; standardise units before best-buy comparison; profit% based on cost price, not selling price.

##### Take-home Practice (assigned as homework, completed before Wk 20)
Full practice test — 100 marks, 90 minutes, A/B/C format matching the Wk 20 test structure. Students complete under timed exam conditions and mark using provided solutions before attending Wk 20.

---

#### Wk 20 · TEST — Y7 T2

**Syllabus:** MA4-ANG-C-01, MA4-GEO-C-01, MA4-PYT-C-01, MA4-FRC-C-01, MA5-FIN-C-01
**Format:** 90-minute in-class test, 100 marks total, calculators permitted throughout.

##### Pre-test Revision (~10 min before test starts)
Final quick recall — key facts (angle sums, parallel-line angle relationships, triangle angle sum, quadrilateral angle sum, Pythagoras a² + b² = c², unitary method, GST multiplier, profit/cost formula), and test technique reminders (show working, state angle reasons, verify Pythagoras answers, check units in financial calculations).

##### Section A — MCQ (20 marks, ~15 min)
- **Content coverage:** Fluency across the term — classify angle, identify adjacent angles, apply vertically opposite, apply corresponding angles, use the converse to identify parallel lines, apply triangle angle sum (and briefly justify why 180°), apply exterior angle rule, identify a convex or non-convex quadrilateral, apply Pythagoras to find hypotenuse, apply converse of Pythagoras to test for right angle, identify or verify a Pythagorean triad, apply unitary method, calculate GST, calculate discount, calculate profit.
- **Question count:** 10 questions × 2 marks each.
- **Diagrams provided:** Angle diagrams, parallel-line configurations, triangles (including a non-right test triangle), quadrilaterals, right triangles for Pythagoras.

##### Section B — Short Answer (50 marks, ~40 min)
- **Content coverage:** Standard application questions — find unknown angles using parallel-line relationships with reasons stated; use the converse of parallel-line facts to justify that two lines ARE parallel; classify and apply properties of triangles and quadrilaterals (including one item asking students to briefly derive/prove the triangle angle sum or the quadrilateral angle sum from triangles); apply Pythagoras to find sides in various contexts including ± reasoning where a shorter side is found; apply the converse of Pythagoras to test whether a triangle is right-angled; verify or scale a Pythagorean triad; apply unitary method and reverse percentages; calculate unit prices and identify best buys; apply GST and discount; calculate profit/loss and percentage.
- **Question count:** 8–10 multi-step questions.
- **Diagrams provided:** Angle configurations, triangle and quadrilateral figures, Pythagoras contexts, product tables for best-buy analysis.

##### Section C — Tiered Difficulty (30 marks, ~35 min)
- **Content coverage:** Extended-response questions — multi-step angle-reasoning proof using parallel-line facts; combined triangle/quadrilateral problem including Pythagoras; applied Pythagoras problem (ladder, diagonal of a garden, indirect measurement); multi-stage financial problem combining discount, GST, and profit calculation.
- **Question count:** 3–5 extended-response questions, with the final question at Challenge tier.
- **Diagrams provided:** Complex angle diagrams, applied Pythagoras contexts, financial scenario tables.

---

### YEAR 7 TERM 3 (Wk 21–30) — Length, Area & Linear Relationships

---

#### Wk 21 · Length 1: Perimeter of Plane Figures

**Syllabus:** MA4-LEN-C-01
**Learning intentions:**
- Calculate the perimeter of standard polygons (squares, rectangles, triangles, regular polygons)
- Calculate the perimeter of composite figures made of standard shapes
- Apply perimeter formulas with algebraic dimensions
- Solve applied problems involving perimeter

**Prerequisite:** Y7 T2 Wk 20 (Y7 T2 term test); Wk 13–14 triangle and quadrilateral properties.

##### Revision/Recap (15 min)
- **Focus:** Reactivate polygon knowledge from Y7 T2 and shift focus to measurement. Extend perimeter fluency from primary school to include composite figures and algebraic dimensions.
- **Retrieval Qs:** 5 questions from Y7 T2 Wk 20 (term test) — find missing angle using parallel lines, apply triangle angle sum, identify quadrilateral, apply Pythagoras to find hypotenuse, calculate a discounted price.

##### Section 1: Perimeter of Standard Polygons (15 min)
- **Objective:** Calculate the perimeter of squares, rectangles, triangles, and regular polygons using standard formulas.
- **Key concept:** Perimeter = total distance around the outside of a shape. Rectangle: P = 2L + 2W. Square: P = 4s. Triangle: P = a + b + c. Regular n-gon: P = n × side.
- **Content:** Introduce perimeter as the sum of all outside edges. Show standard formulas. Include applied contexts (fencing a garden, framing a picture). Emphasise consistent units throughout.
- **Diagrams:**
  - [DIAG: perimeter_shape | shows=rectangle with L and W labelled, perimeter = 2L + 2W indicated | labels=length, width, formula | purpose=reference | placement=theory]
- **Worked examples (4, progressive):**
  1. Perimeter of a rectangle with length 8 cm and width 5 cm. Teaching: standard rectangle formula.
  2. Perimeter of a triangle with sides 3, 4, and 5 cm. Teaching: sum of sides.
  3. Perimeter of a regular hexagon with each side 6 cm. Teaching: n × side for regular polygon.
  4. Perimeter of special quadrilaterals: (a) parallelogram with sides 7 cm and 4 cm — P = 2(7) + 2(4) = 22 cm (opposite sides equal); (b) rhombus with side 6 cm — P = 4 × 6 = 24 cm (all sides equal); (c) trapezium with sides 5, 8, 6, 7 cm — P = 5 + 8 + 6 + 7 = 26 cm (sum all four sides); (d) kite with adjacent equal pairs 4 cm and 9 cm — P = 2(4) + 2(9) = 26 cm. Teaching: apply perimeter to each special quadrilateral using its side-equality properties from Wk 14.
- **Practice sequence:**
  - Concept check (3): Direct perimeter calculation, including one special quadrilateral.
  - Independent practice (6, progressive): Q1 rectangles and squares; Q2 triangles; Q3 regular polygons; Q4 parallelogram or rhombus; Q5 trapezium or kite; Q6 applied context (fencing).
- **Common pitfalls:**
  - Missing a side in the sum
  - Wrong formula (using area instead of perimeter)
  - Unit inconsistency across sides

##### Section 2: Perimeter of Composite Figures (15 min)
- **Objective:** Calculate the perimeter of composite figures — shapes made by combining or removing simpler shapes.
- **Key concept:** Perimeter of a composite = sum of ALL outside edges. Careful workflow: identify each outside edge, calculate any unknown edges using given dimensions, then add.
- **Content:** Show workflow for L-shapes, T-shapes, and figures with rectangular cutouts. Emphasise identifying unknown edges from given dimensions.
- **Diagrams:**
  - [DIAG: composite_shape | shows=L-shaped figure with all outside edges labelled; unknown edges deduced from given dimensions | labels=each edge, deductions | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Perimeter of an L-shaped figure with all edges given. Teaching: standard composite sum.
  2. Perimeter of an L-shape where two edges must be deduced from given horizontal/vertical dimensions. Teaching: deduce unknown edges.
  3. Perimeter of a figure with a rectangular cutout. Teaching: include cutout edges.
- **Practice sequence:**
  - Concept check (3): Basic composite perimeter.
  - Independent practice (6, progressive): Q1–2 L-shapes with all edges given; Q3–4 requiring edge deduction; Q5 with cutouts; Q6 combined applied that also asks students to briefly compare two possible calculation approaches (e.g., "add all edges directly" vs "compute the bounding rectangle perimeter and adjust for cutouts") and evaluate which is more efficient for the given figure.
- **Common pitfalls:**
  - Missing internal cutout edges
  - Wrong edge deduction from partial dimensions
  - Adding an interior line as part of perimeter

##### Section 3: Perimeter with Algebraic Dimensions (15 min)
- **Objective:** Write and simplify perimeter expressions when dimensions are given algebraically.
- **Key concept:** Same formulas apply, but with algebraic terms. Simplify the resulting expression by combining like terms.
- **Content:** Apply to rectangles, triangles, and composite shapes with algebraic side lengths. Include problems requiring evaluation at a specific numerical value.
- **Diagrams:**
  - [DIAG: perimeter_shape | shows=rectangle with length (2x + 3) and width x, perimeter = 6x + 6 | labels=algebraic dimensions | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Rectangle with length (2x + 3) and width x; write and simplify perimeter expression. Teaching: algebraic formula application.
  2. Triangle with sides (x + 1), (2x), and (x + 4); write and simplify perimeter. Teaching: triangle with algebra.
  3. Given a perimeter expression, evaluate when x = 5. Teaching: substitute and evaluate.
- **Practice sequence:**
  - Concept check (3): Basic algebraic perimeter.
  - Independent practice (6, progressive): Q1–2 rectangles with algebraic dimensions; Q3–4 triangles; Q5 composite algebraic; Q6 evaluate at specific value.
- **Common pitfalls:**
  - Not simplifying by combining like terms
  - Sign errors in algebraic sum
  - Missing coefficient when doubling (e.g., 2(2x + 3) = 4x + 6)

##### Structured Problem Solving (10 min)
- **Task:** A garden shaped like an L consists of two rectangles joined together: a 12 m × 8 m rectangle with a 4 m × 3 m rectangle removed from one corner. Students calculate the total perimeter of the L-shaped garden.
- **Diagrams:** [DIAG: composite_shape | shows=L-shaped garden with all given dimensions | labels=each side | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (standard polygons)
- 4 Qs mirroring Section 2 practice sequence (composite figures)
- 4 Qs mirroring Section 3 practice sequence (algebraic dimensions)

---

#### Wk 22 · Length 2: Circumference of a Circle & Arc Length

**Syllabus:** MA4-LEN-C-01
**Learning intentions:**
- State and apply the circumference formula C = πd or C = 2πr
- Calculate the arc length as a fraction of the full circumference
- Combine straight-side perimeter with circular arcs for composite figures
- Solve applied circumference and arc-length problems

**Prerequisite:** Wk 21 perimeter of plane figures; Y6 T4 fraction operations (for sector fractions).

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 21 perimeter; introduce the circle as a new fundamental shape requiring the π formula.
- **Retrieval Qs:** 5 questions from Wk 21 — perimeter of a rectangle, perimeter of a regular polygon, perimeter of an L-shape, deduce unknown edge from given dimensions, write and simplify algebraic perimeter.

##### Section 1: Circle Features, π, and Circumference (15 min)
- **Objective:** Identify and describe the key features of a circle (radius, diameter, arc, chord, sector, segment, tangent); define π as the ratio of circumference to diameter; develop and apply the circumference formula C = πd (or C = 2πr).
- **Key concept:** **Features of a circle.** The **centre** is the point equidistant from all points on the circle. The **radius** (r) is a line segment from the centre to any point on the circle. The **diameter** (d) is a line segment passing through the centre with endpoints on the circle; d = 2r. An **arc** is any portion of the circle itself (the curved part). A **chord** is a line segment joining any two points on the circle (the diameter is the longest chord). A **sector** is a region bounded by two radii and an arc (like a "pizza slice"). A **segment** is a region bounded by a chord and an arc (like a "cap"). A **tangent** is a line that touches the circle at exactly one point without crossing it. **Definition of π.** For ANY circle, the ratio (circumference) ÷ (diameter) is exactly the same value — a constant approximately equal to 3.14159. This constant is called π (pi). By definition, π = C/d, so rearranging gives the formula **C = πd** (or equivalently C = 2πr since d = 2r). Use a calculator's π button for accurate values, or π ≈ 3.14 for quick estimates.
- **Content:** Introduce all circle features with a labelled diagram. Explain the measurement activity behind π: for many different circles of varying sizes, measuring C and d and dividing gives the same value ≈ 3.14159 — this justifies π as a universal constant of the circle. Then derive C = πd from the definition. State both forms of the formula. Show how to choose the appropriate form (which measure is given). Include exact answers (in terms of π) and decimal approximations.
- **Diagrams:**
  - [DIAG: perimeter_shape | shows=circle with centre, radius, diameter, chord, arc, sector, segment, tangent all labelled | labels=each feature | purpose=reference | placement=theory]
- **Worked examples (4, progressive):**
  1. Identify each named feature (radius, diameter, chord, arc, sector, segment, tangent) on a given diagram. Teaching: circle vocabulary.
  2. Verify π as C/d for a given circle: measure indicates a circle has C = 31.4 cm and d = 10 cm; check that C ÷ d ≈ 3.14, confirming π as the ratio. Teaching: definition of π + why it is a constant.
  3. Circle with radius 5 cm; find circumference in exact form (10π cm) and decimal (≈ 31.4 cm). Teaching: apply C = 2πr.
  4. Circle with diameter 14 cm; find circumference. Then applied: how far does a bicycle wheel of radius 30 cm travel in one full turn? Teaching: apply C = πd and real-world circumference.
- **Practice sequence:**
  - Concept check (3): One item labels circle features on a diagram; one applies the definition π = C/d; one direct circumference calculation.
  - Independent practice (6, progressive): Q1 identify features on a diagram; Q2 apply π = C/d to verify the constant; Q3 radius given; Q4 diameter given; Q5 with rounding to different decimal places (using ≈ notation from Wk 36); Q6 applied context (wheels, tracks).
- **Common pitfalls:**
  - Confusing radius and diameter (using r when d is given, or vice versa)
  - Confusing chord (any two points) with diameter (through the centre)
  - Confusing sector (bounded by two radii) with segment (bounded by a chord)
  - Using wrong power of π (linear, not squared as in area)
  - Rounding too aggressively

##### Section 2: Arc Length (15 min)
- **Objective:** Calculate the arc length of a sector as a fraction of the full circumference.
- **Key concept:** Arc length = (angle / 360°) × full circumference. A sector's arc length is the fraction of the circle's circumference given by the sector angle over 360°.
- **Content:** Show workflow: identify the sector angle, express as fraction of 360°, multiply by full circumference. Include quarter-circle (90°), half-circle (180°), and other angles.
- **Diagrams:**
  - [DIAG: perimeter_shape | shows=circle with 90° sector marked, arc length = (90/360) × circumference | labels=sector angle, arc, radius | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Arc length of a quarter circle (90°) with radius 8 cm. Teaching: quarter of full circumference.
  2. Arc length of a 60° sector with radius 12 cm. Teaching: general fraction of circumference.
  3. Arc length of a semicircle (180°) with diameter 10 cm. Teaching: half of full circumference.
- **Practice sequence:**
  - Concept check (3): Basic arc length.
  - Independent practice (6, progressive): Q1–2 quarter and half circles; Q3–4 general sector angles; Q5 with mixed radius/diameter given; Q6 applied.
- **Common pitfalls:**
  - Using wrong fraction (angle / 180° instead of angle / 360°)
  - Confusing arc length (linear) with sector area (comes in Wk 25)
  - Forgetting to multiply by full circumference

##### Section 3: Composite Figures with Circular Elements (15 min)
- **Objective:** Calculate the perimeter of composite figures that include straight sides and circular arcs.
- **Key concept:** Total perimeter = sum of all straight sides + arc length(s). Careful workflow: identify each perimeter component (straight edges and arcs), calculate each, sum.
- **Content:** Show workflow for stadium shapes (rectangle with semi-circular ends), semi-circle plus straight base, and figures with quarter-circles at corners.
- **Diagrams:**
  - [DIAG: composite_shape | shows=stadium shape (rectangle with two semicircular ends) with dimensions labelled | labels=straight sides, arcs | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Semi-circle with a straight base (i.e., total perimeter includes the diameter and the semi-circular arc). Teaching: semi-circle perimeter.
  2. Stadium shape: rectangle with two semi-circular ends. Teaching: two straight sides plus one full circle worth of arc.
  3. Figure with a straight base and a quarter-circle at a corner. Teaching: partial arc plus straight sides.
- **Practice sequence:**
  - Concept check (3): Basic composite perimeter with arcs.
  - Independent practice (6, progressive): Q1–2 semicircle plus base; Q3–4 stadium shapes; Q5 with quarter-circles; Q6 applied context (running track, garden bed).
- **Common pitfalls:**
  - Missing the straight-edge components
  - Missing a curved edge in the sum
  - Wrong fraction of circumference for the arc

##### Structured Problem Solving (10 min)
- **Task:** A running track is a stadium shape: two straight sides each 100 m long, joined by two semicircular ends of radius 30 m. Students calculate the total distance around the track (perimeter).
- **Diagrams:** [DIAG: composite_shape | shows=running track with straight sides 100 m and semicircular ends radius 30 m | labels=each section | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (circumference)
- 4 Qs mirroring Section 2 practice sequence (arc length)
- 4 Qs mirroring Section 3 practice sequence (composite with arcs)

---

#### Wk 23 · Area 1: Rectangles, Triangles & Parallelograms

**Syllabus:** MA4-ARE-C-01
**Learning intentions:**
- Apply A = L × W for rectangles and squares
- Apply A = ½ × b × h for triangles
- Apply A = b × h for parallelograms
- Solve applied area problems

**Prerequisite:** Wk 22 circumference and arc length (shifts topic to area); Y6 area basics.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 22 circumference; shift to area as a related but distinct measurement (linear vs 2D coverage).
- **Retrieval Qs:** 5 questions from Wk 22 — apply C = 2πr, apply C = πd, calculate arc length of a quarter circle, calculate arc length of a general sector, find perimeter of a composite with arcs.

##### Section 1: Area of Rectangles and Squares (15 min)
- **Objective:** Apply A = L × W for rectangles; A = s² for squares; solve applied problems.
- **Key concept:** Area = space enclosed by the shape, measured in square units (cm², m²). Rectangle: A = L × W. Square: A = s². Units always squared.
- **Content:** State formulas. Show applied contexts: floor area, tile coverage. Include applied problems requiring unit conversion.
- **Diagrams:**
  - [DIAG: area_shape | shows=rectangle with L and W labelled, area A = L × W with unit squares | labels=dimensions, unit squares | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Area of a rectangle 8 cm × 5 cm. Teaching: standard rectangle.
  2. Area of a square with side 7 cm. Teaching: A = s².
  3. Applied: how many square metres of tile are needed to cover a 6 m × 4.5 m floor? Teaching: applied context.
- **Practice sequence:**
  - Concept check (3): Direct area calculation.
  - Independent practice (6, progressive): Q1–2 rectangles; Q3–4 squares; Q5 applied floor/tile; Q6 combined with unit conversion.
- **Common pitfalls:**
  - Using perimeter formula (adding) instead of area (multiplying)
  - Missing squared units in the answer
  - Unit inconsistency between dimensions

##### Section 2: Area of Triangles (15 min)
- **Objective:** Apply A = ½ × b × h for triangles; identify base and height correctly.
- **Key concept:** Triangle area = ½ × base × perpendicular height. The height must be perpendicular to the chosen base (drop a perpendicular from opposite vertex). **Why ½bh?** Any triangle can be duplicated and rotated to form a parallelogram (or rectangle, for a right triangle) with the same base and height. That parallelogram has area b × h, so a single triangle — being exactly half — has area ½ × b × h. This is the standard geometric derivation of the triangle area formula.
- **Content:** State formula. Emphasise perpendicular height (not the sloping side). Include acute, right, and obtuse triangles. Note that for right triangles, the two legs can serve directly as base and height.
- **Diagrams:**
  - [DIAG: area_shape | shows=triangle with base b and perpendicular height h clearly marked (dashed line) | labels=base, height, formula | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Right triangle with legs 6 and 8; A = ½ × 6 × 8 = 24. Teaching: right triangle simplest case.
  2. Acute triangle with base 10 and perpendicular height 4 (drawn inside). Teaching: interior perpendicular height.
  3. Obtuse triangle where perpendicular height is drawn outside (extended base). Teaching: exterior perpendicular height.
- **Practice sequence:**
  - Concept check (3): Direct triangle area.
  - Independent practice (6, progressive): Q1–2 right triangles; Q3–4 acute with interior height; Q5 obtuse with external height; Q6 applied context.
- **Common pitfalls:**
  - Using slant side as height instead of perpendicular
  - Missing the ½ factor
  - Confusing base with any side (any side can be base, but height must be perpendicular to that specific base)

##### Section 3: Area of Parallelograms (15 min)
- **Objective:** Apply A = b × h for parallelograms; understand why (rearrange to a rectangle).
- **Key concept:** Parallelogram area = base × perpendicular height. **Why bh?** Take any parallelogram. Drop a perpendicular from one vertex to the base to form a right triangle on one end. Cut off that triangle and slide it across to the opposite end — the parallelogram is now rearranged into a RECTANGLE with the same base b and same perpendicular height h. Since the rectangle has area b × h, the original parallelogram has the same area b × h. This cut-and-rearrange argument is the standard derivation of the parallelogram area formula.
- **Content:** Show the cut-and-rearrange derivation step-by-step with a diagram. Apply formula. Distinguish perpendicular height from slant side.
- **Diagrams:**
  - [DIAG: area_shape | shows=parallelogram cut and rearranged to a rectangle to justify A = b × h | labels=each stage | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Parallelogram with base 8 cm and perpendicular height 5 cm; A = 40 cm². Teaching: standard workflow.
  2. Given slant side and perpendicular height, use only the perpendicular height. Teaching: distinguishing correct dimension.
  3. Applied context: parallelogram-shaped garden area. Teaching: applied.
- **Practice sequence:**
  - Concept check (3): Direct parallelogram area.
  - Independent practice (6, progressive): Q1–2 basic base × height; Q3 with slant side present (must use perpendicular); Q4 applied; Q5 combined with rectangle for comparison; Q6 area of a composite polygon figure (e.g., a house-shape made of a rectangle and a triangle on top, OR an L-shape dissected into two rectangles) requiring dissection into rectangles/triangles/parallelograms and summing the pieces.
- **Common pitfalls:**
  - Using slant side as height
  - Confusing parallelogram formula with triangle (no ½)
  - Missing units squared

##### Structured Problem Solving (10 min)
- **Task:** A garden plot is a parallelogram with base 12 m and perpendicular height 8 m. A triangular flower bed (base 4 m, height 3 m) is inside it. Students calculate (a) the parallelogram's total area, (b) the flower bed's area, and (c) the area of the parallelogram remaining after the flower bed.
- **Diagrams:** [DIAG: area_shape | shows=parallelogram with triangular flower bed inside | labels=dimensions | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (rectangles/squares)
- 4 Qs mirroring Section 2 practice sequence (triangles)
- 4 Qs mirroring Section 3 practice sequence (parallelograms)

---

#### Wk 24 · Area 2: Special Quadrilaterals — Rhombus, Kite & Trapezium

**Syllabus:** MA4-ARE-C-01
**Learning intentions:**
- Apply A = ½ × d₁ × d₂ for a rhombus using its diagonals
- Apply A = ½ × d₁ × d₂ for a kite using its diagonals
- Apply A = ½ × (a + b) × h for a trapezium
- Solve applied problems with special quadrilaterals

**Prerequisite:** Wk 23 area of rectangles, triangles, and parallelograms; Wk 14 quadrilateral properties (including diagonals).

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 23 basic area formulas; extend to special quadrilaterals using diagonal-based and trapezium formulas.
- **Retrieval Qs:** 5 questions from Wk 23 — apply rectangle area, apply triangle area with perpendicular height, apply parallelogram area, identify correct height for a triangle, applied floor tile problem.

##### Section 1: Area of a Rhombus (15 min)
- **Objective:** Apply A = ½ × d₁ × d₂ using the two diagonals of a rhombus.
- **Key concept:** A rhombus's diagonals are perpendicular and bisect each other. Area = half the product of the two diagonals.
- **Content:** State the formula. Motivate by dividing the rhombus into four congruent right triangles (using the diagonals). Apply to numerical examples.
- **Diagrams:**
  - [DIAG: quadrilateral | shows=rhombus with two diagonals labelled d₁ and d₂, meeting perpendicularly at midpoint | labels=diagonals, formula | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Rhombus with diagonals 6 cm and 8 cm; A = ½ × 6 × 8 = 24 cm². Teaching: standard rhombus.
  2. Given a rhombus with one diagonal and its area, find the other diagonal. Teaching: reverse workflow.
  3. Applied: a rhombus-shaped kite frame. Teaching: real-world context.
- **Practice sequence:**
  - Concept check (3): Direct rhombus area.
  - Independent practice (6, progressive): Q1–2 basic rhombus; Q3–4 reverse (find diagonal from area); Q5 applied; Q6 combined with parallelogram area for comparison.
- **Common pitfalls:**
  - Multiplying diagonals without halving
  - Confusing diagonals with sides
  - Using rectangle formula (L × W) instead of ½ d₁ d₂

##### Section 2: Area of a Kite (15 min)
- **Objective:** Apply A = ½ × d₁ × d₂ for a kite using its diagonals.
- **Key concept:** A kite has two pairs of adjacent equal sides. Its diagonals are perpendicular (though only one diagonal bisects the other). Same area formula as rhombus.
- **Content:** State formula. Distinguish kite from rhombus (kite has adjacent equal pairs; rhombus has all sides equal). Apply.
- **Diagrams:**
  - [DIAG: quadrilateral | shows=kite with perpendicular diagonals d₁ and d₂ labelled | labels=diagonals, formula | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Kite with diagonals 10 cm and 6 cm; A = 30 cm². Teaching: standard kite.
  2. Applied: kite-shaped playground with diagonal measurements given. Teaching: real-world.
  3. Compare rhombus and kite of same diagonals; note same area. Teaching: recognising same formula applies.
- **Practice sequence:**
  - Concept check (3): Direct kite area.
  - Independent practice (6, progressive): Q1–2 basic kite; Q3–4 applied; Q5 comparison with rhombus; Q6 combined multi-step.
- **Common pitfalls:**
  - Confusing kite with rhombus (different side properties)
  - Wrong diagonal identification
  - Missing the ½

##### Section 3: Area of a Trapezium (15 min)
- **Objective:** Apply A = ½ × (a + b) × h for a trapezium using its two parallel sides and perpendicular height.
- **Key concept:** Trapezium (has exactly one pair of parallel sides) area = half the sum of parallel sides times the perpendicular height between them.
- **Content:** State formula. Show the derivation intuition (average of parallel sides × height, equivalent to reassembling as a rectangle). Include applied contexts.
- **Diagrams:**
  - [DIAG: quadrilateral | shows=trapezium with parallel sides a and b and perpendicular height h labelled | labels=a, b, h, formula | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Trapezium with parallel sides 8 cm and 12 cm, perpendicular height 5 cm; A = ½ × 20 × 5 = 50 cm². Teaching: standard workflow.
  2. Trapezium with sides given in complex form (e.g., 6.5 cm and 9.5 cm). Teaching: with decimals.
  3. Applied: garden shaped like a trapezium. Teaching: real-world.
- **Practice sequence:**
  - Concept check (3): Direct trapezium area.
  - Independent practice (6, progressive): Q1–2 basic trapezium; Q3–4 with decimals; Q5 applied; Q6 combined multi-step.
- **Common pitfalls:**
  - Multiplying instead of averaging the parallel sides
  - Using a slant side as the height
  - Missing the ½

##### Structured Problem Solving (10 min)
- **Task:** A trapezium-shaped field has parallel sides 30 m and 50 m, with a perpendicular height of 20 m. A rhombus-shaped decorative garden with diagonals 6 m and 10 m is added inside. Students calculate (a) the trapezium's area, (b) the rhombus garden's area, and (c) the remaining field area.
- **Diagrams:** [DIAG: quadrilateral | shows=trapezium field with rhombus garden inside | labels=each dimension | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (rhombus)
- 4 Qs mirroring Section 2 practice sequence (kite)
- 4 Qs mirroring Section 3 practice sequence (trapezium)

---

#### Wk 25 · Area 3: Circles, Sectors & Composite Figures

**Syllabus:** MA4-ARE-C-01
**Learning intentions:**
- Apply A = πr² for the area of a circle
- Calculate sector area as a fraction of the circle area
- Calculate the area of composite figures combining circles/sectors with polygons
- Solve applied problems combining multiple shapes

**Prerequisite:** Wk 24 special quadrilateral areas; Wk 22 circumference and arc length (for π familiarity); Wk 15 Pythagoras (introduces squared notation a², b², c²).

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 24 special quadrilaterals; extend to circular areas and composite figures.
- **Retrieval Qs:** 5 questions from Wk 24 — apply rhombus area formula, apply kite area formula, apply trapezium area formula, distinguish trapezium from parallelogram, applied special-quadrilateral problem.

##### Section 1: Area of a Circle (15 min)
- **Objective:** Apply A = πr² to find the area of a circle.
- **Key concept:** Circle area = π × radius squared. Always use radius (not diameter). Units squared.
- **Content:** State formula. Distinguish from circumference (linear, C = 2πr). Include exact answers (in terms of π) and decimal approximations. Applied contexts.
- **Diagrams:**
  - [DIAG: area_shape | shows=circle with radius r labelled, A = πr² noted | labels=r, formula | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Circle with radius 5 cm; A = 25π cm² ≈ 78.5 cm². Teaching: standard workflow.
  2. Circle given diameter 12 cm (must halve to get radius 6). Teaching: diameter-to-radius conversion.
  3. Applied: area of a pizza with diameter 30 cm. Teaching: real-world.
- **Practice sequence:**
  - Concept check (3): Direct circle area.
  - Independent practice (6, progressive): Q1–2 radius given; Q3–4 diameter given; Q5 exact vs decimal answers; Q6 applied.
- **Common pitfalls:**
  - Using diameter instead of radius
  - Not squaring the radius
  - Confusing area (πr²) with circumference (2πr)

##### Section 2: Sector Area (15 min)
- **Objective:** Calculate the area of a sector as a fraction of the full circle area.
- **Key concept:** Sector area = (angle / 360°) × full circle area = (angle / 360°) × πr². Identifiable fraction × πr².
- **Content:** Show workflow. Include quarter circles, semicircles, and general sector angles.
- **Diagrams:**
  - [DIAG: area_shape | shows=circle with 60° sector shaded, area = (60/360) × πr² | labels=sector angle, area formula | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Sector of 90° with radius 8 cm; area = ¼ × π × 64 = 16π cm². Teaching: quarter-circle sector.
  2. Sector of 60° with radius 12 cm. Teaching: general sector angle.
  3. Semi-circle with diameter 10 cm (angle 180°). Teaching: half of full circle.
- **Practice sequence:**
  - Concept check (3): Basic sector area.
  - Independent practice (6, progressive): Q1–2 quarter and half; Q3–4 general angles; Q5 with diameter given; Q6 applied.
- **Common pitfalls:**
  - Using wrong fraction (angle/180° instead of angle/360°)
  - Confusing sector area (2D) with arc length (1D)
  - Missing r² in the formula

##### Section 3: Composite Figures with Circles & Area Unit Conversions (15 min)
- **Objective:** Calculate the area of composite figures combining circular segments/sectors with polygons; choose appropriate units of measurement for area; convert fluently between metric units of area.
- **Key concept:** Break composite figure into standard shapes, calculate each area, add or subtract as required. Watch for subtraction when a shape is cut out. **Area units and conversions.** Area is measured in SQUARE units — mm² (small objects like a stamp), cm² (a page, a phone screen), m² (a room, a garden bed), ha (hectare, for land like a paddock or park; 1 ha = 10 000 m²), and km² (large regions like a suburb; 1 km² = 100 ha = 1 000 000 m²). To convert between area units, square the linear-conversion factor: since 1 cm = 10 mm, **1 cm² = 10² mm² = 100 mm²** (not 10). Similarly: 1 m = 100 cm, so **1 m² = 100² cm² = 10 000 cm²**. Full ladder to remember: **1 cm² = 100 mm² · 1 m² = 10 000 cm² · 1 ha = 10 000 m² · 1 km² = 100 ha = 1 000 000 m²**. Choosing units: pick the unit that gives a manageable-sized number for the object being measured (a bedroom's area in m² not mm², a country's area in km² not m²).
- **Content:** Show composite workflow for stadium shape (rectangle + two semicircles), circle inscribed in a square (subtraction), figures with corners rounded to quarter-circles. Then introduce area unit conversions with the squaring principle, and show how to convert a given area between units. Emphasise unit consistency across a composite figure (all dimensions must be in the same unit before combining).
- **Diagrams:**
  - [DIAG: composite_shape | shows=composite figure: stadium shape with dimensions; separately a unit-conversion ladder showing mm² ↔ cm² ↔ m² ↔ ha ↔ km² with the multipliers | labels=each component and each conversion factor | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. Stadium shape area: rectangle + two semicircles. Teaching: addition composite.
  2. Circle inscribed in a square (find area between them). Teaching: subtraction composite.
  3. Applied: garden with a circular fountain in the middle; find the planting area. Teaching: real-world subtraction.
  4. **Area unit conversion:** (a) convert 2.5 m² to cm² — multiply by 10 000 → 25 000 cm². (b) Convert 45 000 mm² to cm² — divide by 100 → 450 cm². (c) A rectangular paddock measures 200 m × 150 m; find the area in m² (30 000) then convert to ha (30 000 ÷ 10 000 = 3 ha). (d) A composite region has one part given in m² (12) and another in cm² (30 000) — convert to a shared unit before summing: 30 000 cm² = 3 m², so total = 15 m². Teaching: apply the squared conversion factors + choose appropriate units + convert to shared unit before combining.
- **Practice sequence:**
  - Concept check (3): One composite area; one direct unit conversion; one "which unit is most appropriate?" item.
  - Independent practice (6, progressive): Q1 addition composite; Q2 subtraction composite; Q3 mixed with sectors; Q4 convert an area between adjacent units (cm² ↔ m² or m² ↔ ha); Q5 convert across two steps (mm² → m²); Q6 applied garden/floor plan requiring unit conversion at the end (e.g., calculate in m² then report in ha).
- **Common pitfalls:**
  - Adding instead of subtracting (or vice versa)
  - Missing a component
  - Wrong dimension for a component (e.g., using radius when diameter was given)
  - **Using linear-conversion factor for area (multiplying by 10 instead of 100 when converting cm² to mm², etc.) — the factor must be SQUARED**
  - Mixing units within a composite calculation without converting first

##### Structured Problem Solving (10 min)
- **Task:** A stadium-shaped athletics track infield consists of a 100 m × 50 m rectangle with a semicircle of radius 25 m at each end. Students calculate the total infield area.
- **Diagrams:** [DIAG: composite_shape | shows=stadium infield with dimensions | labels=rectangle and semicircle components | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (circle area)
- 4 Qs mirroring Section 2 practice sequence (sector area)
- 4 Qs mirroring Section 3 practice sequence (composite figures)

---

#### Wk 26 · Linear Relationships 1: Cartesian Plane & Plotting Points

**Syllabus:** MA4-LIN-C-01
**Learning intentions:**
- Identify the four quadrants of the Cartesian plane
- Plot points from ordered pairs onto the Cartesian plane
- Identify coordinates of plotted points
- Recognise horizontal and vertical lines from their equations

**Prerequisite:** Wk 25 area of composite figures (topic shift); Y6 T4 Wk 31 directed numbers (needed for negative coordinates); Y6 T4 Wk 32 BODMAS.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 25 areas; shift to Cartesian plane and coordinate geometry. Reactivate directed numbers for negative coordinates.
- **Retrieval Qs:** 5 questions from Wk 25 — apply circle area formula, calculate sector area (quarter or general), calculate area of composite stadium, subtract area for inscribed shape, applied composite problem.

##### Section 1: The Cartesian Plane & Quadrants (15 min)
- **Objective:** Identify the axes, origin, and four quadrants of the Cartesian plane; recognise coordinate conventions.
- **Key concept:** Cartesian plane = grid formed by horizontal (x-axis) and vertical (y-axis) number lines meeting at the origin (0, 0). Four quadrants numbered anti-clockwise starting from top-right (I, II, III, IV). Coordinates written as (x, y).
- **Content:** Introduce axes, origin, quadrants. Show quadrant signs: I (+, +), II (−, +), III (−, −), IV (+, −). Emphasise x-first, y-second convention.
- **Diagrams:**
  - [DIAG: coordinate_grid | shows=Cartesian plane with x-axis and y-axis, origin, and four quadrants labelled I, II, III, IV with sign conventions | labels=each quadrant, axes | purpose=reference | placement=theory]
- **Worked examples (3, progressive):**
  1. Given coordinates (3, 4), identify the quadrant (I). Teaching: quadrant identification.
  2. Given (−2, 5), identify the quadrant (II). Teaching: negative x, positive y.
  3. Points on axes: (0, 3) — on y-axis; (−4, 0) — on x-axis. Teaching: axis identification.
- **Practice sequence:**
  - Concept check (3): Basic quadrant identification.
  - Independent practice (6, progressive): Q1–2 identify quadrants; Q3–4 points on axes; Q5 from a diagram; Q6 combined.
- **Common pitfalls:**
  - Swapping x and y in coordinate
  - Wrong quadrant numbering
  - Missing that origin belongs to no quadrant (it's the boundary)

##### Section 2: Plotting Points & Reading Coordinates (15 min)
- **Objective:** Plot given points on the Cartesian plane; identify coordinates of shown points.
- **Key concept:** Plot: move x units horizontally (right if +, left if −), then y units vertically (up if +, down if −), mark the point. Read: identify the horizontal distance from origin (x), then vertical distance (y).
- **Content:** Show plotting workflow. Include multiple points across all four quadrants. Include points on axes.
- **Diagrams:**
  - [DIAG: coordinate_grid | shows=Cartesian plane with several plotted points and their coordinates labelled | labels=each point with coordinates | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. Plot (3, 4), (−2, 5), (−4, −1), (2, −3) — one in each quadrant. Teaching: multi-quadrant plotting.
  2. Read the coordinates of three points shown on a labelled grid. Teaching: reverse workflow.
  3. Plot a set of points that form a recognisable shape (e.g., corners of a rectangle). Teaching: apply to identify a pattern.
  4. **Plot points with non-whole-number coordinates:** locate (2.5, 1.5), (−1.5, 3.25), and (0.75, −2.5) on a grid where each unit is subdivided into halves and quarters. Read a point marked between grid lines and estimate its coordinates. Teaching: plot and read non-whole (decimal or fractional) coordinates — a standard Stage 4 expectation.
- **Practice sequence:**
  - Concept check (3): Basic plotting, including one with a non-whole coordinate.
  - Independent practice (6, progressive): Q1 plot integer points; Q2 read integer coordinates; Q3 plot points with decimal coordinates (halves, quarters); Q4 read decimal coordinates from a grid; Q5 plot to form a shape; Q6 identify a shape from plotted vertices (mix of integer and non-integer coordinates).
- **Common pitfalls:**
  - Swapping x and y when plotting
  - Wrong direction for negatives
  - Misreading grid scale

##### Section 3: Horizontal and Vertical Lines (15 min)
- **Objective:** Recognise horizontal (y = k) and vertical (x = k) lines from their equations; plot them on the plane.
- **Key concept:** y = k is horizontal (all points have same y-coordinate = k). x = k is vertical (all points have same x-coordinate = k). Special cases: y = 0 is the x-axis; x = 0 is the y-axis.
- **Content:** Introduce equations of horizontal/vertical lines. Show plotting. Distinguish between horizontal (y = k) and vertical (x = k).
- **Diagrams:**
  - [DIAG: coordinate_grid | shows=y = 3 (horizontal) and x = −2 (vertical) plotted on Cartesian plane | labels=each line, equation | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Plot y = 3 (horizontal line). Teaching: horizontal line from equation.
  2. Plot x = −2 (vertical line). Teaching: vertical line from equation.
  3. Given plotted lines, identify their equations. Teaching: reverse identification.
- **Practice sequence:**
  - Concept check (3): Direct plotting.
  - Independent practice (6, progressive): Q1–2 plot horizontal lines; Q3–4 plot vertical lines; Q5 identify equations from graph; Q6 combined with plotted points on the lines.
- **Common pitfalls:**
  - Confusing horizontal (y = k) with vertical (x = k)
  - Plotting y = k as vertical
  - Missing that these are lines (infinite points), not single points

##### Structured Problem Solving (10 min)
- **Task:** On a Cartesian plane, students plot the points A(2, 3), B(6, 3), C(6, 7), and D(2, 7). They (a) join the points in order to form a shape, (b) identify the shape (rectangle), (c) state the equations of the four sides (two horizontal, two vertical).
- **Diagrams:** [DIAG: coordinate_grid | shows=empty grid ready for plotting | labels=axes | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (quadrants)
- 4 Qs mirroring Section 2 practice sequence (plotting)
- 4 Qs mirroring Section 3 practice sequence (horizontal/vertical)

---

#### Wk 27 · Linear Relationships 2: Number Patterns, Tables & Graphs

**Syllabus:** MA4-LIN-C-01
**Learning intentions:**
- Generate values from a rule to construct a table
- Plot ordered pairs from a table onto the Cartesian plane
- Recognise that linear patterns produce straight-line graphs
- Write a rule from a table of values

**Prerequisite:** Wk 26 Cartesian plane and plotting; Y7 T1 Wk 1 substitution into expressions.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 26 plotting; introduce number patterns as the source of linear relationships.
- **Retrieval Qs:** 5 questions from Wk 26 — identify quadrant of a point, plot a point, read coordinates, plot a horizontal line, plot a vertical line.

##### Section 1: From Rules to Tables to Points (15 min)
- **Objective:** Given a rule (equation), generate a table of values and plot as points.
- **Key concept:** For a rule like y = 2x + 1, substitute chosen x-values to get y-values, forming ordered pairs. Each pair becomes a point on the graph.
- **Content:** Show workflow: choose x-values (typically −3 to 3), substitute into rule, tabulate, plot each pair. Emphasise using the rule from Section 3 of Wk 1 (substitution).
- **Diagrams:**
  - [DIAG: coordinate_grid | shows=table of values for y = 2x + 1 alongside the plotted points | labels=table, points | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Generate a table for y = 2x + 1 for x = −2 to 3, then plot points. Teaching: standard workflow.
  2. Generate a table for y = 3x − 2 (steeper slope). Teaching: different rule.
  3. Generate a table for y = −x + 4 (negative gradient). Teaching: negative multiplier.
- **Practice sequence:**
  - Concept check (3): Direct table generation.
  - Independent practice (6, progressive): Q1–2 simple rules; Q3–4 rules with negative x-coefficient; Q5 with fractional slopes (e.g., y = ½x + 3); Q6 applied context.
- **Common pitfalls:**
  - Substitution errors (especially with negatives)
  - Swapping x and y in the table
  - Plotting errors from table

##### Section 2: Recognising Linear Patterns (15 min)
- **Objective:** Recognise that constant differences in y (as x increments by 1) produce a straight line.
- **Key concept:** A relationship is linear (straight-line) if the y-values change by a constant amount as x changes by a constant amount. This constant is the "step" (which becomes the gradient in Y8).
- **Content:** Show tables with constant y-differences → straight line. Contrast with tables where y-differences aren't constant (non-linear). Include tables from applied contexts.
- **Diagrams:**
  - [DIAG: linear_graph | shows=table with x = 0, 1, 2, 3, 4 and y = 3, 5, 7, 9, 11 (constant difference 2); alongside a plotted straight line | labels=constant y-differences, straight line | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. Given a table with constant y-differences, plot and confirm straight line. Teaching: constant difference → linear.
  2. Given a table with varying y-differences, plot and observe curve. Teaching: non-linear behaviour.
  3. Applied: table of taxi fares (starting fee + per km) plotted, showing linear pattern. Teaching: real-world linear pattern.
  4. **Decreasing pattern with negative step:** given a table with x = 0, 1, 2, 3, 4 and y = 20, 17, 14, 11, 8, identify the constant y-DIFFERENCE of −3 (each y-value is 3 LESS than the previous). Plot the points and confirm the resulting straight line slopes DOWNWARD from left to right. The rule can be written y = 20 − 3x or equivalently y = −3x + 20. Teaching: recognise decreasing linear patterns (negative "step"), plot the downward-sloping line, and write the rule with a negative coefficient of x.
- **Practice sequence:**
  - Concept check (3): Recognise linear vs non-linear from table, including one decreasing case.
  - Independent practice (6, progressive): Q1 table with positive constant difference (increasing); Q2 table with negative constant difference (decreasing); Q3–4 tables with varying differences; Q5 plot and confirm slope direction from sign of the step; Q6 applied context involving a decreasing pattern (e.g., a water tank draining at a constant rate).
- **Common pitfalls:**
  - Assuming any table represents a line (must check constant differences)
  - Missing a plotted point that doesn't fit the pattern
  - Confusing "constant y-values" with "constant y-differences"

##### Section 3: Writing Rules from Tables (15 min)
- **Objective:** Given a table of ordered pairs, write the rule relating y to x.
- **Key concept:** For a linear table: find the constant difference in y as x increases by 1 (this is the coefficient of x). Then find the y-intercept (value of y when x = 0).
- **Content:** Show workflow: find the "step" in y per unit x, use as coefficient; find y when x = 0, use as constant. Verify by testing one row.
- **Diagrams:**
  - [DIAG: linear_graph | shows=table with derivation: y-step = 3 per unit x, y-intercept = 2, so y = 3x + 2 | labels=each derivation step | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Given a table with x = 0, 1, 2, 3 and y = 2, 5, 8, 11; write the rule (y = 3x + 2). Teaching: identify step and intercept.
  2. Given a table where x = 0 is not shown; extrapolate to find y-intercept. Teaching: reverse to find x = 0 value.
  3. Applied: given a table of a phone plan cost vs minutes used; write the cost rule. Teaching: applied rule-writing.
- **Practice sequence:**
  - Concept check (3): Basic rule writing.
  - Independent practice (6, progressive): Q1–2 tables including x = 0; Q3–4 tables without x = 0 (extrapolate); Q5 applied contexts; Q6 combined verification.
- **Common pitfalls:**
  - Wrong sign on the coefficient
  - Wrong y-intercept
  - Not verifying the rule against a second row

##### Structured Problem Solving (10 min)
- **Task:** A car-rental company charges $50 base fee plus $0.30 per kilometre. Students (a) construct a table for x = 0, 100, 200, 300, 400 km; (b) plot the points on a Cartesian plane; (c) write the rule y = 50 + 0.3x connecting cost y to distance x.
- **Diagrams:** [DIAG: linear_graph | shows=blank grid for plotting | labels=distance (km) on x-axis, cost ($) on y-axis | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (rules to tables to points)
- 4 Qs mirroring Section 2 practice sequence (recognising linear)
- 4 Qs mirroring Section 3 practice sequence (rules from tables)

---

#### Wk 28 · Linear Relationships 3: Solving Linear Equations Graphically

**Syllabus:** MA4-LIN-C-01
**Learning intentions:**
- Sketch a straight-line graph from a table of values
- Find the value of x that satisfies a linear equation from its graph
- Find the intersection point of two lines to solve simultaneously
- Solve applied problems using graphical methods

**Prerequisite:** Wk 27 tables of values and rules; Wk 26 plotting on Cartesian plane; Y7 T1 Wk 4 solving linear equations.

##### Revision/Recap (15 min)
- **Focus:** Consolidate Wk 27 tables and rules; extend to using graphs to solve equations.
- **Retrieval Qs:** 5 questions from Wk 27 — generate table from a rule, plot table onto grid, identify linear from a table, write rule from a table with x = 0 shown, write rule from a table without x = 0.

##### Section 1: Sketching Linear Graphs (15 min)
- **Objective:** Sketch a straight line by plotting two or three points from a table and connecting.
- **Key concept:** Two points determine a straight line. Choose two convenient x-values, calculate y for each, plot, and draw the line through them (extending in both directions). **Every point on the line represents an ordered pair (x, y) that satisfies the equation.** Because the line extends infinitely in both directions, a linear relationship has INFINITELY MANY ordered-pair solutions — one for every real x-value. The two points we plotted are just two of those infinitely many; the line "carries" all the rest.
- **Content:** Show workflow: choose two x-values (often the extreme values in a range, e.g., x = 0 and x = 4). Calculate y for each. Plot and draw the line. Plot a third point as a check.
- **Diagrams:**
  - [DIAG: linear_graph | shows=table of two points for y = 2x + 1 and the resulting line drawn through them | labels=two points, line | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Sketch y = 2x + 1 using two points from a table. Teaching: standard workflow.
  2. Sketch y = −x + 4 (negative gradient). Teaching: negative-gradient line.
  3. Sketch y = ½x − 2 (fractional gradient). Teaching: fractional-gradient line.
- **Practice sequence:**
  - Concept check (3): Basic sketching.
  - Independent practice (6, progressive): Q1–2 positive gradient; Q3–4 negative gradient; Q5 fractional gradient; Q6 combined with tables.
- **Common pitfalls:**
  - Wrong sign of gradient
  - Points not aligned (indicating calculation error)
  - Sketching too short (line should extend beyond the plotted points)

##### Section 2: Solving Linear Equations Graphically (15 min)
- **Objective:** Given a linear graph, find the value of x for a specific y-value (or vice versa).
- **Key concept:** **Every point on the graph of a linear relationship is a solution to the equation** — its (x, y) coordinates, when substituted into the equation, produce a true statement. So to solve 2x + 1 = 7 graphically: sketch y = 2x + 1, find the point on the line where y = 7, and read the corresponding x-value. This x-value satisfies the original equation because the point (x, 7) is ON the line, and every point on the line satisfies y = 2x + 1.
- **Content:** Show workflow. Include reading off values from a shown graph, and combined workflow (sketch then solve).
- **Diagrams:**
  - [DIAG: linear_graph | shows=y = 2x + 1 with horizontal line y = 7 drawn to intersect; x-value read at intersection = 3 | labels=intersection, x-value | purpose=illustrative | placement=theory]
- **Worked examples (3, progressive):**
  1. Given a plotted line y = 2x + 1, find x when y = 7. Teaching: reading from graph.
  2. Solve 3x − 2 = 10 graphically: sketch y = 3x − 2, find x when y = 10. Teaching: sketch then solve.
  3. Applied: cost = 50 + 0.3 × distance; find distance when cost = $80. Teaching: real-world graphical solution.
- **Practice sequence:**
  - Concept check (3): Read x from given graph.
  - Independent practice (6, progressive): Q1–2 read x from labelled graph; Q3–4 sketch and solve; Q5 applied contexts; Q6 combined.
- **Common pitfalls:**
  - Reading wrong axis
  - Rounding intersection to imprecise x-value
  - Graph too small to read accurately

##### Section 3: Intersection of Two Lines (Simultaneous Solution) (15 min)
- **Objective:** Find the intersection point of two lines by graphing both and reading the coordinates where they meet.
- **Key concept:** The intersection point (x, y) satisfies BOTH lines simultaneously. This is the solution to the simultaneous system at Y7 level (formal algebra methods come later).
- **Content:** Show workflow: sketch both lines, identify intersection point, read coordinates. Include applied contexts (two cost structures crossing).
- **Diagrams:**
  - [DIAG: linear_graph | shows=two lines y = 2x + 1 and y = −x + 7 plotted, intersecting at (2, 5) | labels=each line and intersection | purpose=illustrative | placement=theory]
- **Worked examples (4, progressive):**
  1. Given two graphed lines, identify the intersection point. Teaching: direct reading.
  2. Sketch two lines and find their intersection, then **verify** the intersection satisfies both equations by substituting the coordinates back. Example: y = 2x + 1 and y = −x + 7 intersect at (2, 5). Check line 1: 2(2) + 1 = 5 ✓. Check line 2: −(2) + 7 = 5 ✓. Both equations are satisfied, confirming (2, 5) is the correct intersection. Teaching: sketch + intersect + verify by substitution (a habit that catches reading errors and, later, algebraic errors).
  3. Applied: two phone plans (different fees and rates); find the number of minutes at which they cost the same, and verify by substituting back into both cost formulas. Teaching: real-world intersection with verification.
  4. **Compare multiple graphs on the same axes:** sketch y = x, y = 2x, and y = −x + 3 on one set of axes. Compare: (a) y = x and y = 2x pass through the origin (both have y-intercept 0), but y = 2x rises MORE steeply (larger positive gradient); (b) y = −x + 3 has a negative gradient (slopes downward) and a y-intercept of 3, so it crosses the y-axis higher than the other two and moves in the opposite direction. Discuss what changes visually when the gradient sign flips, when the gradient magnitude increases, and when the y-intercept shifts. Teaching: compare similarities and differences of multiple straight-line graphs on the same axes — connecting the equation's numbers (gradient and intercept) to visual features of the line.
- **Practice sequence:**
  - Concept check (3): Reading intersection from graphs; one item verifies an intersection by substitution.
  - Independent practice (6, progressive): Q1 read intersection from labelled graph; Q2 sketch and find intersection, then verify by substitution; Q3 applied intersection; Q4 sketch three lines on the same axes and describe similarities/differences in gradient and intercept; Q5 identify which of several graphs shows a specific equation given its gradient and intercept; Q6 challenging with fractional intersections requiring verification.
- **Common pitfalls:**
  - Reading only one coordinate of the intersection
  - Approximating too roughly
  - Missing that the intersection is a single point
  - Not verifying the intersection satisfies BOTH equations (a solution to one line alone is not enough)

##### Structured Problem Solving (10 min)
- **Task:** Two phone plans: Plan A charges $20 monthly plus $0.10 per minute; Plan B charges $10 monthly plus $0.20 per minute. Students (a) write the rule for each plan (cost y in terms of minutes x), (b) sketch both lines on the same axes, (c) find the intersection point graphically, and (d) recommend which plan suits low vs high usage.
- **Diagrams:** [DIAG: linear_graph | shows=blank axes for the two lines | labels=minutes (x-axis), cost (y-axis) | purpose=task | placement=question]

##### Homework (12 Qs, mirrors practice)
- 4 Qs mirroring Section 1 practice sequence (sketching)
- 4 Qs mirroring Section 2 practice sequence (solving equations graphically)
- 4 Qs mirroring Section 3 practice sequence (intersection of two lines)

---

#### Wk 29 · REVISION — Y7 T3

**Syllabus:** MA4-LEN-C-01, MA4-ARE-C-01, MA4-LIN-C-01
**Learning intentions:**
- Consolidate content from Wk 21–28 across Length (Perimeter, Circumference), Area, and Linear Relationships
- Practise mixed-topic questions matching the test format (MCQ, short answer, extended-response)
- Identify individual weaknesses and rehearse test technique under time pressure
- Address common pitfalls flagged across the term's lessons

**Prerequisite:** All Wk 21–28 content.

**Note:** Revision lesson — no new content. Pure consolidation, mixed practice, and test-format rehearsal. Modified 90-minute structure (10-min warm-up + 3 × 25-min consolidation sections). No Structured Problem Solving section; take-home is a full-length practice test.

##### Warm-up Recap (10 min)
Rapid-fire questions spanning the term — 8–10 short items each answerable in 30–60 seconds. Coverage: perimeter of rectangle, perimeter of special quadrilateral (parallelogram or trapezium), perimeter of L-shape, identify circle features (radius, chord, sector, tangent), define π as C/d, apply C = 2πr, arc length of quarter-circle, area of triangle, area of parallelogram, area of trapezium, area of circle, sector area, convert area units (cm² ↔ m², m² ↔ ha), quadrant of a point, plot a non-whole-number coordinate, identify decreasing linear pattern, sketch a line, find x from a graph, find intersection of two lines and verify. No worked solutions during warm-up — quick check-and-move.

##### Section 1: Length Consolidation (25 min)
- **Focus:** Wk 21–22 content — perimeter of plane figures (including special quadrilaterals), composite figures with straight edges, algebraic dimensions, circle features and definition of π, circumference of a circle, arc length, composite figures with curved edges.
- **Practice set (11 Qs, progressive):**
  - Q1–2: Perimeter of standard polygons and special quadrilaterals (parallelogram, rhombus, trapezium, kite)
  - Q3: Perimeter of composite (L-shape, T-shape); briefly compare two methods for efficiency
  - Q4: Identify labelled circle features (radius, diameter, chord, arc, sector, segment, tangent)
  - Q5–6: Circumference of a circle (radius or diameter given); apply the definition π = C/d
  - Q7–8: Arc length of quarter, half, or general sector
  - Q9: Composite perimeter (stadium or figure with arcs)
  - Q10: Perimeter with algebraic dimensions
  - Q11: Challenge — composite figure combining polygons and circular arcs with algebraic dimensions
- **Reminders (common pitfalls callback):** include all outside edges in composite perimeter; identify features of a circle correctly (radius vs diameter, chord vs diameter, sector vs segment); π = C/d as a universal constant; use radius (not diameter) in C = 2πr; use fraction of 360° for arc length.

##### Section 2: Area Consolidation (25 min)
- **Focus:** Wk 23–25 content — area of rectangles/squares, triangles, parallelograms, rhombuses, kites, trapezia, circles, sectors, composite figures, area units and conversions.
- **Practice set (11 Qs, progressive):**
  - Q1–2: Area of rectangles and triangles (recall derivation of ½bh)
  - Q3–4: Area of parallelograms and rhombuses (recall cut-and-rearrange derivation for parallelogram)
  - Q5–6: Area of trapezium and kite
  - Q7–8: Area of circles and sectors
  - Q9: Composite area (stadium or subtraction; both polygon-composite and circle-composite)
  - Q10: Convert an area between units (cm² ↔ m², m² ↔ ha, or across two steps); choose an appropriate unit for a given object
  - Q11: Challenge — complex composite area combining polygon + circular sections, with final answer converted to a different area unit
- **Reminders (common pitfalls callback):** use perpendicular height (not slant) for triangle/parallelogram/trapezium; use radius squared in circle area; half-sum for trapezium; half-product for rhombus/kite diagonals; area conversion factors are SQUARED (1 cm² = 100 mm², not 10); check unit consistency across a composite figure before combining.

##### Section 3: Linear Relationships Consolidation (25 min)
- **Focus:** Wk 26–28 content — Cartesian plane, quadrants, plotting (including non-whole coordinates), horizontal/vertical lines, tables of values, linear patterns (increasing and decreasing), rules from tables, sketching, solving graphically, intersection with verification, comparing multiple graphs.
- **Practice set (11 Qs, progressive):**
  - Q1–2: Plot points (including non-whole coordinates) and identify quadrants
  - Q3–4: Generate table from rule (including a decreasing pattern) and plot
  - Q5–6: Write rule from a table (with or without x = 0; including a decreasing pattern with negative coefficient of x)
  - Q7: Sketch a line and identify a specific ordered pair; note that a line has infinitely many solutions
  - Q8: Solve a linear equation graphically
  - Q9: Sketch two lines on the same axes and describe similarities/differences (gradient sign, gradient magnitude, y-intercept)
  - Q10: Intersection of two lines applied to real context; verify by substituting back into both equations
  - Q11: Challenge — comprehensive graphical problem crossing patterns, rules, and intersection with verification
- **Reminders (common pitfalls callback):** x first then y in coordinates; check linearity via constant y-differences; verify rule against a second row; read both coordinates of intersection.

##### Take-home Practice (assigned as homework, completed before Wk 30)
Full practice test — 100 marks, 90 minutes, A/B/C format matching the Wk 30 test structure. Students complete under timed exam conditions and mark using provided solutions before attending Wk 30.

---

#### Wk 30 · TEST — Y7 T3

**Syllabus:** MA4-LEN-C-01, MA4-ARE-C-01, MA4-LIN-C-01
**Format:** 90-minute in-class test, 100 marks total, calculators permitted throughout.

##### Pre-test Revision (~10 min before test starts)
Final quick recall — key formulas and vocabulary (perimeter including special quadrilaterals, circle features vocabulary, π = C/d, C = 2πr, arc length as fraction, all area formulas including trapezium and rhombus, sector area, area unit conversions with squared factors, table of values workflow, rule identification from table including decreasing patterns, infinite ordered pairs on a line, intersection verification), and test technique reminders (show working, verify formulas, check units squared for area, plot accurately with non-whole coordinates, verify intersection satisfies both equations).

##### Section A — MCQ (20 marks, ~15 min)
- **Content coverage:** Fluency across the term — perimeter of a polygon or special quadrilateral, identify a circle feature (radius, chord, sector, segment, tangent), circumference of a circle, arc length of a common fraction, area of a triangle or parallelogram, area of a trapezium or rhombus, area of a circle, sector area, convert an area between units (cm² ↔ m² or m² ↔ ha), identify a quadrant, plot from coordinates (including non-whole), identify increasing vs decreasing linear pattern, read the rule of a linear graph, identify intersection of two lines.
- **Question count:** 10 questions × 2 marks each.
- **Diagrams provided:** Sample figures for perimeter/area, small Cartesian grids for coordinate questions.

##### Section B — Short Answer (50 marks, ~40 min)
- **Content coverage:** Standard application questions — perimeter of composite figure including special quadrilateral edges; identify labelled circle features; verify π as C/d; circumference and arc length of a sector; areas of standard and special quadrilaterals with brief derivation reference (½bh, cut-and-rearrange); sector area; composite area with subtraction (including polygon-only composite); convert an area between metric units and choose an appropriate unit for a given object; generate table from rule (including a decreasing pattern) and plot non-whole coordinates; write rule from a table (positive OR negative coefficient of x); sketch a line and solve a linear equation graphically; compare two lines on the same axes and describe differences in gradient and intercept; find intersection of two lines and VERIFY by substituting into both equations.
- **Question count:** 8–10 multi-step questions.
- **Diagrams provided:** Composite figures, blank Cartesian grids.

##### Section C — Tiered Difficulty (30 marks, ~35 min)
- **Content coverage:** Extended-response questions — perimeter and area of a complex composite figure with both straight edges and circular arcs; algebraic dimensions on a perimeter/area problem; linear relationships applied to a real context (phone plan, taxi fare) including table, graph, rule-writing, and graphical solution; intersection-of-two-lines applied problem with interpretation.
- **Question count:** 3–5 extended-response questions, with the final question at Challenge tier.
- **Diagrams provided:** Complex composite figures, blank Cartesian grids for sketch-and-solve problems.

---

## Part 6 — NESA Outcome Code Reference

**Stage 4 (Year 7–8) Core outcomes referenced across the Y7 Advanced sequence (Y6 T4 through Y7 T3):**

- **MAO-WM-01** — Working Mathematically (overarching outcome, embedded across all lessons)
- **MA4-INT-C-01** — Compares, orders and calculates with integers (directed numbers, factors, multiples, HCF, LCM)
- **MA4-FRC-C-01** — Represents and operates with fractions, decimals and percentages
- **MA4-ALG-C-01** — Generalises number properties to operate with algebraic expressions (Y7 T1)
- **MA4-EQU-C-01** — Solves linear equations (Y7 T1)
- **MA4-RAT-C-01** — Solves problems involving ratios (Y7 T1)
- **MA4-ANG-C-01** — Applies angle relationships (Y7 T2)
- **MA4-GEO-C-01** — Properties of triangles and quadrilaterals (Y7 T2)
- **MA4-PYT-C-01** — Applies Pythagoras' theorem (Y7 T2)
- **MA4-LEN-C-01** — Perimeter and circumference (Y7 T3)
- **MA4-ARE-C-01** — Area and composite area (Y7 T3)
- **MA4-LIN-C-01** — Linear relationships, patterns, graphical solutions (Y7 T3)

**Stage 5 outcomes previewed where natural at Advanced tier (rare at Y7):**

- **MA5-FIN-C-01** — Financial mathematics preview (light introduction in Y7 T2 Financial Maths)
- **MA5-EQU-C-01** — Simple non-linear equations (light preview in Y7 T1 Equations 3 if pushing further)

Note: Y7 preview slots are limited compared to Y8. Advanced tier at Y7 primarily means deeper problem-solving and more challenging applications of Stage 4 core content, rather than significant Stage 5 preview.

---

## Part 7 — Content Exclusions & Stage 5 Previews

**Stage 6 content (fully excluded from this sequence):**

- All formal calculus (differentiation, integration)
- Trigonometric functions of any angle beyond simple right-triangle SOH CAH TOA (which itself is Y7-appropriate for angles < 90°)
- Logarithms and exponential functions
- Formal function notation and inverse functions
- Sequences and series in their Stage 6 formal treatment
- Probability distributions and formal statistical inference

**Deliberate pedagogical exclusions (even from Stage 5):**

- Surds (formal treatment) — deferred to Y9 plan
- Formal algebraic proof beyond simple justification
- Similarity as a formal Stage 5 topic — deferred to Y8 plan (delivered there per Matrix)
- Compound interest and depreciation — deferred to Y8 plan
- Scientific notation — deferred to Y8 plan (Wk 22 in Y8 file)
- Bivariate data — deferred to Y8 plan

**Stage 5 content permitted as natural preview (limited at Y7):**

- GST and discount at 10% (introduced in Y7 T2 Financial Maths) — light preview of Stage 5 Financial Mathematics
- Distributive-law expansion of simple binomial products may appear briefly in Y7 T1 Algebraic Techniques 3 — natural extension of Stage 4 distributive law

**Guidance for pipeline:** Y7 Advanced tier should focus on strong Stage 4 foundations with harder problem-solving and richer contexts. Stage 5 preview is not a major driver at this level — it's about consolidation and depth of Stage 4, not accelerating into new territory. Save serious Stage 5 preview for Y8 and Y9 plans.

---

## Part 8 — Pipeline Usage Notes

**How to use this spec:**

1. **Per lesson:** Read the lesson block in Part 5. Generate the student booklet using the template in Part 4, drawing content from the Sections' Content descriptions and Diagram callouts. Generate specific worked examples, concept-check questions, independent practice questions, and homework questions using the Worked example types and Practice sequence descriptions as pedagogical direction.
2. **Per test:** Read the test spec in Part 5 combined with the standard format in Part 3. Generate a 90-minute test with 100 marks total split A/B/C.
3. **Style calibration:** Use consistent voice, formatting, and diagram style as specified in Parts 2 and 4.
4. **Tutor Solutions Manual:** Generate in parallel with the student booklet using the same question numbering. Solutions should be complete and pedagogically clear (allow the tutor to explain).
5. **Restrictions:** Do NOT introduce Stage 6 content (see Part 7). Do NOT include worked solutions in the student booklet.
6. **Tax and financial rates:** Where the spec references GST or other Australian rates, the pipeline uses the currently published rate at time of booklet generation.

**One booklet per lesson.** The pipeline generates each lesson's booklet once and does not regenerate variants for the same lesson.

**Quality standards:**
- Every worked example must show the strategic thought, not just the mechanical steps
- Every "common pitfall" from the spec must be explicitly addressed by at least one worked example or a callback in the practice section
- Every diagram must have a clear purpose (reference, illustrative, worked_example, task) and be placed near the text it supports
- Questions must genuinely progress in difficulty across the practice sequence
- Homework questions mirror the practice questions with different numerical values, preserving the same progression per section
- Financial calculations use realistic Australian contexts (AUD, GST at current rate)
- Directed number diagrams use consistent conventions (0 clearly marked, positive to the right, negative to the left on horizontal number lines)
- Fraction visualisations use bars or equivalent clear representations, not obscure area models unless specifically pedagogically useful

---
