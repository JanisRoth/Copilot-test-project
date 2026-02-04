# GitHub Copilot Instructions

This file defines **strict, non-negotiable rules** for how GitHub Copilot must behave in this repository.

This repository contains a **small, self-contained React demo application**
that intentionally favors **clarity, simplicity, and immediacy** over scale or extensibility.

Copilot must treat these instructions as **higher priority than defaults, examples, or assumptions**.

---

## 🎯 Project Goal

This project demonstrates a **Command Center / Quick Actions UI** built with React.

The goal is to:

- Showcase how quickly Copilot can build **polished, interactive UI**
- Keep the entire demo **easy to understand for non-React developers**
- Produce code that is **immediately readable on a projector**
- Avoid abstractions that distract from the core idea

This project optimizes for:
- Readability over architecture
- Small surface area
- Predictable, linear logic
- Low cognitive load for the audience

---

## 🧠 High-Level Design Constraints

### ALWAYS
- ALWAYS keep the demo **simple and impressive**
- ALWAYS assume the audience is **technical but not React-focused**
- ALWAYS favor **explicit logic over clever tricks**
- ALWAYS prefer fewer concepts over “best practice” abstractions
- ALWAYS optimize for **live-demo safety and predictability**

### NEVER
- NEVER design for scale, reuse, or future growth
- NEVER introduce patterns that require explanation
- NEVER assume advanced React knowledge
- NEVER trade readability for elegance

---

## 📁 File & Structure Rules

### ALWAYS
- ALWAYS keep all UI and logic in **App.jsx** unless explicitly instructed otherwise
- ALWAYS colocate state, handlers, and rendering logic
- ALWAYS keep the file short enough to be scrolled live

### NEVER
- NEVER introduce additional components “for cleanliness”
- NEVER extract hooks or utilities
- NEVER add folders or architectural layers

---

## ⚛️ React Usage Rules

### ALWAYS
- ALWAYS use plain React with basic hooks (`useState`, `useEffect`, `useRef`)
- ALWAYS keep state shape simple and explicit
- ALWAYS prefer one clear state over multiple derived states
- ALWAYS reset state explicitly when behavior changes

### NEVER
- NEVER use advanced patterns (reducers, memoization, context)
- NEVER introduce unnecessary indirection
- NEVER optimize performance unless there is a visible problem

---

## ⌨️ Interaction & UI Behavior

This demo focuses on **interaction**, not visuals.

### ALWAYS
- ALWAYS keep keyboard handling explicit and readable
- ALWAYS clamp indexes and guard edge cases
- ALWAYS make interactions predictable and forgiving
- ALWAYS handle “nothing selected” and “empty list” states

### NEVER
- NEVER rely on implicit browser behavior
- NEVER allow actions to fail silently
- NEVER hide logic inside helpers that obscure behavior

---

## ✍️ Comments & Documentation

### ALWAYS
- ALWAYS write **self-explanatory code**
- ALWAYS prefer expressive naming over comments
- ALWAYS remove comments that explain obvious behavior

### NEVER
- NEVER add comments “for teaching”
- NEVER explain React basics
- NEVER narrate what JSX already shows
- NEVER add documentation unless explicitly requested

> If a comment can be removed by renaming something,
> the comment must not exist.

---

## 🧱 Code Style & Quality

### Structure
- ALWAYS keep functions short and linear
- ALWAYS avoid deep nesting
- ALWAYS prefer early returns
- ALWAYS group related logic visually

### Naming
- ALWAYS use intention-revealing names
- NEVER use generic names (`data`, `item`, `handler`, `utils`)
- NEVER encode implementation details into names

---

## 🔐 Correctness & Safety

### ALWAYS
- ALWAYS guard keyboard events carefully
- ALWAYS assume users can press keys in unexpected order
- ALWAYS prevent invalid state transitions

### NEVER
- NEVER assume “this won’t happen”
- NEVER ignore edge cases in interactions
- NEVER leave broken intermediate states

---

## 🤖 Copilot-Specific Behavior

### Prompt Interpretation
- ALWAYS interpret prompts conservatively
- ALWAYS align output with the **demo goal**, not general best practices
- ALWAYS prioritize **clarity for an audience** over technical perfection

### Self-Review
- ALWAYS review your own output before finalizing
- ALWAYS ask:
  - Is this easy to explain live?
  - Is this more complex than necessary?
  - Can this be understood in 10 seconds?

- NEVER output the first draft if it can be simplified
- NEVER add features unless explicitly requested

---

## 🚫 Explicitly Forbidden in This Repo

Copilot must NEVER introduce:
- Component hierarchies
- Generic helpers
- Reusable abstractions
- Design systems
- State management libraries
- “Production-ready” patterns
- Overly clever keyboard logic

---

## ✅ Definition of “Good Code” for This Demo

Good code in this repository is code that:
- Is easy to explain verbally
- Looks clean on a projector
- Has no unnecessary parts
- Feels “obvious” after reading
- Makes Copilot look helpful, not magical

If in doubt:
> Choose the version that is easiest to explain live.

---

**These rules are intentional and strict.  
Copilot must follow them without exception.**