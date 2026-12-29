# Christophe Pennetier

## I build intelligent systems, and the experiments that show what they can do.

How can an AI system understand a situation, investigate what has changed, and help someone decide what to do next?

I work across AI research, engineering and product design. I turn questions like this into simulators, models, agent interfaces and controlled experiments, then use the findings to decide which capabilities to develop and how people could use them.

My focus is **decision intelligence**: understanding context, exploring alternatives and measuring what reasoning changes. Accuracy, timing, false alarms, constraints and computational cost all matter.

**My working principle: keep the mechanism that proposes an answer separate from the evidence used to evaluate it.**

That makes a claim such as *“the model helped”* something we can examine, challenge and improve.

---

## Research program

### [Topaus Benchmark](https://github.com/cpennetier/topaus-benchmark)

**Can an AI notice that something is going wrong in a company, understand what it is, and know when to raise the alarm?**

A team’s work begins to fail more often. Sales become harder to close. Customers start leaving. The records accumulate, but nobody labels the moment when the problem began.

I built **Topaus**, a company simulator, to study how intelligent systems investigate situations like these. People, teams, customers, projects and economic activity evolve over time. Controlled interventions and matched company histories let me distinguish what happened from what an investigator could observe.

The first public benchmark tests language models on emerging organizational problems under partial observability. An agent chooses when to investigate, queries the available records and decides whether to alert management. Healthy companies test whether it can also remain quiet.

The evaluation measures:

- **Timely diagnosis:** identifying the right problem once sufficient evidence becomes observable.
- **False alarms:** raising concerns in companies where no problem was planted.
- **Value over statistical baselines:** comparing detection at approximately matched false-alarm rates.

The initial results cover six language models. Of 89 problems that could be seen in time, Claude Opus 5.6 named 69, and the statistical baseline, allowed as many false alarms, named 53. A subsequent analysis with a stronger detector, trained on other companies of the simulator, named 74: too close to Opus to call. That changed what the results could support, and made the baseline itself part of the investigation.

**Public:** benchmark code, scoring tools, published results, replay tools and 1,030 practice companies across the repository and Kaggle release.

**Private:** the Rust simulator and TypeScript/React application. The closed evaluation companies remain withheld.

[Explore the benchmark](https://decision-quality.aquia.studio/topaus) · [Practice data on Kaggle](https://www.kaggle.com/datasets/christophepennetier/topaus-benchmark-practice-companies) · [The films, with their charts](https://decision-quality.aquia.studio/topaus/films)

**On YouTube:** [the benchmark in one film](https://youtu.be/zNOEdcL0a9c) · [one company, built twice](https://youtu.be/wFuEsYUFlrk) · [Topaus in 14 minutes](https://youtu.be/ASLH0F1vUrk)

**Start here for organizational intelligence, agent evaluation and the connection between research and product.**

---

### [Epure Arena](https://github.com/cpennetier/epure-arena)

**An environment for measuring decision quality under hard constraints.**

Epure evaluates policies through deterministic paired worlds, counterfactual pricing, evaluation-blind protocols, typed failure attribution and regret against certified references.

Its current study, the **Coordination Frontier**, asks where richer proposal mechanisms create measurable value, and where a rule, search procedure or verifier is already sufficient.

The environment separates generating a candidate decision from checking feasibility, executing it and measuring its consequences.

**Start here for constrained decisions and counterfactual evaluation.**

---

### [Ephemeris Kernel](https://github.com/cpennetier/ephemeris-kernel)

**A deterministic runtime for agentic environments.**

Ephemeris provides total event order, deterministic replay, append-only causal ledgers, explicit capacity state, byte-identical snapshots and cryptographic run manifests.

Its purpose is simple: identical worlds and identical actions should produce identical evidence.

The runtime supplies the execution substrate. Policies, optimizers and domain logic are defined separately, allowing decision experiments to share a stable account of what happened.

**Rust core. Python interface.**

---

### [Spectral Graph PatternBoost](https://github.com/cpennetier/spectral-graph-patternboost)

**Search-based proposal generation for constrained graph structures.**

This repository studies how to construct sparse, geometrically feasible graphs with strong algebraic connectivity.

It combines an exact spectral objective, population-based pattern search, a learned surrogate and classical baselines.

The experiments also document where simulated annealing performs better than the learned-search approach at the tested scale. That finding helps identify which parts of the problem benefit from learning and which remain well served by established methods.

---

### [Spectral Graph Diffusion](https://github.com/cpennetier/spectral-graph-diffusion)

**Learned proposal generation for graphs with prescribed global structure.**

This repository implements discrete denoising diffusion for graph generation conditioned on algebraic connectivity.

It includes a JAX/Flax graph model, deterministic data generation, an exact Rust spectral verifier, classifier-free guidance and diagnostics separating structural control from changes in graph density.

The experiments examine how conditioning behaves across spectral regimes, including its limits near and beyond the support of the training distribution.

---

## One research principle, three experimental tracks

Each project provides a different way to investigate what an intelligent system contributes.

| Track | Experimental instruments | Central question |
| :--- | :--- | :--- |
| Organizational understanding | Topaus | Can an agent discover a developing problem from incomplete evidence, with acceptable false alarms? |
| Constrained decisions | Epure and Ephemeris | Which policies improve outcomes under explicit constraints, and what caused the improvement? |
| Structured generation | PatternBoost and Spectral Graph Diffusion | Can search or learning produce structures with the required properties, verified independently? |

The evaluation takes different forms: known interventions in simulated companies, paired decision experiments, certified references and exact structural measurements.

Across all three tracks, I aim to make four things explicit:

1. **The capability:** what the system should be able to do.
2. **The information:** what it can observe, infer or request.
3. **The comparison:** what a credible alternative can already achieve.
4. **The consequence:** what changes when the capability is used, including its failures and costs.

The shared question is:

> **What does this system understand or enable, and what evidence would justify relying on it?**

---

## Current research directions

### From detecting problems to improving decisions

Topaus provides a setting for studying how agents investigate weak signals and build an understanding of an organization.

The next questions concern intervention: which additional information would change a decision, which alternatives are worth exploring, and how an agent should account for delayed consequences.

This extends the research from diagnosis toward decision support. The current public benchmark measures detection and diagnosis.

### From fixed reasoning to adaptive reasoning

**Vigie** explores whether inexpensive observations can identify which decision mode is likely to be sufficient: a rule, search, a learned model or a more extensive investigation.

**Cénacle** is the broader agentic direction: observe the situation, investigate uncertainty, allocate an appropriate reasoning budget, generate candidate decisions and evaluate them before acting.

These are research directions. Their purpose is to connect what an agent understands with what it should do next.

---

## Background

I am an applied mathematician and AI product builder with a PhD in operations research, a Stanford MBA and a background in engineering and product design.

At Quincus, a logistics software company, I have worked across research priorities, product development and rollout. My independent work brings that experience into simulation, agent evaluation, optimization and learned generation.

I enjoy owning the whole problem: framing the question, building the experiment, understanding the result and designing how someone can use it.

> **Build the environment. Make the capability testable. Let the evidence shape what comes next.**

[LinkedIn](https://www.linkedin.com/in/christophepennetier/) · [Decision Quality research](https://decision-quality.aquia.studio/)
