---
title: "State machine diagram"
id: "kb_1795379792987"
category: "SOEN 201"
timestamp: "2026-11-22T20:36:32.987Z"
source: "Class notes"
tags: []
---
# State machine diagram

> **Category:** SOEN 201 | **ID:** `kb_1795379792987` | **Date:** 2026-11-22T20:36:32.987Z
> **Source:** Class notes

State machine diagrams model system or class behavior through state sequences; covered two types (behavior, protocol), notation symbols, three state kinds (simple, composite, submachine), and main uses.



Purpose and Types

State machine diagrams show the sequence of states a system goes through and capture its behavior, from single classes to complex systems.

Two types of state machines:

Behavior state machines: capture system behavior and represent specific implementations of an element

Protocol state machines: capture protocol behavior as states change on different events



Diagram Notation

Symbols and meanings:

Dot: initial state, marks the beginning

Rounded rectangle: state box, a specific moment in an object's lifespan

Diamond: decision box, contains the condition

Dot with a circle around it: final state, marks the end

A transition is the change from one state to another.



Types of State

State kinds:

Simple: no substates

Composite: one or more substates

Submachine: like composite, but reusable



Uses

Used to model system objects and interactive systems, and to display events that trigger changes within the system.
