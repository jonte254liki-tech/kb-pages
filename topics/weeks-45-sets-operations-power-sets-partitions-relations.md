---
title: "Weeks 4–5: Sets, Operations, Power Sets, Partitions & Relations"
id: "kb_1795452142044"
category: "COMP 102"
timestamp: "2026-11-23T16:42:22.044Z"
source: "https://res.cloudinary.com/nd4ofxfu/raw/upload/fl_attachment/v1795451598/units/comp102/notes-w45.pdf"
tags: []
---
# Weeks 4–5: Sets, Operations, Power Sets, Partitions & Relations

> **Category:** COMP 102 | **ID:** `kb_1795452142044` | **Date:** 2026-11-23T16:42:22.044Z
> **Source:** https://res.cloudinary.com/nd4ofxfu/raw/upload/fl_attachment/v1795451598/units/comp102/notes-w45.pdf

## COMP 102 — Sets, Operations, Power Sets, Partitions & Relations

- **Academic Unit:** COMP 102
- **Weekly Batch:** Weeks 4–5
- **Original Source PDF:** [COMP 102NOTES WEEK 4-5.pdf](https://res.cloudinary.com/nd4ofxfu/raw/upload/fl_attachment/v1795451598/units/comp102/notes-w45.pdf)

---

### Page 1

COMP 102 – Sets, Operations, Power Sets,
Partitions & Relations (Weeks 4–5)
Kisii University | Clean Revision Notes
1. Proper Subsets
Definition: A set X is a proper subset of set Y if every element of X is also an element of Y, and X is not equal to Y. Written X
⊂ Y (strict inclusion). Equivalently: X ⊆ Y and |X| < |Y|.
Example: Let X = {1, 2, 3, 4, 5, 6} and Y = {1, 2, 3}. Then Y ⊂ X because every element of Y is in X and X has at least one extra
element.
Note: The empty set ∅ is a proper subset of every non-empty set.
2. Singleton (Unit) Set
A set that contains exactly one element. Denoted {a}. Example: S = {x ∈ N | 7 < x < 9} = {8}.
3. Equal Sets & Equivalent Sets
Equal sets: Two sets contain exactly the same elements (order and repetition do not matter). A = B ⇔ (∀x)(x ∈ A ↔ x ∈ B).
Example: A = {1, 2, 6}, B = {6, 1, 2} ⇒ A = B (and |A| = |B|).
Equivalent sets: Have the same cardinality (|A| = |B|) but may contain different elements. Example: A = {1, 2, 6}, B = {13, 16,
10} ⇒ |A| = |B| = 3, so they are equivalent but not equal.
4. Universal Set
The collection of all elements under consideration in a particular context. Denoted U (or ξ). Every set discussed in that
context is a subset of U.
Example: If U = set of all animals on Earth, then the set of all mammals ⊆ U and the set of all insects ⊆ U.
5. Empty (Null) Set
A set that contains no elements. Denoted ∅ or {}. Its cardinality is zero: |∅| = 0. It is a subset of every set.
6. Overlapping Sets
Two sets that have at least one element in common. Their intersection is non-empty: A ∩ B ≠ ∅.
Cardinality formulae (very useful for exams):
• n(A ∪ B) = n(A) + n(B) − n(A ∩ B)
• n(A ∪ B) = n(A − B) + n(B − A) + n(A ∩ B)
• n(A) = n(A − B) + n(A ∩ B)
• n(B) = n(B − A) + n(A ∩ B)
Example: A = {1, 2, 6}, B = {6, 12, 42}. Common element 6 ⇒ overlapping sets.
7. Disjoint Sets
Two sets A and B are disjoint if they have no element in common: A ∩ B = ∅. Then n(A ∪ B) = n(A) + n(B).
Example: A = {1, 2, 6}, B = {7, 9, 14}. No common element ⇒ disjoint.
8. Venn Diagrams
Schematic diagrams invented by John Venn that show all possible logical relations between sets. Extremely useful for
visualising union, intersection, difference and complement.
U
A B A A ∩ B B
U
A
A'
Two sets (overlap) | Intersection region | Complement of A in U
9. Set Operations
9.1 Union (A ∪ B)
The set of all elements that belong to A, to B, or to both. A ∪ B = {x | x ∈ A ∨ x ∈ B}.
Example: A = {10, 11, 12, 13}, B = {13, 14, 15} ⇒ A ∪ B = {10, 11, 12, 13, 14, 15}.
9.2 Intersection (A ∩ B)
The set of all elements that belong to both A and B. A ∩ B = {x | x ∈ A ∧ x ∈ B}.
Example: A = {11, 12, 13}, B = {13, 14, 15} ⇒ A ∩ B = {13}.
9.3 Complement of a Set (A′ or Ac
)
Tip: A proper subset is strictly smaller – |X| < |Y| and every element of X is in Y. COMP 102 – Sets & Relations | 1/3

### Page 2

Relative to a universal set U, the complement of A is the set of all elements of U that are not in A. A′ = {x ∈ U | x ∉ A}.
Example: If U = {10, 11, 12, 13, 14, 15} and A = {11, 12, 13}, then A′ = {10, 14, 15}.
9.4 Set Difference / Relative Complement (A − B or A \ B)
Elements that are in A but not in B. A − B = {x | x ∈ A ∧ x ∉ B}. Note carefully: A − B ≠ B − A in general.
Example: A = {10, 11, 12, 13}, B = {13, 14, 15} ⇒ A − B = {10, 11, 12}, B − A = {14, 15}.
9.5 Cartesian Product (Cross Product)
The set of all ordered pairs (x, y) where x ∈ A and y ∈ B. Written A × B. For n sets: A1
× A2
× … × An
is the set of all ordered
n-tuples.
Example: A = {a, b}, B = {1, 2} ⇒ A × B = {(a,1), (a,2), (b,1), (b,2)}. Note B × A = {(1,a), (1,b), (2,a), (2,b)} which is different. We
often write A2
for A × A.
10. Power Set
The power set of S, denoted P(S) or 2S
, is the set of all subsets of S, including ∅ and S itself. If |S| = n then |P(S)| = 2n
.
Example: S = {a, b, c, d}, |S| = 4 ⇒ |P(S)| = 24
= 16. The subsets include ∅, {a}, {b}, …, {a,b}, …, {a,b,c,d}.
11. Partitioning of a Set & Bell Numbers
A partition of a set S is a collection of non-empty, pairwise disjoint subsets P1
, P2
, …, Pk
whose union is exactly S. That is:
• Pi
≠ ∅ for every i
• Pi
∩ Pj
= ∅ whenever i ≠ j
• P1
∪ P2
∪ … ∪ Pk
= S
Bell number Bn
counts the number of different partitions of a set with n elements. Important values: B0
= 1, B1
= 1, B2
= 2, B3
= 5, B4
= 15, B5
= 52.
All 5 partitions of S = {1, 2, 3} (B3
= 5):
1. {{1}, {2}, {3}} (three singletons)
2. {{1, 2}, {3}}
3. {{1, 3}, {2}}
4. {{1}, {2, 3}}
5. {{1, 2, 3}} (one block – the whole set)
12. Relations (Binary Relations)
In mathematics we often consider the existence or non-existence of a connection between ordered pairs of objects. Formally, a
binary relation R from set A to set B is a subset of the Cartesian product A × B. We write a R b (or (a, b) ∈ R) when a is
related to b.
A B
R
R ⊆ A × B (binary relation from A to B)
R ⊆ A × B (binary relation from A to B)
If R ⊆ A × A we say R is a relation on A. The empty relation and the universal relation A × A are always possible.
12.1 Domain and Range
• Domain of R = {a ∈ A | ∃ b ∈ B such that (a, b) ∈ R} (the first components that actually appear).
• Range of R = {b ∈ B | ∃ a ∈ A such that (a, b) ∈ R} (the second components that appear).
Example: A = {1, 2, 3}, B = {x, y, z}, R = {(1, x), (1, y), (2, y), (3, z)}. Then domain(R) = {1, 2, 3}, range(R) = {x, y, z}.
12.2 Set Inclusion as a Relation
For any collection of sets, the relation ⊆ is a binary relation: A ⊆ B means (A, B) belongs to the inclusion relation. It is reflexive,
antisymmetric and transitive (a partial order).
12.3 Geometric View of R2
(Cartesian Plane)
R denotes the set of real numbers; R2
= R × R is the set of all ordered pairs of real numbers. Each point P in the plane
represents an ordered pair (a, b). The vertical line through P meets the x-axis at a; the horizontal line meets the y-axis at b. R2
is frequently called the Cartesian plane.
x
y
P(a,b)
a
b
Point P(a, b) in the Cartesian plane R2
Tip: Bell number B_n counts the partitions of an n-element set (B_3 = 5). COMP 102 – Sets & Relations | 2/3

### Page 3

Quick Revision Checklist
• Proper subset: X ⊂ Y means X ⊆ Y and X ≠ Y (strictly smaller).
• Singleton = set with exactly one element; Empty set ∅ has zero elements.
• Equal sets have identical elements; Equivalent sets have same cardinality only.
• Universal set U contains every element under discussion; all other sets ⊆ U.
• Overlapping ⇔ A ∩ B ≠ ∅; Disjoint ⇔ A ∩ B = ∅.
• n(A ∪ B) = n(A) + n(B) − n(A ∩ B) (inclusion-exclusion).
• A − B = {x ∈ A | x ∉ B}; remember A − B ≠ B − A in general.
• Complement A′ = U − A.
• |P(S)| = 2n
; power set contains every possible subset.
• Partition: non-empty, pairwise disjoint subsets whose union is the whole set.
• Bell number Bn
= number of partitions of an n-element set (B3
= 5).
• Binary relation R from A to B is any subset of A × B.
• Domain = first components used; Range = second components used.
• Cartesian product A × B = all ordered pairs (a, b); order matters.
Tip: A − B ≠ B − A in general. Always check both directions. COMP 102 – Sets & Relations | 3/3
