---
title: "Week 10: Cardinality Constraints & Database Relationships"
id: "kb_1795452159902"
category: "SOEN 203"
timestamp: "2026-11-23T16:42:39.902Z"
source: "https://res.cloudinary.com/nd4ofxfu/raw/upload/fl_attachment/v1795451615/units/soen203/notes-w10.pdf"
tags: []
---
# Week 10: Cardinality Constraints & Database Relationships

> **Category:** SOEN 203 | **ID:** `kb_1795452159902` | **Date:** 2026-11-23T16:42:39.902Z
> **Source:** https://res.cloudinary.com/nd4ofxfu/raw/upload/fl_attachment/v1795451615/units/soen203/notes-w10.pdf

## SOEN 203 — Cardinality Constraints & Database Relationships

- **Academic Unit:** SOEN 203
- **Weekly Batch:** Week 10
- **Original Source PDF:** [SOEN203_Week 10 notes.pdf](https://res.cloudinary.com/nd4ofxfu/raw/upload/fl_attachment/v1795451615/units/soen203/notes-w10.pdf)

---

### Page 1

SOEN 203 – Cardinality Constraints
Kisii University | Clean Revision Notes
1. What is Cardinality?
Cardinality is the number of occurrences of one entity associated with an occurrence of another entity. It answers: “How many
instances of A relate to one instance of B (and vice versa)?” Cardinality is driven by business rules.
2. Cardinality for Binary Relationships
• One-to-One (1:1) – one of A relates to at most one of B, and vice versa.
• One-to-Many (1:M) – one of A relates to many of B; each B relates to only one A.
• Many-to-Many (M:N) – one of A relates to many of B, and one of B relates to many of A.
One-to-One (1:1)
COD
UniqueID (PK)
Department
UniqueID (PK)
Chairs
1 COD chairs 1 Department
One-to-Many (1:M)
Painter
PainterNo (PK)
Paintings
PaintNo (PK)
Creates
1 Painter creates many Paintings
Figure: 1:1 = clean straight line · 1:M = proper crow’s foot touches the box edge only
3. One-to-One (1:1) – Examples from Notes
Example 1 – COD and Department
One COD chairs exactly one Department; one Department is chaired by exactly one COD. Relationship verb: Chairs.
Example 2 – Car and Driver
A Car can be driven by one Driver at a time; a Driver drives one Car at a time. Relationship verb: Drives.
4. One-to-Many (1:M) – The Most Common
One Painter creates many Paintings; each Painting is created by only one Painter. When exact numbers are stated the notes call
this Multiplicity (e.g. 1 Painter → 20 Paintings, or a Team must have 15–22 Players).
5. Many-to-Many (M:N) and How to Resolve It
M:N is not supported directly in a relational database. Solution: introduce an associative (bridge) entity. The new entity receives
a composite primary key formed from the two original primary keys.
Many-to-Many (M:N)
Student
RegNo (PK)
Class
ClassCode (PK)
Attends
M:N – not stored directly
resolve
Resolved with Bridge Entity
Student
RegNo (PK)
Attendance
RegNo + Code (CPK)
Class
ClassCode
Registers IsFor
Figure: M:N → two 1:M via Attendance (composite primary key)
Attendance CPK = Student.RegNo + Class.ClassCode
6. Identifying the Foreign Key (Correct Rules)
• One-to-Many – place the foreign key on the many side. The PK of the “one” side becomes FK in the “many” table. Example:
Team → Players → Players table gets TeamNo as FK. Verb: Has.
• One-to-One – place the foreign key in the dependent table (the side that cannot exist without the other, or that is less stable).
Example: a Team continues to exist even if its Coach resigns → put TeamNo as FK in the Coach table. Verb: Has.
SOEN 203 | Cardinality Constraints Tip: 1:M → foreign key goes on the many side. 1

### Page 2

1:M – FK on the Many side
Team
TeamNo (PK)
Player
RegNo (PK)
TeamNo (FK)
Has
1:1 – FK on dependent side
Team
TeamNo (PK)
Coach
CoachNo (PK)
TeamNo (FK)
Has
Figure: FK placement – 1:M on many side · 1:1 on dependent side
7. Worked Example – Kisii Football Database
Business rules:
• A District has one Team (1:1). Verb: Has.
• Team size: 15–22 players (1:M). Verb: Has.
• One Coach per Team (1:1). Verb: Has.
• Each Team plays 2 games in a season. Team–Game is M:N → resolved with bridge entity Match. Verbs: PlaysIn / IsFor.
Entities: District, Team, Player, Coach, Game, and the associative entity Match.
District
DistNo (PK)
Team
TeamNo (PK)
Coach
CoachNo (PK)
TeamNo (FK)
Has Has
Player
RegNo (PK)
TeamNo (FK)
Has
15–22
TeamNo + GameID
(CPK)
Game
GameID (PK)
PlaysIn
(2 games)
IsFor
Figure: Kisii Football – Team–Game M:N resolved by Match bridge (2 games)
Key cardinalities: District–Team 1:1, Team–Coach 1:1, Team–Player 1:M (15–22), Team–Match 1:M, Match–Game M:1 (together
they implement the original Team–Game M:N).
Quick Revision Checklist
■ Cardinality is driven by business rules; always start from the real-world rules.
■ 1:1 – clean straight line only; put FK on the dependent side; name the relationship with a verb (e.g. Chairs, Has).
■ 1:M – proper crow’s foot on the many side (touches the box edge only); put FK on the many side.
■ M:N – crow’s foot on both ends; never implement directly – introduce a bridge entity with composite PK.
■ Multiplicity = precise numeric limits (e.g. 15–22 players, 2 games).
■ Kisii Football: Team–Game is M:N → resolved via Match (associative entity).
SOEN 203 | Cardinality Constraints Tip: 1:1 → foreign key goes on the dependent side. 2
Player Match Sesions
