---
title: "MIT RES.6-012: Probability Models and Axioms (Lecture 1)"
id: "kb_1795460271268"
category: "Math"
timestamp: "2026-11-23T18:57:51.268Z"
source: "https://ocw.mit.edu/courses/res-6-012-introduction-to-probability-spring-2018/91864c7642a58e216e8baa8fcb4a5cb5_MITRES_6_012S18_L01.pdf"
tags: []
---
# MIT RES.6-012: Probability Models and Axioms (Lecture 1)

> **Category:** Math | **ID:** `kb_1795460271268` | **Date:** 2026-11-23T18:57:51.268Z
> **Source:** https://ocw.mit.edu/courses/res-6-012-introduction-to-probability-spring-2018/91864c7642a58e216e8baa8fcb4a5cb5_MITRES_6_012S18_L01.pdf

# MIT RES.6-012: Probability Models and Axioms (Lecture 1)

**Course:** MIT RES.6-012 Introduction to Probability (Spring 2018)  
**Instructors:** Prof. John Tsitsiklis & Prof. Patrick Jaillet  
**Official Source:** [MIT OpenCourseWare Lecture 1 Slides](https://ocw.mit.edu/courses/res-6-012-introduction-to-probability-spring-2018/91864c7642a58e216e8baa8fcb4a5cb5_MITRES_6_012S18_L01.pdf)

---

### 1. What is a Probability Model?
Probability provides a mathematical framework for analyzing phenomena with uncertain outcomes. It connects the real world to formal mathematical deduction:
- **Two-Step Construction:**
  1. **Describe possible outcomes:** Define the Sample Space ($\Omega$).
  2. **Describe beliefs about likelihood:** Assign a Probability Law ($P$) to events.
- **The Cycle of Probability:**
  - Real World $\to$ (Data / Inference / Statistics) $\to$ Probability Theory & Models $\to$ (Predictions & Decision Analysis) $\to$ Real World.

---

### 2. The Sample Space ($\Omega$)
The sample space $\Omega$ is the list (set) of all possible outcomes of an experiment. To be valid, $\Omega$ must satisfy three criteria:
1. **Mutually Exclusive:** Distinct outcomes cannot happen simultaneously.
2. **Collectively Exhaustive:** One outcome from the set is guaranteed to occur.
3. **Right Granularity:** Must capture relevant distinctions without unnecessary, irrelevant clutter.

#### Types of Sample Spaces:
- **Discrete & Finite:**
  - *Example:* Two rolls of a 4-sided tetrahedral die.
  - Outcomes are coordinate pairs $(X, Y)$ where $X, Y \in \{1, 2, 3, 4\}$.
  - Sample space size: $|\Omega| = 4 \times 4 = 16$ outcomes.
- **Continuous:**
  - *Example:* Choosing a point $(x, y)$ in the unit square $0 \le x, y \le 1$.
  - $\Omega = [0, 1] \times [0, 1]$.
- **Discrete & Infinite:**
  - *Example:* Counting coin flips until the first Head appears: $\Omega = \{1, 2, 3, \dots\}$.
  - Probabilities assigned as $P(n) = \frac{1}{2^n}$ for $n = 1, 2, 3, \dots$.

---

### 3. The Probability Axioms (Kolmogorov's Foundation)
An **Event** $A$ is defined as a subset of the sample space ($A \subseteq \Omega$). Probability is assigned to events according to three fundamental axioms:

1. **Nonnegativity:**
   $$P(A) \ge 0$$
   *Probabilities are always non-negative real numbers.*

2. **Normalization:**
   $$P(\Omega) = 1$$
   *The probability that something in the sample space occurs is certain.*

3. **Countable Additivity:**
   If $A_1, A_2, A_3, \dots$ is an infinite sequence of disjoint events (i.e., $A_i \cap A_j = \emptyset$ for all $i \ne j$), then:
   $$P\left(\bigcup_{i=1}^\infty A_i\right) = \sum_{i=1}^\infty P(A_i)$$
   *(Note: This directly implies Finite Additivity for any finite number of disjoint events: $P(A \cup B) = P(A) + P(B)$ when $A \cap B = \emptyset$.)*

---

### 4. Direct Consequences and Theorems
From the axioms, several key mathematical rules follow rigorously:
- **Upper Bound:** $P(A) \le 1$ for all events $A$.
- **Empty Set (Impossible Event):** $P(\emptyset) = 0$.
- **Complement Rule:** $P(A) + P(A^c) = 1 \implies P(A^c) = 1 - P(A)$.
- **Monotonicity:** If $A \subseteq B$, then $P(A) \le P(B)$.
- **Inclusion-Exclusion (Union of Two Events):**
  $$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$
- **Boole's Inequality (Union Bound):**
  $$P(A \cup B) \le P(A) + P(B)$$
- **Disjoint Partitioning:**
  $$P(A \cup B \cup C) = P(A) + P(A^c \cap B) + P(A^c \cap B^c \cap C)$$

---

### 5. Discrete Uniform Law
When a sample space consists of $n$ equally likely outcomes, and an event $A$ consists of $k$ outcomes:
$$P(A) = \frac{k}{n} = \frac{|A|}{|\Omega|}$$

- **Tetrahedral Dice Example:**
  - Let every outcome $(X, Y)$ have probability $\frac{1}{16}$.
  - Event $X = 1$: $P(X = 1) = \frac{4}{16} = \frac{1}{4}$.
  - Let random variable $Z = \min(X, Y)$:
    - $P(Z = 4) = P((4, 4)) = \frac{1}{16}$.
    - $P(Z = 2) = P(\{(2,2), (2,3), (2,4), (3,2), (4,2)\}) = \frac{5}{16}$.

---

### 6. Continuous Probabilities & Geometric Probability
- On continuous spaces (such as the unit square $[0, 1] \times [0, 1]$), probability corresponds to **geometric area**.
  - Example: $P(\{(x, y) \mid x + y \le 1/2\}) = \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} = \frac{1}{8}$.
- **Zero Probability for Single Points:**
  - For any exact single point, e.g., $(0.5, 0.3)$, $P(\{(0.5, 0.3)\}) = 0$.
  - However, an outcome with probability $0$ is not impossible — individual points each have measure zero, yet their continuous union forms the whole space with total probability $1$.
- **Countable vs. Uncountable Subtlety:**
  - Additivity holds strictly for *countable* sequences.
  - The unit square and the real line are uncountable; hence, we cannot compute probabilities by summing points, but rather via calculus and area integrals.

---

### 7. Systematic 4-Step Problem Solving Framework
To solve any probability problem reliably:
1. **Specify the Sample Space ($\Omega$):** Draw a tree or grid of all possible outcomes.
2. **Specify the Probability Law ($P$):** State the probabilities assigned to elementary outcomes or areas.
3. **Identify the Event of Interest ($A$):** Translate the verbal condition into a formal set of outcomes.
4. **Calculate:** Apply axioms, counting principles, or calculus to compute $P(A)$.

---

### 8. Interpretations of Probability: Frequentist vs. Bayesian
- **Frequentist View:** Probability represents the long-run relative frequency of an event in repeated identical trials ($f_n(A) \to P(A)$ as $n \to \infty$). Works well for physical experiments (e.g. coin tosses, die rolls).
- **Bayesian / Subjective View:** Probability represents a quantified measure of belief or state of information (e.g. *"The probability that this political candidate wins is 0.70"*). Used when an event cannot be repeated under identical conditions, providing consistent rules for betting preferences and decision-making under uncertainty.
