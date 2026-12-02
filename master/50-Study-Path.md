---
document_id: "university_theoretical_computer_science_en:study-path"
series_id: "university_theoretical_computer_science_en:_index"
series_part: 188
document_version: "0.1.28"
created: "2026-11-28"
updated: "2026-11-29"
title: "Study path"
author: "Stephan Kühn"
document_type: "Study path"
project_name: "Learning Courses"
course: "Theoretical Computer Science"
language: "en"
group: "Theoretical Computer Science"
study_level: "Bachelor/Master"
study_role: "Path"
categories: ["Education/Learning Courses", "University/Theoretical Computer Science"]
keywords: ["Study path"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-theoretical-computer-science-en"
license: "CC BY-NC-SA 4.0 International"
---

# Study path

## Sequence {#S1}

Complete the available lessons in order. Write your own proofs before revealing the solutions. All 21 modules are available as drafts; final technical and content review remains pending.

[_Course overview_](20-Overview.md)

## Curriculum supplements {#S2}

After M4-L8, study the two computation lessons; after M6-L10, the four algorithms lessons; after M11-L8, the CCS lesson; and after M12-L8, the Markov chains lesson:

- [M4-L9 – Language hierarchy: LBA and type 0](30-M04-L09.md)
- [M4-L10 – LOOP, WHILE and RAM](30-M04-L10.md)
- [M6-L11 – Dynamic sets and balanced search trees](30-M06-L11.md)
- [M6-L12 – Minimum spanning trees and union-find](30-M06-L12.md)

- [M6-L13 – String matching and suffix structures](30-M06-L13.md)

- [M6-L14 – Backtracking and branch-and-bound](30-M06-L14.md)

- [M12-L9 – Markov chains and random walks](30-M12-L09.md)

- [M11-L9 – Process composition and CCS](30-M11-L09.md)

- [M11-L10 – Probabilistic and timed models](30-M11-L10.md) – study after M12-L9.

- [M8-L8 – Polynomial hierarchy and Ladner](30-M08-L08.md)

- [M8-L9 – Counting complexity and PP](30-M08-L09.md)

- [M12-L10 – Isolation and randomised reductions](30-M12-L10.md)

- [M15-L9 – Parallel complexity and matching](30-M15-L09.md) – after M12-L10 and M17-L7.

- [M17-L7 – Polynomial identity testing](30-M17-L07.md)

- [M11-L11 – Omega automata and verification games](30-M11-L11.md)

- [M10-L9 – Data-flow analysis and fixed points](30-M10-L09.md)

- [M9-L9 – Datalog and description logics](30-M09-L09.md) – after M9-L3, M9-L5, M10-L9.

- [M14-L8 – Constraint satisfaction and structure](30-M14-L08.md) – after M14-L3, M14-L4, M6-L14.

- [M12-L11 – Probabilistic method and smoothed analysis](30-M12-L11.md) – after M12-L2, M12-L3, M12-L9.

- [M13-L9 – Convex and robust optimization](30-M13-L09.md) – after M13-L4, M19-L5.

- [M19-L7 – Markov decision processes](30-M19-L07.md) – after M12-L9, M19-L6.

- [M6-L15 – Modular arithmetic and Euclidean algorithms](30-M06-L15.md) – after M1-L6, M6-L1.

- [M6-L16 – Polynomial algorithms and fast Fourier transform](30-M06-L16.md) – after M6-L15, M6-L3.

## Bachelor-to-master bridging diagnostic {#S3}

Complete the six tasks without consulting the solutions and write down your reasoning. Per task: 2 points for a correct result with sound justification, 1 for a correct idea with a repairable gap, otherwise 0. This is an internal self-study diagnostic, not an admissions examination.

| Area | Task | Review if scoring 0–1 |
|---|---|---|
| Logic | Negate ∀x ∃y R(x,y). | [M1-L2](30-M01-L02.md), [M9-L3](30-M09-L03.md) |
| Proofs | Prove 1+…+n=n(n+1)/2 by induction. | [M1-L3](30-M01-L03.md), [M1-L4](30-M01-L04.md) |
| Discrete probability | Two independent fair coin tosses: probability of at least one head? | [M1-L7](30-M01-L07.md) |
| Automata | Construct a DFA for binary words with an even number of ones. | [M2-L2](30-M02-L02.md), [M2-L7](30-M02-L07.md) |
| Computability | If A≤m B and B is decidable, why is A decidable? | [M4-L1](30-M04-L01.md), [M5-L4](30-M05-L04.md) |
| Complexity | T(n)=2T(n/2)+n, T(1)=1 for powers of two: asymptotic bound and justification? | [M6-L2](30-M06-L02.md), [M7-L2](30-M07-L02.md) |

**Sample solutions:** (1) ∃x ∀y ¬R(x,y). (2) Base n=1; add n+1 to the induction hypothesis to get (n+1)(n+2)/2. (3) 1−1/4=3/4. (4) States even/odd; even is initial and accepting; 0 stays, 1 toggles. (5) Compute the total computable reduction function f and decide B on f(x); the equivalence guarantees the answer. (6) Each of log₂ n internal levels costs n; the n leaves cost n in total, so T(n)=n(log₂ n+1)=Θ(n log n).

**Interpretation:** 0–5 points: take the foundations route M1–M7, then repeat the diagnostic. 6–9: review each weak competence. 10–12: begin master's-level extensions but repeat every task scored below 2. Before M20 also review complex numbers, vector spaces, inner products and matrix multiplication; before M13/M19 review calculus, linear algebra and probability. Example supplementary check: the matrix [[0,1],[1,0]] swaps the components of (1,0) to (0,1). Separate mathematics courses are necessary for comprehensive mathematical foundations.

RWTH Aachen identifies prerequisites in theoretical computer science and mathematics and describes individually assigned requirements for limited gaps. This course rubric is an original study path, not a mapping of the university's recognition rules.


For the capstone, first complete [M21-L5](30-M21-L05.md), then [M21-L6](30-M21-L06.md).

## Sources {#S4}

- [RWTH Aachen – Admission requirements](https://sc.informatik.rwth-aachen.de/en/studium/master/informatik/start-ins-studium/) · Admission prerequisites and individual requirements; bridging diagnostic · Last accessed: 2026-11-29
