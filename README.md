# Stochastic Processes: Theory, Intuition, and Computation

**Graduate-Level Self-Study Syllabus**
**Nominal duration:** 14 study-weeks at 6–8 hrs/week (≈100 hrs total) · Self-paced; a "week" is a unit of work, not a calendar week
**Design target:** equivalent depth to a one-semester graduate course (UW Math 632 / MIT 6.262 class), extended toward statistical ML

---

## Course Description

A first graduate course in stochastic processes emphasizing probabilistic intuition, rigorous (but non-measure-theoretic) reasoning, and computational fluency — run entirely in self-study mode. The course develops the canonical process families — Markov chains in discrete and continuous time, Poisson and renewal processes, martingales, Brownian motion, and stochastic differential equations — with simulation as a first-class tool alongside proof.

The back third deliberately bends toward the processes underlying modern statistical computation and ML: MCMC is taught *as* applied Markov chain theory; Gaussian processes and state-space models bridge to Bayesian inference and filtering; the final unit connects Itô calculus to score-based diffusion models.

Because there is no instructor, the syllabus supplies the three things a classroom normally provides: **feedback** (problems chosen from sources with published solutions), **pacing** (mastery checkpoints gating each week), and **accountability** (a public-facing capstone and a from-scratch simulation repo).

---

## Learning Objectives

By completion, you will be able to:

1. **Model** — Recognize when a real system (event streams, latent dynamics, sampling algorithms) is naturally a Markov chain, counting process, martingale, or diffusion, and formalize it.
2. **Analyze** — Classify states, compute stationary distributions, apply optional stopping, derive hitting probabilities, and reason about convergence rates and mixing.
3. **Connect** — Explain precisely why MCMC works (and when it fails), why the Kalman filter is exact for linear-Gaussian models, and how diffusion generative models arise from time-reversed SDEs.
4. **Compute** — Simulate every process studied from scratch (exact simulation, thinning, Euler–Maruyama), and use simulation to check analytical results.
5. **Prove** — Produce short, correct proofs using coupling, generating functions, and martingale techniques — verified against published solutions.

---

## Prerequisites

- Calculus-based probability at strong first-graduate-course level: conditional expectation, joint distributions, MGFs, LLN, CLT.
- Linear algebra: eigendecomposition, matrix powers, positive definiteness.
- Programming proficiency (Python or R) for simulation and visualization.
- *Not required:* measure theory. Where a result genuinely needs it, the statement is learned carefully and the proof cited.

**Two-week warm-up if rusty (do before Week 1):** (a) conditional expectation as a random variable, tower property — Grimmett & Stirzaker §3.7; (b) eigendecomposition and powers of matrices; (c) generating functions — G&S §5.1.

---

## Materials

### Core texts (all free)

| Text | Role |
|---|---|
| **Durrett, *Essentials of Stochastic Processes*, 3rd ed.** (Springer, 2016) | Primary, Weeks 1–8. Free via SpringerLink through most university libraries; author's site hosts a version. Selected answers in the back. |
| **Särkkä & Solin, *Applied Stochastic Differential Equations*** (Cambridge, 2019) | Primary, Weeks 9–12. Free PDF: `users.aalto.fi/~asolin/sde-book/sde-book.pdf`. |
| **Levin & Peres, *Markov Chains and Mixing Times*, 2nd ed.** (AMS, 2017) | Weeks 3–4. Free PDF from authors' pages. |
| **Särkkä, *Bayesian Filtering and Smoothing*** (Cambridge) | Week 13. Free PDF from author's page. |
| **Rasmussen & Williams, *Gaussian Processes for Machine Learning*** (MIT Press, 2006) | Week 12. Free at `gaussianprocess.org/gpml`. |

### Video companion tracks

| Track | Covers | Notes |
|---|---|---|
| **MIT OCW 6.262 Discrete Stochastic Processes (Gallager, Spring 2011)** | Units I–III (Poisson, Markov chains, renewals, martingales) | Full lecture videos **plus problem sets with solutions and exams with solutions** — the feedback backbone of this course. Note Gallager orders topics Poisson-first; the mapping below handles this. |
| **Aalto "Applied SDEs" course (Särkkä, Solin)** | Units III–IV | Lecture videos on YouTube keyed chapter-by-chapter to the SDE book; slides and exercises on the course pages linked from Särkkä's Aalto homepage. |

### Reference / going deeper (buy-if-you-love-it tier)

- Grimmett & Stirzaker, *Probability and Random Processes*, 4th ed. — best single reference; superb exercises (companion volume *One Thousand Exercises in Probability* has full solutions — an excellent self-study asset).
- Ross, *Stochastic Processes*, 2nd ed. — the renewal theory chapter.
- Brémaud, *Markov Chains*, 2nd ed. — rigorous MCMC theory.
- Øksendal, *Stochastic Differential Equations*, 6th ed. — Rigor Track.

