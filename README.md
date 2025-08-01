# 📊 A/B Test Design and Evaluation for Eniac's Landing Page

## 📚 Table of Contents
- [📌 Project Overview](#-project-overview)  
- [🧪 Experiment Design](#-experiment-design)
- [🧰 Tools & Technologies](#-tools--Technologies)

# 📌 Project Overview
This project explores the design, execution, and analysis of an A/B/n test aimed at increasing the click-through rate (CTR) of the “SHOP NOW” button on Eniac’s landing page. Eniac’s primary business objective is to sell the iPhone 13, and the homepage has been structured to highlight this goal prominently. However, analysis of the customer journey revealed that only a small percentage of users click the banner—resulting in significant drop-off at the very top of the purchase funnel.

To improve performance, the Marketing team proposed several design alternatives for the “SHOP NOW” button, which were tested through a controlled A/B experiment.

# 🧪 Experiment Design
Four versions of the homepage were tested:
* **Version A:** Original site (control group).
* **Version B:** Red “SHOP NOW” button.
* **Version C:** New button text (“SEE DEALS”).
* **Version D:** Combination of versions B and C (red button + new text).

Users were randomly assigned to one of the four versions. The metric of interest was CTR: the number of users who clicked the “SHOP NOW” button divided by the number of users shown the respective version.

# 🧰 Tools & Technologies
* Python (Pandas, NumPy, SciPy)
* Statistical hypothesis testing (z-tests, p-values)
* Data visualization (Matplotlib or Seaborn)
