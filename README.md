# Circle Notes

Session notes, reading summaries, and discussion documentation for The Fitzwilliam AI Circle.

**Duration:** February–November 2026
**Location:** Dublin, Ireland

---

## About

This repository contains our collective documentation as we work through questions about how AI systems can support scientific discovery when feedback is sparse, expensive, or uncertain.

Three core questions guide the programme:

1. **Verification under uncertainty** — When ground truth is unavailable, what proxy signals can guide learning?
2. **Research taste as a learnable capability** — Can AI systems learn to judge which problems are worth pursuing?
3. **Exploration without exploitation** — Can AI systems explore like creative humans without mode collapse?

---

## Repository Structure

```
circle-notes/
├── month-01-foundations/
├── month-02-training/
├── month-03-reasoning/
├── ...
└── resources/
```

Each monthly folder contains:
- Session notes
- Reading summaries and discussion questions
- Any outputs or artefacts from that month

---

## Reading List

### Month 0 — Primer Materials

*Complete before the programme begins.*

#### Understanding Neural Networks

- [A short introduction to machine learning](https://www.alignmentforum.org/posts/qE73pqxAZmeACsAdF/a-short-introduction-to-machine-learning)
- [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk) (video)
- [Gradient descent, how neural networks learn](https://www.youtube.com/watch?v=IHZwWFHWa-w) (video)

#### Understanding Transformers & LLMs

- [Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) (video)
- [But what is a GPT? Visual intro to transformers](https://www.youtube.com/watch?v=wjZofJX0v4M) (video)
- [The Illustrated Transformer](http://jalammar.github.io/illustrated-transformer/)

#### Scaling & Big Picture Context

- [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)
- [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361)

#### Optional

- [Attention in transformers, visually explained](https://www.youtube.com/watch?v=eMlx5fFNoYc) (video)
- [Attention? Attention!](https://lilianweng.github.io/posts/2018-06-24-attention/)
- [An introduction to deep reinforcement learning](https://thomassimonini.medium.com/an-introduction-to-deep-reinforcement-learning-17a565999c0c)

---

### Month 1 — April: Foundations

*Foundation model architectures — how do modern LLMs work?*

Discussion prompts [here](https://docs.google.com/document/d/1ktO3FDOHOfPO17mlU_21lSgJ8ZAwmtnTJZM6u88r1Ag/edit?usp=sharing)

**Reading group:** Saturday, April 25th, 3pm
**Technical lab:** Thursday, April 30th, 6pm — implementing GPT-1 from scratch

#### Core

- Vaswani et al. (2017), [Attention is All You Need](https://arxiv.org/abs/1706.03762)
- Radford et al. (2018), [Improving Language Understanding by Generative Pre-Training](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)
- Radford et al. (2019), [Language Models are Unsupervised Multitask Learners](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf)

#### Bonus

- Andrej Karpathy, [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) (video)

#### Supplemental

- [The Illustrated GPT-2](https://jalammar.github.io/illustrated-gpt2/)
- [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437)

---

### Month 2 — May: Scaling

*How do scaling laws shape what we build, and what falls out when you take compute seriously?*

Discussion prompts [here](https://docs.google.com/document/d/1mLPt_kP8Jq63YZUayqpo2q0fOCa9Fn6e2Hp3hnw2puM/edit?usp=sharing)

**Reading group:** Saturday, May 16th, 3pm
**Technical lab:** Tuesday, May 26th — reproducing the scaling laws for GPT-2 ([lab materials](https://github.com/The-Fitzwilliam-AI-Circle/Labs/tree/main/scaling-lab))

#### Core

- Kaplan et al. (2020), [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361)
- Brown et al. (2020), [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165)
- Hoffmann et al. (2022), [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556)

#### Bonus

- Richard Sutton, [The Bitter Lesson](https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf)

#### Supplemental

- [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) (InstructGPT)
- [Learning to summarize from human feedback](https://arxiv.org/abs/2009.01325)
- [Direct Preference Optimization](http://arxiv.org/abs/2305.18290)
- [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
- [QLoRA: Efficient Finetuning of Quantized LLMs](http://arxiv.org/abs/2305.14314)

---

### Month 3 — June: Reasoning

*Chains of thought and reasoning models — how do we get models to reason?*

Discussion prompts [here](https://docs.google.com/document/d/1yKiM335hheUFRGDZfFMv4Qsui1BFYtp-sz8_LKoeJcQ/edit?usp=sharing)

**Reading group:** Saturday, June 13th, 3pm
**Technical lab:** Monday, June 22nd — training [GRPO-based](https://cameronrwolfe.substack.com/p/grpo) reasoning models ([lab materials](https://github.com/The-Fitzwilliam-AI-Circle/Labs/tree/main/grpo-reasoning))

#### Core

- [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/pdf/2201.11903)
- [Solving math word problems with process- and outcome-based feedback](https://arxiv.org/pdf/2211.14275)
- [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/pdf/2501.12948)

#### Bonus

- [Scaling LLM Test-Time Compute Optimally](https://arxiv.org/pdf/2408.03314)

#### Supplemental

- [Large Language Models are Zero-Shot Reasoners](https://arxiv.org/abs/2205.11916)
- [Self-Consistency Improves Chain of Thought Reasoning in Language Models](https://arxiv.org/abs/2203.11171)
- [s1: Simple test-time scaling](https://arxiv.org/abs/2501.19393)
- [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798v1)

---

### Month 4 — July: Interpretability

*What is going on in there?*

**Reading group:** Saturday, July 11th
**Technical lab:** Wednesday, July 22nd — [Chapter 1](https://www.arena.education/chapter1) of ARENA's material on transformer interpretability

#### Core

- [A Mathematical Framework for Transformer Circuits](https://transformer-circuits.pub/2021/framework/index.html) ([Neel Nanda walkthrough](https://www.youtube.com/watch?v=KV5gbOmHbjU))
- [Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html) ([Neel Nanda walkthrough](https://www.youtube.com/watch?v=R3nbXgMnVqQ))
- [Towards Monosemanticity: Decomposing Language Models with Dictionary Learning](https://transformer-circuits.pub/2023/monosemantic-features)

#### Bonus

- [Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet](https://transformer-circuits.pub/2024/scaling-monosemanticity/)

---

### Month 5 — August: Multimodality

**Reading group:** Saturday, August 1st
**Technical lab:** Monday, August 17th — Hugging Face's [Introduction to Vision Language Models](https://huggingface.co/learn/smol-course/unit3/1) course ([Colab notebook](https://colab.research.google.com/github/huggingface/smol-course/blob/main/notebooks/4/4.ipynb))

#### Core

- Bishop & Bishop, [Deep Learning: Foundations and Concepts](https://www.bishopbook.com/), Multimodal Transformers (chapter 12.4, from page 394)
- [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020) (CLIP)
- Bishop & Bishop, [Deep Learning: Foundations and Concepts](https://www.bishopbook.com/), Diffusion Models (chapter 20)

#### Bonus

- [Visual Instruction Tuning](https://arxiv.org/abs/2304.08485)

---

### Month 6 — September: Evals

**Reading group:** Saturday, September 12th
**Technical lab:** Friday, September 18th

#### Core

- [The LLM Evaluation Guidebook](https://huggingface.co/spaces/OpenEvals/evaluation-guidebook)
- [The Anatomy of an LLM Benchmark](https://cameronrwolfe.substack.com/p/llm-bench)
- [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

---

### Month 7 — October: Agents and Tool Use

**Reading group:** Saturday, October 3rd (part of [Dublin AI Week](https://www.dublinaiweek.com/))
**Technical lab:** Monday, October 5th ([lab materials](https://github.com/The-Fitzwilliam-AI-Circle/Labs/tree/main/agents-lab))

#### Core

- [AI Agents from First Principles](https://cameronrwolfe.substack.com/p/ai-agents)
- [Agentic RL: Frameworks and Best Practices](https://cameronrwolfe.substack.com/p/agentic-rl)
- [Patterns and problems in emerging multiagent systems](https://www.anthropic.com/research/multiagent-systems)

#### Bonus

- [Project Deal](https://www.anthropic.com/features/project-deal)
- [Project Vend](https://www.anthropic.com/research/project-vend-2)

---

### Month 8 — November: Verification

**Reading group:** Sunday, November 8th

#### Core

- [What mathematicians should know about the Lean Theorem Prover: questions of reliability and AI](https://terrytao.wordpress.com/2026/10/09/what-mathematicians-should-know-about-the-lean-theorem-proverquestions-of-reliability-and-ai/)
- [Navier–Stokes lost in translation – Why Lean verification of AI autoformalisation does not guarantee correct natural language proofs](https://arxiv.org/html/2610.08144v1)
- [Cheaters and whistleblowers in the agent swarm](https://institute.deepmind.com/essays/cheaters-and-whistleblowers-in-the-agent-swarm/)

#### Bonus

- [Formalizing Hironaka's resolution of singularities](https://resolution.org/post/formalizing-resolution-of-singularities)

---

## Contributing

Session notes should be added to the relevant monthly folder. Use the filename format `session-NN-topic.md`.

Reading summaries can be added as separate files or appended to session notes where they were discussed.

---

## Links

- [Workshops repository](https://github.com/The-Fitzwilliam-AI-Circle/Workshops) — Notebooks and code for technical sessions
- [Experiments repository](https://github.com/The-Fitzwilliam-AI-Circle/Experiments) — Exploratory experiments
- [The Fitzwilliam](https://thefitzwilliam.com/ai-circle) — Programme updates and blog posts