---

## Study Protocol (how to run each week)

This replaces lectures, sections, and office hours. Per week, in order:

1. **Read actively (2–3 hrs).** Primary reading with handwritten notes. Every theorem: restate in your own words, identify where each hypothesis is used, construct one example and one non-example. *(LPD: L)*
2. **Watch selectively (0–1.5 hrs).** Video lectures are for second passes on whatever the reading left murky — not a parallel curriculum. Skip freely.
3. **Simulate from scratch (1–2 hrs).** Build the week's process with NumPy/R primitives before touching any library. One repo, one notebook per week, committed. *(LPD: P)*
4. **Solve problems (2–3 hrs).** Listed per week, drawn from solution-available sources. Attempt honestly before checking; log every miss in an error journal (the single highest-yield self-study habit).
5. **Pass the mastery checkpoint.** Answer the checkpoint questions closed-book, out loud or in writing. Any failure → targeted review before advancing. The checkpoint gates the week: no partial credit, no social pressure to move on, so don't.

**Rhythm and slack.** One "week" may take 4 days or 12 — the unit is completion, not calendar. Budget 2–3 buffer weeks across the course. If life compresses the schedule, cut using the Minimum Viable Path (Appendix B), not by skipping problems.

---

## Schedule

### Unit I — Foundations and Discrete-Time Markov Chains (Weeks 1–4)

**Week 1 — What Is a Stochastic Process?**
Finite-dimensional distributions; Kolmogorov extension (statement/meaning). Conditional expectation as projection. Convergence modes via simulation. Filtrations informally.
*Read:* Durrett Ch. 1 (opening); Grimmett & Stirzaker §§3.7, 7.1–7.2.
*Video:* 6.262 Lecture 1 (probability review).
*Lab:* Simulation harness; visualize LLN/CLT as processes.
*Problems:* 6.262 PS1 (solutions available); Durrett Ch. 1 starred exercises with back-of-book answers.
*Checkpoint:* Can you state the tower property and use it on a two-stage random experiment? Can you explain why "a stochastic process" is more than "a sequence of random variables" (what do the joint distributions add)?

**Week 2 — DTMCs I: Structure**
Markov property; Chapman–Kolmogorov; state classification; absorption probabilities and hitting times via first-step analysis; gambler's ruin; Galton–Watson branching and extinction via generating functions.
*Read:* Durrett §§1.1–1.5.
*Video:* 6.262 Lectures 8–10.
*Lab:* First-step analysis solver (linear system) checked against Monte Carlo.
*Problems:* Durrett §1 exercises (answers in back); 6.262 PS covering finite-state chains.
*Checkpoint:* Derive the extinction probability equation for a branching process from scratch. Given a 5-state transition diagram, classify every state in under 5 minutes.

**Week 3 — DTMCs II: Long-Run Behavior**
Stationary distributions; detailed balance and reversibility; convergence theorem via coupling (work through the proof — first serious technique of the course); ergodic theorem.
*Read:* Durrett §§1.6–1.11; Levin & Peres Chs. 1, 4–5.
*Video:* 6.262 Lectures 11–13.
*Lab:* Measure total-variation distance to stationarity empirically; watch coupling happen in simulation.
*Problems:* Levin & Peres Chs. 4–5 selections; 6.262 quiz problems (solutions available).
*Checkpoint:* Reproduce the coupling proof outline from memory. Explain the difference between existence and uniqueness conditions for stationary distributions, with a counterexample each.

**Week 4 — MCMC as Applied Markov Chain Theory**
Metropolis–Hastings and Gibbs as reversible chains engineered for a target stationary distribution; mixing times, spectral gap; what "hasn't converged" formally means; diagnostics (R-hat, ESS) derived from theory; HMC conceptually.
*Read:* Levin & Peres Chs. 3, 12 (selections); Diaconis, "The Markov Chain Monte Carlo Revolution" (2009); Betancourt, arXiv:1701.02434 §§1–3.
*Lab (the big one):* Metropolis–Hastings from scratch; verify against PyMC/Stan on the same target; deliberately break it (bad proposal scale, multimodal target) and watch the diagnostics catch it — or fail to.
*Problems:* Levin & Peres Ch. 3 exercises; design exercise — construct a target where Gibbs mixes torturously but MH doesn't.
*Checkpoint:* Prove that MH satisfies detailed balance. Explain, mechanistically, one way R-hat can look fine while the chain is unconverged.

### Unit II — Processes in Continuous Time (Weeks 5–7)

