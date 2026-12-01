---
title: "Weeks 1–3: Set Theory & Discrete Mathematical Foundations"
id: "kb_1795452139631"
category: "COMP 102"
timestamp: "2026-11-23T16:42:19.631Z"
source: "https://res.cloudinary.com/nd4ofxfu/raw/upload/fl_attachment/v1795451597/units/comp102/notes.pdf"
tags: []
---
# Weeks 1–3: Set Theory & Discrete Mathematical Foundations

> **Category:** COMP 102 | **ID:** `kb_1795452139631` | **Date:** 2026-11-23T16:42:19.631Z
> **Source:** https://res.cloudinary.com/nd4ofxfu/raw/upload/fl_attachment/v1795451597/units/comp102/notes.pdf

## COMP 102 — Set Theory & Discrete Mathematical Foundations

- **Academic Unit:** COMP 102
- **Weekly Batch:** Weeks 1–3
- **Original Source PDF:** [COMP102_Discrete_Mathematics_Notes.pdf](https://res.cloudinary.com/nd4ofxfu/raw/upload/fl_attachment/v1795451597/units/comp102/notes.pdf)

---

### Page 1

COMP 102 · Discrete Mathematics | Page 1
Tip: A set is a collection of distinct objects. Order does not matter and duplicates are ignored.
COMP 102 – Discrete Mathematics
Lecturer: Silas Momanyi | Kisii University | Set Theory Notes
1. What is Discrete Mathematics?
Discrete Mathematics deals with objects that are separate and distinct (countable). It is the foundation for many areas of
computer science: algorithms, data structures, databases, cryptography, logic and graph theory.
Although topics can vary, a typical Discrete Mathematics course covers: Set Theory, Relations, Functions, Mathematical
Logic, Proof techniques, Counting, Probability, Graph Theory, Trees, Recurrence relations and Boolean Algebra.
Continuous vs Discrete
Continuous
Values on a continuous scale
Any two numbers have another
in between (e.g. real numbers)
Discrete
Separate, distinct values
Can be counted (finite or
infinite but countable)
Continuous mathematics works with smooth quantities; Discrete mathematics works with separate, countable objects
In continuous mathematics (e.g. calculus) a function can be plotted as a smooth curve. In discrete mathematics we deal with
countable sets of points or distinct objects.
2. Introduction to Set Theory
Set Theory was introduced by the German mathematician Georg Cantor. It forms the basis of several other fields such as
counting theory, relations, graph theory and finite state machines.
Definition of a Set
A set is an unordered collection of distinct objects (called elements or members). The objects can be anything: numbers,
letters, people, other sets, etc. Order does not matter, and repeating an element does not change the set.
Sets are usually denoted by capital letters (A, B, S, …). Elements are listed inside curly braces { }.
3. Ways of Describing / Representing Sets
1. Roster (Tabular) form
List all the elements explicitly, separated by commas, inside curly braces.
A = {a, e, i, o, u} (the set of vowels)
B = {1, 2, 3, 5, 7, 9} (some odd numbers)
2. Set-builder form
Describe the property that every element of the set must satisfy.
A = {x | x is a vowel in the English alphabet}
B = {x | x ∈ N, x ≤ 10 and x is odd}
Read “|” or “:” as “such that”. So the second example means: the set of all x such that x is a natural number, x is at most 10,
and x is odd.
Membership
If an element x belongs to a set S we write x ∈ S. If it does not belong we write x ∉ S.
Example: If S = {1, 2, 3} then 2 ∈ S but 5 ∉ S.
4. Special Sets of Numbers
• N – Natural numbers (positive integers): {1, 2, 3, …} (sometimes includes 0)
• Z – Integers: {…, −2, −1, 0, 1, 2, …}
• Q – Rational numbers (fractions): numbers that can be written as p/q where p, q are integers, q ≠ 0
• R – Real numbers (all points on the number line)
• Z+ or N – Positive integers

### Page 2

COMP 102 · Discrete Mathematics | Page 2
Tip: |A| means the number of elements in set A (its cardinality).
• Z− – Negative integers
5. Cardinality of a Set
The cardinality of a set S, written |S|, is the number of elements in S.
Example: A = {1, 2, 3, 4} → |A| = 4
If a set has infinitely many elements we say its cardinality is infinite and often write |S| = ∞.
Equal cardinality / Equivalent sets
Two sets X and Y have the same cardinality (are equivalent) if there exists a one-to-one correspondence (bijection) between
their elements. We write |X| = |Y|. They may have different elements but the same number of elements.
Example: A = {1, 2, 3} and B = {a, b, c} → |A| = |B| = 3 (equivalent sets)
6. Important Types of Sets
Finite set
A set that contains a definite (countable and limited) number of elements. Example: S = {x ∈ N | x ≤ 50} is finite.
Infinite set
A set that contains infinitely many elements. Example: the set of all natural numbers N, or S = {x ∈ N | x > 10}.
Singleton (Unit) set
A set that contains exactly one element. Example: S = {5} or S = {x ∈ N | 7 ≤ x ≤ 7}.
Empty (Null) set
A set that contains no elements at all. It is denoted by ∅ or { }. Its cardinality is zero: |∅| = 0. Example: the set of all natural
numbers less than 0 is empty.
Universal set
The set of all objects under consideration in a particular discussion or application. It is usually denoted by U. Every other set
in that context is a subset of U. Example: if we are talking about animals on Earth, U could be the set of all animals.
Equal sets
Two sets are equal if they contain exactly the same elements (order does not matter). Example: A = {1, 2, 3} and B = {3, 1,
2} → A = B.
Equivalent sets
Two sets are equivalent if they have the same cardinality (same number of elements), even if the elements themselves are
different. Example: {1, 2, 3} and {a, b, c} are equivalent but not equal.
7. Subsets and Proper Subsets
Subset
Set Y is a subset of set X (written Y ⊆ X) if every element of Y is also an element of X. X is then called a superset of Y.
X
Y
Y ⊆ X means every element of Y is also in X
Example: Let X = {1, 2, 3, 4, 5, 6} and Y = {1, 2, 3}. Every element of Y is in X, so Y ⊆ X.
Proper subset
Y is a proper subset of X (often written Y ⊂ X) if Y ⊆ X and Y ≠ X. That is, X has at least one element that is not in Y.
In the example above Y is a proper subset of X because X contains 4, 5 and 6 which are not in Y.
Notes: Every set is a subset of itself (A ⊆ A). The empty set is a subset of every set (∅ ⊆ A).
8. Quick Revision Checklist
• A set is an unordered collection of distinct objects.
• Roster form lists elements; Set-builder form describes a property.
• x ∈ S means x is an element of S; x ∉ S means it is not.

### Page 3

COMP 102 · Discrete Mathematics | Page 3
Tip: Y ⊆ X means Y is a subset of X. Y ⊂ X usually means proper subset (Y ≠ X).
• |S| = number of elements in S (cardinality).
• Finite / Infinite / Singleton / Empty / Universal are important types of sets.
• Y ⊆ X means every element of Y is also in X.
• Equal sets have exactly the same elements; Equivalent sets have the same number of elements.
These notes expand the Set Theory portion of COMP 102 (Silas Momanyi). Master the definitions and the difference between ⊆, ⊂, equal and
equivalent sets — they appear frequently in CATs and exams.
