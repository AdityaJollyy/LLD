# Low-Level Design (LLD) Notes

Clear, interview-focused notes on **Low-Level Design**: what it is, the core design principles, and the **SOLID** principles, explained with real-world analogies and Java examples.

Each note is written to be read top to bottom once, then revised quickly before an interview. Every topic ends with an **Interview Quick Revision** section.

---

## 📚 Contents

| # | Topic | What you will learn |
| - | ----- | ------------------- |
| 1a | [Introduction to LLD](1.%20Introduction/1a.%20Introduction%20to%20LLD.md) | What LLD is, the house-building analogy, key characteristics, stakeholders, HLD vs LLD, why LLD matters |
| 1b | [Software Design Principles (DRY, KISS and YAGNI)](1.%20Introduction/1b.%20Software%20Design%20Principles%20%28DRY%2C%20KISS%20and%20YAGNI%29.md) | The three cornerstone principles, examples, and when **not** to apply DRY and YAGNI |
| 2a | [Single Responsibility Principle (SRP)](2.%20Solid%20Principles/2a.%20Single%20Responsibility%20Principle.md) | "One reason to change", the chef analogy, an online-compiler example, common mistakes, SRP beyond classes |
| 2b | [Open/Closed Principle (OCP)](2.%20Solid%20Principles/2b.%20Open%20Closed%20Principle.md) | "Open for extension, closed for modification", region-based tax calculator (bad vs good design), dependency injection, misconceptions |

### Topic details

<details>
<summary><strong>1a. Introduction to LLD</strong></summary>

- HLD as the architect's blueprint vs LLD as the detailed implementation plan
- Definition of LLD within the SDLC
- Example: designing `login()`, `signUp()` and `forgotPassword()` for a login system
- Key characteristics: granular and code-level, implementation-focused, built on OOP principles
- Stakeholders of LLD
- HLD vs LLD comparison table
- Why LLD matters: avoids rework, improves collaboration, promotes scalability, encourages best practices

</details>

<details>
<summary><strong>1b. Software Design Principles: DRY, KISS, YAGNI</strong></summary>

- **DRY** (Don't Repeat Yourself): single source of truth, refactoring duplicated logic
  - When **not** to use DRY: premature abstraction, performance-critical code, readability, tiny repetition, legacy code
- **KISS** (Keep It Simple, Stupid): the simplest solution that works
- **YAGNI** (You Aren't Gonna Need It): build only what is needed now
  - When **not** to use YAGNI: well-known upcoming requirements, performance-critical areas
- DRY vs KISS vs YAGNI comparison table

</details>

<details>
<summary><strong>2a. Single Responsibility Principle</strong></summary>

- Definition: a class should have only one reason to change
- Real-life analogy: splitting a chef's many jobs across a team
- Example: breaking an online compiler into `DriverCodeGenerator`, `SyntaxChecker`, `TestRunner`, `DatabaseManager` and `UserOutputHandler`
- Advantages: maintainability, readability, reusability, testing, lower risk
- Common violations: mixing database logic or UI code with business logic
- SRP applied to methods, modules, microservices and whole systems

</details>

<details>
<summary><strong>2b. Open/Closed Principle</strong></summary>

- Definition: open for extension, closed for modification
- Real-life analogy: a travel power adapter
- Bad design: one `calculateTax()` method full of `if-else` branches per region
- Good design: a `TaxCalculator` interface, one class per region, and `Invoice` receiving the calculator through **dependency injection**
- Adding a new region (Germany, France) without touching existing classes
- When to apply OCP, and when not to apply it too early
- Six common misconceptions about OCP
- Bad vs good design comparison table

</details>

---

## 🗂️ Folder Structure

```text
LLD/
├── 1. Introduction/
│   ├── 1a. Introduction to LLD.md
│   └── 1b. Software Design Principles (DRY, KISS and YAGNI).md
└── 2. Solid Principles/
    ├── 2a. Single Responsibility Principle.md
    └── 2b. Open Closed Principle.md
```

Files are numbered in reading order. Sections inside each note are collapsible, so you can open only the part you want to revise.

## 🧭 SOLID Progress

| Principle | Status |
| --------- | ------ |
| **S** — Single Responsibility | ✅ [Notes](2.%20Solid%20Principles/2a.%20Single%20Responsibility%20Principle.md) |
| **O** — Open/Closed | ✅ [Notes](2.%20Solid%20Principles/2b.%20Open%20Closed%20Principle.md) |
| **L** — Liskov Substitution | Not added yet |
| **I** — Interface Segregation | Not added yet |
| **D** — Dependency Inversion | Not added yet |

## ▶️ Running the Code Examples

The examples are written in **Java** and live inside the notes (there are no separate source files). To try one:

1. Copy the code block into a file named `Main.java` (the class with `main` must be `public class Main`).
2. Compile and run it with a JDK installed:

   ```bash
   javac Main.java
   java Main
   ```

For example, the **Complete Code** section of note 2b puts the interface, the region classes, `Invoice` and `Main` together, and calculates the tax on an amount of `1000` with the India tax calculator.

## 💡 How to Use These Notes

- **First read:** go through the notes in order, starting with 1a.
- **Revision:** jump straight to the **Interview Quick Revision** section at the end of each note.
- **Practice:** after reading a principle, try spotting where it is broken in your own projects and refactor one example.
