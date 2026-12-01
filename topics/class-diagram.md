---
title: "Class diagram"
id: "kb_1795379355254"
category: "SOEN 201"
timestamp: "2026-11-22T20:29:15.254Z"
source: "Class notes"
tags: []
---
# Class diagram

> **Category:** SOEN 201 | **ID:** `kb_1795379355254` | **Date:** 2026-11-22T20:29:15.254Z
> **Source:** Class notes

Class diagram fundamentals covered: purpose and benefits, naming rules, attributes and visibility notations (+, -, #, ~), and relationship types (dependency, generalization, association, multiplicity, aggregation, composition), plus abstract classes.



What Class Diagrams Are

A class is a set of rules used to create an object.

A class diagram gives an overview of the system by showing classes, operations, methods, and relationships between object types.

Benefits: illustrates data models even for complex systems, shows system structure, aids understanding of the application, and helps programmers know the code required.



Class Name Rules

Class name is the name of the object it represents: start with a capital letter, centered, in bold.

Abstract class names are written in italics.



Attributes and Visibility

Attributes are named properties of a class that describe the object.

Derived attributes are computed from main attributes, e.g. age from date of birth.

Attributes are written with visibility notations:

Public: plus (+)

Private: minus (-)

Protected: hash (#)

Package: wave-like notation (likely tilde ~)



Relationships

Dependency: a change in one class affects another, e.g. a student depends on college.

Generalization: subclass inherits from a superclass, e.g. student generalized under college.

Association: simplest relationship; named with a verb or verb phrase, or by the roles of classes at the path ends.

Multiplicity shows how many instances can be initialized, e.g. a college can have many students.

Aggregation (heard as 'aggression'): a related class can exist independently.

Composition: stricter aggregation; if one class breaks, the dependent class stops existing.



Abstract Classes

An abstract class does not represent any object; it identifies functionality shared across classes.

Its name must be italicized.
