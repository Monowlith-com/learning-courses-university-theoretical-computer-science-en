---
document_id: "university_theoretical_computer_science_en:introduction"
series_id: "university_theoretical_computer_science_en:_index"
series_part: 1
document_version: "0.1.0"
created: "2026-11-29"
updated: "2026-11-29"
title: "Introduction – Theoretical Computer Science"
author: "Stephan Kühn"
document_type: "Introduction"
project_name: "Learning Courses"
course: "Theoretical Computer Science"
language: "en"
group: "Theoretical Computer Science"
study_level: "Bachelor/Master"
study_role: "Introduction"
categories: ["Education/Learning Courses", "University/Theoretical Computer Science"]
keywords: ["Theoretical Computer Science"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-theoretical-computer-science-en"
license: "CC BY-NC-SA 4.0 International"
---

# Introduction – Theoretical Computer Science {#einleitung}

## Scope of theoretical computer science {#S1}

Theoretical computer science studies computation, information and formal structures using mathematics. Its primary subject is not a particular computer or programming language, but what can be represented, decided and computed by well-defined procedures. An algorithm is a precisely specified procedure; a computational model determines which elementary operations are permitted. Together they make it possible to reason about the capabilities and limitations of a solution.

## Why the discipline matters {#S2}

A working implementation initially shows only that a procedure produces useful results on particular inputs. Theory also asks whether it is correct on every admissible input, how much time and memory it requires, and whether a general solution procedure exists at all. This separates engineering difficulties from fundamental limitations. The distinction matters when resources are scarce, systems must behave reliably, or security depends on the difficulty of a problem.

## Historical development {#S3}

Algorithmic thinking predates electronic computers: Euclid’s algorithm computes the greatest common divisor by repeatedly taking remainders. In the twentieth century, formal logic and abstract machine models placed computability itself at the centre of attention. The undecidability of the halting problem demonstrates that even an idealised computer cannot solve every precisely formulated problem. Complexity theory further distinguishes solvable problems by the resources they require. Randomised and quantum models extend the question of which computational operations and resources are available.

## Central questions {#S4}

Can a machine recognise whether a word belongs to a formally defined language? Can a procedure decide for every program whether it halts? Is a solution easier to verify than to find? What probability of error is acceptable in a randomised procedure? These questions concern different levels: expressive power, decidability, resource requirements and solution quality. A negative result in one model cannot be transferred to another model without proof.

## Foundations and subfields {#S5}

Discrete mathematics provides sets, relations, graphs, logic and proof techniques. Automata and grammars describe languages; Turing machines model general computation. Computability theory studies the existence of procedures, while complexity theory studies their resource requirements. Algorithm design constructs and analyses solutions; logic, semantics and type theory formalise statements about programs. Randomness, communication and quantum information introduce further resources. These fields meet, for example, in reductions that address one problem through a solution to another.

## Methods and ways of thinking {#S6}

A typical sequence is definition, example, claim and proof. Induction and invariants can establish the correctness of a loop; counterexamples refute universal claims. A reduction transforms instances of one problem into instances of another and must preserve the solution condition. A running-time claim must also account for the cost of the transformation. Experiments can reveal errors and support conjectures but do not replace a proof for arbitrary inputs. Asymptotic analysis studies growth in resource requirements rather than execution time on a particular computer.

## Applications {#S7}

A lexer can use regular languages to divide character sequences into tokens. Graph algorithms determine, for example, reachable states or shortest paths. Formal verification describes system states and requirements mathematically; a counterexample can expose an incorrect execution. Cryptographic security arguments use precise adversary models and reductions, while learning theory describes the assumptions under which samples support conclusions about unseen data. In each case the models and their assumptions limit the strength of the conclusion.

## Connections to other disciplines {#S8}

Mathematics supplies notions of proof and structure; practical computer science implements algorithms and formal specifications in software. Linguistics and compiler design use formal languages, while economics and operations research study optimisation and strategic decisions. Probability theory connects randomised procedures with statistics and machine learning. Quantum information connects computation to physical models. Theoretical analysis complements these disciplines but replaces neither empirical measurement nor domain expertise.

## Open questions and challenges {#S9}

A central open question is P versus NP: it is not known whether every decision problem with efficiently verifiable certificates can also be solved deterministically in polynomial time. Further challenges concern provable limits of randomised and quantum computation and the management of large state spaces in verification. A proven advantage for a specific family of problems does not establish general superiority of a computational model. Distinguishing established theorems, open questions and conditional statements is therefore essential.

## Outlook {#S10}

Theoretical computer science combines construction with proofs of limitations: it develops procedures, establishes their properties and investigates when particular goals cannot be achieved. This creates a common framework for different technical tasks. The [course overview](20-Overview.md) shows how the foundations, advanced subjects and capstone projects build on one another.

## Sources {#S11}

- [MIT 6.1200J – Mathematics for Computer Science (2024), Syllabus](https://ocw.mit.edu/courses/6-1200j-mathematics-for-computer-science-spring-2024/pages/syllabus/) · Course Description: discrete foundations and proof methods · Last accessed: 2026-11-29
- [MIT 6.045J – Automata, Computability, and Complexity (2011), Syllabus](https://ocw.mit.edu/courses/6-045j-automata-computability-and-complexity-spring-2011/pages/syllabus/) · Course Description / List of Topics: historical context, models and scope · Last accessed: 2026-11-29
- [MIT 18.404J – Theory of Computation (2020), Syllabus](https://ocw.mit.edu/courses/18-404j-theory-of-computation-fall-2020/pages/syllabus/) · Course Outline: computability, reductions, complexity and P versus NP · Last accessed: 2026-11-29
- [Universität des Saarlandes – Verification](https://dcms.cs.uni-saarland.de/v/) · Contents: model checking and state-space explosion · Last accessed: 2026-11-29
