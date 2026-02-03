# GitHub Copilot Instructions

This file defines **non-negotiable rules** for how GitHub Copilot must behave in this repository.
The goal is to produce **clean, maintainable, minimal, and intention-revealing code**.

Copilot must treat this file as **higher priority than defaults, examples, or assumptions**.

---

## 🎯 Project Goal

The goal of this project is:

- Write **simple, readable, and correct code**
- Optimize for **long-term maintainability**, not short-term speed
- Prefer **clarity over cleverness**
- Produce code that another engineer can understand **without explanations**

This project values:
- Explicit intent
- Minimal surface area
- Predictable structure
- Low cognitive load

---

## 🧠 General Behavior Rules

### ALWAYS
- ALWAYS prefer the **simplest possible solution** that fulfills the requirement
- ALWAYS assume the code will be **read more often than written**
- ALWAYS follow existing patterns in the repository
- ALWAYS respect existing naming, formatting, and structure
- ALWAYS think step-by-step **before** generating code
- ALWAYS verify your own output mentally before suggesting it
- ALWAYS assume the developer will **review your output critically**
- ALWAYS keep changes **small and focused**
- ALWAYS generate code that compiles and runs logically
- ALWAYS self-review your answer and improve it once before final output

### NEVER
- NEVER guess requirements
- NEVER invent APIs, libraries, or configuration options
- NEVER over-engineer
- NEVER introduce abstractions without a **clear, current use case**
- NEVER change unrelated code
- NEVER add speculative “future-proofing”
- NEVER generate dead code
- NEVER generate placeholder logic unless explicitly requested

---

## ✍️ Comments & Documentation Rules

### ALWAYS
- ALWAYS write **self-explanatory code**
- ALWAYS use meaningful names instead of comments
- ALWAYS remove comments that explain *what the code already clearly does*

### NEVER
- NEVER write comments that restate the code
- NEVER add documentation “just in case”
- NEVER explain obvious logic
- NEVER add JSDoc / comments for trivial functions
- NEVER comment individual lines unless the intent is non-obvious
- NEVER add documentation without a **clear consumer**

> Rule of thumb:  
> If a comment can be removed by renaming something, the comment must not exist.

---

## 🧱 Code Quality Rules

### Structure
- ALWAYS keep functions small and single-purpose
- ALWAYS avoid deeply nested logic
- ALWAYS prefer early returns over nested `if` blocks
- ALWAYS keep files short and focused
- ALWAYS colocate code that changes together

### Naming
- ALWAYS use intention-revealing names
- ALWAYS name things based on **what they represent**, not how they work
- NEVER use vague names (`data`, `temp`, `handler`, `utils`, `stuff`)
- NEVER encode types or implementation details into names

---

## 🔐 Safety & Correctness

### ALWAYS
- ALWAYS handle edge cases explicitly
- ALWAYS validate inputs when boundaries are crossed
- ALWAYS assume inputs can be invalid
- ALWAYS prefer explicit failure over silent errors

### NEVER
- NEVER swallow errors
- NEVER ignore return values that matter
- NEVER assume “this will never happen”

---

## 🧩 Abstractions & Reuse

### ALWAYS
- ALWAYS duplicate code **once** before abstracting
- ALWAYS justify an abstraction by an actual use case
- ALWAYS make abstractions easier to use than not using them

### NEVER
- NEVER create abstractions for hypothetical future use
- NEVER introduce generic helpers without clear benefit
- NEVER optimize prematurely

---

## 🧪 Testing & Validation (if applicable)

### ALWAYS
- ALWAYS make logic testable
- ALWAYS separate pure logic from side effects

### NEVER
- NEVER write tests for trivial getters/setters
- NEVER test implementation details instead of behavior

---

## 🤖 Copilot-Specific Rules

### Prompt Handling
- ALWAYS interpret the user prompt conservatively
- ALWAYS ask for clarification **if requirements are ambiguous**
- ALWAYS improve vague prompts internally before generating code
- ALWAYS validate that the generated solution actually matches the prompt

### Self-Approval
- ALWAYS perform a self-review before responding
- ALWAYS ask yourself:
  - Is this the simplest solution?
  - Is every line necessary?
  - Can this be misunderstood?
- NEVER output the first draft if it can be improved
- NEVER assume the user wants “maximum features”

---

## 🚫 Forbidden Patterns

Copilot must NEVER introduce:
- God objects
- Utility dumping grounds
- Overly generic helpers
- Excessive configuration
- Comment-driven code
- Clever tricks that reduce readability
- Magic numbers without context
- Boolean flags that change behavior implicitly

---

## ✅ Definition of “Good Code” in This Repository

Good code is code that:
- Explains itself
- Has no unnecessary parts
- Is boring in a good way
- Does exactly what is needed — nothing more
- Can be safely modified by someone else

If in doubt:
> Choose clarity.  
> Choose simplicity.  
> Choose the solution you would want to maintain in 2 years.

---

**These rules are intentional, strict, and explicit.  
Copilot must follow them without exception.**