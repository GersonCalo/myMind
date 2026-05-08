# Refactoring Guru - Refactoring Guide

Fuente: https://refactoring.guru/refactoring

## Clean Code

The main purpose of refactoring is to fight technical debt. It transforms a mess into clean code and simple design.

### Features of Clean Code

- **Obvious for other programmers.** Poor variable naming, bloated classes and methods, magic numbers make code sloppy and difficult to grasp.
- **Doesn't contain duplication.** Each time you have to make a change in duplicate code, you have to remember to make the same change to every instance. This increases cognitive load and slows down progress.
- **Contains a minimal number of classes and other moving parts.** Less code is less stuff to keep in your head. Less code is less maintenance. Less code is fewer bugs. Code is liability, keep it short and simple.
- **Passes all tests.** You know your code is dirty when only 95% of your tests passed. You know you're screwed when your test coverage is 0%.

## Technical Debt

The metaphor of "technical debt" in regards to unclean code was originally suggested by Ward Cunningham.

If you get a loan from a bank, this allows you to make purchases faster. You pay extra for expediting the process - you don't just pay off the principal, but also the additional interest on the loan. You can even rack up so much interest that the amount of interest exceeds your total income, making full repayment impossible.

The same thing can happen with code. You can temporarily speed up without writing tests for new features, but this will gradually slow your progress every day until you eventually pay off the debt by writing tests.

### Causes of Technical Debt

1. **Business pressure** - Circumstances might force you to roll out features before they're completely finished. Patches and kludges appear to hide unfinished parts.
2. **Lack of understanding of the consequences** - Employer/management might not understand that technical debt has "interest" as it slows down development pace.
3. **Failing to combat the strict coherence of components** - Project resembles a monolith rather than individual modules. Changes to one part affect others.
4. **Lack of tests** - Lack of immediate feedback encourages quick, risky workarounds. Hotfixes might corrupt databases or send emails to thousands of customers.
5. **Lack of documentation** - Slows down introduction of new people and can grind development to a halt if key people leave.
6. **Lack of interaction between team members** - Knowledge base isn't distributed, people work with outdated understanding.
7. **Long-term simultaneous development in several branches** - Debt accumulates and increases when changes are merged in isolation.
8. **Delayed refactoring** - Requirements change, code becomes obsolete. Longer delay means more dependent code to rework.
9. **Lack of compliance monitoring** - Everyone writes code as they see fit.
10. **Incompetence** - Developer doesn't know how to write decent code.

## When to Refactor

### Rule of Three
1. When doing something for the first time, just do it.
2. When doing something similar a second time, it feels repetitive, but you do the same thing.
3. When doing it a third time, start refactoring.

### When Adding a Feature
- Refactoring helps understand others' code. Try refactoring messy code first - clean code is easier to understand.
- Refactoring makes adding features easier. It's much simpler to make changes in clean code.

### When Fixing a Bug
- Bugs hide in the darkest, hardest-to-find corners. Clean your code and bugs will practically find themselves.
- Managers appreciate proactive refactoring since it eliminates the need for special refactoring tasks later.

### During Code Review
- Code review may be the last chance to polish code before it becomes public.
- Best done collaboratively with the author to quickly resolve simple problems and estimate time for complex ones.

## How to Refactor

Refactoring should be done as a series of small changes, each of which slightly improves the existing code without compromising program functionality.

### Checklist for Well-Done Refactoring

1. **The code should be cleaner.** If code is just as messy after refactoring... you just lost an hour of your life. This happens when mixing multiple refactorings into one big change or working with extremely deficient code.
2. **No new features during refactoring.** Don't mix refactoring with direct development of new features. Try to separate these processes, at least within each commit.
3. **All existing tests must pass after refactoring.**
   - You made an error during refactoring → fix it.
   - Tests were too low level (e.g. testing private methods) → refactor tests or write new higher-level ones. Consider writing BDD-style tests.

## Code Smells

### Bloaters
Code, methods, and classes that have grown to enormous proportions making them hard to work with. These accumulate over time as the program evolves.

- Long Method
- Large Class
- Primitive Obsession
- Long Parameter List
- Data Clumps

### Object-Orientation Abusers
Incomplete or incorrect application of OOP principles.

- Alternative Classes with Different Interfaces
- Refused Bequest
- Switch Statements
- Temporary Field

### Change Preventers
If you need to change something in one place, you must make many changes elsewhere.

- Divergent Change
- Parallel Inheritance Hierarchies
- Shotgun Surgery

### Dispensables
Something useless and unnecessary whose absence would make code cleaner, more efficient, and easier to understand.

- Comments
- Duplicate Code
- Data Class
- Dead Code
- Lazy Class
- Speculative Generality

### Couplers
Excessive coupling between classes or what happens when coupling is replaced by excessive delegation.
