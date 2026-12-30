<div align="center">

# 🎓 Student Performance – Probability & Statistical Analysis
### *Python, Pandas & Probability Distribution Project*

![Python](https://img.shields.io/badge/Python-Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Probability%20%26%20Statistics-1F4FD8?style=for-the-badge)

**Student Performance Analysis using Probability**

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Project Objective](#-project-objective)
- [Dataset Description](#-dataset-description)
- [Questions and Analysis](#-questions-and-analysis)
  - [Q1: Understanding the Basics](#-q1-understanding-the-basics)
  - [Q2: Empirical and Theoretical Probability](#-q2-empirical-and-theoretical-probability)
  - [Q3: Random Variable and Probability Distribution](#-q3-random-variable-and-probability-distribution)
  - [Q4: Venn Diagram](#-q4-venn-diagram)
  - [Q5: Contingency Table and Probability](#-q5-contingency-table-and-probability)
  - [Q6: Understanding Relationships](#-q6-understanding-relationships)
- [Key Findings](#-key-findings)
- [Tools and Libraries](#-tools-and-libraries)
- [Repository Structure](#-repository-structure)
- [How to Run](#-how-to-run-the-project)
- [Video Explanation](#-video-explanation)
- [Learning Outcomes](#-learning-outcomes)
- [Author](#-author)

---

## 📌 Overview

This project analyzes a dataset of **1,000 students** using the concepts of probability and statistics. The work is implemented in a Jupyter Notebook using Python. It studies examination results, study hours, attendance and participation in group discussions.

The notebook answers **Q1 to Q6** through probability calculations, a binomial probability distribution, a Venn diagram, a contingency table and comparisons between events.

## 🎯 Project Objective

The objectives of this project are to:

- Understand basic probability and its terminology.
- Calculate probabilities from observed student data.
- Compare empirical and theoretical probability.
- Create a random variable and its probability distribution.
- Calculate the mean and variance of a discrete random variable.
- Visualize the relationship between study hours and attendance.
- Use a contingency table to calculate joint, marginal and conditional probabilities.
- Identify whether events are dependent and mutually exclusive.

## 📦 Dataset Description

**Dataset file:** `expectation_decider_dataset_1000_students.csv`

- Total records: **1,000 students**
- Total columns: **5**

| Column | Description |
|---|---|
| `study_hours` | Number of hours a student studies |
| `attendance` | Student attendance percentage |
| `group_discussion` | Whether the student joins group discussion (`Yes` / `No`) |
| `previous_test_score` | Student's previous test score |
| `final_exam_pass` | Final examination result (`Pass` / `Fail`) |

The dataset contains **338 Pass** records and **662 Fail** records. A student is considered to have attendance above 80% when `attendance > 80`, and study hours above 10 when `study_hours > 10`.

---

## 🧮 Questions and Analysis

### 1️⃣ Q1: Understanding the Basics

**Probability** measures how likely an event is to happen. Its value ranges from 0 to 1.

\[
P(E)=\frac{\text{Favourable outcomes}}{\text{Total outcomes}}
\]

Key terms used:

- **Experiment:** An activity with an uncertain result.
- **Outcome:** One possible result of an experiment.
- **Sample Space:** The set of all possible outcomes. For the exam result, it is `{Pass, Fail}`.
- **Event:** The outcome or group of outcomes being studied.
- **Complement:** The event not happening. \(P(\text{not A})=1-P(A)\).

The notebook calculates these probabilities from the dataset:

| Event | Number of students | Probability |
|---|---:|---:|
| Pass the final exam | 338 | 0.338 (33.8%) |
| Join group discussion | 450 | 0.450 (45.0%) |
| Attendance above 80% | 403 | 0.403 (40.3%) |

### 2️⃣ Q2: Empirical and Theoretical Probability

- **Empirical probability** is calculated from actual observations in the dataset.
- **Theoretical probability** is calculated using an assumed mathematical model and possible outcomes.

For passing the final exam:

\[
P(\text{Pass})_{\text{empirical}}=\frac{338}{1000}=0.338
\]

Using the notebook's equally-likely two-outcome assumption (`Pass`, `Fail`):

\[
P(\text{Pass})_{\text{theoretical}}=\frac{1}{2}=0.500
\]

The empirical result is **33.8%**, while the assumed theoretical result is **50%**. The 50% value is a simple equally-likely-outcomes model; it is not an estimate from the observed dataset.

### 3️⃣ Q3: Random Variable and Probability Distribution

Let **X** be the number of students who pass when 3 students are selected. The possible values are:

\[
X=\{0,1,2,3\}
\]

The notebook uses the binomial probability formula:

\[
P(X=x)=\binom{3}{x}p^x(1-p)^{3-x}
\]

where \(p=0.338\), the observed pass proportion.

| X (number passing) | P(X) |
|---:|---:|
| 0 | 0.2901 |
| 1 | 0.4444 |
| 2 | 0.2269 |
| 3 | 0.0386 |
| **Total** | **1.0000** |

**Mean:**

\[
E(X)=\sum xP(X=x)=1.0140
\]

**Variance:**

\[
Var(X)=\sum (x-E(X))^2P(X=x)=0.6713
\]

A Matplotlib bar chart in the notebook displays the probability distribution. The binomial calculation models the three selections as having the same pass probability and being independent.

### 4️⃣ Q4: Venn Diagram

Two events are defined:

- **A:** Student studies more than 10 hours (`study_hours > 10`).
- **B:** Student has attendance above 80% (`attendance > 80`).

The Venn diagram is created using Matplotlib.

| Category | Number of students |
|---|---:|
| A only: Study hours above 10 | 341 |
| B only: Attendance above 80% | 139 |
| Both A and B | 264 |
| Neither A nor B | 256 |
| **Total** | **1,000** |

The corresponding probabilities are:

- \(P(A)=605/1000=0.605\) (**60.5%**)
- \(P(B)=403/1000=0.403\) (**40.3%**)
- \(P(A\cap B)=264/1000=0.264\) (**26.4%**)
- \(P(A\cup B)=744/1000=0.744\) (**74.4%**)

### 5️⃣ Q5: Contingency Table and Probability

This question compares **group discussion participation** with the **final examination result**.

| Group discussion | Fail | Pass | Total |
|---|---:|---:|---:|
| Yes | 226 | 224 | 450 |
| No | 436 | 114 | 550 |
| **Total** | **662** | **338** | **1,000** |

**Joint probability:**

\[
P(\text{Discussion Yes and Pass})=\frac{224}{1000}=0.224
\]

**Marginal probability:**

\[
P(\text{Pass})=\frac{338}{1000}=0.338
\]

**Conditional probability:**

\[
P(\text{Pass}\mid\text{Discussion Yes})=\frac{224}{450}=0.4978
\]

Therefore, approximately **49.78%** of students who joined group discussions passed the final exam. The notebook also plots a bar chart to compare group discussion participation and exam results.

### 6️⃣ Q6: Understanding Relationships

This question interprets conditional probability and checks the relationship between the two events:

- Event A: Student joins group discussion.
- Event B: Student passes the final exam.

Among students who joined group discussions:

\[
P(\text{Pass}\mid\text{Yes})=\frac{224}{450}=0.4978
\]

Among students who did not join group discussions:

\[
P(\text{Pass}\mid\text{No})=\frac{114}{550}=0.2073
\]

The observed pass rate is approximately **49.78%** for participants and **20.73%** for non-participants.

**Checking independence:**

\[
P(\text{Yes})P(\text{Pass})=0.45\times0.338=0.1521
\]

\[
P(\text{Yes}\cap\text{Pass})=0.224
\]

Since \(0.1521 \ne 0.224\), the events are **dependent** in this dataset.

**Checking mutual exclusivity:** 224 students both joined group discussions and passed. Since the intersection is not zero, the events are **not mutually exclusive**.

These results show an association in this dataset; they do not prove that group discussion participation causes students to pass.

---

## 💡 Key Findings

- The dataset contains **1,000 students**: 338 passed and 662 failed.
- The empirical probability of passing is **33.8%**.
- **45.0%** of students joined group discussions.
- **40.3%** of students had attendance above 80%.
- For the three-student binomial model, the expected number of passes is **1.0140**, with variance **0.6713**.
- **264 students** met both the study-hours and attendance conditions.
- The pass rate among group-discussion participants is **49.78%**, compared with **20.73%** among non-participants.
- Group discussion participation and passing are dependent, and they are not mutually exclusive, based on the observed data.

## 🛠️ Tools and Libraries

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Writing and running the analysis |
| Pandas | Reading, filtering and summarizing the dataset |
| Matplotlib | Bar charts and Venn diagram visualization |
| `math.comb` | Binomial combination calculation |
| IPython Display | Displaying formatted explanations and tables |

## 🏗️ Repository Structure

```text
Student-Performance-Probability/
│
├── PR.1 Expectation Decider.ipynb
├── expectation_decider_dataset_1000_students.csv
├── README.md
└── video/                         (optional)
```

## 🚀 How to Run the Project

1. Download or clone this repository.
2. Keep the CSV dataset and notebook in the same folder.
3. Install the required libraries:

   ```bash
   pip install pandas matplotlib jupyter
   ```

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `PR.1 Expectation Decider.ipynb`.
6. Run the notebook cells from top to bottom.
7. Make sure the CSV filename matches the filename used in the notebook.

## 🎥 Video Explanation

A video explanation of this project will be added here.

🔗 **[Watch the Project Explanation Video](https://drive.google.com/file/d/1atedI6xAtaPe_wAgmoCp17eF9ZOf6oBS/view?usp=sharing)**

## 📈 Learning Outcomes

- Learned the fundamentals and terminology of probability.
- Calculated empirical and theoretical probability.
- Applied the binomial probability distribution.
- Calculated the mean and variance of a random variable.
- Created a Venn diagram to visualize two events.
- Built and interpreted a contingency table.
- Calculated joint, marginal and conditional probabilities.
- Identified dependent and mutually exclusive events.
- Used Python libraries to analyze and visualize real dataset records.

---

## 👤 Author

**Yashvi Jasani**

**Project:** Student Performance – Probability & Statistical Analysis

*Python · Pandas · Matplotlib · Probability & Statistics*

---

<div align="center">

### ⭐ Thank You for Visiting This Project! ⭐

*Made with ❤️ using Python*

</div>
