# FOSSEE_TASK3
 Evaluating Open Source Models for Student  Competence Analysis
 
**Research Approach :**
This research investigates how open-source language models can support student competence assessment in Python programming. The aim is not just to detect code errors, but to evaluate whether a model can generate educational feedback that stimulates student reasoning.

A curated dataset will be built from authentic student submissions, capturing a wide spectrum of difficulties:

Beginner-level mistakes such as indentation errors, type mismatches, or misuse of built-in functions.

Intermediate gaps like incorrect loop conditions or misuse of recursion.

Advanced inefficiencies such as poorly optimized algorithms.

Candidate models : CodeBERT, StarCoder, and fine-tuned LLaMA-based variants , will be tested on three unique dimensions:

Error Awareness : Can the model identify both syntactic and conceptual flaws?

Feedback Quality : Does the model generate hints and reflective questions rather than solutions?

Adaptability : Can the model adjust its style of explanation for beginners versus advanced learners?


**Evaluation Workflow**
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/afb35f00-2123-4d5c-b58d-aa0265ea7ebd" />
Evaluation will blend quantitative metrics (error detection accuracy, consistency of feedback) with qualitative human review (educators rating usefulness of feedback). This hybrid method ensures the research measures both technical and pedagogical effectiveness.

**Criteria for Suitability :**
A suitable model must:
Demonstrate reliable Python code understanding.

Provide constructive, solution-avoiding guidance.

Be computationally efficient enough for classroom integration.

Support fine-tuning to align with curriculum goals.

**Trade-offs:** Larger models (e.g., LLaMA-2/3) may provide richer reasoning but at a higher computational cost, while lightweight ones (e.g., CodeBERT) offer efficiency at the expense of nuanced explanation.

**Proposed Starting Point:** Begin with CodeBERT as a lightweight baseline, then expand to StarCoder for richer feedback. This staged approach balances scalability and depth.


**Related Research Examples:**

CodeXGLUE Benchmark (Microsoft Research, 2021): Evaluated code intelligence tasks using models like CodeBERT, showing effectiveness in error classification.

EduCoder (ACM, 2022): Demonstrated how tailored models can analyze student code and provide formative feedback in learning environments.

Neural Feedback Models in Education (IEEE, 2023): Compared fine-tuned LLMs for generating feedback without giving away solutions, highlighting the role of interpretability in pedagogy.

These studies show that while models can detect technical errors effectively, the gap remains in generating educationally useful guidance, which this research aims to address.

