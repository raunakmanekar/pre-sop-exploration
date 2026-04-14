# Pre-SOP Exploration Task (for Prospective Students)

This document outlines a **preliminary exploration task** for students interested in working on a formal project (SOP) next semester.  

The goal of this exercise is **not** to obtain perfect results, but to evaluate your:
- ability to **use chatgpt to successfully explore a new problem (in computer vision)**
- ability to **design meaningful experiments** 
- ability to **analyze and reason about results** 

## 🤖 Use of ChatGPT (Important)

You may be new to this topic — that is completely fine.

A key part of this exercise is to **effectively use tools like ChatGPT** to:
- Understand unfamiliar concepts
- Design experiments and sanity checks
- Debug issues and interpret results

The expectation is **not prior expertise**, but the ability to:
- Ask the right questions
- Use AI tools thoughtfully to answer these questions.
- Arrive at **clear, well-reasoned conclusions**

In many ways, this is also an evaluation of how well you can **leverage modern AI tools for scientific problem-solving**.

The task is intentionally quite elaborate, and you may not be able to complete it fully. This is completely fine—your progress and approach will be evaluated (especially for the Part 3 - reasoning and diagnostics), not just completion.

---

## 💡 Notes

- This problem does not require a huge GPU or downloading a big dataset
- This is **only an example problem**.  
- Selected students may work on this or other ongoing research problems during the SOP.
- For most students, it takes time to develop data science intuition and research skills. Therefore, in the initial phase, learning these skills through participation in an ongoing project is more important than working on a problem of specific personal interest.

---

## 📌 Problem Context

You will work on a **2D–2D registration problem SE(3),** under **out-of-plane motion”** on physics generated images (in this case, ultrasound).
  
- **Task Description:** https://github-pages.ucl.ac.uk/tus-rec-challenge/task.html  

For initial experiments, you may use this **smaller subset** of the entire dataset:  
- [https://drive.google.com/file/d/1gvAtwQBpc4QwCCO7B2lR9_OOY9JbNsyz/view?usp=drive_link](https://drive.google.com/drive/folders/1GlKcjNG3CaxEbD9sFgqQLLiipRkvnLdZ?usp=drive_link)
- You dont need to download the entire large dataset. The above subset is sufficient even training a deep learning model.

---

## 🧪 Suggested Tasks

Please attempt the following:

### 1. Data Understanding & Visualization
- Visualize **consecutive frames** from the dataset.
- Try different visualization techniques to better understand motion and structure.

---

### 2. Classical Registration Methods
- Solve the **registration problem between two frames** (consecutive or nearby).
- Use **classical computer vision methods (non-deep learning)** appropriate for ultrasound images.

> Note: These methods may or may not work well — that is expected.

---

### 3. Reasoning & Diagnostics (**Most Important**)

Please reason carefully through your results. This is the most important part of the exercise.

- If your method **works well**:
  - How can you build confidence that the results are correct and meaningful?
  - Can you compare with **baselines** or alternative methods?

- If your method **does not work** (this is expected in many cases):
  - Can you think of **diagnostic experiments / sanity checks** to understand why
  - Try some **sanity check** to determine whether the **registration problem is feasible** under given conditions
  - Test your implementation on **standard real-world image pairs** for:
    - **In-plane motion**
    - **Out-of-plane motion**
  - This helps verify correctness of your classical OpenCV pipeline


<!-- > The key goal is to understand: *when does this problem become solvable, and when does it break?* -->

---

### 4. Result Presentation
- Present results clearly using:
  - Visual overlays (aligned images)
  - Before/after comparisons
  - Plots (error metrics, trajectories, etc.)
  - (Optional) simple 3D visualizations
- Present all results on slides.

> Focus on clarity and interpretability.

---

### 5. (Optional) Deep Learning Baseline
- Try a simple **deep learning-based approach** as a proof of concept.

Long-term direction (for reference):
- Vision foundation models for tracking/registration:
  - https://arxiv.org/pdf/2507.13145  
  - https://dino-tracker.github.io/

However, **any simple baseline is sufficient** at this stage.

One possible direction to explore:
- Use DINO ( a SOTA Vision foundation model)
  - download a 4-bit quantized version on colab GPU
  - add a CNN adapter head, keep DINO weights frozen, train the CNN for the registration task
  - optionally, fine-tune the DINO weights using QLoRA
  - note that the above training and fintuning can be done on even a handgul of samples (provided above). This is still effective.
  - for more info check the papers listed above
  - this approach is doable on a colab GPU


---

## 🎯 What We Are Evaluating

This exercise is primarily meant to assess:

- Your ability to **formulate hypotheses**
- Your ability to **design experiments systematically**
- Your ability to **debug and analyze failures**
- Your ability to **build confidence in results**

> The **reasoning and experimental design** matter far more than raw performance.

---

## 📅 Discussion

You should be prepared to:
- Present your findings (slides only; not on python/colab notebooks)
- Explain your reasoning and decisions
<!-- - Discuss what worked, what didn’t, and why -->

<!-- --- -->

<!-- ---

## 🚀 Suggested Workflow

1. Start small (1–2 image pairs)
2. Verify correctness on simple cases
3. Gradually scale up
4. Continuously validate assumptions -->

---

If you have questions while working on this, feel free to reach out.

Good luck!