**Week 5 — Poisson Processes**
Three equivalent definitions and why equivalence matters; memorylessness; superposition, thinning, conditional uniformity; nonhomogeneous processes; Hawkes preview.
*Read:* Durrett Ch. 2; Ross Ch. 2 selections.
*Video:* 6.262 Lectures 2–5 (Gallager's Poisson treatment is the best on video anywhere).
*Lab:* Thinning-based simulation of an inhomogeneous process; fit an intensity to a real event stream.
*Problems:* 6.262 PS2–3 (solutions available) — the strongest problem source in the whole course.
*Checkpoint:* Given a merged process, compute the probability the next arrival is type A. Explain conditional uniformity and use it on one problem cold.

**Week 6 — Continuous-Time Markov Chains**
Exponential holding times; generator matrix as continuous-time P−I; Kolmogorov forward/backward equations; birth–death; M/M/1 and Little's law.
*Read:* Durrett Ch. 4; Grimmett & Stirzaker §6.9.
*Video:* 6.262 Lectures 16–20 (countable-state Markov, queues).
*Lab:* Gillespie-style exact simulation of a birth–death process; verify stationary distribution.
*Problems:* Durrett Ch. 4; 6.262 exam problems on CTMCs (solutions available).
*Checkpoint:* Write down the generator for a described system and derive its stationary distribution. Explain what the backward equation computes that the forward doesn't.

**Week 7 — Renewal Theory + Self-Administered Midterm**
Renewal processes; elementary renewal theorem; renewal–reward; inspection paradox; regeneration as a proof device.
*Read:* Durrett Ch. 3; Ross Ch. 3.
*Video:* 6.262 Lectures 12–15.
**Midterm (self-administered):** one MIT 6.262 quiz (from the Exams section, which includes solutions), taken closed-book under timed exam conditions, graded against the published solutions. Below ~70%: spend a review week on the weak unit before proceeding. This is the honest-signal moment of the course — do not skip it.

### Unit III — Martingales and Brownian Motion (Weeks 8–10)

**Week 8 — Martingales**
Fair games; optional stopping (conditions, and what breaks without them); Wald's identity; ABRACADABRA; martingale convergence (statement, upcrossing sketch).
*Read:* Durrett Ch. 5; Grimmett & Stirzaker Ch. 12 selections.
*Video:* 6.262 Lectures 23–25.
*Lab:* Simulate stopped martingales; empirically violate an optional-stopping hypothesis and watch the theorem fail.
*Problems:* Durrett Ch. 5; G&S Ch. 12 via *One Thousand Exercises* (full solutions).
*Checkpoint:* State optional stopping with all hypotheses from memory; give a concrete example where dropping each one breaks the conclusion. Solve gambler's ruin by martingale methods without notes.

**Week 9 — Brownian Motion**
Random-walk scaling limits; Donsker (statement + simulation); definition and existence (Lévy construction sketched); nowhere differentiability; quadratic variation; reflection principle; hitting times.
*Read:* Durrett's Brownian motion chapter; Särkkä & Solin Ch. 1, §2.1.
*Video:* Aalto SDE course, Lecture 1.
*Lab:* Scaling-limit visualization; empirical quadratic variation (the plot that makes Itô inevitable).
*Problems:* Durrett BM exercises; G&S Ch. 13 via *One Thousand Exercises*.
*Checkpoint:* Use the reflection principle to compute a maximum-process probability. Explain in two sentences why quadratic variation forces a new calculus.

**Week 10 — Stochastic Calculus**
Why ∫f dB can't be Riemann–Stieltjes; Itô integral as L²-limit; Itô isometry; **Itô's lemma** derived heuristically from quadratic variation, then drilled; Stratonovich as the alternative convention.
*Read:* Särkkä & Solin Chs. 2–4.
*Video:* Aalto Lectures 2–3.
*Lab:* Numerically verify Itô isometry and the Itô correction term on B².
*Problems:* Särkkä & Solin end-of-chapter exercises Chs. 3–4 (self-check by simulation where no written solutions exist — every answer in this book is numerically verifiable, which is the point).
*Checkpoint:* Apply Itô's lemma to three functions cold. State the isometry and explain what it buys you.

### Unit IV — SDEs, GPs, and State-Space Models (Weeks 11–13)

**Week 11 — Stochastic Differential Equations**
Drift + diffusion as modeling language; **Ornstein–Uhlenbeck worked completely** (solution, stationary distribution, autocovariance); linear SDEs; Euler–Maruyama, strong vs. weak convergence; Fokker–Planck.
*Read:* Särkkä & Solin Chs. 5–6, 8–9 selections.
*Video:* Aalto Lectures 3–4.
*Lab:* Euler–Maruyama on OU; verify stationary distribution and autocovariance against closed form; demonstrate the convergence-order difference empirically.
*Problems:* Särkkä & Solin Chs. 5, 8 exercises, simulation-verified.
*Checkpoint:* Solve the OU SDE by hand start to finish. Explain what Fokker–Planck evolves and how it relates to the SDE.

**Week 12 — Gaussian Processes**
GPs as distributions over functions; kernels and what they encode; BM/OU/Matérn as kernels — the SDE ↔ kernel correspondence; GP regression as exact Bayesian inference; the O(n³) problem and state-space GP solutions.
*Read:* Rasmussen & Williams Chs. 2, 4; Särkkä & Solin Ch. 12.
*Lab:* GP regression from scratch (Cholesky, log marginal likelihood); then recover the same posterior via Kalman smoothing on the state-space form — the unification moment of the course.
*Problems:* R&W Ch. 2 exercises; derive the OU kernel from its SDE.
*Checkpoint:* Given a kernel, describe the sample paths; given a description, propose a kernel. Explain why the state-space route is O(n).

**Week 13 — HMMs and State-Space Models**
Latent Markov dynamics + noisy observations as the universal template; filtering/smoothing/prediction; forward–backward; **Kalman filter derived, not asserted**, as the exact linear-Gaussian case; particle filters; Baum–Welch and the Bayesian alternative.
*Read:* Särkkä, *Bayesian Filtering and Smoothing*, Chs. 1–4, 6; Rabiner (1989) tutorial.
*Lab:* Kalman filter from scratch on a tracking problem; particle filter on a nonlinear variant; compare.
*Problems:* Exercises from *Bayesian Filtering and Smoothing*; re-derive the Kalman gain from the joint Gaussian.
*Checkpoint:* Derive the Kalman update from Bayes' rule on a joint Gaussian, unaided. Explain when particle filters are necessary and what degeneracy is.

### Unit V — Synthesis (Week 14 + Capstone)

**Week 14 — Frontier Applications**
1. **Diffusion generative models as stochastic processes:** forward noising as an SDE; Anderson's time-reversal; score matching as learning the reverse drift — Weeks 9–11 wearing a neural network.
2. **Self-exciting point processes:** Hawkes intensity, branching representation, inference; cascading events and anomaly detection.
*Read:* Song et al., arXiv:2011.13456 §§1–3; Laub, Taimre & Pollett, arXiv:1507.02822.
*Lab:* Simulate a Hawkes process by thinning; run a pretrained toy diffusion model and identify each SDE ingredient in the code.
*Checkpoint:* Map every symbol in the score-SDE paper's Eq. (1)–(6) region to a concept from this course.

---

## Assessment (Self-Study Version)

There is no grader; there is evidence. The course is "passed" when all four artifacts exist:

| Artifact | Replaces | Standard |
|---|---|---|
| **Error journal + problem log** | Graded problem sets | Every listed problem attempted; every miss logged with a one-line diagnosis. Solution-available sources (6.262, Durrett answers, *One Thousand Exercises*) are mandatory; others verified by simulation. |
| **Midterm score sheet** | Midterm exam | One 6.262 quiz under timed, closed-book conditions, self-graded against published solutions, ≥70% or a review week taken. |
| **Simulation repo** | Labs/participation | One repo, one notebook per week, every process built from primitives before any library. Public on GitHub. |
| **Capstone** | Final project + presentation | See below. |

### Capstone (choose one archetype)

An 8–12 page writeup **published publicly** (blog post, technical report, or repo README of substance) plus code:

1. **Reproduce & extend** — reproduce a published stochastic-process result computationally and probe one assumption.
2. **Applied modeling** — formulate a real problem from your own domain as a stochastic process, fit it, validate it. Event-stream and latent-dynamics problems both qualify.
3. **Methods from scratch** — build and derive a nontrivial algorithm from the course: particle filter, HMC, state-space GP, or a toy diffusion model on 2-D data.

Publication is the presentation. Pick the topic by Week 8, draft by Week 12, publish within two weeks of finishing Week 14. In self-study, the capstone isn't a nice-to-have — it is the only external forcing function in the whole system. Treat its deadline as real.

---

## Rigor Track (Optional, Parallel or Afterward)

- Williams, *Probability with Martingales* — the ideal bridge; self-contained measure theory in Part A.
- Durrett, *Probability: Theory and Examples*, 5th ed. — free PDF from the author; the standard graduate text.
- Le Gall, *Brownian Motion, Martingales, and Stochastic Calculus* — the rigorous Weeks 9–11.
- Natural sequels: measure-theoretic probability, stochastic calculus for finance/physics, spatial and point-process statistics.

---