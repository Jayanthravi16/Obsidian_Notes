---
title: "Classical Machine Learning: Zero to Principal ML Engineer Master Guide"
aliases: [Classical ML Master Guide, FAANG ML Guide, ML Foundations to Production]
tags: [machine-learning, classical-ml, evaluation-metrics, feature-engineering, optimization, sklearn, xgboost, interview-prep, faang, mango]
created: 2026-12-07
updated: 2026-12-07
status: complete
chapters_completed: 9
chapters_total: 9
target_roles: [Principal Machine Learning Engineer, Staff ML Engineer, Applied ML Scientist]
interview_bar: FAANG / MANGO (Meta, Amazon, Netflix, Google, Apple)
---

# 📊 Classical Machine Learning: Zero to Principal ML Engineer Dashboard

> [!quote] Mission & Interview Bar Calibration
> This Obsidian Master Guide is built from the perspective of a **Principal Machine Learning Engineer & FAANG/MANGO ML Interviewer**. Classical ML is not obsolete—in industry production, gradient boosted trees, linear/logistic baselines, calibrated probability pipelines, and rigorous feature engineering still power **80%+ of ranking, fraud, ads CTR, pricing, forecasting, and tabular systems** across Meta, Amazon, Netflix, Google, and Apple.
>
> **How to use this guide:** Do not treat equations as black boxes. Read every **first-principles derivation**, trace every **worked numerical calculation by hand**, compare the **NumPy scratch code** side-by-side with **`scikit-learn`**, and test yourself with the **Interview Gold** questions before moving to the next chapter.

---

## 🏛️ The 7-Pillar Mastery Template (Applied to Every Topic)

| # | Pillar | What You Master |
|---|---|---|
| 1 | **Core Intuition & Real-World Examples** | Why the concept exists and exactly how Meta, Amazon, Netflix, Google, Uber, and Stripe use it in production |
| 2 | **Mathematical Foundation & Derivations** | Exact LaTeX formulas AND **how the formula is derived from first principles** (MLE, geometry, calculus) |
| 3 | **Worked Numerical Example** | Step-by-step hand calculations with concrete numbers so every equation becomes mechanical intuition |
| 4 | **Visuals, Plots & Mermaid Diagrams** | Clean `mermaid` flowcharts for decision pipelines plus visual ASCII plots of loss surfaces, trade-offs, and curves |
| 5 | **Python Code (Scratch NumPy + Scikit-Learn)** | From-scratch NumPy implementation + production `scikit-learn` implementation with line-by-line walkthroughs |
| 6 | **Shortcomings, Assumptions & When to Use It** | Exact failure modes (outliers, multicollinearity, imbalance, scaling sensitivity, leakage) and selection rules |
| 7 | **FAANG / MANGO Interview POV** | 3–5 high-frequency theory, math, coding, and scenario interview questions with Staff/Principal-grade answers |

---

## 🗺️ Master 9-Chapter Syllabus Roadmap

```mermaid
flowchart LR
    C1["Ch 1: Foundations, Paradigms and Metrics"] --> C2["Ch 2: End-to-End Raw Data to Model Pipeline"]
    C2 --> C3["Ch 3: Loss Functions and Gradient Descent"]
    C3 --> C4["Ch 4: Linear, Ridge, Lasso and Logistic"]
    C2 --> C5["Ch 5: KNN and Naive Bayes"]
    C3 --> C6["Ch 6: Support Vector Machines and Kernel Trick"]
    C2 --> C7["Ch 7: Decision Trees, Random Forest and XGBoost"]
    C2 --> C8["Ch 8: Clustering and PCA / t-SNE / UMAP"]
    C4 --> C9["Ch 9: Prod Pipelines, Tuning, Comparison and MLOps"]
    C5 --> C9
    C6 --> C9
    C7 --> C9
    C8 --> C9
```

---

## ✅ Progress Tracker

- [x] [[#Chapter 1: ML Foundations, Learning Paradigms & Evaluation Metrics]]
- [x] [[#Chapter 2: The End-to-End ML Workflow (Raw Dataset to Trained Model)]]
- [x] [[#Chapter 3: Loss Functions & Optimization (Gradient Descent Deep Dive)]]
- [x] [[#Chapter 4: Linear & Regularized Models]]
- [x] [[#Chapter 5: Distance-Based & Probabilistic Models]]
- [x] [[#Chapter 6: Support Vector Machines (SVM)]]
- [x] [[#Chapter 7: Tree-Based Models & Ensemble Learning (FAANG Tabular Favorites)]]
- [x] [[#Chapter 8: Unsupervised Learning & Dimensionality Reduction]]
- [x] [[#Chapter 9: Production ML Pipelines, Testing Parameters, Master Model Comparison & Deployment]]

---

## 📚 Chapter Map & Core Concept Index

| Ch | Title | Core Concept Wikilinks | Status |
|---|---|---|---|
| **1** | [[#Chapter 1: ML Foundations, Learning Paradigms & Evaluation Metrics]] | [[Supervised Learning]], [[Unsupervised Learning]], [[Semi-Supervised Learning]], [[Reinforcement Learning]], [[Variance]], [[Bessel's Correction]], [[Bias-Variance Tradeoff]], [[MAE]], [[MSE]], [[RMSE]], [[R-Squared]], [[Confusion Matrix]], [[Precision]], [[Recall]], [[F1-Score]], [[ROC-AUC]], [[PR-AUC]], [[Log Loss]], [[Silhouette Score]], [[NDCG]] | ✅ Complete |
| **2** | [[#Chapter 2: The End-to-End ML Workflow (Raw Dataset to Trained Model)]] | [[EDA]], [[Feature Engineering]], [[One-Hot Encoding]], [[Label Encoding]], [[Ordinal Encoding]], [[Target Encoding]], [[Feature Scaling]], [[Normalization]], [[Standardization]], [[SMOTE]] | ✅ Complete |
| **3** | [[#Chapter 3: Loss Functions & Optimization (Gradient Descent Deep Dive)]] | [[Loss Function]], [[Gradient Descent]], [[Huber Loss]], [[Convex Optimization]] | ✅ Complete |
| **4** | [[#Chapter 4: Linear & Regularized Models]] | [[Linear Regression]], [[Regularization]], [[Lasso]], [[Ridge]], [[Logistic Regression]] | ✅ Complete |
| **5** | [[#Chapter 5: Distance-Based & Probabilistic Models]] | [[K-Nearest Neighbors (KNN)]], [[Naive Bayes]], [[Curse of Dimensionality]], [[Laplace Smoothing]] | ✅ Complete |
| **6** | [[#Chapter 6: Support Vector Machines (SVM)]] | [[Support Vector Machines (SVM)]], [[Hinge Loss]], [[Kernel Trick]] | ✅ Complete |
| **7** | [[#Chapter 7: Tree-Based Models & Ensemble Learning (FAANG Tabular Favorites)]] | [[Decision Trees]], [[Gini Impurity]], [[Random Forest]], [[XGBoost]], [[LightGBM]], [[CatBoost]] | ✅ Complete |
| **8** | [[#Chapter 8: Unsupervised Learning & Dimensionality Reduction]] | [[K-Means]], [[DBSCAN]], [[PCA (Principal Component Analysis)]], [[t-SNE and UMAP]] | ✅ Complete |
| **9** | [[#Chapter 9: Production ML Pipelines, Testing Parameters, Master Model Comparison & Deployment]] | [[Scikit-Learn Pipelines]], [[Cross-Validation]], [[Threshold Tuning]], [[Model Calibration]], [[Master ML Comparison Table]] | ✅ Complete |

---

# Chapter 1: ML Foundations, Learning Paradigms & Evaluation Metrics

> [!info] Chapter Focus
> Before writing a single `model.fit()` call, a Principal ML Engineer must answer three non-negotiable questions:
> 1. **Which learning paradigm** matches the available supervision signal and business loop?
> 2. **What kind of error** is hurting my model ([[Bias-Variance Tradeoff]])?
> 3. **Which exact mathematical evaluation metric** aligns with asymmetric business costs, outliers, and class imbalance?
> Optimizing the wrong metric is the fastest way to ship a "99% accurate" model that loses millions of dollars in production.

---

## 1.1 Learning Paradigms: [[Supervised Learning]] vs. [[Unsupervised Learning]] vs. [[Semi-Supervised Learning]] vs. [[Reinforcement Learning]]

### 1. Core Intuition & Real-World Examples

Machine Learning replaces hand-coded `IF-THEN` rules with algorithms that induce statistical structure or decision rules from experience $\mathcal{E}$ with respect to task $\mathcal{T}$ and performance measure $\mathcal{P}$ (Tom Mitchell's classic formal definition). Paradigms differ fundamentally in **what feedback signal the environment gives the learner**:

1. **[[Supervised Learning]] (Learning from Input–Label Pairs):**
   - **Intuition:** A teacher provides explicit ground-truth answers $y_i$ for every feature vector $\mathbf{x}_i$. Splits into **Regression** ($y \in \mathbb{R}$, continuous predictions) and **Classification** ($y \in \{0, \dots, K-1\}$, discrete classes).
   - **Production Examples:** Uber Eats delivery ETA prediction (Regression), Stripe real-time payment fraud classification (Binary Classification), Meta Ads Click-Through Rate $P(\text{click})$ estimation.
2. **[[Unsupervised Learning]] (Discovering Hidden Structure Without Labels):**
   - **Intuition:** Only raw inputs $\mathbf{x}_i$ exist—zero labels $y_i$. The model must uncover latent geometry: clustering similar points, compressing high-dimensional noise into low-dimensional manifolds, or flagging rare statistical outliers.
   - **Production Examples:** Netflix/Spotify listener taste segmentation (`K-Means` / GMM), Datadog server CPU anomaly detection (`Isolation Forest`), visualizing 100-dimensional customer behavior (`PCA` / `UMAP`).
3. **[[Semi-Supervised Learning]] (Massive Unlabeled Data + Tiny Labeled Seed):**
   - **Intuition:** Obtaining human labels is brutally expensive (e.g., radiologists labeling CT scans at $50/image), while raw unlabeled examples are practically free. Semi-supervised algorithms exploit the **Cluster / Smoothness Assumption**: points sitting close together in dense input manifolds likely share the same label!
   - **Production Examples:** Google/Meta content moderation (human moderators label 10k toxic posts; **Self-Training / Label Propagation / Pseudo-Labeling** bootstraps millions of unlabeled posts), medical pathology triage.
4. **[[Reinforcement Learning]] (Sequential Decision Making via Delayed Scalar Rewards):**
   - **Intuition:** No static dataset of "correct answers" exists. An **Agent** observes state $s_t$, chooses action $a_t$, transitions to $s_{t+1}$, and receives scalar reward $r_{t+1}$. Actions **alter future states** (*credit assignment problem*: did you win chess because of move 42 or move 14?) and require balancing **Exploration vs. Exploitation**.
   - **Production Examples:** Dynamic surge pricing & ride-dispatch optimization (Uber/Lyft), Contextual Multi-Armed Bandits for personalized homepage carousel ranking (Netflix/Spotify), warehouse robot pathing (Amazon Robotics).

### 2. Mathematical Foundation & First-Principles Formulation

| Paradigm | Dataset / Feedback | Objective / Optimization Problem | Core Mathematical Assumption |
|---|---|---|---|
| **Supervised** | $\mathcal{D} = \{(\mathbf{x}_i, y_i)\}_{i=1}^N$ | **Empirical Risk Minimization (ERM):** $\min_\theta \frac{1}{N}\sum_{i=1}^N \ell\big(f_\theta(\mathbf{x}_i), y_i\big) + \lambda \Omega(\theta)$ | Data is **i.i.d.** drawn from stationary $P(X, Y)$ |
| **Unsupervised** | $\mathcal{D} = \{\mathbf{x}_i\}_{i=1}^N$ | Density/distortion minimization: e.g., $\min_{\{\mu_k\}} \sum_{k=1}^K \sum_{\mathbf{x}_i \in C_k} \lVert \mathbf{x}_i - \mu_k \rVert_2^2$ (`K-Means`) | Meaningful structure exists in marginal $P(X)$ geometry |
| **Semi-Supervised** | $\mathcal{D}_L = \{(\mathbf{x}_i, y_i)\}_{i=1}^l$, $\mathcal{D}_U = \{\mathbf{x}_j\}_{j=1}^u$ ($u \gg l$) | $\min_\theta \mathcal{L}_{\text{sup}}(\mathcal{D}_L) + \lambda \mathcal{L}_{\text{unsup}}(\mathcal{D}_U)$ (e.g., pseudo-label confidence loss or graph smoothness) | **Manifold / Low-Density Separation:** Decision boundary passes through sparse valleys of $P(X)$ |
| **Reinforcement** | Trajectory $(s_t, a_t, r_{t+1}, s_{t+1})$ under MDP $(\mathcal{S}, \mathcal{A}, P, R, \gamma)$ | Maximize expected discounted return: $J(\pi) = \mathbb{E}_\pi\left[\sum_{t=0}^{\infty} \gamma^t R_{t+1}\right]$ | **Markov Property:** $P(s_{t+1} \mid s_t, a_t, \dots, s_0, a_0) = P(s_{t+1} \mid s_t, a_t)$ |

### 3. Worked Numerical Example: Supervised Loss vs. Unsupervised Distortion vs. RL Discounted Return

> [!example] Worked Numerical: Comparing Objective Computations
> 1. **Supervised (Regression MSE):** Given 2 true house prices $y = [300, 500]$ and predictions $\hat{y} = [310, 480]$:
>    $$\mathcal{L}_{\text{MSE}} = \frac{(310 - 300)^2 + (480 - 500)^2}{2} = \frac{100 + 400}{2} = \mathbf{250.0}$$
> 2. **Unsupervised (K-Means Distortion):** Given cluster $C_1 = \{[1, 0], [3, 0]\}$ with centroid $\mu_1 = [2, 0]$:
>    $$J = \lVert [1,0] - [2,0] \rVert_2^2 + \lVert [3,0] - [2,0] \rVert_2^2 = 1^2 + 1^2 = \mathbf{2.0}$$
> 3. **Reinforcement Learning (Discounted Return $G_t$):** Suppose a pricing agent earns rewards $r_1 = +10, r_2 = +20, r_3 = +100$ over 3 steps with discount factor $\gamma = 0.9$:
>    $$G_0 = r_1 + \gamma r_2 + \gamma^2 r_3 = 10 + 0.9(20) + 0.9^2(100) = 10 + 18 + 81 = \mathbf{109.0}$$
>    *(Notice how $\gamma \in [0, 1)$ bounds infinite sums and controls myopia: $\gamma=0$ optimizes strictly immediate greedy reward, while $\gamma=0.99$ plans long-term!)*

### 4. Visuals & Mermaid Flowchart: Selecting the Right ML Paradigm

```mermaid
flowchart TD
    Start["Raw ML Problem and Data"] --> Q1{"Do you have sequential actions that alter future environment states?"}
    Q1 -->|"Yes (Robotics, Bidding, Bandits)"| RL["Reinforcement Learning / Bandits"]
    Q1 -->|"No (Static or IID samples)"| Q2{"Do you have ground-truth target labels y?"}
    Q2 -->|"Yes, on most/all samples"| Sup["Supervised Learning"]
    Sup --> SupType{"Target y type?"}
    SupType -->|"Continuous real number"| Reg["Regression (MAE / RMSE / R2)"]
    SupType -->|"Discrete categories"| Clf["Classification (PR-AUC / F1 / LogLoss)"]
    Q2 -->|"Only on a tiny subset (<5%)"| Semi["Semi-Supervised Learning (Self-Training / Pseudo-Labeling)"]
    Q2 -->|"No labels at all"| Unsup["Unsupervised Learning (Clustering / PCA / Anomaly Detection)"]
```

### 5. Python Code (Scratch NumPy + Scikit-Learn) & Line-by-Line Walkthrough

Below we implement **Pseudo-Labeling (Semi-Supervised Self-Training)** from scratch in NumPy using a simple Logistic Regression classifier, alongside `sklearn.semi_supervised.SelfTrainingClassifier`, illustrating how Supervised $\to$ Semi-Supervised works mechanically.

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.linear_model import LogisticRegression
from sklearn.semi_supervised import SelfTrainingClassifier
from sklearn.metrics import accuracy_score
from sklearn.model_selection import train_test_split

# 1. Create synthetic classification data: 1000 samples, 10 features
X, y = make_classification(n_samples=1000, n_features=10, n_informative=6, random_state=42)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, stratify=y, random_state=42)

# Simulate expensive labeling: mask 90% of training labels with -1 (unlabeled!)
rng = np.random.default_rng(42)
labeled_mask = rng.random(len(y_train)) < 0.10  # Only ~80 labeled rows!
y_semi = np.where(labeled_mask, y_train, -1)

# ============================================================
# A. FROM-SCRATCH NUMPY: Supervised -> Pseudo-Labeling Loop
# ============================================================
def sigmoid(z: np.ndarray) -> np.ndarray:
    z_clip = np.clip(z, -500.0, 500.0)
    return 1.0 / (1.0 + np.exp(-z_clip))

def fit_logreg_numpy(X_tr: np.ndarray, y_tr: np.ndarray, lr: float = 0.2, steps: int = 400):
    n_samples, n_features = X_tr.shape
    w = np.zeros(n_features)
    b = 0.0
    for _ in range(steps):
        probs = sigmoid(X_tr @ w + b)               # (N,)
        err = probs - y_tr                          # Gradient of BCE wrt logits
        w -= lr * (X_tr.T @ err) / n_samples        # (D, N) @ (N,) -> (D,)
        b -= lr * err.mean()
    return w, b

# Step 1: Fit strictly on the small labeled subset (~80 rows)
X_lab, y_lab = X_train[y_semi != -1], y_semi[y_semi != -1]
X_unlab = X_train[y_semi == -1]
w, b = fit_logreg_numpy(X_lab, y_lab)
base_acc = ((sigmoid(X_test @ w + b) >= 0.5).astype(int) == y_test).mean()

# Step 2: Score unlabeled pool & harvest high-confidence pseudo-labels (p >= 0.90 or p <= 0.10)
p_unlab = sigmoid(X_unlab @ w + b)
conf_mask = (p_unlab >= 0.90) | (p_unlab <= 0.10)
X_aug = np.vstack([X_lab, X_unlab[conf_mask]])
y_aug = np.concatenate([y_lab, (p_unlab[conf_mask] >= 0.5).astype(int)])

# Step 3: Retrain on combined labeled + high-confidence pseudo-labeled data
w_semi, b_semi = fit_logreg_numpy(X_aug, y_aug)
semi_acc = ((sigmoid(X_test @ w_semi + b_semi) >= 0.5).astype(int) == y_test).mean()
print(f"Scratch Supervised-Only Acc: {base_acc:.4f} | Scratch Semi-Supervised Acc: {semi_acc:.4f}")

# ============================================================
# B. PRODUCTION SCIKIT-LEARN EQUIVALENT
# ============================================================
sup_only = LogisticRegression(max_iter=1000).fit(X_lab, y_lab)
self_train = SelfTrainingClassifier(LogisticRegression(max_iter=1000), threshold=0.90)
self_train.fit(X_train, y_semi)

print(f"Sklearn Supervised-Only Acc: {accuracy_score(y_test, sup_only.predict(X_test)):.4f}")
print(f"Sklearn SelfTraining Acc:    {accuracy_score(y_test, self_train.predict(X_test)):.4f}")
```

#### Line-by-Line Walkthrough
- **`y_semi = np.where(labeled_mask, y_train, -1)`**: Standard `scikit-learn` semi-supervised convention—unlabeled samples MUST be encoded as `-1` inside `y_semi` so `SelfTrainingClassifier` knows which rows to hold out for iterative pseudo-labeling.
- **`z_clip = np.clip(z, -500.0, 500.0)`**: Prevents `np.exp(-z)` from overflowing IEEE `float64` (which caps near `exp(709)`).
- **`err = probs - y_tr`**: Exact closed-form derivative of Binary Cross-Entropy wrt raw logit $z = \mathbf{w}^T\mathbf{x} + b$ (proven in Chapter 4!).
- **`conf_mask = (p_unlab >= 0.90) | (p_unlab <= 0.10)`**: Only accepts pseudo-labels where the initial model is $\ge 90\%$ confident, limiting confirmation bias from noisy boundary errors.
- **`SelfTrainingClassifier(..., threshold=0.90)`**: Runs the exact iterative loop (`fit on labeled -> predict_proba on unlabeled -> add confident predictions -> refit`) cleanly until convergence or `max_iter`.

### 6. Shortcomings, Assumptions & When to Use Each

> [!warning] Shortcomings: Paradigm Traps
> - **Supervised Learning:** Assumes static i.i.d. distribution ($P_{\text{train}}(X, Y) = P_{\text{test}}(X, Y)$) and clean labels—breaks silently under **Data/Concept Drift** or **Label Bias** (e.g., training fraud exclusively on *caught* fraud ignores undetected fraud!).
> - **Unsupervised Learning:** Lacks objective ground truth; two clustering algorithms can yield totally incompatible clusters with no single automatic accuracy score.
> - **Semi-Supervised Learning (Confirmation Bias):** If the tiny initial labeled seed is skewed or poorly calibrated, early pseudo-label errors amplify themselves iteratively into confident garbage!
> - **Reinforcement Learning:** Requires millions of safe trial-and-error interactions (often impossible in healthcare/finance without simulators) and suffers **Reward Hacking** if the scalar reward is misspecified.

### 7. FAANG / MANGO Interview POV (Section 1.1)

> [!quote] Interview Gold — Q1 (Applied ML / Netflix & Amazon):
> **Q: When should you formulate a recommendation or dynamic pricing problem as Contextual Multi-Armed Bandits (RL) rather than standard Supervised Learning?**
> **Ideal Senior Answer:** Standard Supervised Learning assumes **full-information i.i.d. feedback**—you only see clicks on items your old system *actually showed*, creating severe **selection bias** and ignoring how showing item A today changes user satisfaction next week. **Contextual Bandits** explicitly model partial (*bandit*) feedback ($r$ observed only for chosen action $a$) and inject **exploration** (Thompson Sampling / UCB) so the system deliberately collects unbiased reward estimates on under-explored items, preventing rich-get-richer feedback loops.

> [!quote] Interview Gold — Q2 (ML Systems / Meta):
> **Q: You are tasked with detecting duplicate product listings on Facebook Marketplace, but you have ZERO human labels initially. Do you treat this purely as Unsupervised Clustering?**
> **Ideal Senior Answer:** Pure unsupervised clustering across millions of listings struggles because distance metrics in raw feature/text space conflate "iPhone 15 Case" with "iPhone 15". Instead, convert it into **Weakly Supervised / Self-Supervised Learning**: harvest cheap proxy labels from historical seller merges, identical seller SKU/image perceptual hashes (positive pairs), and random non-matching listings in the same category (hard negative pairs), train a Siamese/GBDT pairwise similarity classifier on top of image+text features, and actively route borderline pairs to human reviewers (**Active Learning**) to quickly build a gold supervised evaluation set!

> [!quote] Interview Gold — Q3 (Theory / Google):
> **Q: Explain the exact difference between Semi-Supervised Learning and Active Learning.**
> **Ideal Senior Answer:** Both reduce human labeling cost when unlabeled data is abundant. **Semi-Supervised Learning** operates *autonomously* without a human in the loop—it uses the model's own high-confidence predictions (pseudo-labels) or structural smoothness constraints on unlabeled data to adjust the boundary. **Active Learning** flips the threshold: it picks the *lowest-confidence / highest-uncertainty* unlabeled samples (near the decision boundary or highest disagreement across a committee) and **asks a human oracle** to label those maximally informative points!

---

## 1.2 [[Variance]], The [[Bias-Variance Tradeoff]], Underfitting & Optimal Variance

### 0. First-Principles Definition: What Is [[Variance]] & What Is "Optimal Variance"?

Before analyzing *model* variance, you must master statistical **[[Variance]]** from first principles—because it governs feature scaling, PCA (`max u^T Sigma u`), Decision Tree Regression splits, and generalization bounds.

1. **What Is Variance? (Intuition & Formulas):**
   Variance measures the **average squared dispersion** of a random variable $X$ around its expected value $\mu = \mathbb{E}[X]$ (why *squared*? Positive and negative deviations don't cancel out, squaring heavily emphasizes spread/outliers, and quadratic form is smoothly differentiable!).
   - **Population Variance ($\sigma^2$):**
     $$\text{Var}(X) = \sigma^2 = \mathbb{E}\big[(X - \mu)^2\big] = \frac{1}{N}\sum_{i=1}^{N} (x_i - \mu)^2$$
   - **Computational Shortcut Identity (Derived in 2 Lines):**
     $$\mathbb{E}\big[(X - \mu)^2\big] = \mathbb{E}[X^2 - 2\mu X + \mu^2] = \mathbb{E}[X^2] - 2\mu\underbrace{\mathbb{E}[X]}_{=\mu} + \mu^2 = \mathbf{\mathbb{E}[X^2] - \big(\mathbb{E}[X]\big)^2}$$
   - **Sample Variance & [[Bessel's Correction]] ($N - 1$):**
     When estimating unknown population variance from a finite sample $\{x_1, \dots, x_N\}$ using the **sample mean** $\bar{x}$ instead of the true $\mu$, every sample point pulls $\bar{x}$ slightly closer to itself, causing $\frac{1}{N}\sum (x_i - \bar{x})^2$ to **systematically underestimate** $\sigma^2$ by exact factor $\frac{N-1}{N}$! Dividing by **$N - 1$** (consumes 1 degree of freedom used by $\bar{x}$) produces an **unbiased estimator** ($\mathbb{E}[s^2] = \sigma^2$):
     $$s^2 = \frac{1}{N - 1}\sum_{i=1}^{N} (x_i - \bar{x})^2$$
     *(Code Trap: `np.var(x)` defaults to `ddof=0` [$\div N$], whereas `pd.Series.var()` defaults to `ddof=1` [$\div (N-1)$]!)*
   - **Standard Deviation & Covariance:** $\sigma = \sqrt{\text{Var}(X)}$ (restores original units), and **Covariance** measures joint co-movement: $\text{Cov}(X, Y) = \mathbb{E}[(X - \mu_X)(Y - \mu_Y)]$ (note $\text{Cov}(X, X) = \text{Var}(X)$!).
   - **Linear Variance Rules (Essential for Ensembles & Scaling):**
     $$\text{Var}(aX + b) = a^2\,\text{Var}(X), \qquad \text{Var}(X + Y) = \text{Var}(X) + \text{Var}(Y) + 2\,\text{Cov}(X, Y)$$

2. **What Is "Optimal Variance" in Machine Learning?**
   A common student misconception is *"lower variance is always better, so optimal variance = 0."* **False!**
   - **Why Zero Variance Is Terrible:** A constant dummy predictor $\hat{f}(x) = 5.0$ across every dataset has **exact $\text{Variance} = 0$**, yet huge $\text{Bias}^2$ because it ignores all features!
   - **Optimal Complexity & Optimal Variance Balance:** At optimal complexity $c^*$, total expected test MSE $\text{Err}(c) = \text{Bias}^2(c) + \text{Variance}(c) + \sigma_\epsilon^2$ reaches its minimum strictly where the **marginal drop in squared Bias equals the marginal rise in Variance**:
     $$\frac{\partial\,\text{Bias}^2(c)}{\partial c} + \frac{\partial\,\text{Variance}(c)}{\partial c} = 0 \implies -\frac{\partial\,\text{Bias}^2}{\partial c} = \frac{\partial\,\text{Variance}}{\partial c}$$
   - **Finite-Sample Variance Formula & Ridge Optimal Shrinkage:** For OLS regression with $d$ orthogonal features and label noise $\sigma_\epsilon^2$, prediction variance scales linearly with parameter count and inversely with sample size: $\text{Var}_{\text{OLS}} = \frac{d\,\sigma_\epsilon^2}{N}$. **Ridge** shrinks variance to $\sigma_\epsilon^2 \sum_{j=1}^d \frac{\sigma_j^2}{(\sigma_j^2 + \lambda)^2}$!
   - **Minimum-Variance Unbiased Estimator (MVUE) vs. Cramér–Rao Lower Bound (CRLB):** Among all *unbiased* estimators ($\text{Bias} = 0$), the **Cramér–Rao Lower Bound** proves no unbiased estimator can ever achieve variance lower than $\text{Var}(\hat{\theta}) \ge \frac{1}{\mathcal{I}(\theta)}$ (inverse Fisher Information). Yet by accepting a tiny Bias via regularization ($\lambda > 0$), **Optimal Total MSE strictly beats the Cramér–Rao MVUE variance**!
   - **Bayes Optimal Limit ($N \to \infty$):** Only in the asymptotic infinite-data limit can both $\text{Bias}^2 \to 0$ and $\text{Variance} \to 0$, leaving purely the **Irreducible Bayes Error Floor $\sigma_\epsilon^2$**.

### 1. Core Intuition & Real-World Examples

Why does a model that gets **99.8% accuracy on training data** collapse to **62% on unseen production users**? Because training error measures *memorization*, whereas production demands **generalization** to unseen draws from the true data-generating process.
- **High Bias (Underfitting):** The model makes overly rigid simplifying assumptions (e.g., fitting a straight line to curved housing prices). Even if you change the training dataset, the model produces nearly the same overly simple curve every time—consistently wrong in the same systematic direction!
- **High Variance (Overfitting):** The model has excessive flexibility (e.g., a depth-30 unpruned Decision Tree or degree-20 polynomial), chasing random sampling noise in the training set. Retraining on a slightly different random split produces a wildly different jagged curve!
- **Real-World Example:** On **Netflix**, a global popularity baseline (*"recommend Top 10 movies to everyone"*) has **High Bias** (ignores personal taste). A hyper-complex model memorizing *"user clicked one dinosaur documentary on Tuesday at 2 AM $\implies$ recommend only dinosaurs forever"* has **High Variance** (chases idiosyncratic noise).

### 2. Mathematical Foundation & First-Principles Derivation

> [!info] Derivation: Exact Algebraic Decomposition of Expected Test MSE
> Assume the true relationship is $Y = f(\mathbf{x}) + \epsilon$, where $f(\mathbf{x})$ is the deterministic true function and $\epsilon$ is irreducible random noise with $\mathbb{E}[\epsilon] = 0$ and $\text{Var}(\epsilon) = \sigma_\epsilon^2$.
>
> Suppose we draw many independent training sets $\mathcal{D}$ of size $N$, fit estimator $\hat{f}_{\mathcal{D}}(\mathbf{x})$ on each, and let $\bar{f}(\mathbf{x}) \equiv \mathbb{E}_{\mathcal{D}}[\hat{f}_{\mathcal{D}}(\mathbf{x})]$ denote the average prediction across datasets at a fixed test point $\mathbf{x}$.
>
> We want to expand the expected squared prediction error at $\mathbf{x}$:
> $$\text{Err}(\mathbf{x}) = \mathbb{E}_{\mathcal{D}, \epsilon}\Big[\big(Y - \hat{f}_{\mathcal{D}}(\mathbf{x})\big)^2\Big]$$
>
> **Step 1:** Substitute $Y = f + \epsilon$ (dropping $(\mathbf{x})$ and subscript $\mathcal{D}$ temporarily for clean notation, writing $\hat{f} \equiv \hat{f}_{\mathcal{D}}(\mathbf{x})$):
> $$\mathbb{E}\big[(f + \epsilon - \hat{f})^2\big] = \mathbb{E}\big[(f - \hat{f})^2\big] + 2\,\mathbb{E}\big[(f - \hat{f})\epsilon\big] + \mathbb{E}[\epsilon^2]$$
> Since test noise $\epsilon$ is independent of the training set $\mathcal{D}$ (so independent of $\hat{f}$) and $\mathbb{E}[\epsilon] = 0$:
> $$2\,\mathbb{E}[(f - \hat{f})\epsilon] = 2\,\mathbb{E}[f - \hat{f}]\cdot \underbrace{\mathbb{E}[\epsilon]}_{=0} = 0, \qquad \text{and } \mathbb{E}[\epsilon^2] = \text{Var}(\epsilon) + (\mathbb{E}[\epsilon])^2 = \sigma_\epsilon^2$$
>
> **Step 2:** Now add and subtract the mean prediction $\bar{f} = \mathbb{E}[\hat{f}]$ inside $\mathbb{E}[(f - \hat{f})^2]$:
> $$\mathbb{E}\big[(f - \bar{f} + \bar{f} - \hat{f})^2\big] = \mathbb{E}\big[(f - \bar{f})^2\big] + \mathbb{E}\big[(\bar{f} - \hat{f})^2\big] + 2\,\mathbb{E}\big[(f - \bar{f})(\bar{f} - \hat{f})\big]$$
> Because $f$ and $\bar{f}$ are deterministic constants wrt $\mathcal{D}$:
> $$2\,(f - \bar{f})\,\mathbb{E}[\bar{f} - \hat{f}] = 2\,(f - \bar{f})(\bar{f} - \bar{f}) = 0$$
>
> **Final Exact Identity:**
> $$\mathbb{E}_{\mathcal{D}, \epsilon}\Big[\big(Y - \hat{f}_{\mathcal{D}}(\mathbf{x})\big)^2\Big] = \underbrace{\big(f(\mathbf{x}) - \mathbb{E}_{\mathcal{D}}[\hat{f}_{\mathcal{D}}(\mathbf{x})]\big)^2}_{\text{Bias}^2} + \underbrace{\mathbb{E}_{\mathcal{D}}\Big[\big(\hat{f}_{\mathcal{D}}(\mathbf{x}) - \mathbb{E}_{\mathcal{D}}[\hat{f}_{\mathcal{D}}(\mathbf{x})]\big)^2\Big]}_{\text{Variance}} + \underbrace{\sigma_\epsilon^2}_{\text{Irreducible Error}}$$

### 3. Worked Numerical Example

> [!example] Worked Numerical: Statistical Variance (Bessel's N-1), Shortcut Identity & Optimal Variance
> **Part A — Statistical Variance on $X = [10, 12, 14, 16, 18]$ ($N = 5$):**
> - Mean $\mu = \frac{10 + 12 + 14 + 16 + 18}{5} = \mathbf{14.0}$.
> - Sum of Squares $SS = (-4)^2 + (-2)^2 + 0^2 + 2^2 + 4^2 = 16 + 4 + 0 + 4 + 16 = \mathbf{40.0}$.
> - **Population Variance ($\div N$):** $\sigma^2 = \frac{40}{5} = \mathbf{8.00}$. *(Shortcut check: $\mathbb{E}[X^2] = \frac{100+144+196+256+324}{5} = 204 \implies 204 - 14^2 = 204 - 196 = \mathbf{8.00}$!)*
> - **Unbiased Sample Variance (Bessel $\div (N - 1)$):** $s^2 = \frac{40}{5 - 1} = \mathbf{10.00}$, Sample Std $s = \sqrt{10.00} = \mathbf{3.1623}$.
>
> **Part B — Optimal Variance Balance ($\sigma_\epsilon^2 = 1.0$) Across Model Complexities:**
> - **Constant Predictor ($\text{Var} = 0$):** $\text{Bias}^2 = 12.00,\ \text{Var} = 0.00 \implies \text{Total MSE} = \mathbf{13.00}$ *(Zero variance, terrible model!)*
> - **Too Simple Linear:** $\text{Bias}^2 = 4.00,\ \text{Var} = 0.40 \implies \text{Total MSE} = \mathbf{5.40}$
> - **Optimal Sweet Spot ($c^*$):** $\text{Bias}^2 = 0.35,\ \text{Var} = \mathbf{0.55} \implies \text{Total MSE} = \mathbf{1.90}$ *(Optimal non-zero variance!)*
> - **Overfit Degree-15 Poly:** $\text{Bias}^2 = 0.02,\ \text{Var} = 5.20 \implies \text{Total MSE} = \mathbf{6.22}$
>
> **Part C — Computing Model Bias² and Variance Across 3 Datasets**
> Suppose at test point $x_0$, the true deterministic signal is $f(x_0) = \mathbf{10.0}$, and irreducible measurement noise variance is $\sigma_\epsilon^2 = \mathbf{1.0}$.
> We train a model on 3 independent random training subsets and get predictions at $x_0$:
> - **Model A (Simple Linear):** $\hat{f}_1 = 7.0,\ \hat{f}_2 = 7.2,\ \hat{f}_3 = 6.8$
>   - Mean prediction: $\bar{f}_A = \frac{7.0 + 7.2 + 6.8}{3} = \mathbf{7.0}$
>   - $\text{Bias}^2 = (10.0 - 7.0)^2 = \mathbf{9.00}$ (huge systematic under-prediction!)
>   - $\text{Variance} = \frac{(7.0-7.0)^2 + (7.2-7.0)^2 + (6.8-7.0)^2}{3} = \frac{0 + 0.04 + 0.04}{3} = \mathbf{0.0267}$
>   - **Total Expected Error** $= 9.00 + 0.0267 + 1.0 = \mathbf{10.0267}$ *(High Bias / Underfitting!)*
>
> - **Model B (Unregularized Deep Tree):** $\hat{f}_1 = 14.0,\ \hat{f}_2 = 6.0,\ \hat{f}_3 = 10.0$
>   - Mean prediction: $\bar{f}_B = \frac{14.0 + 6.0 + 10.0}{3} = \mathbf{10.0}$
>   - $\text{Bias}^2 = (10.0 - 10.0)^2 = \mathbf{0.00}$ (unbiased on average!)
>   - $\text{Variance} = \frac{16 + 16 + 0}{3} = \mathbf{10.6667}$ (wild instability!)
>   - **Total Expected Error** $= 0.00 + 10.6667 + 1.0 = \mathbf{11.6667}$ *(High Variance / Overfitting!)*

### 4. Visuals: Bias-Variance U-Curve Plot & Diagnostic Loop Mermaid Flowchart

#### Visual Plot: Classical Bias-Variance Error Trade-Off vs. Complexity

![Classical Bias-Variance Trade-Off & Generalization Regimes](assets/bias_variance_tradeoff.png)

#### Required Mermaid Flowchart: The Staff Engineer Bias-Variance Diagnostic Loop

```mermaid
flowchart TD
    Train["Train Model and Measure Train Error vs. Validation Error"] --> C1{"Is Train Error unacceptably HIGH (above human/baseline floor)?"}
    C1 -->|"Yes: Model fails even on training data"| HB["Diagnosis: HIGH BIAS (Underfitting)"]
    HB --> FixHB["Remedies: Increase model capacity (trees/depth/poly), Engineer richer domain features, Reduce regularization lambda, Train longer"]
    FixHB --> Train

    C1 -->|"No: Train Error is low"| C2{"Is Validation Error >> Train Error (large generalization gap)?"}
    C2 -->|"Yes: Memorized training noise"| HV["Diagnosis: HIGH VARIANCE (Overfitting)"]
    HV --> FixHV["Remedies: Collect more training data, Add Regularization (L1/L2), Prune/limit depth, Bagging (Random Forest), Feature Selection"]
    FixHV --> Train

    C2 -->|"No: Both Train and Val errors are low and close"| Ready["Diagnosis: Well-Generalized -> Evaluate Once on Locked Test Set"]
```

### 5. Python Code (Scratch NumPy + Scikit-Learn) & Line-by-Line Walkthrough

```python
import numpy as np
from sklearn.model_selection import learning_curve
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import Ridge

# True nonlinear function y = sin(1.5 * pi * x) + noise
rng = np.random.default_rng(7)
def true_fn(x: np.ndarray) -> np.ndarray:
    return np.sin(1.5 * np.pi * x)

# ============================================================
# A. FROM-SCRATCH NUMPY: Measure Bias^2 & Variance Across Degrees
# ============================================================
x_eval = np.linspace(0.0, 1.0, 50)
y_true_clean = true_fn(x_eval)

def fit_poly_ols(x_tr: np.ndarray, y_tr: np.ndarray, deg: int, ridge_eps: float = 1e-8) -> np.ndarray:
    # Build Vandermonde design matrix Phi: shape (N, deg + 1)
    Phi = np.vstack([x_tr ** d for d in range(deg + 1)]).T
    # Solve stabilized Normal Equation: (Phi^T Phi + eps*I) w = Phi^T y
    reg = ridge_eps * np.eye(deg + 1)
    return np.linalg.solve(Phi.T @ Phi + reg, Phi.T @ y_tr)

def eval_poly(x: np.ndarray, w: np.ndarray) -> np.ndarray:
    Phi = np.vstack([x ** d for d in range(len(w))]).T
    return Phi @ w

for degree in (1, 4, 15):
    preds_across_datasets = []
    for _ in range(100):  # 100 independent training draws of size N=25
        x_tr = rng.uniform(0.0, 1.0, size=25)
        y_tr = true_fn(x_tr) + rng.normal(0.0, 0.2, size=25)
        w = fit_poly_ols(x_tr, y_tr, degree)
        preds_across_datasets.append(eval_poly(x_eval, w))

    P = np.array(preds_across_datasets)                  # Shape: (100, 50)
    mean_pred = P.mean(axis=0)                           # E_D[f_hat(x)]: (50,)
    bias_sq = np.mean((y_true_clean - mean_pred) ** 2)
    variance = np.mean(np.var(P, axis=0))
    print(f"Degree {degree:2d} | Bias^2: {bias_sq:.4f} | Variance: {variance:.4f} | Bias^2+Var: {bias_sq+variance:.4f}")

# ============================================================
# B. PRODUCTION SCIKIT-LEARN: Learning Curves Diagnostic
# ============================================================
X_all = rng.uniform(0.0, 1.0, size=(300, 1))
y_all = true_fn(X_all[:, 0]) + rng.normal(0.0, 0.2, size=300)

pipe = make_pipeline(PolynomialFeatures(degree=4), Ridge(alpha=1e-3))
train_sizes, train_scores, val_scores = learning_curve(
    pipe, X_all, y_all, cv=5, scoring="neg_mean_squared_error", train_sizes=np.linspace(0.2, 1.0, 5)
)
print("Learning Curve Val RMSE across sizes:", np.sqrt(-val_scores.mean(axis=1)).round(4))
```

#### Line-by-Line Walkthrough
- **`Phi = np.vstack([x_tr ** d for d in range(deg + 1)]).T`**: Constructs the polynomial basis matrix $[1, x, x^2, \dots, x^{\text{deg}}]$ of shape `(N, deg + 1)` without calling `PolynomialFeatures`.
- **`np.linalg.solve(Phi.T @ Phi + reg, Phi.T @ y_tr)`**: Solves linear system $\mathbf{A}\mathbf{w} = \mathbf{b}$ directly using LU decomposition rather than computing explicit `np.linalg.inv(...)`, which is faster and far more numerically accurate; tiny `ridge_eps = 1e-8` prevents singular-matrix crashes for `degree = 15` on only `25` points!
- **`P = np.array(preds_across_datasets)` `(100, 50)`**: Simulates the exact theoretical expectation $\mathbb{E}_{\mathcal{D}}$ across 100 random datasets! At `degree=1` (line fitting sine wave), `Bias^2` is huge and `Variance` is tiny; at `degree=15`, `Bias^2` shrinks while `Variance` explodes wildly; `degree=4` nails the sweet spot!
- **`learning_curve(..., scoring="neg_mean_squared_error")`**: Scikit-learn convention maximizes all scorers, so loss metrics are negated (`neg_mean_squared_error`); flipping the sign `-val_scores` and taking `np.sqrt(...)` recovers exact RMSE.

### 6. Shortcomings, Assumptions & When to Use

> [!warning] Shortcomings: Modern Caveats on the Classical U-Curve
> - **Double Descent (Belkin et al., 2019):** The classical U-curve assumes complexity stops near the **interpolation threshold** ($P \approx N$, where variance spikes wildly because the model barely interpolates noisy training data!). In modern heavily overparameterized regimes ($P \gg N$, e.g., huge random forests or deep neural nets with implicit minimum-norm bias), test error drops a *second time* past $P > N$!
> - **More Data Does NOT Fix High Bias:** Beginners blindly request *"more training rows"* when a linear model underfits non-linear data. Collecting 10M more rows simply makes the straight line slightly more confident in being equally wrong!

### 7. FAANG / MANGO Interview POV (Section 1.2)

> [!quote] Interview Gold — Q1 (Fundamentals / Meta):
> **Q: You doubled your training dataset from 100k to 200k rows, yet your validation RMSE barely moved (stuck at 12.4) and training RMSE is 12.1. What happened and what are your next 3 moves?**
> **Ideal Senior Answer:** Because train RMSE (`12.1`) and validation RMSE (`12.4`) have almost zero gap and both are high, the model is suffering from **High Bias (Underfitting)**, NOT High Variance! Adding more rows to an underfitting model does not fix high bias. My next 3 moves: (1) upgrade from a linear/shallow model to a higher-capacity non-linear learner (`XGBoost` / deeper trees / neural net), (2) engineer richer interaction and domain features, and (3) relax overly aggressive regularization ($\lambda$) if present.

> [!quote] Interview Gold — Q2 (Ensemble Theory / Amazon):
> **Q: Map Bagging (Random Forest) and Boosting (XGBoost) cleanly onto the Bias-Variance decomposition.**
> **Ideal Senior Answer:** **Bagging** starts with low-bias, high-variance base learners (deep unpruned Decision Trees) and averages $B$ bootstrapped trees trained on random subsets. Averaging uncorrelated estimators leaves Bias unchanged while shrinking Variance by $\frac{1+\rho(B-1)}{B} \to \rho \sigma^2$ (where feature subsampling shrinks pairwise tree correlation $\rho$!). **Boosting** starts with high-bias, low-variance weak learners (shallow trees, `max_depth=3–6`) and trains sequentially on negative loss gradients, systematically driving **Bias** down step by step (while risking Variance/overfitting if learning rate or `n_estimators` is too large).

> [!quote] Interview Gold — Q3 (Theory / Google):
> **Q: Can an unbiased estimator ($\text{Bias} = 0$) ever perform worse in test MSE than a biased estimator?**
> **Ideal Senior Answer:** Yes—**almost always in finite noisy or high-dimensional data!** By Gauss-Markov, OLS is the Best *Linear Unbiased* Estimator (BLUE), yet **Ridge Regression** intentionally injects slight **Bias** ($\lambda \mathbf{w}$) in exchange for a massive drop in **Variance**, strictly beating OLS in total MSE (proved by James-Stein & Hoerl-Kennard theorems, especially under collinearity!).

> [!quote] Interview Gold — Q4 (Statistics & Coding / Amazon & Meta):
> **Q: Why does Sample Variance divide by $N - 1$ instead of $N$, and what subtle bug happens between `np.var(x)` and `df['col'].var()` in Python?**
> **Ideal Senior Answer:** Computing deviations around the **sample mean** $\bar{x}$ (rather than the true unknown $\mu$) guarantees $\sum (x_i - \bar{x})^2 \le \sum (x_i - \mu)^2$ because $\bar{x}$ is the exact least-squares minimizer for that specific sample—consuming 1 degree of freedom and underestimating true variance by factor $\frac{N-1}{N}$. **Bessel's Correction** divides by $N - 1$ so $\mathbb{E}[s^2] = \sigma^2$. In Python, **`np.var(x)` defaults to `ddof=0` ($\div N$)** whereas **`pandas` `.var()` defaults to `ddof=1` ($\div (N-1)$)**—mixing them up on small $N$ or custom A/B significance t-tests silently corrupts confidence intervals!

> [!quote] Interview Gold — Q5 (Theoretical ML / Google DeepMind):
> **Q: Is the optimal model variance zero? Explain Optimal Variance using the Bias-Variance calculus condition and the Cramér–Rao Lower Bound.**
> **Ideal Senior Answer:** No—a zero-variance estimator simply outputs a constant ignoring the input ($\text{Bias}^2 \to \infty$). In finite data of size $N$, **Optimal Variance** is positive and occurs at the complexity $c^*$ where marginal Bias$^2$ savings equal marginal Variance cost ($-\frac{\partial \text{Bias}^2}{\partial c} = \frac{\partial \text{Variance}}{\partial c}$), e.g., scaling as $O(\frac{d_{\text{eff}}\sigma_\epsilon^2}{N})$. Furthermore, while the **Cramér–Rao Lower Bound** caps the lowest possible variance ($\ge 1/\mathcal{I}(\theta)$) achievable by any *unbiased* estimator, regularized ML intentionally leaves the unbiased class so combined $\text{Bias}^2 + \text{Variance}$ beats the Cramér–Rao MVUE!

---

## 1.3 Regression Evaluation Metrics (`[[MAE]]`, `[[MSE]]`, `[[RMSE]]`, `[[R-Squared]]`, Adjusted $R^2$, `MAPE`)

### 1. Core Intuition & Real-World Examples
Every regression metric implies a different penalty curve over prediction errors $e_i = \hat{y}_i - y_i$ and a different optimal point summary of $P(Y \mid X)$:
- **MSE / RMSE:** Punishes large mistakes **quadratically**—missing an ETA by 20 minutes costs $100\times$ more than missing by 2 minutes! Used when rare catastrophic misses destroy trust (**Autonomous braking distance, SLA latency bounds, Power-grid load forecasting**).
- **MAE:** Linear penalty—all errors weighted equally. **Robust to outliers** (**Real estate prices where 1 billionaire mansion shouldn't distort predictions for regular apartments**).
- **MAPE:** Scale-free percentage error (**Retail inventory forecasting across $2 toothbrushes and $2,000 TVs simultaneously**).
- **$R^2$ & Adjusted $R^2$:** Dimensionless goodness-of-fit relative to simply guessing the mean $\bar{y}$.

### 2. Mathematical Foundation & First-Principles Derivations

> [!info] Derivation: Where MSE & MAE Come From (Maximum Likelihood Estimation!)
> 1. **MSE Derived from Gaussian MLE (Predicting the Conditional Mean):**
>    Assume targets equal prediction plus Gaussian noise $y_i \sim \mathcal{N}(\hat{y}_i, \sigma^2)$:
>    $$\log \mathcal{L} = \sum_{i=1}^n \log\left(\frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{(y_i - \hat{y}_i)^2}{2\sigma^2}\right)\right) = -\frac{n}{2}\log(2\pi\sigma^2) - \frac{1}{2\sigma^2}\sum_{i=1}^n (y_i - \hat{y}_i)^2$$
>    Maximizing log-likelihood $\equiv$ minimizing **MSE**: $\text{MSE} = \frac{1}{n}\sum_{i=1}^n (y_i - \hat{y}_i)^2$, and $\text{RMSE} = \sqrt{\text{MSE}}$ restores the original units of $y$!
>    *Setting $\frac{\partial}{\partial c}\sum (y_i - c)^2 = 0 \implies c^* = \frac{1}{n}\sum y_i = \text{Mean}(y)$.*
>
> 2. **MAE Derived from Laplace MLE (Predicting the Conditional Median):**
>    Assume heavy-tailed Laplace noise $y_i \sim \text{Laplace}(\hat{y}_i, b) = \frac{1}{2b}\exp\left(-\frac{\lvert y_i - \hat{y}_i \rvert}{b}\right)$:
>    Maximizing $\log \mathcal{L}$ $\equiv$ minimizing **MAE**: $\text{MAE} = \frac{1}{n}\sum_{i=1}^n \lvert y_i - \hat{y}_i \rvert$.
>    *Setting subgradient $\frac{\partial}{\partial c}\sum \lvert y_i - c \rvert = \sum \text{sign}(c - y_i) = 0 \implies$ equal count of points above and below $c^* \implies c^* = \text{Median}(y)$!*
>
> 3. **$R^2$ (Coefficient of Determination) & Adjusted $R^2$:**
>    $$R^2 = 1 - \frac{SS_{\text{res}}}{SS_{\text{tot}}} = 1 - \frac{\sum_{i=1}^n (y_i - \hat{y}_i)^2}{\sum_{i=1}^n (y_i - \bar{y})^2}$$
>    *Why $R^2$ cheats with extra noise features:* Adding any useless feature column $x_{p+1}$ strictly cannot increase training $SS_{\text{res}}$ (OLS can just set $w_{p+1} = 0$, or exploit random noise correlation to drop $SS_{\text{res}}$ slightly!), so training $R^2$ **monotonically increases**!
>    **Adjusted $R^2$** divides sums of squares by their respective **Degrees of Freedom** ($n - p - 1$ for residuals, $n - 1$ for total):
>    $$R^2_{\text{adj}} = 1 - \frac{SS_{\text{res}} / (n - p - 1)}{SS_{\text{tot}} / (n - 1)} = 1 - (1 - R^2)\frac{n - 1}{n - p - 1}$$
>    Unless the new feature drops $SS_{\text{res}}$ enough to beat the $(n - p - 1)$ penalty, **$R^2_{\text{adj}}$ drops**!
>
> 4. **MAPE (Mean Absolute Percentage Error):**
>    $$\text{MAPE} = \frac{100\%}{n} \sum_{i=1}^n \left\lvert \frac{y_i - \hat{y}_i}{y_i} \right\rvert$$

### 3. Worked Numerical Example

> [!example] Worked Numerical: Computing All 6 Regression Metrics by Hand
> Given $n = 4$ samples with $p = 2$ features:
> $y = [10, 12, 15, 20]$, $\hat{y} = [11, 11, 14, 26]$ (notice sample 4 has a $+6$ outlier error!).
> - Errors $(\hat{y}_i - y_i)$: $[+1, -1, -1, +6]$
> - Absolute errors: $[1, 1, 1, 6]$ $\implies$ **$\text{MAE} = \frac{1 + 1 + 1 + 6}{4} = \mathbf{2.25}$**
> - Squared errors: $[1, 1, 1, 36]$ $\implies$ **$\text{MSE} = \frac{1 + 1 + 1 + 36}{4} = \mathbf{9.75}$**, **$\text{RMSE} = \sqrt{9.75} \approx \mathbf{3.1225}$**
>   *(Notice how RMSE `3.12` jumps 39% above MAE `2.25` solely because of that single `+6` outlier!)*
> - Mean target: $\bar{y} = \frac{10 + 12 + 15 + 20}{4} = 14.25$.
>   $SS_{\text{res}} = 39.00$.
>   $SS_{\text{tot}} = (10-14.25)^2 + (12-14.25)^2 + (15-14.25)^2 + (20-14.25)^2 = 18.0625 + 5.0625 + 0.5625 + 33.0625 = 56.75$.
> - **$R^2 = 1 - \frac{39.00}{56.75} = \mathbf{0.3128}$**
> - **$\text{Adjusted } R^2\ (p=2) = 1 - (1 - 0.3128)\frac{4 - 1}{4 - 2 - 1} = 1 - 0.6872 \times 3 = \mathbf{-1.0617}$** *(severely penalized because $n=4$ with $p=2$ leaves only 1 residual degree of freedom!)*
> - **$\text{MAPE} = \frac{100\%}{4}\left(\frac{1}{10} + \frac{1}{12} + \frac{1}{15} + \frac{6}{20}\right) = 25\% \times (0.10 + 0.0833 + 0.0667 + 0.30) = \mathbf{13.75\%}$**

### 4. Visuals: MSE vs. MAE vs. Huber Loss Curve & Regression Metric Selector

![Regression Loss Geometry: MSE vs. MAE vs. Huber](assets/loss_curves_mse_mae_huber.png)

```mermaid
flowchart TD
    R["Choose Regression Metric"] --> Q1{"Are extreme outliers real errors you MUST heavily penalize?"}
    Q1 -->|"Yes (SLA latency, structural loads)"| RMSE["RMSE / MSE"]
    Q1 -->|"No (noisy sensors, luxury mansions)"| Q2{"Need scale-free % across disparate magnitudes?"}
    Q2 -->|"Yes and targets strictly > 0"| MAPE["WMAPE / sMAPE (avoid raw MAPE near 0)"]
    Q2 -->|"No, native units preferred"| MAE["MAE (predicts median) or Huber Loss for training"]
    R --> Q3{"Comparing models with different feature counts p on train?"}
    Q3 -->|"Yes"| AdjR2["Adjusted R^2 (plus CV RMSE)"]
```

### 5. Python Code (Scratch NumPy + Scikit-Learn) & Line-by-Line Walkthrough

```python
import numpy as np
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score, mean_absolute_percentage_error

y_true = np.array([10.0, 12.0, 15.0, 20.0])
y_pred = np.array([11.0, 11.0, 14.0, 26.0])
p_features = 2

# ============================================================
# A. FROM-SCRATCH NUMPY
# ============================================================
errors = y_pred - y_true
mae_np = np.mean(np.abs(errors))
mse_np = np.mean(errors ** 2)
rmse_np = np.sqrt(mse_np)

ss_res = np.sum((y_true - y_pred) ** 2)
ss_tot = np.sum((y_true - np.mean(y_true)) ** 2)
r2_np = 1.0 - (ss_res / ss_tot)
n = len(y_true)
adj_r2_np = 1.0 - (1.0 - r2_np) * (n - 1) / (n - p_features - 1)
mape_np = np.mean(np.abs(errors) / np.maximum(np.abs(y_true), 1e-8)) * 100.0

print(f"NumPy -> MAE={mae_np:.4f}, RMSE={rmse_np:.4f}, R2={r2_np:.4f}, Adj_R2={adj_r2_np:.4f}, MAPE={mape_np:.2f}%")

# ============================================================
# B. PRODUCTION SCIKIT-LEARN
# ============================================================
mae_sk = mean_absolute_error(y_true, y_pred)
mse_sk = mean_squared_error(y_true, y_pred)
rmse_sk = np.sqrt(mse_sk)  # Note: root_mean_squared_error() also added in sklearn 1.4+
r2_sk = r2_score(y_true, y_pred)
mape_sk = mean_absolute_percentage_error(y_true, y_pred) * 100.0
assert np.allclose([mae_np, rmse_np, r2_np, mape_np], [mae_sk, rmse_sk, r2_sk, mape_sk])
print("All NumPy regression metrics match scikit-learn identically!")
```

#### Line-by-Line Walkthrough
- **`np.mean(errors ** 2)` & `np.sqrt(mse_np)`**: Vectorized O(N) elementwise squaring and square root; `RMSE >= MAE` always holds by Cauchy–Schwarz / Jensen's inequality (and `RMSE - MAE` grows large whenever error variance/outliers spike!).
- **`1.0 - (ss_res / ss_tot)`**: On an unseen test set, if your model predicts worse than simply guessing $\bar{y}_{\text{test}}$, `ss_res > ss_tot` and **$R^2$ becomes negative!**
- **`np.maximum(np.abs(y_true), 1e-8)`**: Guards against ZeroDivisionError if any ground-truth sample equals `0.0` (note: `sklearn`'s `mean_absolute_percentage_error` clamps denominator with `np.finfo(float).eps`, which can skyrocket MAPE to $10^{16}$ if $y_i = 0$!).

### 6. Shortcomings, Assumptions & When to Use

> [!warning] Shortcomings: Regression Metric Traps
> - **MSE / RMSE:** One extreme garbage label or sensor spike dominates the gradient and metric completely.
> - **MAE:** Non-differentiable corner at $0$ (constant gradient $\pm 1$ regardless of distance from 0, slowing convergence near minima unless LR decays or **Huber Loss** smooths the region $|e| \le \delta$).
> - **MAPE Fatal Asymmetry & Zero Explosion:** (1) Explodes to $\infty$ when $y_i = 0$ (e.g., zero daily item sales!), (2) **Asymmetric Bias:** if $y=100$, predicting $\hat{y}=50$ gives $50\%$ MAPE while predicting $\hat{y}=200$ gives $100\%$ MAPE—penalizing over-prediction far harder than under-prediction and biasing models to systematically **under-forecast**! Use **WMAPE** ($\frac{\sum |y_i - \hat{y}_i|}{\sum |y_i|}$) or **sMAPE** instead!

### 7. FAANG / MANGO Interview POV (Section 1.3)

> [!quote] Interview Gold — Q1 (Demand Forecasting / Amazon):
> **Q: Why does training a retail demand forecaster on MAPE systematically cause out-of-stock under-forecasting, and what metric fixes it?**
> **Ideal Senior Answer:** Look at $\lvert \frac{\hat{y} - y}{y} \rvert$: when true demand $y = 10$, predicting $5$ incurs $50\%$ error whereas predicting $20$ incurs $100\%$ error; worse, whenever actual demand is $0$ or $1$, any small positive prediction produces a massive percentage penalty. Minimizing MAPE incentivizes the model to predict near the harmonic/weighted-low end of the conditional distribution, **causing chronic under-forecasting and stockouts**. Production forecasting uses **WMAPE** ($\frac{\sum \lvert y_i - \hat{y}_i \rvert}{\sum \lvert y_i \rvert}$, weighting high-volume items fairly and avoiding $y_i=0$ explosions) or **Quantile / Pinball Loss** aligned to stockout vs. holding cost margins!

> [!quote] Interview Gold — Q2 (Theory / Google):
> **Q: Can $R^2$ ever be negative? Explain intuitively what $R^2 < 0$ means.**
> **Ideal Senior Answer:** Yes! While OLS with an intercept guarantees $R^2 \in [0, 1]$ *on the training set* (because the constant $\bar{y}_{\text{train}}$ is inside the model's hypothesis space), on an **unseen validation/test set**, or with regularization/tree models, $R^2 = 1 - \frac{SS_{\text{res}}}{SS_{\text{tot}}}$ has no lower bound. $R^2 < 0$ simply means $SS_{\text{res}} > SS_{\text{tot}}$: your model's predictions have higher squared error than a dumb horizontal line predicting the test mean $\bar{y}_{\text{test}}$!

> [!quote] Interview Gold — Q3 (Product ML / Uber):
> **Q: For Uber pickup ETA prediction, when does a model optimized for RMSE hurt user experience compared to MAE or Quantile Loss?**
> **Ideal Senior Answer:** RMSE targets the **conditional mean**, which gets pulled right by rare severe traffic accidents; MAE targets the **conditional median** (50th percentile—meaning half of all rides arrive later than shown!). In ETA UI, arriving 3 minutes late angers riders far more than arriving 3 minutes early—an **asymmetric cost**! Therefore, production ETA models often evaluate RMSE/MAE offline while predicting **Pinball / Quantile Loss** (e.g., $\tau = 0.70$ or asymmetric Huber) so displayed ETAs align with on-time reliability targets.


---

## 1.4 Classification Evaluation Metrics (`[[Confusion Matrix]]`, Precision, Recall, $F_\beta$, [[ROC-AUC]], [[PR-AUC]], [[Log Loss]])

### 1. Core Intuition & Real-World Examples
In classification, predicted probabilities $\hat{p}_i = P(y_i = 1 \mid \mathbf{x}_i) \in [0, 1]$ must be evaluated both **before thresholding** (ranking & calibration via `ROC-AUC`, `PR-AUC`, `Log Loss`) and **after thresholding** ($\hat{y}_i = \mathbb{I}(\hat{p}_i \ge \tau)$ via Confusion Matrix metrics):
- **Fraud Detection (Stripe / PayPal):** Positive class (fraud) is `< 0.5%`. Missing fraud (`FN`) loses direct cash; falsely blocking a real VIP user (`FP`) causes churn. Needs **[[PR-AUC]]** + calibrated **[[Log Loss]]** + cost-weighted **$F_\beta$** threshold tuning.
- **Cancer / Anomaly Screening:** False Negatives can kill a patient $\implies$ optimize **[[Recall]]** (or **$F_2$**) at tolerable false-alarm capacity.
- **Spam Filter / Legal Hold:** Marking an executive job offer as spam (`FP`) is catastrophic $\implies$ demand ultra-high **[[Precision]]** (or **$F_{0.5}$**).

### 2. Mathematical Foundation & First-Principles Derivations

1. **The [[Confusion Matrix]] & Threshold Metrics ($\hat{y} = \mathbb{I}(\hat{p} \ge \tau)$):**
   - **Accuracy** $= \frac{TP + TN}{TP + TN + FP + FN}$ *(fails under imbalance!)*
   - **[[Precision]] (PPV)** $= \frac{TP}{TP + FP}$ (*"When the model alarms Positive, how often is it right?"*)
   - **[[Recall]] (Sensitivity / TPR)** $= \frac{TP}{TP + FN}$ (*"Out of all true Positives, what fraction did we catch?"*)
   - **Specificity (TNR)** $= \frac{TN}{TN + FP}$ (*"Out of all true Negatives, what fraction stayed cleared?"*) and **FPR** $= 1 - \text{Specificity} = \frac{FP}{TN + FP}$.

2. **Why $F_1$ and $F_\beta$ Use the Harmonic Mean (Derivation):**

> [!info] Derivation: Harmonic Mean Penalty & $F_\beta$ Cost Weighting
> Why don't we average Precision $P$ and Recall $R$ with the arithmetic mean $\frac{P + R}{2}$?
> Suppose a trivial model predicts **every single point Positive** on a 1% fraud dataset: $R = 1.00, P = 0.01$.
> - Arithmetic mean: $\frac{1.00 + 0.01}{2} = \mathbf{0.505}$ *(looks half decent for a completely broken model!)*.
> - **Harmonic mean** is the reciprocal of the arithmetic mean of reciprocals:
>   $$F_1 = \frac{2}{\frac{1}{P} + \frac{1}{R}} = \frac{2PR}{P + R} = \frac{2(0.01)(1.0)}{1.01} = \mathbf{0.0198}$$
> The harmonic mean is pulled aggressively toward the **smaller** of $P$ and $R$, making it impossible to cheat!
>
> Generalizing with $\beta > 0$ so **Recall is weighted $\beta^2$ times as heavily as Precision** in the weighted harmonic denominator $\frac{1}{1+\beta^2}\left(\frac{1}{P} + \frac{\beta^2}{R}\right)$:
> $$F_\beta = \frac{1 + \beta^2}{\frac{1}{P} + \frac{\beta^2}{R}} = \frac{(1 + \beta^2) \cdot P \cdot R}{\beta^2 \cdot P + R}$$
> - $\beta = 2 \implies F_2$ (**Recall matters $4\times$ more** in denominator—screening/safety).
> - $\beta = 0.5 \implies F_{0.5}$ (**Precision matters $4\times$ more**—spam/auto-banning).

3. **[[Log Loss]] (Binary Cross-Entropy) Derived from Bernoulli MLE:**
   Assume $y_i \in \{0, 1\}$ is drawn from $\text{Bernoulli}(\hat{p}_i)$: $P(y_i \mid \hat{p}_i) = \hat{p}_i^{y_i}(1 - \hat{p}_i)^{1 - y_i}$.
   Taking the negative average log-likelihood across $N$ i.i.d. samples yields **Log Loss**:
   $$\text{LogLoss} = -\frac{1}{N} \sum_{i=1}^N \Big[y_i \log(\hat{p}_i) + (1 - y_i)\log(1 - \hat{p}_i)\Big]$$
   *Crucial insight:* Unlike Accuracy/F1/ROC-AUC, Log Loss is a **strictly proper scoring rule**—it attains its minimum *only* when $\hat{p}_i$ equals the true conditional probability $P(Y=1 \mid \mathbf{x}_i)$, evaluating **calibration** as well as ranking!

4. **[[ROC-AUC]] vs. [[PR-AUC]] (And the Imbalance Trap):**
   - **ROC Curve:** Plots $\text{TPR}$ (Recall) on y-axis vs. $\text{FPR} = \frac{FP}{FP + TN}$ on x-axis across all thresholds $\tau \in [0, 1]$.
     - **Probabilistic Interpretation (Mann–Whitney U Statistic):**
       $$\text{ROC-AUC} = P\big(\hat{p}(\mathbf{x}^+) > \hat{p}(\mathbf{x}^-)\big)$$
       *(The exact probability that a randomly chosen true positive gets scored higher than a randomly chosen true negative! Random guessing $= 0.5$).*
   - **PR Curve (Precision vs. Recall):** Plots $\text{Precision} = \frac{TP}{TP + FP}$ vs. $\text{Recall} = \frac{TP}{TP + FN}$ across all thresholds $\tau$. *(Random baseline Precision $=$ positive base rate $\pi = \frac{P}{P+N}$).*
   - **Why ROC-AUC Lies on Severe Imbalance:** Look at $\text{FPR} = \frac{FP}{FP + TN}$ vs. $\text{Precision} = \frac{TP}{TP + FP}$! When negatives $TN \approx 999,000$ dwarf positives $TP \approx 1,000$ (`0.1%` fraud): generating **10,000 false alarms** (`FP = 10,000`) barely budges $\text{FPR} = \frac{10,000}{999,000} \approx \mathbf{1.0\%}$ (keeping ROC-AUC $> 0.96$!), whereas $\text{Precision} = \frac{950}{950 + 10,000} = \mathbf{8.7\%}$ immediately exposes on **PR-AUC** that 91% of your fraud alerts are false alarms!

### 3. Worked Numerical Example

> [!example] Worked Numerical: Full Evaluation of a 10-Sample Imbalanced Classifier
> Suppose we evaluate 10 transactions (`3` frauds, `7` legitimate) with predicted probabilities $\hat{p}$ sorted descending:
> - `y_true = [1,    1,    0,    0,    1,    0,    0,    0,    0,    0]`
> - `p_hat  = [0.92, 0.78, 0.65, 0.55, 0.40, 0.30, 0.20, 0.15, 0.10, 0.05]`
>
> **A. Threshold Metrics at $\tau = 0.50$ ($\hat{y} = [1, 1, 1, 1, 0, 0, 0, 0, 0, 0]$):**
> - $TP = 2,\ FP = 2,\ FN = 1,\ TN = 5$.
> - **Accuracy** $= \frac{2 + 5}{10} = \mathbf{0.7000}$
> - **Precision** $= \frac{2}{2 + 2} = \mathbf{0.5000}$
> - **Recall (TPR)** $= \frac{2}{2 + 1} = \mathbf{0.6667}$
> - **Specificity (TNR)** $= \frac{5}{5 + 2} = \mathbf{0.7143}$ ($\text{FPR} = 1 - 0.7143 = 0.2857$)
> - **$F_1$** $= \frac{2(0.5)(0.6667)}{0.5 + 0.6667} = \mathbf{0.5714}$, **$F_2$** $= \frac{5(0.5)(0.6667)}{4(0.5) + 0.6667} = \mathbf{0.6250}$
>
> **B. Probability & Ranking Metrics (Threshold-Independent):**
> - **Log Loss** $= -\frac{1}{10}\big[\ln(0.92) + \ln(0.78) + \ln(0.35) + \ln(0.45) + \ln(0.40) + \ln(0.70) + \ln(0.80) + \ln(0.85) + \ln(0.90) + \ln(0.95)\big] = \mathbf{0.3995}$
> - **ROC-AUC (Pairwise Concordance over $3 \times 7 = 21$ Pos-Neg pairs):**
>   - Positive `0.92` beats all `7` negatives ($7$).
>   - Positive `0.78` beats all `7` negatives ($7$).
>   - Positive `0.40` beats `5` negatives (`0.30..0.05`), loses to `0.65, 0.55` ($5$).
>   - $\text{ROC-AUC} = \frac{7 + 7 + 5}{21} = \frac{19}{21} = \mathbf{0.9048}$!
> - **PR-AUC (Average Precision across positive ranks `1, 2, 5`):**
>   - At rank 1 (`0.92`): $\text{Prec}@1 = 1/1 = 1.0$.
>   - At rank 2 (`0.78`): $\text{Prec}@2 = 2/2 = 1.0$.
>   - At rank 5 (`0.40`): $\text{Prec}@5 = 3/5 = 0.6$.
>   - $\text{AP} = \frac{1.0 + 1.0 + 0.6}{3} = \mathbf{0.8667}$.

### 4. Visuals: ROC vs. PR Curves & Classification Metric Selector Mermaid

![ROC Curve vs. Precision-Recall Curve on Imbalanced Data](assets/roc_vs_pr_imbalanced.png)

```mermaid
flowchart TD
    Clf["Evaluate Binary Classifier"] --> Q1{"Are predicted probabilities used directly (e.g., Ads eCPM = pClick * bid)?"}
    Q1 -->|"Yes"| Cal["Log Loss + Brier Score + Calibration Curve"]
    Q1 -->|"No, ranking/threshold decision"| Q2{"Is positive class rare (< 5-10%)?"}
    Q2 -->|"Yes (Fraud, Churn, Safety)"| PR["PR-AUC + Precision@K + F_beta at cost-optimal threshold"]
    Q2 -->|"No (Balanced classes)"| ROC["ROC-AUC + Accuracy / F1"]
```

### 5. Python Code (Scratch NumPy + Scikit-Learn) & Line-by-Line Walkthrough

```python
import numpy as np
from sklearn.metrics import (
    confusion_matrix, accuracy_score, precision_score, recall_score,
    f1_score, fbeta_score, log_loss, roc_auc_score, average_precision_score
)

y_true = np.array([1, 1, 0, 0, 1, 0, 0, 0, 0, 0])
p_hat  = np.array([0.92, 0.78, 0.65, 0.55, 0.40, 0.30, 0.20, 0.15, 0.10, 0.05])
tau = 0.50

# ============================================================
# A. FROM-SCRATCH NUMPY METRICS
# ============================================================
y_pred = (p_hat >= tau).astype(int)
tp = np.sum((y_true == 1) & (y_pred == 1))
fp = np.sum((y_true == 0) & (y_pred == 1))
fn = np.sum((y_true == 1) & (y_pred == 0))
tn = np.sum((y_true == 0) & (y_pred == 0))

acc = (tp + tn) / len(y_true)
prec = tp / max(1, tp + fp)
rec = tp / max(1, tp + fn)
f1 = 2 * prec * rec / max(1e-12, prec + rec)
beta = 2.0
f2 = (1 + beta**2) * prec * rec / max(1e-12, (beta**2) * prec + rec)

# Numerically clipped Log Loss
eps = 1e-15
p_clip = np.clip(p_hat, eps, 1.0 - eps)
logloss_np = -np.mean(y_true * np.log(p_clip) + (1 - y_true) * np.log(1 - p_clip))

# Exact ROC-AUC via pairwise concordance (Mann-Whitney U)
pos_p = p_hat[y_true == 1][:, None]                  # (N_pos, 1)
neg_p = p_hat[y_true == 0][None, :]                  # (1, N_neg)
roc_auc_np = np.mean((pos_p > neg_p) + 0.5 * (pos_p == neg_p))

# Exact Average Precision (PR-AUC step integral)
order = np.argsort(-p_hat)                           # Sort probabilities descending
y_sorted = y_true[order]
cum_tp = np.cumsum(y_sorted)
precisions_at_ranks = cum_tp / (np.arange(len(y_sorted)) + 1)
ap_np = np.sum(precisions_at_ranks * y_sorted) / np.sum(y_true)

print(f"NumPy -> Acc={acc:.4f}, Prec={prec:.4f}, Rec={rec:.4f}, F1={f1:.4f}, F2={f2:.4f}, LogLoss={logloss_np:.4f}, ROC={roc_auc_np:.4f}, PR-AUC={ap_np:.4f}")

# ============================================================
# B. PRODUCTION SCIKIT-LEARN EQUIVALENTS
# ============================================================
cm = confusion_matrix(y_true, y_pred)
assert np.allclose(
    [acc, prec, rec, f1, f2, logloss_np, roc_auc_np, ap_np],
    [
        accuracy_score(y_true, y_pred),
        precision_score(y_true, y_pred),
        recall_score(y_true, y_pred),
        f1_score(y_true, y_pred),
        fbeta_score(y_true, y_pred, beta=2.0),
        log_loss(y_true, p_hat),
        roc_auc_score(y_true, p_hat),
        average_precision_score(y_true, p_hat),
    ],
)
print("Confusion Matrix:\n", cm)
print("All NumPy classification metrics match scikit-learn identically!")
```

#### Line-by-Line Walkthrough
- **`p_clip = np.clip(p_hat, 1e-15, 1.0 - 1e-15)`**: Essential safety guard—without clipping, predicting `p_hat = 0.0` when `y_true = 1` evaluates `np.log(0) = -inf`, turning Log Loss into `inf` or `NaN`!
- **`pos_p[:, None] > neg_p[None, :]`**: Uses NumPy broadcasting (`(N_pos, 1)` vs `(1, N_neg)`) to evaluate every positive-negative pair simultaneously, verifying Mann–Whitney equivalence to `roc_auc_score` (`+ 0.5 * (pos_p == neg_p)` handles tied probability scores cleanly!).
- **`average_precision_score` vs. `auc(rec, prec)`**: Notice `sklearn`'s `average_precision_score` integrates the exact step-wise precision-recall function without optimistic linear interpolation between steps (unlike trapezoidal `auc(recall, precision)` which overstates PR-AUC on sparse thresholds!).

### 6. Shortcomings, Assumptions & When to Use

> [!warning] Shortcomings: Classification Metric Blind Spots
> - **Accuracy Paradox:** Predict `"Not Fraud"` on 99.5% negative traffic $\implies$ 99.5% accuracy, 0% recall!
> - **ROC-AUC Insensitivity to Calibration:** Multiplying *all* probabilities by `0.01` keeps ROC-AUC (`0.9048`) completely unchanged because order didn't change, while destroying **Log Loss** and breaking downstream decision thresholds (`p >= 0.5`) or expected value math (`bid * pClick`)!
> - **F1 Assumes Equal FP/FN Cost:** Real business problems almost never have `cost(FP) == cost(FN)`—tune threshold $\tau^*$ to minimize expected dollar loss directly!

### 7. FAANG / MANGO Interview POV (Section 1.4)

> [!quote] Interview Gold — Q1 (Ads & Monetization / Meta & Google):
> **Q: Your Ads CTR model achieves `ROC-AUC = 0.88`, yet when launched in an A/B test, revenue drops 15% because bids are wildly mispriced. What metric did you fail to check, and why?**
> **Ideal Senior Answer:** **Log Loss / Calibration (ECE)!** Ads auctions compute $\text{eCPM} = \hat{p}(\text{click}) \times \text{bid}$. `ROC-AUC` is strictly **rank-invariant**—if your model predicts true probabilities divided by 2 (or distorted by negative downsampling without prior offset correction!), rank order stays identical (`ROC-AUC = 0.88`) while expected value math over- or under-bids every single auction! Monitoring **Log Loss** and **Calibration Error** (plus applying log-odds prior correction or isotonic calibration) catches probability distortion before launch.

> [!quote] Interview Gold — Q2 (Fraud & Safety / Stripe & Amazon):
> **Q: Why is PR-AUC strictly preferred over ROC-AUC on a 0.1% fraud detection dataset, and can ROC-AUC ever be less than 0.5?**
> **Ideal Senior Answer:** Because ROC's horizontal axis is $\text{FPR} = \frac{FP}{FP + TN}$. With `999,000` legitimate transactions in the denominator, generating 10,000 false blocks looks like an innocent `1%` FPR, hiding the disaster that **Precision collapsed below 10%**! PR-AUC omits $TN$ entirely, measuring Precision vs. Recall directly on positive detections. And yes, **ROC-AUC can be `< 0.5`** (say `0.15`)—meaning the model is systematically inverted (ranking negatives higher than positives, e.g., flipped labels `1 - y` during preprocessing!).

> [!quote] Interview Gold — Q3 (Thresholding / Netflix & Apple):
> **Q: Suppose catching a fraudulent $500 transaction saves $500, while falsely blocking a legitimate user costs $25 in support/churn. How do you derive the exact optimal probability threshold $\tau^*$ mathematically instead of guessing `0.5`?**
> **Ideal Senior Answer:** Minimize expected cost! Blocking a transaction with probability $\hat{p}$ incurs false-block expected cost $(1 - \hat{p}) \cdot \$25$; letting it pass incurs missed-fraud expected cost $\hat{p} \cdot \$500$. We block iff:
> $$\hat{p} \cdot 500 > (1 - \hat{p}) \cdot 25 \implies 525\hat{p} > 25 \implies \hat{p} > \frac{25}{525} \approx \mathbf{0.0476}$$
> Notice how far $\tau^* \approx 0.048$ sits from naive `0.50`—and note this decision rule requires **well-calibrated probabilities $\hat{p}$**!

---

## 1.5 Multi-Class Metric Averaging (`micro`, `macro`, `weighted`)

### 1. Core Intuition & Real-World Examples
When classifying across $C \ge 3$ classes (e.g., **Amazon 100 product categories** or **5-level ER clinical severity triage**), you get $C$ separate Precision/Recall/F1 scores. How you aggregate them changes which failures stay visible:
- **`macro`:** Unweighted average across all $C$ classes—treats a 10-sample rare critical disease class identically to a 5,000-sample common cold class!
- **`micro`:** Aggregates global $TP, FP, FN$ across all classes first—weights every **sample** equally (reflects overall system hit rate).
- **`weighted`:** Averages per-class scores weighted by each class's true support $N_c / N$.

### 2. Mathematical Foundations

$$\text{Macro-}F_1 = \frac{1}{C} \sum_{c=1}^{C} F_{1,c}, \qquad \text{Weighted-}F_1 = \sum_{c=1}^{C} \frac{N_c}{N} F_{1,c}$$
$$\text{Micro-Precision} = \frac{\sum_{c=1}^C TP_c}{\sum_{c=1}^C (TP_c + FP_c)}, \qquad \text{Micro-Recall} = \frac{\sum_{c=1}^C TP_c}{\sum_{c=1}^C (TP_c + FN_c)}$$
*(Key identity: In **single-label multi-class** classification, every wrong prediction creates exactly 1 $FP$ for the predicted class and 1 $FN$ for the true class, so $\sum FP_c = \sum FN_c \implies \textbf{Micro-Precision} \equiv \textbf{Micro-Recall} \equiv \textbf{Micro-}F_1 \equiv \textbf{Overall Accuracy}$! In **multi-label** problems where a sample can have multiple tags, they diverge!)*

### 3. Worked Numerical Example

> [!example] Worked Numerical: When Macro-F1 Exposes What Weighted/Micro Hide
> Suppose $N = 100$ test items across 3 classes (`A: 50`, `B: 40`, `C: 10` rare critical class):
> - **Class A:** $TP=45, FP=5, FN=5 \implies P_A = \frac{45}{50}=0.90,\ R_A = \frac{45}{50}=0.90,\ F_{1,A} = \mathbf{0.9000}$
> - **Class B:** $TP=30, FP=8, FN=10 \implies P_B = \frac{30}{38}=0.7895,\ R_B = \frac{30}{40}=0.75,\ F_{1,B} = \mathbf{0.7692}$
> - **Class C (Rare):** $TP=2, FP=10, FN=8 \implies P_C = \frac{2}{12}=0.1667,\ R_C = \frac{2}{10}=0.20,\ F_{1,C} = \mathbf{0.1818}$
>
> Compute all three averages:
> 1. **Macro-$F_1$** $= \frac{0.9000 + 0.7692 + 0.1818}{3} = \mathbf{0.6170}$ *(immediately screams that one class is broken!)*
> 2. **Weighted-$F_1$** $= 0.50(0.9000) + 0.40(0.7692) + 0.10(0.1818) = \mathbf{0.7759}$ *(masks Class C's collapse behind A & B!)*
> 3. **Micro-$F_1$:** $\sum TP = 77,\ \sum FP = 23,\ \sum FN = 23 \implies \text{Micro-P} = \text{Micro-R} = \text{Micro-}F_1 = \frac{77}{100} = \mathbf{0.7700} \equiv \text{Accuracy}$!

### 4. Visuals: Multi-Class Aggregation Decision Flow

```mermaid
flowchart TD
    MC["Multi-Class Problem (C >= 3)"] --> Q{"Do rare minority classes matter equally to majority classes?"}
    Q -->|"Yes (Medical triage, Safety violation subtypes)"| Macro["Use Macro-F1 (exposes minority failure)"]
    Q -->|"No, every individual sample matters equally"| Micro["Use Micro-F1 (= Accuracy in single-label)"]
    Q -->|"Want per-class metric proportional to dataset share"| Weighted["Use Weighted-F1 (track alongside Macro-F1!)"]
```

### 5. Python Code (Scratch NumPy + Scikit-Learn) & Line-by-Line Walkthrough

```python
import numpy as np
from sklearn.metrics import precision_recall_fscore_support, f1_score

# Construct 3-class predictions matching exact counts above:
# Total TP=77, A_sup=50, B_sup=40, C_sup=10
y_true = np.array([0]*50 + [1]*40 + [2]*10)
# A: 45 correct, 5 pred as B; B: 30 correct, 10 pred as C; C: 2 correct, 5 pred as A, 3 pred as B
y_pred = np.array([0]*45 + [1]*5 + [1]*30 + [2]*10 + [2]*2 + [0]*5 + [1]*3)

# ============================================================
# A. FROM-SCRATCH NUMPY
# ============================================================
classes = np.unique(y_true)
f1_per_class, supports = [], []
total_tp, total_fp, total_fn = 0, 0, 0

for c in classes:
    tp_c = np.sum((y_true == c) & (y_pred == c))
    fp_c = np.sum((y_true != c) & (y_pred == c))
    fn_c = np.sum((y_true == c) & (y_pred != c))
    p_c = tp_c / max(1, tp_c + fp_c)
    r_c = tp_c / max(1, tp_c + fn_c)
    f1_c = 2 * p_c * r_c / max(1e-12, p_c + r_c)
    f1_per_class.append(f1_c)
    supports.append(np.sum(y_true == c))
    total_tp += tp_c
    total_fp += fp_c
    total_fn += fn_c

macro_f1 = np.mean(f1_per_class)
weighted_f1 = np.average(f1_per_class, weights=supports)
micro_p = total_tp / (total_tp + total_fp)
micro_r = total_tp / (total_tp + total_fn)
micro_f1 = 2 * micro_p * micro_r / (micro_p + micro_r)

# ============================================================
# B. PRODUCTION SCIKIT-LEARN
# ============================================================
assert np.isclose(macro_f1, f1_score(y_true, y_pred, average="macro"))
assert np.isclose(weighted_f1, f1_score(y_true, y_pred, average="weighted"))
assert np.isclose(micro_f1, f1_score(y_true, y_pred, average="micro"))
print(f"Macro-F1={macro_f1:.4f} | Weighted-F1={weighted_f1:.4f} | Micro-F1={micro_f1:.4f}")
```

#### Line-by-Line Walkthrough
- **`tp_c, fp_c, fn_c` loop:** Treats each class $c$ as a binary One-vs-Rest subproblem to compute exact per-class counts.
- **`np.average(f1_per_class, weights=supports)`:** Computes $\frac{\sum N_c F_{1,c}}{\sum N_c}$ cleanly for Weighted-$F_1$.
- **Notice `micro_f1` vs. `macro_f1`:** Look how `macro_f1` (`0.6170`) differs sharply from `micro_f1` (`0.7700`) and `weighted_f1` (`0.7759`), proving why reporting *only* `weighted` or `accuracy` hides minority-class collapse!

### 6. Shortcomings & 7. FAANG Interview POV (Section 1.5)

> [!warning] Shortcomings: Averaging Traps
> - **Macro-F1 Noise Trap:** If a 500-class dataset has 50 tiny noisy classes with only 1–2 samples each, Macro-F1 fluctuates wildly depending on 1 prediction!
> - **Micro-F1 Minority Blindness:** Dominated completely by head classes in Zipfian distributions.

> [!quote] Interview Gold — Q1 (Applied ML / Amazon):
> **Q: Under what exact condition does `Micro-F1 == Accuracy`, and when do they differ?**
> **Ideal Senior Answer:** They are **mathematically identical in single-label multi-class classification** (every sample has exactly 1 true label and 1 predicted label, so every misclassified row contributes $+1$ to global $FP$ and $+1$ to global $FN$, forcing $\text{Micro-Precision} = \text{Micro-Recall} = \text{Micro-}F_1 = \text{Accuracy}$). They **differ in multi-label classification** (e.g., tagging a movie with `[Action, Sci-Fi, Thriller]` simultaneously), where a sample can incur independent FPs and FNs per tag!

---

## 1.6 Ranking & Clustering Metrics Overview (`[[Silhouette Score]]`, Davies-Bouldin Index, `[[NDCG]]`)

### 1. Core Intuition & Real-World Examples
- **[[NDCG]] (Normalized Discounted Cumulative Gain @ K):** Measures **graded search & recommendation ranking quality** (Amazon search, YouTube feeds, Google SERPs) where top positions (`rank 1, 2`) matter far more than buried items (`rank 10`) and relevance is **graded** (`0=irrelevant, 1=ok, 2=good, 3=exact match`) rather than binary!
- **[[Silhouette Score]] & Davies-Bouldin Index (DBI):** **Internal** unsupervised clustering validation metrics (no ground-truth labels!) measuring how **tight/cohesive** points sit inside their own cluster vs. how **far/separated** they sit from neighboring clusters (used to pick optimal $K$ in customer segmentation!).

### 2. Mathematical Foundations & Derivations

1. **[[Silhouette Score]] ($s(i) \in [-1, +1]$, Higher is Better):**
   For each point $i$ assigned to cluster $C_I$:
   - **Cohesion $a(i)$:** Mean intra-cluster distance to all other points in $C_I$: $a(i) = \frac{1}{\lvert C_I \rvert - 1} \sum_{j \in C_I, j \neq i} d(i, j)$.
   - **Separation $b(i)$:** Mean distance to the **nearest other cluster** $C_J \neq C_I$: $b(i) = \min_{J \neq I} \frac{1}{\lvert C_J \rvert} \sum_{j \in C_J} d(i, j)$.
   $$s(i) = \frac{b(i) - a(i)}{\max\big(a(i),\, b(i)\big)}$$
   - $s \to +1$: tightly clustered and far from neighbors; $s \approx 0$: sitting on cluster boundary; $s < 0$: assigned to wrong cluster!

2. **Davies–Bouldin Index ($\text{DB} \in [0, \infty)$, Lower is Better):**
   Let $s_i$ be the average distance of cluster $i$ points to centroid $\mu_i$, and $d(\mu_i, \mu_j)$ be distance between centroids:
   $$\text{DB} = \frac{1}{K} \sum_{i=1}^{K} \max_{j \neq i} \left( \frac{s_i + s_j}{d(\mu_i, \mu_j)} \right)$$
   Measures the worst-case ratio of **within-cluster scatter** to **between-cluster separation**.

3. **[[NDCG]]@K (Derived from Three Ranking Axioms):**
   - *Gain:* $2^{\text{rel}_i} - 1$ (exponentially rewards top relevance `3` $\to 7$ vs. `1` $\to 1$!).
   - *Discount:* $\frac{1}{\log_2(i + 1)}$ for 1-based rank $i$ (models smooth logarithmic drop in user attention down the page!).
   - *Normalization:* Divide by **IDCG@K** (the DCG of the *ideal* sorted permutation of the items) so scores lie in $[0, 1]$ across queries of varying difficulty!
   $$\text{DCG@}K = \sum_{i=1}^{K} \frac{2^{\text{rel}_i} - 1}{\log_2(i + 1)}, \qquad \text{NDCG@}K = \frac{\text{DCG@}K}{\text{IDCG@}K}$$

### 3. Worked Numerical Example

> [!example] Worked Numerical: Silhouette & NDCG@3 by Hand
> 1. **Silhouette for $x_0 = (0,0)$** given $C_1 = \{(0,0), (1,0)\}$ and $C_2 = \{(4,0), (5,0)\}$:
>    - $a(x_0) = d((0,0), (1,0)) = \mathbf{1.0}$
>    - $b(x_0) = \frac{d((0,0),(4,0)) + d((0,0),(5,0))}{2} = \frac{4 + 5}{2} = \mathbf{4.5}$
>    - $s(x_0) = \frac{4.5 - 1.0}{\max(1.0, 4.5)} = \frac{3.5}{4.5} = \mathbf{0.7778}$
>
> 2. **NDCG@3** for predicted ranking relevances `[3, 1, 2]` (ideal sorted: `[3, 2, 1]`):
>    - $\text{DCG@3} = \frac{2^3 - 1}{\log_2(2)} + \frac{2^1 - 1}{\log_2(3)} + \frac{2^2 - 1}{\log_2(4)} = \frac{7}{1} + \frac{1}{1.585} + \frac{3}{2} = 7 + 0.6309 + 1.5 = \mathbf{9.1309}$
>    - $\text{IDCG@3} = \frac{7}{1} + \frac{3}{1.585} + \frac{1}{2} = 7 + 1.8928 + 0.5 = \mathbf{9.3928}$
>    - $\text{NDCG@3} = \frac{9.1309}{9.3928} = \mathbf{0.9721}$!

### 4. Visuals: DCG Logarithmic Position Decay & Unsupervised Metric Flow

![NDCG Logarithmic Position Discount Curve](assets/ndcg_position_decay.png)

```mermaid
flowchart LR
    Task{"Unsupervised Clustering or Ranking?"} -->|"Clustering"| Clust{"Are clusters convex spheres or arbitrary shapes?"}
    Clust -->|"Convex (K-Means)"| SilDB["Silhouette Score (higher=better) + Davies-Bouldin (lower=better)"]
    Clust -->|"Non-convex rings/moons (DBSCAN)"| DBCV["Use DBCV / density validity (Silhouette fails here!)"]
    Task -->|"Search / Recs Ranking"| Rank{"Graded relevance (0..3) or Binary first hit?"}
    Rank -->|"Graded multi-item list"| NDCG["NDCG@K"]
    Rank -->|"Single first exact match"| MRR["MRR (Mean Reciprocal Rank)"]
```

### 5. Python Code (Scratch NumPy + Scikit-Learn) & Line-by-Line Walkthrough

```python
import numpy as np
from sklearn.metrics import silhouette_score, davies_bouldin_score, ndcg_score

# 1. Clustering Data: 2 well-separated blobs
X_clust = np.array([[0.0, 0.0], [1.0, 0.0], [0.5, 0.8], [4.0, 0.0], [5.0, 0.0], [4.5, 0.8]])
labels = np.array([0, 0, 0, 1, 1, 1])

# ============================================================
# A. FROM-SCRATCH NUMPY SILHOUETTE & NDCG@K
# ============================================================
def silhouette_numpy(X: np.ndarray, y: np.ndarray) -> float:
    # Pairwise Euclidean distance matrix: (N, N)
    diffs = X[:, None, :] - X[None, :, :]
    dists = np.sqrt(np.sum(diffs ** 2, axis=-1))
    scores = []
    for i in range(len(X)):
        own_mask = (y == y[i])
        own_mask[i] = False                                    # Exclude self!
        a_i = np.mean(dists[i, own_mask]) if np.any(own_mask) else 0.0
        b_i = min(
            np.mean(dists[i, y == c]) for c in np.unique(y) if c != y[i]
        )
        scores.append((b_i - a_i) / max(a_i, b_i))
    return float(np.mean(scores))

def ndcg_at_k_numpy(y_true_rel: np.ndarray, y_scores: np.ndarray, k: int = 3) -> float:
    order = np.argsort(-y_scores)[:k]
    pred_rels = y_true_rel[order]
    ideal_rels = np.sort(y_true_rel)[::-1][:k]
    discounts = np.log2(np.arange(1, len(pred_rels) + 1) + 1.0)
    dcg = np.sum((2.0 ** pred_rels - 1.0) / discounts)
    idcg = np.sum((2.0 ** ideal_rels - 1.0) / discounts)
    return float(dcg / idcg) if idcg > 0 else 0.0

sil_np = silhouette_numpy(X_clust, labels)
sil_sk = silhouette_score(X_clust, labels)
dbi_sk = davies_bouldin_score(X_clust, labels)
assert np.isclose(sil_np, sil_sk)

true_rels = np.array([3.0, 1.0, 2.0])
model_scores = np.array([0.9, 0.6, 0.4])  # Orders items as [3, 1, 2]
ndcg_np = ndcg_at_k_numpy(true_rels, model_scores, k=3)
ndcg_sk = ndcg_score(true_rels[None, :], model_scores[None, :], k=3)
assert np.isclose(ndcg_np, ndcg_sk)
print(f"Silhouette={sil_np:.4f}, DBI={dbi_sk:.4f}, NDCG@3={ndcg_np:.4f}")
```

#### Line-by-Line Walkthrough
- **`diffs = X[:, None, :] - X[None, :, :]`**: Broadcasting trick producing all pairwise vector differences `(N, N, D)` cleanly in NumPy without explicit nested loops.
- **`own_mask[i] = False`**: Critical detail in Silhouette—excluding sample `i` from its own intra-cluster mean $a(i)$, otherwise $d(i, i) = 0$ would artificially shrink $a(i)$!
- **`ndcg_score(true_rels[None, :], model_scores[None, :], k=3)`**: Scikit-learn's `ndcg_score` expects 2D arrays `(n_queries, n_items)` (hence `[None, :]`) and internally handles tied `model_scores` consistently.

### 6. Shortcomings & 7. FAANG Interview POV (Section 1.6)

> [!warning] Shortcomings: Clustering & Ranking Metric Traps
> - **Silhouette Fails on Non-Convex Clusters:** On concentric circles or crescent moons (`DBSCAN`), points on opposite ends of the same crescent are geometrically farther apart than nearby points on the inner circle—giving **terrible Silhouette scores even for a perfect clustering!**
> - **Silhouette $O(N^2)$ Cost:** Computing pairwise distances across $1\text{M}$ points allocates a $10^{12}$-element matrix (terabytes of RAM!)—always subsample $N \le 10\text{k}$ (`sample_size=5000` in `sklearn`) when running Silhouette!
> - **Offline NDCG Position Bias:** When training/evaluating search rankers on historical user clicks, users click Rank 1 disproportionately simply because it was shown at the top—ignoring **position bias** makes offline NDCG overfit to the legacy ranker unless **Inverse Propensity Scoring (IPS)** is applied!

> [!quote] Interview Gold — Q1 (Search & Ranking / Amazon & Google):
> **Q: Why does Amazon/Google evaluate search rankers with `NDCG@10` instead of binary `MAP` or `ROC-AUC`?**
> **Ideal Senior Answer:** Three reasons: (1) **Graded Relevance:** An exact product match (`rel=3`) contributes exponentially more gain ($2^3 - 1 = 7$) than a loosely related accessory (`rel=1` $\to 1$), whereas MAP/ROC-AUC treat all positives identically; (2) **Position Sensitivity:** Swapping Rank 1 and Rank 10 leaves ROC-AUC completely unchanged, whereas NDCG heavily penalizes burying relevant hits below the fold via $\frac{1}{\log_2(i+1)}$; (3) **Top-K Cutoff:** Users rarely scroll past page 1, so `@10` aligns evaluation directly with real engagement.

> [!quote] Interview Gold — Q2 (Unsupervised ML / Netflix):
> **Q: You ran DBSCAN on user behavioral embeddings and got two clean crescent-shaped clusters, yet Silhouette Score is `0.12`. Should you throw away the clustering?**
> **Ideal Senior Answer:** No! **Silhouette Score and Davies–Bouldin Index inherently assume convex, globular (spherical) clusters** centered around centroids. On non-convex elongated manifolds (`DBSCAN`, `Spectral Clustering`), intra-cluster distances along a curved crescent exceed inter-cluster gap distances, penalizing Silhouette unfairly. Evaluate density-based clusterings using **DBCV (Density-Based Clustering Validation)**, downstream task utility, or qualitative stability under subsampling!

---

## 1.7 Chapter 1 Mastery Checklist & Self-Test Bank

Before typing **`Next Chapter`** to unlock **Chapter 2: The End-to-End ML Workflow (Raw Dataset to Trained Model)**, verify you can answer these without peeking:

- [ ] **Paradigms:** Can I distinguish Supervised, Unsupervised, Semi-Supervised, and RL mathematically, and explain confirmation bias in Pseudo-Labeling?
- [ ] **Bias–Variance:** Can I derive $\text{Err}(x) = \text{Bias}^2 + \text{Variance} + \sigma_\epsilon^2$ algebraically from scratch and diagnose High Bias vs. High Variance using the diagnostic flowchart?
- [ ] **Regression Metrics:** Can I derive MSE from Gaussian MLE, MAE from Laplace MLE, explain negative test $R^2$, and prove why MAPE causes under-forecasting?
- [ ] **Classification Metrics:** Can I derive Harmonic Mean F1 / $F_\beta$, Log Loss from Bernoulli MLE, compute ROC-AUC via pairwise concordance, and prove why PR-AUC beats ROC-AUC on 0.1% fraud?
- [ ] **Multi-Class & Ranking:** Can I prove `Micro-F1 == Accuracy` in single-label multi-class, explain when Macro-F1 exposes failures, and compute `NDCG@3` and `Silhouette` by hand?

---

> [!tip] Chapter Navigation
> [[#📊 Classical Machine Learning: Zero to Principal ML Engineer Dashboard]] · Next: [[#Chapter 2: The End-to-End ML Workflow (Raw Dataset to Trained Model)]]


---

# Chapter 2: The End-to-End ML Workflow (Raw Dataset to Trained Model)

> [!info] Chapter Focus
> In FAANG and FinTech/Banking ML roles, **80% of real model performance comes from data hygiene, leak-free splitting, domain feature engineering, encoding, and scaling—not tweaking model hyperparameters**. This chapter traces every exact step from an uncleaned raw banking table (`dirty strings, missing incomes, $50M typo outliers, mixed nominal/ordinal/high-cardinality columns, 8% loan defaults`) to calibrated Classification & Regression models.

---

## 2.1 Full End-to-End ML Lifecycle Flowchart

```mermaid
flowchart TD
    Raw["1. Raw Data Ingestion (SQL / Parquet / Logs)"] --> Clean["2. Data Cleaning (Schema, Types, Deduplication, Deterministic Fixes)"]
    Clean --> EDA["3. Exploratory Data Analysis (Distributions, Skew, Missingness, VIF)"]
    EDA --> Split["4. Leakage-Free Split (Stratified / Time-Based / Group Lockbox Test Set)"]
    Split -->|"Fit ONLY on X_train!"| Impute["5. Missing Value Imputation + Missing Flags"]
    Impute --> FE["6. Domain Feature Engineering and Skew Transforms (Log/Box-Cox, Ratios)"]
    FE --> Encode["7. Categorical Encoding (OHE, Ordinal, Smoothed Target, Hashing)"]
    Encode --> Scale["8. Feature Scaling (StandardScaler / MinMax / RobustScaler)"]
    Scale --> Imb["9. Imbalance Handling (Class Weights or SMOTE inside CV folds)"]
    Imb --> Train["10. Model Training and Cross-Validation Tuning"]
    Train --> Eval["11. Threshold Tuning, Calibration and Locked Test Eval"]
```

> [!warning] The Cardinal Sin of ML: Data Leakage
> **NEVER** compute global `mean`, `median`, `StandardScaler`, `TargetEncoder`, `PCA`, or `SMOTE` on the **combined dataset before splitting**! Doing so leaks validation/test distribution statistics into training—inflating offline metrics while failing mysteriously in production. Every stateful transformer MUST call `.fit_transform(X_train)` and strictly `.transform(X_val)` / `.transform(X_test)`!

---

## 2.2 Data Cleaning: Missing Values, Deduplication & Outliers

### 1. Missing Value Taxonomy (Critical in Banking & Healthcare!)
Why is `annual_income` or `credit_utilization` missing? Ignoring the *mechanism* introduces severe selection bias:
- **MCAR (Missing Completely At Random):** Lab sample dropped on the floor—missingness is independent of both observed and unobserved values. Dropping small rows is unbiased (costs power only).
- **MAR (Missing At Random):** Missingness depends on *other observed features* (e.g., younger Gen-Z bank applicants skip `landline_phone` or `mortgage_balance` far more often than older applicants). `KNNImputer` or `IterativeImputer (MICE)` predicts missing entries accurately using observed features!
- **MNAR (Missing Not At Random):** Missingness depends on the **missing value itself**! E.g., ultra-high-debt or gig-economy borrowers deliberately omit `declared_income`, OR ultra-wealthy private clients skip reporting assets!
  - **Staff Solution for MNAR:** **NEVER just impute the median blindly!** Add an explicit binary **missingness indicator feature** (`income_is_missing = 1`) via `SimpleImputer(strategy="median", add_indicator=True)` so the model learns the risk signal hidden inside the refusal to disclose!

### 2. Imputation Strategies Compared

| Imputer | Mechanism | Strengths | Shortcomings & Traps |
|---|---|---|---|
| **Mean / Median / Mode** | Fills column constant (Median preferred for skewed income!) | Fast $O(N)$, trivial inference serving | Shrinks variance artificially, destroys feature correlations |
| **Missing Indicator + Median** | Adds binary `is_null` column alongside median fill | Captures **MNAR** signal cheaply; works linearly & with trees | Doubles column count for sparse tables |
| **KNNImputer** | Averages $K$ nearest complete rows in feature space | Preserves local feature correlations (**MAR**) | **$O(N^2)$ slow**, requires **Feature Scaling BEFORE imputing**, sensitive to outliers |
| **IterativeImputer (MICE)** | Fits round-robin regressors predicting each missing column from others | Gold standard tabular MAR imputation | Slow inference serving (`fit` stores $D$ models) |
| **Native Tree Sparsity (`XGBoost`/`LightGBM`)** | Learns optimal default Left/Right split branch directly for `NaN` | Zero manual imputation needed; treats `NaN` as first-class signal! | Only supported by modern GBDTs (`HistGradientBoosting`, `XGBoost`), NOT `LogisticRegression`/`SVM` |

### 3. Outlier Detection & Handling (IQR, Z-Score, Modified Z-Score & Winsorization)

![Tukey IQR Boxplot & Outlier Fence Rule](assets/iqr_boxplot_outliers.png)

- **Standard Z-Score:** $z_i = \frac{x_i - \mu}{\sigma}$ (flag $\lvert z_i \rvert > 3$). *Fatal flaw:* Outliers inflate $\mu$ and $\sigma$ themselves (**masking effect**)!
- **Modified Z-Score (Iglewicz & Hoaglin — Robust!):** Uses Median and **MAD (Median Absolute Deviation)**:
  $$M_i = \frac{0.6745\,(x_i - \tilde{x})}{\text{MAD}}, \qquad \text{MAD} = \text{median}\big(\lvert x_i - \tilde{x} \rvert\big)$$
  Flag $\lvert M_i \rvert > 3.5$. Immune to single extreme `$50M` typos!
- **IQR Rule:** Flag $< Q_1 - 1.5 \cdot \text{IQR}$ or $> Q_3 + 1.5 \cdot \text{IQR}$ where $\text{IQR} = Q_3 - Q_1$.
- **Winsorization (Clipping) vs. Removal:**
  - *Dirty data typo* (`age = 999` or `income = -50000`): Replace with `NaN` + impute, or drop.
  - *Valid extreme banking tail* (`transaction_amount = $45,000`): **NEVER drop valid fraud spikes**, or your fraud detector becomes blind to big thefts! Instead, **Winsorize** (`clip(p1, p99)`) *only* for linear/distance models, or apply **`np.log1p()`**, or use **Trees**!

---

## 2.3 Exploratory Data Analysis (`[[EDA]]`)

A disciplined EDA follows a three-tier statistical audit before modeling:

1. **Univariate Analysis (1 variable at a time):**
   - Check cardinality, null %, min/max domain bounds, **Skewness** ($\gamma_1 = \mathbb{E}[(\frac{X-\mu}{\sigma})^3]$: $> 1$ indicates strong right tail like income/transaction size $\implies$ apply `log1p`), and **Kurtosis** (heavy tails).

   ![Fixing Right-Skewed Monetary Features with np.log1p](assets/skewness_log1p_transform.png)
2. **Bivariate Analysis (Feature vs. Target / Feature vs. Feature):**
   - **Pearson Correlation ($r$):** Measures strictly **linear** association $r = \frac{\text{Cov}(X, Y)}{\sigma_X \sigma_Y} \in [-1, 1]$. Zero Pearson correlation can still hide a strong parabola ($Y = X^2$ gives $r = 0$)!
   - **Spearman Rank Correlation ($\rho$):** Computes Pearson on *rank orders*—captures any **monotonic non-linear** curve robustly and resists extreme outliers!
   - **Mutual Information ($I(X; Y)$):** Captures *arbitrary* non-linear dependencies (both continuous and discrete).
3. **Multivariate Analysis & Multicollinearity (VIF):**
   - **Variance Inflation Factor (VIF):** Regress feature $X_j$ against *all other features* $X_{-j}$ to measure how redundant $X_j$ is:
     $$\text{VIF}_j = \frac{1}{1 - R_j^2}$$
     - $\text{VIF} = 1$: zero collinearity. $\text{VIF} > 5\text{–}10$: severe **multicollinearity** (e.g., putting `monthly_income` AND `annual_income`, or `loan_amount`, `term`, and `monthly_installment` into OLS!). Breaks Linear/Logistic Regression coefficient interpretability (`weights flip signs wildly!`), though Ridge/Trees tolerate it.

---

## 2.4 Data Splitting & Testing Parameters

1. **Train / Validation / Test Lockbox Architecture:**
   - Standard tabular ratio: **70% Train / 15% Val / 15% Test** (or **80% Train-CV / 20% Locked Test** when using K-Fold Cross-Validation). On massive `10M+` row click logs, **98% / 1% / 1%** gives plenty of validation/test rows (`100k` each!) without starving training.
   - **Strict Lockbox Rule:** Touch `X_test` **ONLY ONCE** at the very end! Tuning hyperparameters repeatedly against `X_test` leaks test info and turns `X_test` into a second validation set.
2. **Critical `train_test_split` Parameters & Splitting Traps:**
   - **`test_size=0.2`:** Fraction/count held out.
   - **`random_state=42`:** Deterministic PRNG seed for reproducible benchmarks and CI tests.
   - **`stratify=y`:** **Mandatory on imbalanced classification** (e.g. `2%` fraud or `8%` loan defaults)—guarantees exact positive class ratio in both train and test (preventing a random split from putting 0 defaults in small folds!).
   - **`shuffle=False` (or Explicit Timestamp Cutoff) for Time-Series / Banking:** **NEVER random-split temporal financial transactions!** Random shuffling leaks *future* macro conditions and future fraud behavior into past training rows (**Temporal Leakage**). Always split strictly by time: `train < 2025-09-01`, `val = Sep`, `test = Oct`!
   - **`GroupShuffleSplit` / `GroupKFold`:** When one bank customer (`customer_id`) has 50 historical transactions or 10 loan applications, random row splitting puts Customer A's January loan in Train and Customer A's February loan in Test—leaking customer identity! Group splitting keeps **all rows of a customer strictly in Train OR strictly in Test**.

---

## 2.5 Feature Engineering & Feature Selection

1. **Domain Banking Ratios (Highest ROI in Tabular ML!):**
   - `debt_to_income (DTI)` $= \frac{\text{monthly\_debt}}{\text{monthly\_income} + \epsilon}$
   - `credit_utilization` $= \frac{\text{revolving\_balance}}{\text{total\_credit\_limit} + \epsilon}$
   - `payment_to_income` $= \frac{\text{installment}}{\text{monthly\_income} + \epsilon}$
   - `tx_velocity_1h` / `amount_vs_user_30d_mean` (behavioral deviation!)
2. **Skewness & Power Transformations:**
   - `np.log1p(x)` ($x \ge 0$) compresses heavy monetary tails cleanly.
   - **Box–Cox Transform** ($x > 0$ strictly) vs. **Yeo–Johnson Transform** (handles `0` and negative numbers too!) learn optimal $\lambda$ via MLE to make distributions Gaussian-like for Linear/LDA/Logistic models.
3. **Binning / Discretization & Banking Weight of Evidence (`WoE` / `IV`):**
   - Converts continuous `age` or `fico_score` into buckets (`<600`, `600–680`, `680–740`, `740+`) so linear models capture non-linear risk plateaus!
   - **Banking Gold Standard — Weight of Evidence (`WoE`) & Information Value (`IV`):**
     $$\text{WoE}_i = \ln\left(\frac{\%\text{Non-Events}_i}{\%\text{Events}_i}\right), \qquad \text{IV} = \sum_i \big(\%\text{Non-Events}_i - \%\text{Events}_i\big)\cdot \text{WoE}_i$$
     Turns nonlinear buckets monotonically into linear log-odds features for regulatory banking Logistic Regression scorecards! (`IV < 0.02`: useless; `0.1–0.3`: medium predictor; `> 0.5`: strong—or check for target leakage!).
4. **Feature Selection Taxonomy:**
   - **Filter Methods** (Fast, model-agnostic): Variance Threshold (drop constants), Pearson/Spearman, Chi-Squared ($\chi^2$), Mutual Information (`mutual_info_classif`).
   - **Wrapper Methods** (Slow, captures interactions): Recursive Feature Elimination (**RFE / RFECV**), Sequential Forward/Backward Selection.
   - **Embedded Methods** (During training): **L1 Lasso** zeroing weak coefficients, **Tree Split Gain / Permutation Importance** (prefer **Permutation Importance** on validation set—tree impurity importance biases toward high-cardinality noisy features!).

---

## 2.6 Categorical Encoding (All 6 Types & When to Use Which)

| Encoding Method | How It Maps Categories | Best For | Fatal Traps / Shortcomings |
|---|---|---|---|
| **[[One-Hot Encoding]] (OHE)** | Binary vector of length $K$ (or $K - 1$ with `drop='first'`) | **Low-cardinality nominal** (`K <= 15`, e.g., `home_ownership`: Rent/Own/Mortgage) | **Dummy Variable Trap:** Collinear sum $= 1$ breaks unregularized OLS! High $K$ causes curse of dimensionality & huge sparse matrices |
| **[[Ordinal Encoding]]** | Maps ordered categories explicitly: `G=0, F=1, ..., A=6` | **True ordinal features** (`credit_grade`, `education_level`) | Must pass explicit category order; invalid if distances between levels aren't meaningful for linear nets |
| **[[Label Encoding]]** | Arbitrary alphabetical ints: `NY=0, CA=1, TX=2` | **ONLY target vector `y`** (or native Tree categorical handling) | **Breaks Linear/KNN/SVM!** Invents fake arithmetic order (`TX > CA > NY`, `(NY + TX)/2 = CA`)! |
| **[[Target Encoding]]** | Replaces category $c$ with smoothed empirical target mean: $\frac{n_c \bar{y}_c + m \bar{y}_{\text{global}}}{n_c + m}$ | **High-cardinality nominal** (`zip_code`, `employer`) for Trees & Linear nets | **Severe Target Leakage / Overfitting** on rare categories unless smoothed ($m \approx 10$) AND computed **Out-of-Fold (`sklearn` `TargetEncoder(cv=5)`)**! |
| **Frequency / Count Encoding** | Replaces category with count or % in `X_train` (`CA -> 0.14`) | High-cardinality features where **popularity** carries risk signal (e.g., rare unseen merchant!) | Collisions if two distinct categories happen to share exact same count |
| **Binary / Feature Hashing** | Binary: encodes int ID into $\lceil \log_2 K \rceil$ bits.<br>Hashing: `hash(cat) % B` into $B$ fixed buckets | Streaming / extreme cardinality (`user_id`, `IP`, $K > 100\text{k}$) with **zero fitted dictionary state** | **Hash Collisions** merge unrelated categories; completely uninterpretable weights |

---

## 2.7 Feature Scaling: [[Normalization]] vs. [[Standardization]] vs. `RobustScaler`

| Scaler | Formula | Output Range / Properties | When to Use |
|---|---|---|---|
| **[[Normalization]] (`MinMaxScaler`)** | $x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$ | Bounded strictly in **$[0, 1]$** | Pixel intensities `[0, 255]`, bounded neural inputs, K-Means/KNN when data has **no extreme outliers** |
| **[[Standardization]] (`StandardScaler`)** | $x' = \frac{x - \mu}{\sigma}$ | Mean $= 0$, Std $= 1$ (unbounded) | **Default for Linear/Logistic, Ridge/Lasso, SVM, PCA, Neural Nets** (handles mild outliers far better than MinMax!) |
| **`RobustScaler`** | $x' = \frac{x - \text{median}}{\text{IQR}}$ | Median $= 0$, scaled by $Q_3 - Q_1$ | **Heavy-tailed / outlier-rich financial data** (income, loan balances) where $\mu, \sigma$ get distorted! |

### Which Algorithms MUST Be Scaled vs. Which Are Scale-Invariant?

| Requires Feature Scaling (`YES`) | Reason Why | Scale-Invariant (`NO` Scaling Needed) | Reason Why |
|---|---|---|---|
| **Gradient Descent / Linear / Ridge / Lasso / Logistic** | Unscaled features stretch loss contours into narrow ravines $\implies$ GD oscillates & **Ridge/Lasso unfairly penalize small-unit features!** | **Decision Trees (`CART`)** | Splits compare single feature ranks (`income > 50k`)—invariant to positive monotonic scaling! |
| **KNN / K-Means / DBSCAN / SVM (RBF)** | Pure Euclidean/RBF distance—feature with range `[0, 100k]` completely drowns `[0, 1]`! | **Random Forest / XGBoost / LightGBM / CatBoost** | Ensemble of axis-aligned threshold splits! |
| **PCA / Neural Networks** | PCA maximizes variance ($\sigma^2$): raw dollar variance dominates age variance! | **Naive Bayes** | Estimates per-feature conditional probability independently |

---

## 2.8 Handling Imbalanced Datasets (Banking Fraud & Loan Defaults)

1. **Class Weights (`class_weight='balanced'` or `scale_pos_weight = N_neg / N_pos`):**
   - Multiplies minority class loss gradient by $\frac{N}{2 N_{\text{pos}}}$. Zero synthetic noise, zero extra runtime, preserves original data distribution! *(Note: alters output probability calibration—recalibrate with Platt/Isotonic if raw calibrated probabilities are needed!)*
2. **Oversampling (`[[SMOTE]]` — Synthetic Minority Over-sampling Technique):**
   - Picks a minority point $\mathbf{x}_i$, finds one of its $K$ nearest minority neighbors $\mathbf{x}_{nn}$, and synthesizes a new point along the line segment: $\mathbf{x}_{\text{new}} = \mathbf{x}_i + \lambda (\mathbf{x}_{nn} - \mathbf{x}_i)$ where $\lambda \sim \text{Uniform}(0, 1)$.
   - **Critical Traps:** (a) **NEVER run SMOTE before CV splitting** (synthesizing points across train/val boundaries leaks test patterns into train!), (b) Breaks in high dimensions / categorical features unless using `SMOTENC`, and (c) can blur overlapping noisy boundaries!
3. **Random Undersampling:** Drops majority rows to balance 1:1 or 1:5. Useful only when majority rows are massive (`100M` non-fraud rows) AND combined with Bagging ensembles or post-training **prior probability log-odds correction**:
   $$\text{logit}(p_{\text{calibrated}}) = \text{logit}(p_{\text{undersampled}}) - \ln\left(\frac{p_{\text{sample\_rate}}}{1}\right)$$

---

## 2.9 Complete End-to-End Code Lab: Messy Raw Banking Dataset $\to$ Classification & Regression Models

Below is a **complete, self-contained runnable Python script** starting from an ugly raw banking dataset (dirty currency strings `"$82,500"`, sentinel `-999`, missing MNAR incomes, `$25M` outlier typo, skewed balances, ordinal credit grades `A–G`, nominal loan purposes, high-cardinality employer sectors, `8%` default imbalance) and running **Cleaning $\to$ EDA Audit $\to$ Stratified Split $\to$ `ColumnTransformer` + `Pipeline` (Scaling, All Encodings, Missing Flags) $\to$ Classification (`Loan Default`) + Regression (`Approved Credit Limit`)**.

```python
import numpy as np
import pandas as pd
from sklearn.base import BaseEstimator, TransformerMixin
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import (
    OneHotEncoder, OrdinalEncoder, TargetEncoder,
    StandardScaler, RobustScaler, FunctionTransformer
)
from sklearn.pipeline import Pipeline
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression, Ridge
from sklearn.ensemble import HistGradientBoostingClassifier, HistGradientBoostingRegressor
from sklearn.metrics import average_precision_score, roc_auc_score, f1_score, mean_absolute_error, r2_score

# ==============================================================================
# 1. SIMULATE REAL MESSY RAW BANKING DATASET (2,000 Applicants)
# ==============================================================================
rng = np.random.default_rng(42)
N = 2000

raw_income = rng.lognormal(mean=11.0, sigma=0.55, size=N)         # Right-skewed income
raw_debt = raw_income * rng.uniform(0.05, 0.55, size=N)
credit_score = rng.normal(690, 65, size=N).clip(300, 850).round()
grade = np.where(credit_score > 740, "A", np.where(credit_score > 680, "B", np.where(credit_score > 620, "C", "D")))
purpose = rng.choice(["debt_consolidation", "home_improvement", "small_business", "medical"], size=N, p=[0.5, 0.25, 0.15, 0.10])
employer_sector = rng.choice([f"sector_{i}" for i in range(40)], size=N)  # High-cardinality nominal!

# Realistic Default Risk (~8-10% imbalance) & Approved Credit Limit (Regression target)
dti_true = raw_debt / raw_income
risk_logit = -4.2 + 3.8 * dti_true - 0.012 * (credit_score - 650) + 0.7 * (purpose == "small_business")
default_prob = 1.0 / (1.0 + np.exp(-risk_logit))
y_default = (rng.random(N) < default_prob).astype(int)
y_credit_limit = (0.35 * raw_income * (credit_score / 700.0) + rng.normal(0, 2500, size=N)).clip(1000, 150000)

df_raw = pd.DataFrame({
    "income_str": [f"${v:,.0f}" for v in raw_income],              # Dirty currency string!
    "monthly_debt": raw_debt,
    "credit_score": credit_score,
    "credit_grade": grade,                                        # Ordinal: A (best) -> D (worst)
    "loan_purpose": purpose,                                      # Low-card nominal
    "employer_sector": employer_sector,                           # High-card nominal (40 levels)
})

# Inject real-world data bugs: duplicates, sentinel -999, extreme $50M typo, MNAR nulls!
df_raw.loc[rng.choice(N, 120, replace=False), "income_str"] = np.nan      # Missing incomes
df_raw.loc[rng.choice(N, 50, replace=False), "credit_score"] = -999       # Sentinel error!
df_raw.loc[10, "income_str"] = "$50,000,000"                              # Extreme data-entry outlier!
df_raw = pd.concat([df_raw, df_raw.iloc[:15]], ignore_index=True)         # Duplicate rows!
y_default = np.concatenate([y_default, y_default[:15]])
y_credit_limit = np.concatenate([y_credit_limit, y_credit_limit[:15]])

# ==============================================================================
# 2. DETERMINISTIC DATA CLEANING (Safe Before Split: Pure Row/Schema Ops!)
# ==============================================================================
# Drop exact duplicates while tracking aligned target indices
keep_mask = ~df_raw.duplicated()
df_clean = df_raw.loc[keep_mask].copy().reset_index(drop=True)
y_clf = y_default[keep_mask]
y_reg = y_credit_limit[keep_mask]

# Parse dirty "$82,500" strings -> float; convert sentinel -999 -> NaN
df_clean["annual_income"] = (
    df_clean["income_str"].astype(str).str.replace(r"[$,]", "", regex=True).replace("nan", np.nan).astype(float)
)
df_clean = df_clean.drop(columns=["income_str"])
df_clean.loc[df_clean["credit_score"] < 300, "credit_score"] = np.nan

# ==============================================================================
# 3. QUICK EDA SUMMARY (Skewness, Null Rate, Class Imbalance)
# ==============================================================================
print("=== EDA Audit ===")
print("Rows:", len(df_clean), "| Default rate:", f"{y_clf.mean():.2%}")
print("Null counts:\n", df_clean.isna().sum()[df_clean.isna().sum() > 0])
print("Raw income skewness (before outlier clip / log):", round(df_clean["annual_income"].skew(), 2))

# ==============================================================================
# 4. LEAKAGE-FREE STRATIFIED TRAIN / TEST SPLIT
# ==============================================================================
X_train, X_test, y_clf_tr, y_clf_te, y_reg_tr, y_reg_te = train_test_split(
    df_clean, y_clf, y_reg, test_size=0.20, stratify=y_clf, random_state=42
)

# ==============================================================================
# 5. CUSTOM LEAK-FREE FEATURE ENGINEER + CLIPPER (Fits quantiles ONLY on Train!)
# ==============================================================================
class BankingFeatureEngineer(BaseEstimator, TransformerMixin):
    """Clips extreme income outliers on train quantiles & adds domain DTI ratio."""

    def __init__(self, upper_quantile: float = 0.995):
        self.upper_quantile = upper_quantile

    def fit(self, X: pd.DataFrame, y=None):
        self.income_cap_ = X["annual_income"].quantile(self.upper_quantile)
        return self

    def transform(self, X: pd.DataFrame) -> pd.DataFrame:
        out = X.copy()
        out["annual_income"] = out["annual_income"].clip(upper=self.income_cap_)
        # Domain ratio: Debt-to-Income (handles missing income cleanly as NaN for imputer)
        out["dti_ratio"] = out["monthly_debt"] / out["annual_income"].clip(lower=1.0)
        return out


# Define feature groups by statistical & encoding semantics
num_skewed = ["annual_income", "monthly_debt"]
num_std = ["credit_score", "dti_ratio"]
ord_cols = ["credit_grade"]
nom_low_cols = ["loan_purpose"]
nom_high_cols = ["employer_sector"]

# ColumnTransformer applying distinct cleaning, log-transform, encoding, and scaling per group
preprocessor = ColumnTransformer(
    transformers=[
        # Skewed monetary cols -> median impute + missing indicator -> log1p -> RobustScaler
        ("skew_num", Pipeline([
            ("imp", SimpleImputer(strategy="median", add_indicator=True)),
            ("log", FunctionTransformer(np.log1p, feature_names_out="one-to-one")),
            ("scale", RobustScaler()),
        ]), num_skewed),
        # Bounded/ratio cols -> median impute + missing indicator -> StandardScaler
        ("std_num", Pipeline([
            ("imp", SimpleImputer(strategy="median", add_indicator=True)),
            ("scale", StandardScaler()),
        ]), num_std),
        # Ordinal grades: A(best=0) < B(1) < C(2) < D(3)
        ("ord_cat", OrdinalEncoder(categories=[["A", "B", "C", "D"]], handle_unknown="use_encoded_value", unknown_value=-1), ord_cols),
        # Low-cardinality nominal -> One-Hot Encoding (drop='first' prevents collinear Dummy Variable Trap)
        ("ohe_cat", OneHotEncoder(drop="first", handle_unknown="ignore", sparse_output=False), nom_low_cols),
        # High-cardinality nominal -> Out-of-Fold Smoothed Target Encoding (prevents overfitting!)
        ("tgt_cat", TargetEncoder(cv=5, smooth="auto", random_state=42), nom_high_cols),
    ],
    remainder="drop",
)

# ==============================================================================
# 6A. CLASSIFICATION PIPELINE: Loan Default Prediction (Imbalanced!)
# ==============================================================================
clf_logreg = Pipeline([
    ("fe", BankingFeatureEngineer(upper_quantile=0.995)),
    ("prep", preprocessor),
    ("model", LogisticRegression(class_weight="balanced", max_iter=1000, random_state=42)),
])
clf_gbdt = Pipeline([
    ("fe", BankingFeatureEngineer(upper_quantile=0.995)),
    ("prep", preprocessor),
    ("model", HistGradientBoostingClassifier(class_weight="balanced", max_depth=4, random_state=42)),
])

for name, pipe in [("Balanced LogisticRegression", clf_logreg), ("Balanced HistGBDT", clf_gbdt)]:
    pipe.fit(X_train, y_clf_tr)
    probs = pipe.predict_proba(X_test)[:, 1]
    preds = (probs >= 0.50).astype(int)
    print(f"[CLF] {name:26s} | PR-AUC: {average_precision_score(y_clf_te, probs):.4f} | ROC-AUC: {roc_auc_score(y_clf_te, probs):.4f} | F1@0.5: {f1_score(y_clf_te, preds):.4f}")

# ==============================================================================
# 6B. REGRESSION PIPELINE: Approved Credit Limit Prediction
# ==============================================================================
# TargetEncoder inside preprocessor adapts automatically to continuous y_reg_tr when target_type='continuous'!
reg_pipe = Pipeline([
    ("fe", BankingFeatureEngineer(upper_quantile=0.995)),
    ("prep", preprocessor),
    ("model", Ridge(alpha=1.0)),
])
reg_pipe.fit(X_train, y_reg_tr)
limit_preds = reg_pipe.predict(X_test)
print(f"[REG] Ridge Credit Limit           | MAE: ${mean_absolute_error(y_reg_te, limit_preds):,.2f} | R2: {r2_score(y_reg_te, limit_preds):.4f}")
```

#### Line-by-Line Walkthrough
- **Deterministic vs. Stateful Cleaning (`df_raw.duplicated()`, string parsing, `-999 -> NaN`):** Removing exact duplicates and parsing `"$50,000"` or `-999 -> NaN` depends strictly on *single-row schema rules*—zero statistics across rows are computed, so doing this before splitting introduces zero leakage.
- **`stratify=y_clf`:** Preserves the ~8–10% loan default ratio identically across `X_train` and `X_test`.
- **`BankingFeatureEngineer` (`fit` learns `self.income_cap_` ONLY on `X_train`):** Notice why `$50,000,000` is clipped inside a custom `TransformerMixin` rather than on the full table—even clipping percentiles (`0.995`) must be learned solely on `X_train`!
- **`SimpleImputer(strategy="median", add_indicator=True)`:** Fills missing incomes/scores using `X_train`'s median AND appends a binary `missingindicator` column so MNAR refusal-to-disclose signals survive for the classifier!
- **`FunctionTransformer(np.log1p)` $\to$ `RobustScaler()`:** Compresses heavy monetary right-skewness with $\ln(1 + x)$ before robust interquartile scaling.
- **`OrdinalEncoder(categories=[["A", "B", "C", "D"]])`:** Explicitly preserves risk ordering `A < B < C < D` rather than alphabetical luck.
- **`OneHotEncoder(drop="first", handle_unknown="ignore")`:** Eliminates the collinear Dummy Variable Trap for `LogisticRegression` / `Ridge` and safely maps unseen categories in production to all-zeros instead of crashing.
- **`TargetEncoder(cv=5, smooth="auto")`:** Uses internal 5-fold cross-fitting during `.fit(X_train, y_train)` so row `i`'s encoded `employer_sector` never uses row `i`'s own label, preventing catastrophic target leakage! *(Note: `sklearn` 1.3+ `TargetEncoder` automatically infers `binary` vs `continuous` `target_type` from `y`!)*

---

## 2.10 FAANG / MANGO Interview POV (Chapter 2)

> [!quote] Interview Gold — Q1 (ML Leakage / Meta & Stripe):
> **Q: A junior engineer ran `StandardScaler` and `SMOTE` on the full dataset, then ran 5-fold CV and got `ROC-AUC = 0.99`. In production, `ROC-AUC` collapsed to `0.64`. Explain both bugs.**
> **Ideal Senior Answer:** Classic **Preprocessing + Oversampling Data Leakage**: (1) Fitting `StandardScaler` globally leaked validation/test mean and variance into training; (2) far worse, running **SMOTE before splitting** interpolated synthetic minority samples *between* points that later ended up split across Train and Validation! The model simply memorized near-duplicate synthetic neighbors sitting millimeters away from validation frauds! Fix: wrap ALL scalers, imputers, target encoders, and `imblearn.pipeline.Pipeline` `SMOTE` inside the CV pipeline so they fit strictly on the 4 training folds of each split!

> [!quote] Interview Gold — Q2 (Encoding / Amazon):
> **Q: Why does `LabelEncoder` on `city = ["NYC", "LA", "Austin"]` ruin `LogisticRegression` and `KNN`, yet barely hurt `XGBoost`?**
> **Ideal Senior Answer:** `LabelEncoder` maps strings to arbitrary integers `{Austin: 0, LA: 1, NYC: 2}`. Linear models compute $w_{\text{city}} \cdot x_{\text{city}}$, falsely imposing a monotonic straight-line order (`NYC = 2 * LA`) and forcing `d(Austin, NYC) = 2 * d(Austin, LA)` in KNN! Decision Trees/XGBoost can isolate `LA` with two threshold splits (`city > 0.5` AND `city < 1.5`), compensating for arbitrary ordering—though One-Hot or Target/CatBoost encoding still yields cleaner, shallower trees!

> [!quote] Interview Gold — Q3 (Banking MNAR / FinTech):
> **Q: In bank loan applications, `employer_tenure` is missing on 18% of rows, and applicants with missing `employer_tenure` default at $3\times$ the baseline rate. What happens if you just run `SimpleImputer(strategy="median")`?**
> **Ideal Senior Answer:** Plain median imputation destroys the strongest risk signal! Missingness here is **MNAR** (unemployed or gig workers skip the field). Imputing median (`5 years`) disguises high-risk non-disclosers as stable 5-year employees! You MUST pass `add_indicator=True` (or feed raw `NaN` natively into XGBoost/LightGBM) so the missingness flag preserves the $3\times$ risk bump.


> [!tip] Chapter Navigation
> [[#📊 Classical Machine Learning: Zero to Principal ML Engineer Dashboard]] · Prev: [[#Chapter 1: ML Foundations, Learning Paradigms & Evaluation Metrics]] · Next: [[#Chapter 3: Loss Functions & Optimization (Gradient Descent Deep Dive)]]

---

# Chapter 3: Loss Functions & Optimization (Gradient Descent Deep Dive)

> [!info] Chapter Focus
> Machine Learning turns "learning from data" into **mathematical optimization**: define a smooth **[[Loss Function]]** measuring model error, then navigate its surface using **[[Gradient Descent]]** to reach the minimum. Understanding loss geometry explains *why* feature scaling accelerates convergence $100\times$, *why* Huber beats MSE on dirty banking outliers, and *when* analytical closed-form solutions collapse.

---

## 3.1 [[Loss Function]] vs. Cost Function & Core Loss Taxonomy

- **Loss Function $\ell(\hat{y}_i, y_i)$:** Error on **one single training sample**.
- **Cost / Objective Function $J(\theta)$:** Average loss over the dataset *plus* any regularization penalty: $J(\theta) = \frac{1}{N}\sum_{i=1}^N \ell(f_\theta(\mathbf{x}_i), y_i) + \lambda \Omega(\theta)$.

| Loss Function | Formula | Derivative wrt Prediction $\hat{y}$ | Optimal When |
|---|---|---|---|
| **MSE (L2 Loss)** | $\frac{1}{2}(\hat{y} - y)^2$ | $\hat{y} - y$ (grows linearly without bound!) | Gaussian clean noise; penalize large misses hard |
| **MAE (L1 Loss)** | $\lvert \hat{y} - y \rvert$ | $\text{sign}(\hat{y} - y) \in \{-1, +1\}$ (constant step!) | Heavy outliers; predicts conditional median |
| **[[Huber Loss]]** | $\begin{cases} \frac{1}{2}e^2 & \text{if } \lvert e \rvert \le \delta \\ \delta(\lvert e \rvert - \frac{1}{2}\delta) & \text{if } \lvert e \rvert > \delta \end{cases}$ | $\text{clip}(\hat{y} - y, -\delta, +\delta)$ | **Best of both:** Smooth quadratic near $0$ (fast convergence!) + capped gradient $\pm \delta$ on outliers! |
| **Log Loss (BCE)** | $-\big[y\ln \hat{p} + (1-y)\ln(1-\hat{p})\big]$ | $\hat{p} - y$ (wrt logit $z$!) | Calibrated binary probability & ranking |
| **[[Hinge Loss]]** | $\max(0,\; 1 - y\cdot z)$ ($y \in \{-1, +1\}$) | $-y$ if $y z < 1$, else **$0$** | Maximal-margin SVM classification (ignores confident points!) |

---

## 3.2 Why [[Gradient Descent]] Instead of Solving Equations Directly?

For OLS Linear Regression, calculus gives the **Normal Equation**: $\mathbf{w}^* = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}$. Why don't we just use closed-form equations everywhere?
1. **Cubic Matrix Inversion Bottleneck $O(d^3 + n d^2)$:** Inverting $\mathbf{X}^T\mathbf{X} \in \mathbb{R}^{d \times d}$ for $d = 100,000$ one-hot/hashed features takes $\sim 10^{15}$ operations and ~80 GB RAM just to store the matrix! Iterative GD costs only $O(n d)$ per pass.
2. **Non-Invertibility ($d > n$ or Multicollinearity):** If duplicate features exist or features exceed rows, $\mathbf{X}^T\mathbf{X}$ is singular (non-invertible).
3. **No Closed Form for Most Models:** Logistic Regression, Neural Networks, Huber Loss, and XGBoost have nonlinear transcendental equations with **no analytical closed-form root**—iterative gradient optimization is mandatory!

---

## 3.3 Geometry of Optimization: Bowls, Condition Numbers, Saddles & Divergence

### 1. Convexity, Condition Number & Why Feature Scaling Speeds Up GD
- **Convex Bowl (Linear/Logistic Regression, Linear SVM):** Any local minimum is guaranteed to be the **unique global minimum** ($\text{Hessian } \mathbf{H} \succeq 0$).
- **Condition Number ($\kappa = \lambda_{\max} / \lambda_{\min}$ of $\mathbf{X}^T\mathbf{X}$):** When feature 1 (`income` in `[10k, 500k]`) and feature 2 (`dti` in `[0.05, 0.8]`) are unscaled, the loss surface stretches into an **extremely skinny elliptical ravine**! Gradients point nearly perpendicular to the valley walls, forcing GD to **zig-zag violently across steep walls while crawling along the flat valley floor**. Standardizing features turns the stretched ravine into a round symmetric bowl ($\kappa \approx 1$), letting GD march straight to the center!
- **Saddle Points vs. Local Minima:** In high-dimensional non-convex spaces (e.g., $d = 10,000$), for a critical point $\nabla J = 0$ to be a true local minimum, *all* $10,000$ Hessian eigenvalues must be positive simultaneously (exponentially rare!). Most flat zero-gradient zones are **Saddle Points** (positive curvature along some axes, negative along others—like a horse saddle / Pringle chip).

### 2. Visual Plots: Learning Rate ($\alpha$) Regimes & Optimization Surfaces

![Gradient Descent Step-Size Regimes](assets/gd_learning_rate_regimes.png)

### 3. Batch GD vs. SGD vs. Mini-Batch GD + Momentum
- **Batch GD:** Computes exact gradient over all $N$ rows per update. Smooth convergence, **terrible for $N = 100\text{M}$ rows** (1 step per full disk scan!).
- **Stochastic GD (SGD):** Updates using **1 random sample** per step. Ultra-fast iterations, high variance noise helps bounce out of shallow saddles, noisy oscillation around minimum.
- **Mini-Batch GD ($B = 32\text{–}1024$):** Vectorized GPU/CPU sweet spot—low noise + cache/SIMD throughput!
- **Momentum ($v_t = \beta v_{t-1} + \nabla_\theta J(\theta_t),\; \theta_{t+1} = \theta_t - \alpha v_t$):** Accumulates exponential moving average of gradients ($\beta \approx 0.9$), **canceling zig-zag ravine oscillations** while accelerating steadily down consistent slopes!

---

### 4. Worked Numerical Example: 2 Iterations of Gradient Descent by Hand

> [!example] Worked Numerical: 2 Manual GD Steps on a 3-Point Dataset
> Dataset: $(x, y) \in \{(1, 2),\ (2, 4),\ (3, 6)\}$ (true relationship $y = 2x$).
> Model: $\hat{y}_i = w x_i + b$. Cost: $J(w, b) = \frac{1}{2n}\sum_{i=1}^n (w x_i + b - y_i)^2$.
> Initialize $w_0 = 0.0,\ b_0 = 0.0$, Learning Rate $\alpha = \mathbf{0.1}$.
>
> **Iteration 1:**
> - Predictions: $\hat{y} = [0, 0, 0]$; Errors $(\hat{y}_i - y_i) = [-2, -4, -6]$.
> - Initial Cost: $J_0 = \frac{(-2)^2 + (-4)^2 + (-6)^2}{2 \times 3} = \frac{56}{6} = \mathbf{9.3333}$.
> - Gradients:
>   $$\frac{\partial J}{\partial w} = \frac{1}{3}\big[(-2)(1) + (-4)(2) + (-6)(3)\big] = \frac{-28}{3} = \mathbf{-9.3333}$$
>   $$\frac{\partial J}{\partial b} = \frac{1}{3}\big[-2 - 4 - 6\big] = \frac{-12}{3} = \mathbf{-4.0000}$$
> - Parameter Update:
>   $$w_1 = 0.0 - 0.1(-9.3333) = \mathbf{0.9333}, \qquad b_1 = 0.0 - 0.1(-4.0) = \mathbf{0.4000}$$
>
> **Iteration 2:**
> - New Predictions ($0.9333 x + 0.4$): $[1.3333,\ 2.2667,\ 3.2000]$; Errors: $[-0.6667,\ -1.7333,\ -2.8000]$.
> - New Cost: $J_1 = \frac{0.4444 + 3.0044 + 7.8400}{6} = \mathbf{1.8815}$ *(dropped from 9.33 to 1.88 in 1 step!)*.
> - Gradients: $\frac{\partial J}{\partial w} = \frac{-0.6667(1) - 1.7333(2) - 2.8000(3)}{3} = \mathbf{-4.1778}$, $\frac{\partial J}{\partial b} = \mathbf{-1.7333}$.
> - Parameter Update:
>   $$w_2 = 0.9333 - 0.1(-4.1778) = \mathbf{1.3511}, \qquad b_2 = 0.4000 - 0.1(-1.7333) = \mathbf{0.5733}$$
>   *(Cost drops further to $\mathbf{0.4028}$ after Step 2!)*

---

### 5. Visuals & Mermaid Flowchart: Optimization Diagnostic Flow

```mermaid
flowchart TD
    GD["Run Gradient Descent / SGD"] --> Check{"Inspect Loss Curve Over Iterations"}
    Check -->|"Loss spikes to inf or NaN"| FixDiv["LR alpha too high OR features unscaled -> Scale features, cut alpha 10x, clip gradients"]
    Check -->|"Loss oscillates wildly without dropping"| FixOsc["Ill-conditioned ravine or tiny batch -> Standardize X, add Momentum, decay LR"]
    Check -->|"Loss drops glacially"| FixSlow["LR too small -> Increase alpha 3x or switch to closed-form/L-BFGS if small D"]
    Check -->|"Smooth monotonic drop to plateau"| Converged["Converged to minimum"]
```

### 6. Python Code (Scratch NumPy GD + Momentum vs. Scikit-Learn `SGDRegressor`)

```python
import numpy as np
from sklearn.linear_model import SGDRegressor
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

X = np.array([[1.0], [2.0], [3.0], [4.0], [5.0]])
y = np.array([2.1, 3.9, 6.2, 7.8, 10.1])

# ============================================================
# A. FROM-SCRATCH NUMPY: Mini-Batch GD with Momentum & Huber Option
# ============================================================
def fit_gd_momentum(X_in: np.ndarray, y_in: np.ndarray, lr: float = 0.05, beta: float = 0.9, epochs: int = 120):
    N, D = X_in.shape
    w = np.zeros(D)
    b = 0.0
    vw, vb = np.zeros(D), 0.0
    history = []

    for _ in range(epochs):
        err = (X_in @ w + b) - y_in                 # (N,)
        loss = 0.5 * np.mean(err ** 2)              # Half-MSE cost
        history.append(loss)
        dw = (X_in.T @ err) / N                     # (D,)
        db = np.mean(err)

        vw = beta * vw + dw                         # Momentum velocity update
        vb = beta * vb + db
        w -= lr * vw
        b -= lr * vb
    return w, b, history

w_np, b_np, hist = fit_gd_momentum(X, y)
print(f"Scratch Momentum GD -> w={w_np[0]:.4f}, b={b_np:.4f}, Final Cost={hist[-1]:.5f}")

# ============================================================
# B. PRODUCTION SCIKIT-LEARN: SGDRegressor (with mandatory Scaling!)
# ============================================================
sgd_pipe = make_pipeline(
    StandardScaler(),
    SGDRegressor(loss="huber", epsilon=1.35, penalty="l2", alpha=1e-4, learning_rate="invscaling", eta0=0.05, max_iter=2000, random_state=42)
)
sgd_pipe.fit(X, y)
print(f"Sklearn SGDRegressor (Huber) pred on x=6: {sgd_pipe.predict([[6.0]])[0]:.4f}")
```

#### Line-by-Line Walkthrough
- **`loss = 0.5 * np.mean(err ** 2)`**: Multiplying MSE by `1/2` cleanly cancels the factor of `2` from the power rule derivative, simplifying `dw` to `(X_in.T @ err) / N`.
- **`vw = beta * vw + dw; w -= lr * vw`**: Classical heavy-ball momentum smoothing gradient noise across steps.
- **`SGDRegressor(loss="huber", epsilon=1.35)`**: Production trick—passing `loss="huber"` makes linear SGD automatically cap gradients at `±1.35 * scale` on outlier banking points while remaining smoothly quadratic near `0`!

### 7. Shortcomings & 8. FAANG Interview POV (Chapter 3)

> [!warning] Shortcomings: Gradient Descent Pitfalls
> - **Unscaled Features Break GD:** One feature in millions alongside `[0, 1]` ratios explodes condition number $\kappa$ and causes NaNs unless scaled!
> - **Static LR Never Converges in SGD:** Fixed step size keeps noisy SGD bouncing permanently in a ball around the minimum—requires decaying schedule (`invscaling` / `cosine`) or adaptive Adam/L-BFGS.

> [!quote] Interview Gold — Q1 (Optimization / Google):
> **Q: Why does unscaled input data cripple Gradient Descent on Linear/Logistic Regression, and how does the Hessian condition number explain it mathematically?**
> **Ideal Senior Answer:** For MSE $J(w) = \frac{1}{2N}\|Xw - y\|_2^2$, the Hessian is $\mathbf{H} = \frac{1}{N}\mathbf{X}^T\mathbf{X}$. When one feature has scale $10^5$ and another has scale $10^{-1}$, the largest eigenvalue $\lambda_{\max}(\mathbf{H})$ is $\sim 10^{12}\times$ larger than $\lambda_{\min}(\mathbf{H})$ ($\kappa \gg 1$). Gradient Descent requires step size $\alpha < \frac{2}{\lambda_{\max}}$ to avoid diverging along the steep axis, which forces progress along the shallow axis (proportional to $\alpha \lambda_{\min} \sim \frac{1}{\kappa}$) to take billions of steps! `StandardScaler` equalizes column variances so $\kappa \to O(1)$.

> [!quote] Interview Gold — Q2 (Loss Design / Uber & Stripe):
> **Q: Why is Huber Loss preferred over both MSE and MAE when training gradient-based regression models on noisy real-world tabular data?**
> **Ideal Senior Answer:** MSE's gradient $\hat{y} - y$ grows unboundedly on extreme outliers, hijacking gradient steps; MAE's gradient $\pm 1$ stays constant even at $e = 0.0001$, causing step-size jitter around the minimum and lacking a smooth second derivative for Newton/L-BFGS solvers. **Huber Loss** acts quadratic ($\frac{1}{2}e^2$) for small errors $\lvert e \rvert \le \delta$ (smooth zero-gradient convergence!) and linear ($\delta(\lvert e \rvert - \frac{1}{2}\delta)$) for large errors $\lvert e \rvert > \delta$ (bounded $\pm \delta$ outlier gradient!).

---

> [!tip] Chapter Navigation
> [[#📊 Classical Machine Learning: Zero to Principal ML Engineer Dashboard]] · Prev: [[#Chapter 2: The End-to-End ML Workflow (Raw Dataset to Trained Model)]] · Next: [[#Chapter 4: Linear & Regularized Models]]

---

# Chapter 4: Linear & Regularized Models

> [!info] Chapter Focus
> Linear and Logistic models remain the **mandatory baseline and regulatory gold standard** across banking credit scorecards, ads CTR calibration, and A/B inference engines. Here you will derive OLS, Ridge, Lasso, and Logistic Regression from first principles, see geometrically **why L1 creates sparse zeros while L2 only shrinks**, and master collinearity and log-odds interpretation.

---

## 4.1 [[Linear Regression]]: OLS & MLE Derivation + Assumptions

### 1. Core Intuition & Real-World Examples
Models target $y$ as a weighted linear combination $\hat{y} = \mathbf{w}^T \mathbf{x} + b = \tilde{\mathbf{w}}^T \tilde{\mathbf{x}}$ (absorbing bias $b$ into $\tilde{\mathbf{w}}$ by prepending $x_0 = 1$). Used in banking econometric forecasting, pricing elasticities, and baseline calibration heads.

### 2. Mathematical Derivation (Matrix Calculus OLS)

> [!info] Derivation: Closed-Form Normal Equation $\mathbf{w}^* = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}$
> Define matrix loss $J(\mathbf{w}) = \frac{1}{2}\lVert \mathbf{y} - \mathbf{X}\mathbf{w} \rVert_2^2 = \frac{1}{2}(\mathbf{y} - \mathbf{X}\mathbf{w})^T(\mathbf{y} - \mathbf{X}\mathbf{w})$.
> Expand the quadratic form (remember $(\mathbf{w}^T\mathbf{X}^T\mathbf{y})^T = \mathbf{y}^T\mathbf{X}\mathbf{w}$ is a scalar!):
> $$J(\mathbf{w}) = \frac{1}{2}\Big(\mathbf{y}^T\mathbf{y} - 2\mathbf{w}^T\mathbf{X}^T\mathbf{y} + \mathbf{w}^T\mathbf{X}^T\mathbf{X}\mathbf{w}\Big)$$
> Differentiate wrt vector $\mathbf{w}$ using $\nabla_{\mathbf{w}}(\mathbf{w}^T\mathbf{a}) = \mathbf{a}$ and $\nabla_{\mathbf{w}}(\mathbf{w}^T\mathbf{A}\mathbf{w}) = 2\mathbf{A}\mathbf{w}$ (since $\mathbf{X}^T\mathbf{X}$ is symmetric):
> $$\nabla_{\mathbf{w}} J(\mathbf{w}) = -\mathbf{X}^T\mathbf{y} + \mathbf{X}^T\mathbf{X}\mathbf{w} = \mathbf{0}$$
> $$\implies \mathbf{X}^T\mathbf{X}\mathbf{w}^* = \mathbf{X}^T\mathbf{y} \implies \mathbf{w}^* = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}$$
> *Geometric Meaning:* Setting $\mathbf{X}^T(\mathbf{y} - \mathbf{X}\mathbf{w}^*) = \mathbf{0}$ forces the residual vector $\mathbf{e} = \mathbf{y} - \hat{\mathbf{y}}$ to be **strictly orthogonal** to every feature column in the column space of $\mathbf{X}$!

### 3. The 5 Classical Assumptions (**LINE + No Multicollinearity**)
1. **Linearity:** $\mathbb{E}[y \mid \mathbf{x}]$ is linear in parameters *(fix nonlinearity with Polynomial/Spline basis or Trees)*.
2. **Independence of Errors:** Residuals aren't autocorrelated *(violated in time-series—check Durbin–Watson)*.
3. **Normality of Residuals:** $\epsilon_i \sim \mathcal{N}(0, \sigma^2)$ *(needed for valid p-values / confidence intervals, NOT strictly required for point prediction!)*.
4. **Equal Variance (Homoscedasticity):** $\text{Var}(\epsilon_i \mid \mathbf{x}_i) = \sigma^2$ constant *(violated when variance fans out at high incomes—Heteroscedasticity; fix with `log(y)` or WLS)*.
5. **No Perfect Multicollinearity:** Columns of $\mathbf{X}$ are linearly independent *(otherwise $\mathbf{X}^T\mathbf{X}$ is singular and weights explode in opposite directions!)*.

---

## 4.2 [[Regularization]]: [[Ridge]] (L2), [[Lasso]] (L1) & ElasticNet

### 1. Mathematical Formulations
- **[[Ridge]] (L2 Penalty):** $\min_{\mathbf{w}} \frac{1}{2n}\lVert \mathbf{y} - \mathbf{X}\mathbf{w} \rVert_2^2 + \frac{\lambda}{2}\lVert \mathbf{w} \rVert_2^2 \implies \mathbf{w}_{\text{ridge}}^* = (\mathbf{X}^T\mathbf{X} + n\lambda \mathbf{I})^{-1}\mathbf{X}^T\mathbf{y}$.
  *(Notice adding $+n\lambda \mathbf{I}$ guarantees positive eigenvalues $\ge n\lambda > 0$, making $\mathbf{X}^T\mathbf{X} + n\lambda \mathbf{I}$ **ALWAYS invertible** even under perfect collinearity or $d > n$!)*
- **[[Lasso]] (L1 Penalty):** $\min_{\mathbf{w}} \frac{1}{2n}\lVert \mathbf{y} - \mathbf{X}\mathbf{w} \rVert_2^2 + \lambda \lVert \mathbf{w} \rVert_1$ (no closed form; solved via Coordinate Descent or ISTA Proximal Soft-Thresholding!).
- **ElasticNet:** Combines both: $\lambda_1 \lVert \mathbf{w} \rVert_1 + \frac{\lambda_2}{2}\lVert \mathbf{w} \rVert_2^2$ (keeps correlated feature groups together while zeroing irrelevant noise!).

### 2. Visual Geometric Proof: Why L1 Creates Exact Zeros While L2 Only Shrinks

![Geometric Proof: L1 Diamond vs. L2 Circle](assets/l1_lasso_vs_l2_ridge_geometry.png)
Because the L1 constraint $\lvert w_1 \rvert + \lvert w_2 \rvert \le t$ forms a **diamond with sharp corners lying directly on the coordinate axes**, the expanding elliptical MSE loss contours almost always **strike a sharp axis corner first**—forcing $w_2 = 0$ identically (**Automatic Feature Selection**)! Conversely, the L2 circle has **no corners**, so the ellipse touches at a smooth off-axis tangent where weights stay tiny yet non-zero!

*(Note: **Always standardize features before Ridge/Lasso** and **never penalize the intercept $b$**, otherwise regularization depends arbitrarily on feature units like dollars vs. cents!)*

---

## 4.3 [[Logistic Regression]]: Log-Odds, Sigmoid & MLE Derivation

### 1. Derivation from Odds & Bernoulli MLE

> [!info] Derivation: Log-Odds $\to$ Sigmoid $\to$ Exact Gradient $\frac{1}{N}\mathbf{X}^T(\hat{\mathbf{p}} - \mathbf{y})$
> Linear regression fails for binary probabilities $p \in [0, 1]$ because $\mathbf{w}^T\mathbf{x} + b \in (-\infty, +\infty)$.
> Define **Odds** $= \frac{p}{1 - p} \in (0, \infty)$ and take the natural log (**Log-Odds / Logit** $\in (-\infty, +\infty)$), modeling it linearly:
> $$\ln\left(\frac{p}{1 - p}\right) = \mathbf{w}^T\mathbf{x} + b = z \implies \frac{p}{1-p} = e^z \implies p = \frac{e^z}{1 + e^z} = \frac{1}{1 + e^{-z}} = \sigma(z)$$
>
> **Bernoulli Log-Likelihood Loss:** For $y_i \in \{0, 1\}$, $P(y_i \mid \mathbf{x}_i) = \hat{p}_i^{y_i}(1 - \hat{p}_i)^{1 - y_i}$ where $\hat{p}_i = \sigma(\mathbf{w}^T\mathbf{x}_i + b)$. Minimizing average negative log-likelihood gives Binary Cross-Entropy:
> $$J(\mathbf{w}, b) = -\frac{1}{N}\sum_{i=1}^N \Big[y_i \ln \hat{p}_i + (1 - y_i)\ln(1 - \hat{p}_i)\Big]$$
> Using $\frac{\partial \hat{p}_i}{\partial z_i} = \hat{p}_i(1 - \hat{p}_i)$:
> $$\frac{\partial \ell_i}{\partial z_i} = -\left(\frac{y_i}{\hat{p}_i} - \frac{1 - y_i}{1 - \hat{p}_i}\right)\hat{p}_i(1 - \hat{p}_i) = -\big[y_i(1 - \hat{p}_i) - (1 - y_i)\hat{p}_i\big] = \hat{p}_i - y_i$$
> Therefore, the exact matrix gradient is:
> $$\nabla_{\mathbf{w}} J = \frac{1}{N}\mathbf{X}^T(\hat{\mathbf{p}} - \mathbf{y}), \qquad \frac{\partial J}{\partial b} = \frac{1}{N}\sum_{i=1}^N (\hat{p}_i - y_i)$$
> **Bonus Interpretation:** Each weight $w_j$ equals the change in log-odds per unit increase in $x_j$, so $e^{w_j}$ is the exact **Odds Ratio**—making Logistic Regression the regulatory gold standard for banking credit explanations!

### 2. Multi-Class Logistic Regression: Softmax vs. One-vs-Rest (OvR)
- **Multinomial (Softmax):** Learns $K$ weight vectors jointly optimizing Categorical Cross-Entropy with $P(y=k \mid \mathbf{x}) = \frac{e^{\mathbf{w}_k^T \mathbf{x} + b_k}}{\sum_{j=1}^K e^{\mathbf{w}_j^T \mathbf{x} + b_j}}$ (`multi_class='multinomial'` default in modern `sklearn`). Produces coherent calibrated probabilities summing to `1.0`.
- **One-vs-Rest (OvR):** Trains $K$ independent binary classifiers ($k$ vs. not-$k$)—can suffer severe class imbalance per binary split and uncalibrated independent outputs before renormalization.

---

### 3. Worked Numericals (OLS + Logistic Step) & Mermaid Selection Flow

> [!example] Worked Numerical: OLS Closed Form + 1 Logistic Regression Update
> 1. **OLS on 3 Points** $(1, 2),\ (2, 3),\ (3, 5)$:
>    $\bar{x} = 2.0,\ \bar{y} = \frac{10}{3} = 3.3333$.
>    $$w_1 = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2} = \frac{(-1)(-1.3333) + 0 + (1)(1.6667)}{(-1)^2 + 0 + 1^2} = \frac{3.0}{2.0} = \mathbf{1.5000}$$
>    $$b = \bar{y} - w_1\bar{x} = 3.3333 - 1.5(2.0) = \mathbf{0.3333} \implies \hat{y} = 1.5x + 0.3333$$
> 2. **Logistic Step:** Given $\mathbf{x} = [2.0, -1.0]^T$, $y = 1$, $\mathbf{w} = [0.5, 0.5]^T$, $b = 0.0$, $\alpha = 0.5$:
>    - Logit $z = 0.5(2.0) + 0.5(-1.0) + 0 = \mathbf{0.5000}$.
>    - Probability $\hat{p} = \frac{1}{1 + e^{-0.5}} = \mathbf{0.6225}$.
>    - Error $\hat{p} - y = 0.6225 - 1.0 = \mathbf{-0.3775}$.
>    - Update: $\mathbf{w}_{\text{new}} = [0.5, 0.5] - 0.5(-0.3775)[2.0, -1.0] = \mathbf{[0.8775,\; 0.3112]}$, $b_{\text{new}} = \mathbf{0.1888}$.

```mermaid
flowchart TD
    Lin["Linear / Regularized Model Selection"] --> Target{"Continuous or Categorical Target?"}
    Target -->|"Categorical"| LogReg["LogisticRegression (Tune C = 1/lambda; penalty='l1'/'l2')"]
    Target -->|"Continuous"| Q1{"Are many features collinear or irrelevant?"}
    Q1 -->|"Mostly correlated informative features"| Ridge["Ridge (L2): Shrinks evenly, keeps all"]
    Q1 -->|"Need sparse feature selection"| Lasso["Lasso (L1): Zeros redundant noise features"]
    Q1 -->|"Both collinear AND sparse"| ENet["ElasticNet: L1 + L2 compromise"]
```

### 4. Python Code (Scratch NumPy Ridge, Lasso ISTA & Logistic vs. Scikit-Learn)

```python
import numpy as np
from sklearn.linear_model import Ridge, Lasso, LogisticRegression
from sklearn.preprocessing import StandardScaler

rng = np.random.default_rng(11)
X_reg = rng.normal(size=(120, 5))
# Only features 0 and 1 truly matter; features 2,3,4 are noise!
y_reg = 3.0 * X_reg[:, 0] - 2.0 * X_reg[:, 1] + rng.normal(0, 0.5, size=120)

# ============================================================
# A. FROM-SCRATCH NUMPY: Closed-Form Ridge & Soft-Threshold Lasso (ISTA)
# ============================================================
def fit_ridge_numpy(X: np.ndarray, y: np.ndarray, alpha: float = 1.0):
    N, D = X.shape
    X_aug = np.column_stack([np.ones(N), X])                  # Prepend 1s for unpenalized intercept!
    reg_eye = np.eye(D + 1)
    reg_eye[0, 0] = 0.0                                       # NEVER regularize intercept!
    theta = np.linalg.solve(X_aug.T @ X_aug + alpha * reg_eye, X_aug.T @ y)
    return theta[0], theta[1:]

def soft_threshold(v: np.ndarray, thresh: float) -> np.ndarray:
    """Proximal operator of L1 norm: shrinks toward 0 and clamps |v| <= thresh to exact 0."""
    return np.sign(v) * np.maximum(np.abs(v) - thresh, 0.0)

def fit_lasso_ista_numpy(X: np.ndarray, y: np.ndarray, lam: float = 0.2, lr: float = 0.05, iters: int = 500):
    N, D = X.shape
    w, b = np.zeros(D), 0.0
    for _ in range(iters):
        err = (X @ w + b) - y
        w = soft_threshold(w - lr * (X.T @ err) / N, lr * lam)
        b -= lr * np.mean(err)
    return b, w

b_r, w_r = fit_ridge_numpy(X_reg, y_reg, alpha=5.0)
b_l, w_l = fit_lasso_ista_numpy(X_reg, y_reg, lam=0.25)
print("Scratch Ridge weights:", w_r.round(3))
print("Scratch Lasso weights (zeros noise!):", w_l.round(3))

# ============================================================
# B. PRODUCTION SCIKIT-LEARN EQUIVALENTS
# ============================================================
sk_ridge = Ridge(alpha=5.0).fit(X_reg, y_reg)
sk_lasso = Lasso(alpha=0.25).fit(X_reg, y_reg)
assert np.allclose(w_r, sk_ridge.coef_, atol=1e-4)
assert np.allclose(w_l, sk_lasso.coef_, atol=1e-2)
print("Sklearn Lasso coefs:", sk_lasso.coef_.round(3))

# Binary Logistic Regression check
y_bin = (y_reg > 0).astype(int)
sk_log = LogisticRegression(C=1.0, penalty="l2").fit(StandardScaler().fit_transform(X_reg), y_bin)
print("Sklearn LogReg C=1.0 coefs:", sk_log.coef_.round(3))
```

#### Line-by-Line Walkthrough
- **`reg_eye[0, 0] = 0.0`**: Essential detail in Ridge—we must **exclude the bias/intercept column from regularization**, otherwise shrinking $b$ pulls all predictions artificially toward zero!
- **`soft_threshold(..., lr * lam)`**: **ISTA (Iterative Shrinkage-Thresholding Algorithm)** alternates a standard MSE gradient step with the exact L1 proximal operator $\text{sign}(v)\max(\lvert v \rvert - \gamma, 0)$—mathematically demonstrating *how* Lasso drives small noisy weights strictly to `0.0`!
- **`LogisticRegression(C=1.0)`**: Notice `scikit-learn` uses **inverse regularization strength $C = \frac{1}{\lambda}$**! Smaller `C` (`0.01`) = **stronger** regularization; larger `C` (`100.0`) = **weaker** regularization!

### 5. Shortcomings & 6. FAANG Interview POV (Chapter 4)

> [!warning] Shortcomings: Linear & Logistic Limitations
> - **Fails on Non-Linear Interactions Without Manual Engineering:** Cannot learn XOR or nonlinear thresholds like `age > 65 AND income < 30k` unless manually crossed (`PolynomialFeatures` or `WoE` binning).
> - **Logistic Regression Separation Explosion:** On **perfectly linearly separable** data without regularization (`penalty=None`), $\lVert \mathbf{w} \rVert \to \infty$ as the model pushes probabilities toward `0` and `1` infinitely! Regularization ($C$ finite) is always mandatory.

> [!quote] Interview Gold — Q1 (Banking / FinTech):
> **Q: If two features `annual_income` and `monthly_income * 12` are both fed into Lasso vs. Ridge, how do their coefficients behave?**
> **Ideal Senior Answer:** OLS explodes/becomes singular. **Ridge (L2)** splits the total weight evenly between both collinear copies ($w_1 \approx w_2 \approx w_{\text{true}}/2$), maximizing stability because $\frac{1}{2}w^2 + \frac{1}{2}w^2$ beats $w^2 + 0^2$! **Lasso (L1)** is indifferent between $(w, 0)$ and $(w/2, w/2)$ since $\lvert w \rvert + 0 = \lvert w/2 \rvert + \lvert w/2 \rvert$, so Lasso arbitrarily picks **one** and zeroes the other unpredictably across bootstrap samples! **ElasticNet** fixes this instability via L2 grouping + L1 sparsity.

> [!quote] Interview Gold — Q2 (Theory / Meta):
> **Q: Why does `scikit-learn`'s `LogisticRegression` apply L2 regularization by default, and what happens if `C` is increased from `0.01` to `10000`?**
> **Ideal Senior Answer:** Without L2 regularization, linearly separable features (very common in high-dimensional sparse one-hot text/ads features!) drive weights toward $\pm\infty$ to push $\sigma(z) \to 0/1$ and minimize log-loss indefinitely, causing numerical overflow and severe overfitting. Increasing $C = 1/\lambda$ from `0.01` to `10000` **weakens** regularization, reducing Bias while sharply raising Variance!


> [!tip] Chapter Navigation
> [[#📊 Classical Machine Learning: Zero to Principal ML Engineer Dashboard]] · Prev: [[#Chapter 3: Loss Functions & Optimization (Gradient Descent Deep Dive)]] · Next: [[#Chapter 5: Distance-Based & Probabilistic Models]]

---

# Chapter 5: Distance-Based & Probabilistic Models

> [!info] Chapter Focus
> Chapter 5 contrasts two fundamentally opposite non-tree philosophies: **non-parametric lazy instance lookup (`[[K-Nearest Neighbors (KNN)]]`)** and **ultra-fast generative probabilistic counting (`[[Naive Bayes]]`)**. Understanding why KNN collapses in high dimensions (`[[Curse of Dimensionality]]`) and why Naive Bayes survives correlated text while miscalibrating probabilities gives you instant answers for search, RAG similarity, and spam filtering interviews.

---

## 5.1 [[K-Nearest Neighbors (KNN)]]

### 1. Core Intuition & Real-World Examples
KNN stores the training dataset (`lazy learning`: **$O(1)$ training time**) and predicts a query point $\mathbf{x}_q$ at inference by finding the $K$ closest points in $\mathbf{X}_{\text{train}}$ and taking a majority vote (or weighted average in regression).
- **Production Examples:** Recommending similar credit products or lookalike bank cohorts, **ANN vector retrieval** (`HNSW`/`FAISS`—large-scale approximate KNN!), missing value imputation (`KNNImputer`), and anomaly distance scoring.

### 2. Distance Metrics, $K$ Trade-off & [[Curse of Dimensionality]]
- **Minkowski Distance ($L_p$):** $d_p(\mathbf{x}, \mathbf{z}) = \left(\sum_{j=1}^D \lvert x_j - z_j \rvert^p\right)^{1/p}$.
  - $p = 2$: **Euclidean ($L_2$)** — standard geometric distance (MUST standardize features first!).
  - $p = 1$: **Manhattan ($L_1$)** — grid/taxicab distance; less sensitive to single-axis spikes and preferred in higher dimensions!
  - **Cosine Distance:** $1 - \frac{\mathbf{x}\cdot \mathbf{z}}{\lVert \mathbf{x} \rVert_2 \lVert \mathbf{z} \rVert_2}$ — measures **angle**, ignoring document length/magnitude (gold standard for text/embeddings!).
- **Choosing $K$ (Visual Bias–Variance Boundary):**

  ![KNN Bias-Variance Boundary: K=1 vs K=15](assets/knn_k_bias_variance.png)
  *(Always pick **odd $K$** for binary classification to avoid tie votes, and tune via CV!)*

> [!info] Derivation: The [[Curse of Dimensionality]] (Why KNN Breaks as $D \to \infty$)
> Consider a unit hypercube $[0, 1]^D$. To capture a tiny fraction $r = 0.10$ (10%) of total training volume inside a local hypercube neighborhood of side length $\ell$:
> $$\ell^D = r \implies \ell = r^{1/D}$$
> - In $D = 2$: $\ell = 0.10^{1/2} = 0.316$ (search spans 32% of each axis).
> - In $D = 100$: $\ell = 0.10^{1/100} = \mathbf{0.977}$! You must stretch across **97.7% of the entire range of every single feature** just to capture 10% of the data—meaning **"nearest neighbors" are no longer local!**
> Worse, by Concentration of Measure, as $D \to \infty$, $\frac{d_{\max} - d_{\min}}{d_{\min}} \to 0$: **every point becomes nearly equidistant from every other point!** That also ruins **KD-Trees** and **Ball Trees**—once $D > 20$, spatial partitioning backtracks through almost every node, degrading lookup back to brute-force $O(N \cdot D)$!

---

## 5.2 [[Naive Bayes]] & [[Laplace Smoothing]]

### 1. Core Intuition & Real-World Examples
Instead of learning a direct boundary $P(y \mid \mathbf{x})$ (Discriminative), **Naive Bayes** is a **Generative** classifier learning the class-conditional distribution $P(\mathbf{x} \mid y)$ and prior $P(y)$, then inverting via Bayes' Theorem.
- **Production Examples:** Ultra-low-latency (`<1 ms`) spam/phishing screening, baseline text topic routing, real-time streaming threat tagging on embedded CPUs.

### 2. Mathematical Derivation & The "Naive" Assumption

> [!info] Derivation: Bayes Rule + Conditional Independence + Log-Space Stability
> By Bayes' Theorem:
> $$P(y = k \mid x_1, \dots, x_D) = \frac{P(y = k)\,P(x_1, \dots, x_D \mid y = k)}{P(x_1, \dots, x_D)} \propto P(y = k)\,P(x_1, \dots, x_D \mid y = k)$$
> Modeling the full joint distribution $P(x_1, \dots, x_D \mid y)$ requires exponential $O(2^D)$ parameters!
> Naive Bayes injects the **Conditional Independence Assumption**—assuming features $x_j$ are independent *given the class $y$*:
> $$P(x_1, \dots, x_D \mid y = k) \approx \prod_{j=1}^{D} P(x_j \mid y = k)$$
> Multiplying thousands of tiny probabilities ($10^{-4} \times 10^{-4} \dots$) underflows IEEE `float64` to `0.0`! Taking $\log(\cdot)$ turns products into stable sums:
> $$\hat{y} = \arg\max_{k} \left[\ln P(y = k) + \sum_{j=1}^{D} \ln P(x_j \mid y = k)\right]$$

- **Three Variants:**
  1. **Gaussian NB:** Continuous features modeled as $\mathcal{N}(\mu_{jk}, \sigma_{jk}^2)$ per feature per class.
  2. **Multinomial NB:** Integer word/token frequency counts (classic text/spam!).
  3. **Bernoulli NB:** Binary presence/absence indicators ($x_j \in \{0, 1\}$; explicitly penalizes absent keywords!).
- **[[Laplace Smoothing]] (Fixing the Zero-Frequency Catastrophe):**
  If the word `"crypto"` never appeared in training Ham emails (`count = 0`), then $P(\text{"crypto"} \mid \text{Ham}) = 0$, which **multiplies the entire posterior product to `0.0` regardless of 50 strong Ham clues**! Adding pseudocount $\alpha > 0$ ($\alpha=1$ = Laplace; $\alpha < 1$ = Lidstone) across vocabulary size $V$ fixes it:
  $$P(w \mid y = k) = \frac{\text{count}(w, k) + \alpha}{\sum_{w' \in V} \text{count}(w', k) + \alpha \lvert V \rvert}$$

---

### 3. Worked Numerical Example: Classifying a Spam Email by Hand

> [!example] Worked Numerical: Multinomial Naive Bayes with Laplace Smoothing ($\alpha = 1$)
> Training corpus: 6 emails (`3` Spam, `3` Ham $\implies P(\text{Spam}) = 0.5, P(\text{Ham}) = 0.5$). Vocabulary size $\lvert V \rvert = 5$: `{"free", "win", "money", "meeting", "project"}`.
> - **Spam counts** (total words $= 9$): `free: 3, win: 2, money: 3, meeting: 0, project: 1`. Denominator $= 9 + 1(5) = \mathbf{14}$.
> - **Ham counts** (total words $= 8$): `free: 0, win: 1, money: 0, meeting: 4, project: 3`. Denominator $= 8 + 1(5) = \mathbf{13}$.
>
> **Classify New Email:** `"free money meeting"` *(Notice `"meeting"` has 0 occurrences in Spam!)*
> - $P(\text{free} \mid \text{Spam}) = \frac{3 + 1}{14} = 0.2857, \quad P(\text{money} \mid \text{Spam}) = \frac{3 + 1}{14} = 0.2857, \quad P(\text{meeting} \mid \text{Spam}) = \frac{0 + 1}{14} = \mathbf{0.0714}$
>   $$\text{Score}(\text{Spam}) = 0.5 \times 0.2857 \times 0.2857 \times 0.0714 = \mathbf{0.002915}$$
> - $P(\text{free} \mid \text{Ham}) = \frac{0 + 1}{13} = 0.0769, \quad P(\text{money} \mid \text{Ham}) = \frac{0 + 1}{13} = 0.0769, \quad P(\text{meeting} \mid \text{Ham}) = \frac{4 + 1}{13} = \mathbf{0.3846}$
>   $$\text{Score}(\text{Ham}) = 0.5 \times 0.0769 \times 0.0769 \times 0.3846 = \mathbf{0.001138}$$
> - **Normalized Posterior:** $P(\text{Spam} \mid \text{email}) = \frac{0.002915}{0.002915 + 0.001138} = \mathbf{71.93\%} \implies \textbf{SPAM!}$ *(Without Laplace smoothing, `"meeting"` would have killed `Score(Spam)` to exact `0.0`!)*

---

### 4. Visuals & Mermaid Decision Flow + 5. Python Code (Scratch NumPy + Scikit-Learn)

```mermaid
flowchart TD
    M{"Fast Baseline: KNN vs. Naive Bayes"} --> Q1{"High-Dim Sparse Text / Word Counts (D > 10,000)?"}
    Q1 -->|"Yes"| NB["Multinomial / Bernoulli Naive Bayes (O(N*D) train, O(D) fast inference!)"]
    Q1 -->|"No, low-dim continuous (D < 20)"| Q2{"Need O(1) training or local non-linear decision boundary?"}
    Q2 -->|"Low inference QPS + low D"| KNN["KNN (with StandardScaler + odd K)"]
    Q2 -->|"High inference QPS / continuous Gaussian assumptions ok"| GNB["Gaussian Naive Bayes"]
```

```python
import numpy as np
from sklearn.neighbors import KNeighborsClassifier
from sklearn.naive_bayes import MultinomialNB

# ============================================================
# A. FROM-SCRATCH NUMPY: Vectorized KNN & Multinomial Naive Bayes
# ============================================================
class ScratchKNN:
    def __init__(self, k: int = 3):
        self.k = k

    def fit(self, X: np.ndarray, y: np.ndarray):
        self.X_tr, self.y_tr = X, y
        return self

    def predict(self, X_q: np.ndarray) -> np.ndarray:
        # Pairwise Euclidean distance: (M, 1, D) - (1, N, D) -> (M, N)
        dists = np.linalg.norm(X_q[:, None, :] - self.X_tr[None, :, :], axis=-1)
        nn_idx = np.argpartition(dists, kth=self.k - 1, axis=1)[:, :self.k]  # O(N) partial sort!
        nn_labels = self.y_tr[nn_idx]                                        # (M, k)
        return np.array([np.bincount(row).argmax() for row in nn_labels])

class ScratchMultinomialNB:
    def __init__(self, alpha: float = 1.0):
        self.alpha = alpha

    def fit(self, X_counts: np.ndarray, y: np.ndarray):
        self.classes_ = np.unique(y)
        V = X_counts.shape[1]
        self.log_priors_ = np.zeros(len(self.classes_))
        self.log_liks_ = np.zeros((len(self.classes_), V))
        for idx, c in enumerate(self.classes_):
            X_c = X_counts[y == c]
            self.log_priors_[idx] = np.log(len(X_c) / len(X_counts))
            word_counts = X_c.sum(axis=0) + self.alpha                       # Laplace smoothing!
            self.log_liks_[idx] = np.log(word_counts / word_counts.sum())
        return self

    def predict_proba(self, X_q: np.ndarray) -> np.ndarray:
        # Log-posterior up to normalization constant: (M, C)
        log_joint = X_q @ self.log_liks_.T + self.log_priors_
        log_joint -= log_joint.max(axis=1, keepdims=True)                    # Log-sum-exp shift
        probs = np.exp(log_joint)
        return probs / probs.sum(axis=1, keepdims=True)

# Verify Multinomial NB on our worked Spam Numerical!
# Counts per vocab [free, win, money, meeting, project]
X_train_nb = np.array([[3, 2, 3, 0, 1], [0, 1, 0, 4, 3]])                    # Aggregated spam/ham docs
# Expand to 3 spam + 3 ham balanced docs to match 0.5 prior
X_docs = np.array([[1,1,1,0,0], [1,1,1,0,0], [1,0,1,0,1], [0,1,0,2,1], [0,0,0,1,1], [0,0,0,1,1]])
y_docs = np.array([1, 1, 1, 0, 0, 0])                                        # 1=Spam, 0=Ham
X_test_email = np.array([[1, 0, 1, 1, 0]])                                   # "free money meeting"

nb_scratch = ScratchMultinomialNB(alpha=1.0).fit(X_docs, y_docs)
nb_sk = MultinomialNB(alpha=1.0).fit(X_docs, y_docs)
assert np.allclose(nb_scratch.predict_proba(X_test_email), nb_sk.predict_proba(X_test_email))
print("Worked Spam P(Spam | 'free money meeting'):", round(nb_sk.predict_proba(X_test_email)[0, 1], 4))

# Verify KNN
X_knn = np.array([[0,0], [0,1], [1,0], [5,5], [5,6], [6,5]], dtype=float)
y_knn = np.array([0, 0, 0, 1, 1, 1])
assert np.array_equal(ScratchKNN(k=3).fit(X_knn, y_knn).predict(np.array([[0.5, 0.5], [5.2, 5.2]])),
                      KNeighborsClassifier(n_neighbors=3).fit(X_knn, y_knn).predict(np.array([[0.5, 0.5], [5.2, 5.2]])))
print("Scratch KNN matches scikit-learn identically!")
```

#### Line-by-Line Walkthrough
- **`np.argpartition(dists, kth=self.k - 1, axis=1)[:, :self.k]`**: Uses Quickselect $O(N)$ instead of full $O(N \log N)$ `argsort` to extract the $K$ smallest indices—classic systems optimization!
- **`log_joint = X_q @ self.log_liks_.T + self.log_priors_`**: Notice how **Multinomial Naive Bayes inference is algebraically identical to a Linear Classifier** $\mathbf{X}\mathbf{W}^T + \mathbf{b}$ in log-space! That's why NB scores in microseconds!

### 6. Shortcomings & 7. FAANG Interview POV (Chapter 5)

> [!warning] Shortcomings: KNN vs. Naive Bayes
> - **KNN:** $O(N \cdot D)$ inference latency and massive RAM footprint (must ship entire training dataset to production unless indexed via HNSW/FAISS); fails completely above $D \sim 20$ without dimensionality reduction; dominated by unscaled large features.
> - **Naive Bayes:** **Severely uncalibrated extreme probabilities** (`0.999999` or `0.000001`) when correlated features are double-counted (e.g., `"San"` and `"Francisco"` multiply evidence twice despite 99% correlation!). Never trust raw Naive Bayes probabilities for pricing/eCPM without Platt/Isotonic calibration!

> [!quote] Interview Gold — Q1 (ML Fundamentals / Google):
> **Q: Why does Naive Bayes still achieve high classification accuracy even when its conditional independence assumption is blatantly violated (like adjacent correlated words in NLP)?**
> **Ideal Senior Answer:** Classification accuracy depends only on **which side of the decision boundary $\arg\max_k$ lands**, NOT on whether probability magnitudes are exact (Domingos & Pazzani, 1997)! Even when correlated features double-count evidence and push $P(\text{Spam} \mid x)$ from true `0.85` to an overconfident `0.9999`, the *ranking* between classes often stays intact—meaning accuracy stays strong while **Log Loss / calibration breaks**!

> [!quote] Interview Gold — Q2 (Systems / Meta):
> **Q: How do you accelerate KNN for 100 million 256-dimensional user embeddings in production?**
> **Ideal Senior Answer:** Exact KD-Trees / Ball-Trees collapse to $O(N)$ linear scan at $D = 256$ due to the Curse of Dimensionality! In production, we switch to **Approximate Nearest Neighbors (ANN)** such as **HNSW** (hierarchical small-world graph, $O(\log N)$ latency, ~99% recall) or **IVF-PQ** (`FAISS`/`ScaNN`, Voronoi clustering + Product Quantization cutting RAM $16\text{–}32\times$).

---

> [!tip] Chapter Navigation
> [[#📊 Classical Machine Learning: Zero to Principal ML Engineer Dashboard]] · Prev: [[#Chapter 4: Linear & Regularized Models]] · Next: [[#Chapter 6: Support Vector Machines (SVM)]]

---

# Chapter 6: Support Vector Machines (SVM)

> [!info] Chapter Focus
> While Logistic Regression settles for *any* line separating classes, **[[Support Vector Machines (SVM)]]** find the **unique widest street (Maximal Margin Hyperplane)** between classes, anchored solely by boundary **Support Vectors**, and unlock infinite-dimensional non-linear boundaries via the **[[Kernel Trick]]**.

---

## 6.1 Geometric Intuition & Primal / Dual Formulation

![SVM Maximal Margin Hyperplane & Support Vectors](assets/svm_margin_support_vectors.png)

### 1. Mathematical Derivation: Margin $\frac{2}{\lVert \mathbf{w} \rVert_2}$, Hinge Loss & Soft Margin $C$

> [!info] Derivation: Why Minimizing $\frac{1}{2}\lVert \mathbf{w} \rVert_2^2$ Maximizes the Street Width
> Label classes as $y_i \in \{-1, +1\}$. Place the decision hyperplane at $\mathbf{w}^T\mathbf{x} + b = 0$, and scale $(\mathbf{w}, b)$ so the closest positive and negative points sit on parallel margin planes $\mathbf{w}^T\mathbf{x}^+ + b = +1$ and $\mathbf{w}^T\mathbf{x}^- + b = -1$.
> Subtracting the two margin plane equations:
> $$\mathbf{w}^T(\mathbf{x}^+ - \mathbf{x}^-) = 2$$
> Projecting $(\mathbf{x}^+ - \mathbf{x}^-)$ onto the unit normal vector $\frac{\mathbf{w}}{\lVert \mathbf{w} \rVert_2}$ gives the exact perpendicular **street width (Margin)**:
> $$\text{Margin} = \frac{\mathbf{w}^T}{\lVert \mathbf{w} \rVert_2}(\mathbf{x}^+ - \mathbf{x}^-) = \frac{2}{\lVert \mathbf{w} \rVert_2}$$
> Maximizing $\frac{2}{\lVert \mathbf{w} \rVert_2}$ is strictly equivalent to minimizing the convex quadratic **$\frac{1}{2}\lVert \mathbf{w} \rVert_2^2$**!
>
> **Soft Margin ($C$) & Hinge Loss:** Real data isn't cleanly separable. Introducing slack violations $\xi_i \ge 0$ gives the Soft-Margin Primal problem:
> $$\min_{\mathbf{w}, b, \xi} \frac{1}{2}\lVert \mathbf{w} \rVert_2^2 + C \sum_{i=1}^{N} \xi_i \qquad \text{s.t. } y_i(\mathbf{w}^T\mathbf{x}_i + b) \ge 1 - \xi_i,\; \xi_i \ge 0$$
> Solving for $\xi_i$ directly yields the unconstrained **[[Hinge Loss]]** formulation:
> $$\min_{\mathbf{w}, b} \frac{1}{2N}\lVert \mathbf{w} \rVert_2^2 + \frac{C}{N}\sum_{i=1}^N \max\big(0,\; 1 - y_i(\mathbf{w}^T\mathbf{x}_i + b)\big)$$
> - **High $C$ (`C = 100`):** Huge penalty for margin violations $\implies$ narrow tight street (**Low Bias, High Variance** / sensitive to boundary outliers).
> - **Low $C$ (`C = 0.01`):** Tolerates a few misclassifications for a wide street (**High Bias, Low Variance**).

- **Dual Formulation Intuition:** Introducing Lagrange multipliers $\alpha_i \ge 0$ reveals that $\mathbf{w}^* = \sum_{i=1}^N \alpha_i y_i \mathbf{x}_i$, where **$\alpha_i > 0$ ONLY for Support Vectors** sitting inside or on the margin! Far-away easy points have $\alpha_i = 0$ and zero influence. And the dual objective depends **strictly on pairwise inner products $\mathbf{x}_i^T \mathbf{x}_j$**!

---

## 6.2 The [[Kernel Trick]]: Infinite Dimensions in $O(D)$ Time

What if classes form concentric circles (`x1^2 + x2^2 <= 1` vs `> 1`)—impossible to slice with a straight line in $\mathbb{R}^2$?
Mapping $\mathbf{x} \to \phi(\mathbf{x})$ explicitly into a high-dimensional feature space makes them linearly separable—**but** expanding $D=100$ features to degree-5 polynomials explodes to $\sim 96\text{ million}$ coordinates!

**The [[Kernel Trick]] (Mercer's Theorem):** Because the Dual SVM only needs inner products $\phi(\mathbf{x})^T \phi(\mathbf{z})$, a valid symmetric positive semi-definite kernel $K(\mathbf{x}, \mathbf{z})$ computes the exact dot product in higher-dimensional space **directly in original $O(D)$ coordinates without ever computing $\phi(\mathbf{x})$**!

> [!info] Derivation: Exact Degree-2 Polynomial Kernel Proof
> Consider $\mathbf{x} = [x_1, x_2]^T$ and $\mathbf{z} = [z_1, z_2]^T$ and kernel $K(\mathbf{x}, \mathbf{z}) = (\mathbf{x}^T \mathbf{z})^2$:
> $$(\mathbf{x}^T \mathbf{z})^2 = (x_1 z_1 + x_2 z_2)^2 = x_1^2 z_1^2 + 2 x_1 x_2 z_1 z_2 + x_2^2 z_2^2 = \phi(\mathbf{x})^T \phi(\mathbf{z})$$
> where $\phi(\mathbf{x}) = \big[x_1^2,\; \sqrt{2} x_1 x_2,\; x_2^2\big]^T \in \mathbb{R}^3$! Computing $(\mathbf{x}^T\mathbf{z})^2$ takes just 2 multiplies and 1 square—giving the exact 3D inner product effortlessly!

- **Common SVM Kernels Compared (Mercer PSD Kernels & Hyperparameters):**

![The SVM Kernel Trick: Lifting 2D Rings into Linearly Separable Space](assets/svm_kernel_trick_2d_to_3d.png)

| Kernel | Formula $K(\mathbf{x}, \mathbf{z})$ | Implicit Feature Space | Key Parameters | Best Used When & Exact Pitfalls |
|---|---|---|---|---|
| **Linear** | $\mathbf{x}^T \mathbf{z}$ | Original $\mathbb{R}^D$ | `C` | **High-D sparse text / $D \gg N$** (`LinearSVC` runs in $O(ND)$ instead of $O(N^2)$!). Zero non-linear curvature |
| **Polynomial** | $(\gamma \mathbf{x}^T \mathbf{z} + r)^d$ | All monomials up to degree $d$ | `degree` ($d$), `gamma`, `coef0` ($r$), `C` | Known polynomial feature interactions (NLP/Vision). High `degree >= 4` causes extreme numerical overflow & overfitting |
| **RBF / Gaussian** | $\exp\big(-\gamma \lVert \mathbf{x} - \mathbf{z} \rVert_2^2\big)$ | **Infinite-dim Taylor space** | `gamma` ($\gamma$), `C` | **Default non-linear SVM** on smooth medium-$N$ continuous data. High $\gamma$ $\implies$ tiny overfitting islands; low $\gamma$ $\implies$ underfits |
| **Sigmoid** | $\tanh(\gamma \mathbf{x}^T \mathbf{z} + r)$ | 2-layer neural proxy | `gamma`, `coef0`, `C` | Rarely used; **NOT strictly Positive Semi-Definite (violates Mercer's Theorem)** for many $(\gamma, r)$ pairs $\implies$ non-convex! |
| **Custom / String / Graph** | Domain-specific similarity matrix $K_{ij}$ | Sequence/Graph edit space | Precomputed Gram matrix | Bioinformatics (DNA alignment) / Graphs (`kernel='precomputed'`), requires careful PSD guarantee |

- **Hyperparameter Rules of Thumb (`gamma` & `C`):**
  - **High $\gamma$:** Narrow tiny bell around each support vector $\implies$ wiggly overfitting islands (**High Variance**).
  - **Low $\gamma$:** Broad smooth influence radius $\implies$ smooth near-linear boundary (**High Bias**).
  - Always use `gamma="scale"` ($1 / (D \cdot \text{Var}(X))$) after `StandardScaler` as your baseline!

---

### 3. Worked Numerical Example: Margin, Hinge Loss & RBF Similarity

> [!example] Worked Numerical: Hand SVM Calculations
> Suppose a trained Linear SVM has $\mathbf{w} = [3.0,\ 4.0]^T$ and $b = -5.0$:
> 1. **Margin Width:** $\lVert \mathbf{w} \rVert_2 = \sqrt{3^2 + 4^2} = \mathbf{5.0} \implies \text{Margin} = \frac{2}{5.0} = \mathbf{0.40}$.
> 2. **Support Vector & Hinge Loss Check:**
>    - Point $A = (2, 1),\ y_A = +1$: $\mathbf{w}^T\mathbf{x}_A + b = 3(2) + 4(1) - 5 = +5 \implies y_A z_A = +5 \ge 1 \implies \text{Hinge Loss} = \max(0, 1 - 5) = \mathbf{0}$ (safely outside margin!).
>    - Point $B = (1, 0.4),\ y_B = +1$: $\mathbf{w}^T\mathbf{x}_B + b = 3(1) + 4(0.4) - 5 = -0.4 \implies y_B z_B = -0.4 \implies \text{Hinge Loss} = \max(0, 1 - (-0.4)) = \mathbf{1.40}$ (violated margin AND wrong side!).
> 3. **RBF Kernel Similarity** between $\mathbf{x} = [1, 0]^T$ and $\mathbf{z} = [2, 1]^T$ with $\gamma = 0.5$:
>    $$K(\mathbf{x}, \mathbf{z}) = \exp\big(-0.5 \cdot ((1-2)^2 + (0-1)^2)\big) = e^{-0.5(2)} = e^{-1} = \mathbf{0.3679}$$

---

### 4. Mermaid Decision Flow & 5. Python Code (Scratch Hinge-Loss Subgradient SVM + Scikit-Learn)

```mermaid
flowchart TD
    SVM["Considering SVM?"] --> Size{"Dataset size N?"}
    Size -->|"N > 100,000 rows"| Warn["DO NOT use kernel SVC (O(N^2-N^3) blowup!) -> Use LinearSVC, LogisticRegression, or XGBoost"]
    Size -->|"N <= 50,000 rows"| Scale["Mandatory: StandardScaler inside Pipeline!"]
    Scale --> Lin{"Linearly separable or high-D sparse text?"}
    Lin -->|"Yes"| LSVC["LinearSVC (O(N*D) fast primal solver)"]
    Lin -->|"No, complex medium-N non-linear"| RBF["SVC(kernel='rbf', C=..., gamma=...) + CalibratedClassifierCV if probs needed"]
```

```python
import numpy as np
from sklearn.datasets import make_moons
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.svm import LinearSVC, SVC

# ============================================================
# A. FROM-SCRATCH NUMPY: Linear SVM via Subgradient Hinge Loss
# ============================================================
class ScratchLinearSVM:
    def __init__(self, C: float = 1.0, lr: float = 0.01, epochs: int = 500):
        self.C, self.lr, self.epochs = C, lr, epochs

    def fit(self, X: np.ndarray, y_zero_one: np.ndarray):
        # Convert {0, 1} labels to {-1, +1} required by Hinge Loss!
        y = np.where(y_zero_one == 0, -1.0, 1.0)
        N, D = X.shape
        self.w = np.zeros(D)
        self.b = 0.0
        for _ in range(self.epochs):
            margins = y * (X @ self.w + self.b)                    # (N,)
            violated = margins < 1.0                               # Active Hinge Loss indicator
            # Subgradient of (0.5 * ||w||^2 + C * sum(max(0, 1 - y*(wx+b)))) / N
            dw = (self.w / N) - (self.C / N) * (X[violated].T @ y[violated])
            db = -(self.C / N) * np.sum(y[violated])
            self.w -= self.lr * dw
            self.b -= self.lr * db
        return self

    def predict(self, X: np.ndarray) -> np.ndarray:
        return ((X @ self.w + self.b) >= 0.0).astype(int)

# Compare Linear vs. RBF Kernel SVM on non-linear concentric Moons!
X, y = make_moons(n_samples=300, noise=0.18, random_state=42)
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.25, stratify=y, random_state=42)

scaler = StandardScaler()
X_tr_s, X_te_s = scaler.fit_transform(X_tr), scaler.transform(X_te)

scratch_lin = ScratchLinearSVM(C=10.0, lr=0.05, epochs=800).fit(X_tr_s, y_tr)
sk_lin = make_pipeline(StandardScaler(), LinearSVC(C=1.0, random_state=42)).fit(X_tr, y_tr)
sk_rbf = make_pipeline(StandardScaler(), SVC(kernel="rbf", C=1.0, gamma="scale", probability=True, random_state=42)).fit(X_tr, y_tr)

print(f"Scratch Linear SVM Moons Acc: {np.mean(scratch_lin.predict(X_te_s) == y_te):.4f}")
print(f"Sklearn LinearSVC Moons Acc:  {sk_lin.score(X_te, y_te):.4f}")
print(f"Sklearn RBF SVC Moons Acc:    {sk_rbf.score(X_te, y_te):.4f}")  # Jumps from ~85% -> ~97%!
```

#### Line-by-Line Walkthrough
- **`y = np.where(y_zero_one == 0, -1.0, 1.0)`**: Hinge Loss requires signed labels $\{-1, +1\}$, never $\{0, 1\}$.
- **`violated = margins < 1.0`**: Exact Support-Vector subgradient mask—points outside the margin ($y_i z_i \ge 1$) exert **zero Hinge Loss gradient**, leaving only $\mathbf{w}$ decay pulling the street wider!
- **`SVC(kernel="rbf", probability=True)`**: Note that raw SVMs output signed margin distances (`decision_function`), NOT probabilities! Enabling `probability=True` runs an internal **5-fold cross-validated Platt Scaling** logistic fit on top of distances—making `.fit()` **$5\times$ slower**!

### 6. Shortcomings & 7. FAANG Interview POV (Chapter 6)

> [!warning] Shortcomings: Why Kernel SVMs Lost Tabular Dominance to XGBoost
> 1. **Quadratic/Cubic Training Scaling $O(N^2\text{–}N^3)$:** Storing and solving the $N \times N$ kernel matrix on $N = 1,000,000$ banking rows requires terabytes of RAM and days of compute!
> 2. **Not Naturally Probabilistic:** Raw outputs are unbounded distances; Platt Scaling adds latency and assumes sigmoid calibration shape.
> 3. **Sensitive to Feature Scaling & Mixed Types:** Breaks completely without standardization and struggles on messy uncleaned `NaN`s and mixed categoricals compared to GBDTs.

> [!quote] Interview Gold — Q1 (Theory / Google):
> **Q: How do SVM and Logistic Regression differ in their sensitivity to confident points and outliers?**
> **Ideal Senior Answer:** Logistic Regression's BCE gradient $(\sigma(z) - y)$ decays exponentially yet **never hits exact zero**—meaning every single point (even far confident ones) pulls on the boundary slightly. SVM's **Hinge Loss** hits exact zero for all points outside the margin ($y_i z_i \ge 1$), so **only Support Vectors** determine the boundary! However, if a gross outlier lies deeply on the *wrong* side of the margin, Hinge Loss grows linearly without bound just like BCE, pulling the soft margin unless $C$ is small.

> [!quote] Interview Gold — Q2 (Hyperparameters / Meta):
> **Q: Explain the Bias-Variance behavior of `C` and `gamma` in an RBF SVM.**
> **Ideal Senior Answer:** **`C`** controls misclassification penalty: small `C` widens the margin allowing slack violations (High Bias, Low Variance); huge `C` forces classifying every point cleanly (Low Bias, High Variance). **`gamma`** controls the inverse radius of each RBF Gaussian bump $\exp(-\gamma \lVert x - z \rVert^2)$: tiny `gamma` makes wide smooth influence across space (High Bias); huge `gamma` shrinks each support vector's bubble so closely around itself that the model draws tiny isolated islands around every training point (extreme High Variance / overfitting!).

> [!quote] Interview Gold — Q3 (Kernel Choice & Scaling / Amazon):
> **Q: When do you pick a Linear Kernel (`LinearSVC`) over an RBF Kernel (`SVC(kernel='rbf')`), and why can't you just compute explicit polynomial features instead of using a Kernel?**
> **Ideal Senior Answer:** Pick **`LinearSVC`** whenever $D$ is already huge (e.g., 50,000 TF-IDF text features) or $N > 50,000$: high-dimensional sparse data is usually already linearly separable, and `LinearSVC` solves the primal directly in $O(N \cdot D_{\text{nonzero}})$ without building an $N \times N$ Gram matrix! Pick **`RBF SVC`** on smaller ($N < 30\text{k}$), low/medium-$D$ continuous data with curved boundaries. Using the Kernel Trick avoids materializing $\binom{D+d}{d}$ explicit polynomial coordinates (or infinite-dimensional RBF coordinates!) while evaluating exact inner products in $O(D)$.


> [!tip] Chapter Navigation
> [[#📊 Classical Machine Learning: Zero to Principal ML Engineer Dashboard]] · Prev: [[#Chapter 5: Distance-Based & Probabilistic Models]] · Next: [[#Chapter 7: Tree-Based Models & Ensemble Learning (FAANG Tabular Favorites)]]

---

# Chapter 7: Tree-Based Models & Ensemble Learning (FAANG Tabular Favorites)

> [!info] Chapter Focus
> In FAANG, Stripe, and Banking tabular ML systems, **Gradient Boosted Decision Trees (`[[XGBoost]]`, `[[LightGBM]]`, `[[CatBoost]]`)** and **[[Random Forest]]** win almost every structured benchmark over Deep Neural Networks (*Grinsztajn et al., 2022*). You will master impurity math, derive XGBoost's second-order Newton leaf weights from Taylor expansion, understand why Bagging attacks Variance while Boosting attacks Bias, and learn banking-grade monotonic constraints and extrapolation traps.

---

## 7.1 [[Decision Trees]]: [[Gini Impurity]], Entropy, Information Gain, Variance Reduction & Pruning

### 1. Core Intuition & Geometric Reality
A Decision Tree partitions feature space recursively via greedy **axis-aligned threshold rules** (`credit_score < 650`, `dti >= 0.42`) into pure rectangular leaves.

![Decision Boundary Geometry: Axis-Aligned Tree Stairs vs. Smooth Linear Hyperplane](assets/tree_axis_aligned_vs_linear.png)

### 2. How Decision Trees Are Evaluated: CART (`Gini`) vs. `Entropy` / `Information Gain` vs. `Gain Ratio` vs. `Variance Reduction`

![Decision Tree Impurity Criteria: Gini vs. Entropy vs. Misclassification Error](assets/gini_vs_entropy_curves.png)

1. **[[Gini Impurity]] (CART Default — Classification):** Probability that two randomly drawn items from a node with class proportions $p_k$ get mislabeled:
   $$\text{Gini}(S) = 1 - \sum_{k=1}^{K} p_k^2 \qquad \big(\text{Binary: } 2p(1 - p) \in [0, 0.5]\big)$$
   $$\Delta \text{Gini}(S, t) = \text{Gini}(S) - \left(\frac{\lvert S_L \rvert}{\lvert S \rvert}\text{Gini}(S_L) + \frac{\lvert S_R \rvert}{\lvert S \rvert}\text{Gini}(S_R)\right)$$
2. **Shannon Entropy & Information Gain (ID3 / C4.5 — Classification):** Measures expected surprise/bits needed to encode class labels:
   $$H(S) = -\sum_{k=1}^{K} p_k \log_2(p_k) \in [0, \log_2 K], \qquad \text{IG}(S, A) = H(S) - \sum_{v \in \{\text{L}, \text{R}\}} \frac{\lvert S_v \rvert}{\lvert S \rvert} H(S_v)$$
3. **Gain Ratio (C4.5 Fix for High-Cardinality IDs):** Raw Information Gain is biased toward splitting on high-cardinality features like `customer_id` or `zip_code` (creating 1,000 tiny pure leaves of size 1!). C4.5 normalizes IG by **Split Information** (entropy of the partition sizes themselves):
   $$\text{SplitInfo}(S, A) = -\sum_{v} \frac{\lvert S_v \rvert}{\lvert S \rvert}\log_2\left(\frac{\lvert S_v \rvert}{\lvert S \rvert}\right), \qquad \text{GainRatio}(S, A) = \frac{\text{IG}(S, A)}{\text{SplitInfo}(S, A)}$$
4. **Decision Tree Regressor — Variance / MSE Reduction:**
   For continuous targets $y \in \mathbb{R}$, each leaf predicts the **sample mean** $\bar{y}_{\text{leaf}} = \frac{1}{N_{\text{leaf}}}\sum_{i \in \text{leaf}} y_i$. Impurity of node $S$ is the within-node **Variance (MSE around the mean)**:
   $$\text{Var}(S) = \frac{1}{\lvert S \rvert}\sum_{i \in S} (y_i - \bar{y}_S)^2$$
   The best split $(j, t)$ maximizes **Variance Reduction**:
   $$\Delta \text{Var}(S, t) = \text{Var}(S) - \left(\frac{\lvert S_L \rvert}{\lvert S \rvert}\text{Var}(S_L) + \frac{\lvert S_R \rvert}{\lvert S \rvert}\text{Var}(S_R)\right)$$

| Criterion / Algorithm | Formula / Core Metric | Split Structure | Key Advantage | Exact Shortcoming / Bias |
|---|---|---|---|---|
| **CART (`Gini`)** | $1 - \sum p_k^2$ | Strictly **Binary splits** ($x_j \le t$) | Fastest to compute (squaring vs. $\log_2$); handles continuous & missing values cleanly | Slightly favors larger/majority partition compared to Entropy |
| **ID3 (`Entropy` / IG)** | $-\sum p_k \log_2 p_k$ | Multi-way categorical splits | Clean information-theoretic bit interpretation | **Biased toward high-cardinality IDs** (`customer_id`); no native continuous split handling |
| **C4.5 (`Gain Ratio`)** | $\text{IG} / \text{SplitInfo}$ | Binary + multi-way | Fixes ID3 high-cardinality bias; handles continuous thresholds & pruning | Can over-penalize very unbalanced tiny splits where `SplitInfo` $\to 0$ |
| **CART Regressor (`Variance Reduction`)** | $\text{Var}(S) - \sum \frac{N_v}{N}\text{Var}(S_v)$ | Strictly Binary splits | Exact MSE minimization; piecewise-constant smoothable by ensembles | Sensitive to extreme $y$ outliers (use `criterion="absolute_error"` for MAE median splits!); **zero extrapolation** |

### 3. Pre-Pruning vs. Cost-Complexity Post-Pruning (`ccp_alpha`)

Unconstrained trees keep splitting until every training leaf has 1 noisy point (**100% train accuracy, terrible test overfitting**!).
- **Pre-Pruning (Early Stopping During Growth):** Halts splitting early using hyperparameters:
  - `max_depth`: Caps vertical splits (e.g., `3–8`).
  - `min_samples_split`: Minimum samples required to consider splitting an internal node.
  - `min_samples_leaf`: Minimum samples required in both resulting child leaves (critical smoothness knob!).
  - `min_impurity_decrease`: Rejects any split whose weighted gain falls below threshold $\tau$.
  - *Shortcoming — The Horizon Effect:* Stopping early may miss a super-informative XOR-like 2-step interaction hidden behind a weak first split!
- **Post-Pruning (Cost-Complexity / Weakest-Link Pruning via `ccp_alpha`):**
  1. First grow the **full overfitted tree $T_0$** (avoiding the Horizon Effect!).
  2. Iteratively prune weakest subtrees minimizing total **Cost-Complexity Objective**:
     $$R_\alpha(T) = R(T) + \alpha \lvert T_{\text{leaves}} \rvert$$
     where $R(T)$ is total training impurity/error and $\alpha \ge 0$ (`ccp_alpha`) penalizes each extra leaf!
  3. Use `cost_complexity_pruning_path(X_train, y_train)` to extract candidate $\alpha$ values and select optimal $\alpha^*$ maximizing **Validation Score**!

![Cost-Complexity Post-Pruning: Accuracy vs. ccp_alpha](assets/tree_ccp_alpha_pruning.png)

### 4. Worked Numericals: Gini vs. Entropy/IG vs. Regressor Variance Reduction

> [!example] Worked Numerical A: Banking Loan Default Classification Split (Gini vs. Entropy & Gain Ratio)
> Root node has **$N = 10$ loan applicants**: `4 Defaults (+)` and `6 Paid (-)`.
> Candidate split: `Credit_Score < 650`.
> - **Left Child (`< 650`):** $4$ applicants (`3 Defaults, 1 Paid`).
> - **Right Child (`>= 650`):** $6$ applicants (`1 Default, 5 Paid`).
>
> **Method 1 — CART Gini Impurity:**
> - $\text{Gini}(\text{Root}) = 1 - (0.4^2 + 0.6^2) = \mathbf{0.4800}$.
> - $\text{Gini}(L) = 1 - \big((3/4)^2 + (1/4)^2\big) = \mathbf{0.3750}$; $\text{Gini}(R) = 1 - \big((1/6)^2 + (5/6)^2\big) = \mathbf{0.2778}$.
> - Weighted Child Gini $= 0.4(0.3750) + 0.6(0.2778) = \mathbf{0.3167} \implies \mathbf{\Delta \text{Gini} = 0.4800 - 0.3167 = 0.1633}$.
>
> **Method 2 — Shannon Entropy, Information Gain & Gain Ratio:**
> - $H(\text{Root}) = -\big(0.4\log_2(0.4) + 0.6\log_2(0.6)\big) = \mathbf{0.9710\text{ bits}}$.
> - $H(L) = -\big(0.75\log_2(0.75) + 0.25\log_2(0.25)\big) = \mathbf{0.8113}$; $H(R) = -\big(\frac{1}{6}\log_2\frac{1}{6} + \frac{5}{6}\log_2\frac{5}{6}\big) = \mathbf{0.6500}$.
> - Weighted Child Entropy $= 0.4(0.8113) + 0.6(0.6500) = \mathbf{0.7145}$.
> - **Information Gain:** $\text{IG} = 0.9710 - 0.7145 = \mathbf{0.2564\text{ bits}}$.
> - **Gain Ratio:** $\text{SplitInfo} = -(0.4\log_2 0.4 + 0.6\log_2 0.6) = 0.9710 \implies \text{GainRatio} = \frac{0.2564}{0.9710} = \mathbf{0.2641}$.

> [!example] Worked Numerical B: Decision Tree Regressor Variance Reduction (Credit Limit Prediction)
> Predict approved `Credit_Limit ($k)` from `Income`: `(Income, Limit) = [(30k, 15), (40k, 25), (80k, 65), (100k, 75)]`.
> Candidate split: `Income < 55k`.
> - **Root:** $\bar{y} = \frac{15+25+65+75}{4} = \mathbf{45.0}$, $\text{Var}(\text{Root}) = \frac{(-30)^2 + (-20)^2 + 20^2 + 30^2}{4} = \frac{2600}{4} = \mathbf{650.0}$.
> - **Left (`< 55k`: `[15, 25]`):** $\bar{y}_L = \mathbf{20.0}$, $\text{Var}(L) = \frac{(-5)^2 + 5^2}{2} = \mathbf{25.0}$.
> - **Right (`>= 55k`: `[65, 75]`):** $\bar{y}_R = \mathbf{70.0}$, $\text{Var}(R) = \frac{(-5)^2 + 5^2}{2} = \mathbf{25.0}$.
> - **Weighted Child Variance** $= 0.5(25.0) + 0.5(25.0) = \mathbf{25.0}$.
> - **Variance Reduction** $= 650.0 - 25.0 = \mathbf{625.0}$ *(96.2% variance eliminated in 1 split!)*.

---

## 7.2 Bagging vs. Boosting & [[Random Forest]]

### 1. Variance Reduction Proof & Why Feature Subsampling Matters

> [!info] Derivation: Bagging Variance & Out-of-Bag (OOB) Probability
> Suppose we train $B$ deep unpruned trees, each with prediction variance $\sigma^2$ and pairwise correlation $\rho \in [0, 1]$ between any two trees. The variance of the ensemble average $\frac{1}{B}\sum_{b=1}^B T_b$ is:
> $$\text{Var}\left(\frac{1}{B}\sum_{b=1}^B T_b\right) = \rho \sigma^2 + \frac{1 - \rho}{B}\sigma^2$$
> As $B \to \infty$, the second term vanishes, leaving the floor **$\rho \sigma^2$**! If one dominant feature (`fico_score`) sits at the root of *every* bootstrapped tree, $\rho$ stays high! **[[Random Forest]]** breaks correlation $\rho$ by sampling only **$m \approx \sqrt{p}$** features (classification) or **$p/3$** (regression) randomly at *each* split!
>
> **Out-of-Bag (OOB) Validation:** Drawing $N$ samples with replacement leaves each point unselected with probability $(1 - \frac{1}{N})^N \xrightarrow{N\to\infty} e^{-1} \approx \mathbf{36.8\%}$. Every tree can be evaluated on its held-out 36.8% OOB samples for free validation!

---

## 7.3 Gradient Boosting: [[XGBoost]], [[LightGBM]] & [[CatBoost]]

### 1. Second-Order Taylor Expansion Derivation (Why XGBoost Crushes Plain GBDT)

> [!info] Derivation: XGBoost Exact Optimal Leaf Weight & Split Gain
> Additive ensemble: $\hat{y}_i^{(t)} = \hat{y}_i^{(t-1)} + \eta\, f_t(\mathbf{x}_i)$, minimizing regularized objective:
> $$\mathcal{L}^{(t)} = \sum_{i=1}^N \ell\big(y_i,\; \hat{y}_i^{(t-1)} + f_t(\mathbf{x}_i)\big) + \gamma T + \frac{1}{2}\lambda \sum_{j=1}^{T} w_j^2$$
> Apply a **2nd-order Taylor expansion** around $\hat{y}_i^{(t-1)}$ where $g_i = \partial_{\hat{y}^{(t-1)}} \ell(y_i, \hat{y}^{(t-1)})$ (gradient) and $h_i = \partial^2_{\hat{y}^{(t-1)}} \ell(y_i, \hat{y}^{(t-1)})$ (Hessian curvature!):
> $$\mathcal{L}^{(t)} \approx \sum_{j=1}^{T} \left[\left(\sum_{i \in I_j} g_i\right) w_j + \frac{1}{2}\left(\sum_{i \in I_j} h_i + \lambda\right) w_j^2\right] + \gamma T = \sum_{j=1}^{T}\left[G_j w_j + \frac{1}{2}(H_j + \lambda)w_j^2\right] + \gamma T$$
> Taking $\frac{\partial \mathcal{L}^{(t)}}{\partial w_j} = 0$ yields the exact **closed-form optimal leaf weight** and minimum loss:
> $$w_j^* = -\frac{G_j}{H_j + \lambda}, \qquad \mathcal{L}_{\min}^{(t)} = -\frac{1}{2}\sum_{j=1}^{T}\frac{G_j^2}{H_j + \lambda} + \gamma T$$
> Therefore, splitting a leaf $(G_L + G_R, H_L + H_R)$ into Left and Right children improves the objective by:
> $$\text{Gain} = \frac{1}{2}\left[\frac{G_L^2}{H_L + \lambda} + \frac{G_R^2}{H_R + \lambda} - \frac{(G_L + G_R)^2}{H_L + H_R + \lambda}\right] - \gamma$$
> *(If $\text{Gain} < 0$, pruning complexity cost $\gamma$ rejects the split automatically!)*

### 2. Comparing [[XGBoost]] vs. [[LightGBM]] vs. [[CatBoost]]

| Framework | Tree Growth & Key Innovations | Best When | Watch Out For |
|---|---|---|---|
| **[[XGBoost]]** | Level-wise (or `hist` approx); 2nd-order Taylor Gain; **Sparsity-aware `NaN` routing**; L1/L2 leaf regularization; Monotonic constraints | General-purpose tabular gold standard; missing values; regulatory banking constraints | Higher RAM/compute without `tree_method="hist"` on huge datasets |
| **[[LightGBM]]** | **Leaf-wise** (splits max-gain leaf globally); **GOSS** (keeps large-gradient rows); **EFB** (bundles sparse mutually exclusive OHE columns); native histogram binning | **Massive datasets (`1M–100M+` rows)** needing fastest training speed and lowest RAM | **Overfits small datasets (`<10k` rows)** unless `num_leaves` ($< 2^{\text{max\_depth}}$) & `min_child_samples` are tightly constrained! |
| **[[CatBoost]]** | **Symmetric (Oblivious) Trees** (same split across entire depth level $\implies$ $10\times$ faster branchless inference!); **Ordered Target Statistics** (leak-free categorical encoding!) | **Categorical-heavy datasets** (`merchant_id`, `city`, `device`) & ultra-low-latency CPU serving | Slower training on pure dense numerical tables vs. LightGBM |

---

### 3. Mermaid Diagram: Bagging (Random Forest) vs. Boosting (GBDT) & 4. Python Code

```mermaid
flowchart LR
    subgraph RF["Bagging / Random Forest (Reduces Variance)"]
        D1["Bootstrap Data + Random Features"] --> T1["Deep Tree 1"]
        D2["Bootstrap Data + Random Features"] --> T2["Deep Tree 2"]
        D3["Bootstrap Data + Random Features"] --> T3["Deep Tree B"]
        T1 --> Avg["Average / Majority Vote"]
        T2 --> Avg
        T3 --> Avg
    end

    subgraph GBDT["Gradient Boosting / XGBoost (Reduces Bias)"]
        B0["Base Prediction F0"] -->|"Compute Gradients g_i, h_i"| ST1["Shallow Tree f1"]
        ST1 -->|"F1 = F0 + eta * f1"| ST2["Shallow Tree f2"]
        ST2 -->|"F2 = F1 + eta * f2"| Final["Strong Additive Ensemble F_M"]
    end
```

```python
import numpy as np
from sklearn.datasets import make_classification, make_regression
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier, DecisionTreeRegressor, plot_tree
from sklearn.ensemble import RandomForestClassifier, HistGradientBoostingClassifier
from sklearn.metrics import roc_auc_score, accuracy_score, r2_score

# ============================================================
# A. FROM-SCRATCH NUMPY: CART Classifier (Gini/Entropy) & Regressor (Variance Reduction)
# ============================================================
def impurity_score(y: np.ndarray, criterion: str = "gini") -> float:
    if len(y) == 0:
        return 0.0
    p1 = np.mean(y == 1)
    if criterion == "gini":
        return 1.0 - p1**2 - (1.0 - p1)**2
    # Shannon Entropy H(S)
    h = 0.0
    for p in (p1, 1.0 - p1):
        if p > 0:
            h -= p * np.log2(p)
    return float(h)

class ScratchDecisionTreeClassifier:
    def __init__(self, criterion: str = "gini", max_depth: int = 3, min_samples_leaf: int = 5):
        self.criterion = criterion
        self.max_depth = max_depth
        self.min_samples_leaf = min_samples_leaf

    def _best_split(self, X: np.ndarray, y: np.ndarray):
        N, D = X.shape
        parent_imp = impurity_score(y, self.criterion)
        best_gain, best_feat, best_thresh = 0.0, None, None

        for j in range(D):
            thresholds = np.unique(X[:, j])
            mids = 0.5 * (thresholds[:-1] + thresholds[1:])
            for t in mids:
                left, right = y[X[:, j] <= t], y[X[:, j] > t]
                if len(left) < self.min_samples_leaf or len(right) < self.min_samples_leaf:
                    continue
                weighted = (len(left) / N) * impurity_score(left, self.criterion) + (len(right) / N) * impurity_score(right, self.criterion)
                gain = parent_imp - weighted
                if gain > best_gain:
                    best_gain, best_feat, best_thresh = gain, j, t
        return best_feat, best_thresh

    def _build(self, X: np.ndarray, y: np.ndarray, depth: int):
        p1 = float(np.mean(y == 1))
        if depth >= self.max_depth or len(np.unique(y)) == 1:
            return {"leaf": True, "prob": p1}
        feat, thresh = self._best_split(X, y)
        if feat is None:
            return {"leaf": True, "prob": p1}
        mask = X[:, feat] <= thresh
        return {
            "leaf": False, "feat": feat, "thresh": thresh,
            "left": self._build(X[mask], y[mask], depth + 1),
            "right": self._build(X[~mask], y[~mask], depth + 1),
        }

    def fit(self, X: np.ndarray, y: np.ndarray):
        self.root_ = self._build(X, y, 0)
        return self

    def _pred_one(self, node: dict, x: np.ndarray) -> float:
        if node["leaf"]:
            return node["prob"]
        return self._pred_one(node["left"] if x[node["feat"]] <= node["thresh"] else node["right"], x)

    def predict_proba(self, X: np.ndarray) -> np.ndarray:
        return np.array([self._pred_one(self.root_, row) for row in X])


class ScratchDecisionTreeRegressor:
    """CART Regression Tree minimizing leaf MSE via exact Variance Reduction."""

    def __init__(self, max_depth: int = 4, min_samples_leaf: int = 5):
        self.max_depth = max_depth
        self.min_samples_leaf = min_samples_leaf

    def _best_split(self, X: np.ndarray, y: np.ndarray):
        N, D = X.shape
        parent_var = float(np.var(y))
        best_red, best_feat, best_thresh = 0.0, None, None
        for j in range(D):
            thresholds = np.unique(X[:, j])
            for t in 0.5 * (thresholds[:-1] + thresholds[1:]):
                left, right = y[X[:, j] <= t], y[X[:, j] > t]
                if len(left) < self.min_samples_leaf or len(right) < self.min_samples_leaf:
                    continue
                weighted_var = (len(left) / N) * np.var(left) + (len(right) / N) * np.var(right)
                red = parent_var - weighted_var
                if red > best_red:
                    best_red, best_feat, best_thresh = red, j, t
        return best_feat, best_thresh

    def _build(self, X: np.ndarray, y: np.ndarray, depth: int):
        leaf_mean = float(np.mean(y))
        if depth >= self.max_depth or len(y) < 2 * self.min_samples_leaf:
            return {"leaf": True, "val": leaf_mean}
        feat, thresh = self._best_split(X, y)
        if feat is None:
            return {"leaf": True, "val": leaf_mean}
        mask = X[:, feat] <= thresh
        return {
            "leaf": False, "feat": feat, "thresh": thresh,
            "left": self._build(X[mask], y[mask], depth + 1),
            "right": self._build(X[~mask], y[~mask], depth + 1),
        }

    def fit(self, X: np.ndarray, y: np.ndarray):
        self.root_ = self._build(X, y, 0)
        return self

    def _pred_one(self, node: dict, x: np.ndarray) -> float:
        if node["leaf"]:
            return node["val"]
        return self._pred_one(node["left"] if x[node["feat"]] <= node["thresh"] else node["right"], x)

    def predict(self, X: np.ndarray) -> np.ndarray:
        return np.array([self._pred_one(self.root_, row) for row in X])

# ============================================================
# B. PRODUCTION SCIKIT-LEARN: Pre-Pruning, Post-Pruning (ccp_alpha), Regressor & Ensembles
# ============================================================
X, y = make_classification(n_samples=1200, n_features=12, n_informative=6, weights=[0.85, 0.15], random_state=42)
X_tr, X_tmp, y_tr, y_tmp = train_test_split(X, y, test_size=0.40, stratify=y, random_state=42)
X_val, X_te, y_val, y_te = train_test_split(X_tmp, y_tmp, test_size=0.50, stratify=y_tmp, random_state=42)

# 1. Pre-Pruning Implementation (Gini vs Entropy comparison)
dt_pre_gini = DecisionTreeClassifier(criterion="gini", max_depth=5, min_samples_split=10, min_samples_leaf=5, min_impurity_decrease=1e-3, random_state=42).fit(X_tr, y_tr)
dt_pre_ent  = DecisionTreeClassifier(criterion="entropy", max_depth=5, min_samples_split=10, min_samples_leaf=5, random_state=42).fit(X_tr, y_tr)

# 2. Cost-Complexity Post-Pruning Implementation (Sweep ccp_alpha path!)
full_tree = DecisionTreeClassifier(random_state=42)
path = full_tree.cost_complexity_pruning_path(X_tr, y_tr)
ccp_alphas = path.ccp_alphas[:-1]  # Exclude final trivial 1-node root tree alpha
pruned_trees = [DecisionTreeClassifier(ccp_alpha=a, random_state=42).fit(X_tr, y_tr) for a in ccp_alphas]
val_scores = [accuracy_score(y_val, clf.predict(X_val)) for clf in pruned_trees]
best_pruned = pruned_trees[int(np.argmax(val_scores))]
print(f"Unpruned Nodes={pruned_trees[0].tree_.node_count} vs Best Post-Pruned Nodes={best_pruned.tree_.node_count} | Val Acc={max(val_scores):.4f}")

# 3. Decision Tree Regressor (Scratch vs Sklearn + Post-Pruning)
Xr, yr = make_regression(n_samples=500, n_features=6, noise=12.0, random_state=42)
Xr_tr, Xr_te, yr_tr, yr_te = train_test_split(Xr, yr, test_size=0.25, random_state=42)
reg_scratch = ScratchDecisionTreeRegressor(max_depth=5, min_samples_leaf=5).fit(Xr_tr, yr_tr)
reg_sk = DecisionTreeRegressor(criterion="squared_error", max_depth=5, min_samples_leaf=5, ccp_alpha=0.5, random_state=42).fit(Xr_tr, yr_tr)
print(f"Scratch Regressor R2: {r2_score(yr_te, reg_scratch.predict(Xr_te)):.4f} | Sklearn Regressor R2: {r2_score(yr_te, reg_sk.predict(Xr_te)):.4f}")

# 4. Ensembles: Random Forest vs HistGBDT
scratch_dt = ScratchDecisionTreeClassifier(criterion="entropy", max_depth=4).fit(X_tr, y_tr)
sk_rf = RandomForestClassifier(n_estimators=200, max_features="sqrt", class_weight="balanced", oob_score=True, random_state=42).fit(X_tr, y_tr)
sk_gbdt = HistGradientBoostingClassifier(max_iter=200, learning_rate=0.05, max_leaf_nodes=31, l2_regularization=1.0, class_weight="balanced", random_state=42).fit(X_tr, y_tr)

print(f"Scratch Entropy Tree AUC: {roc_auc_score(y_te, scratch_dt.predict_proba(X_te)):.4f}")
print(f"Pre-Pruned Gini Tree AUC: {roc_auc_score(y_te, dt_pre_gini.predict_proba(X_te)[:, 1]):.4f}")
print(f"Post-Pruned Tree AUC:     {roc_auc_score(y_te, best_pruned.predict_proba(X_te)[:, 1]):.4f}")
print(f"RandomForest AUC:         {roc_auc_score(y_te, sk_rf.predict_proba(X_te)[:, 1]):.4f} (OOB Acc={sk_rf.oob_score_:.4f})")
print(f"HistGBDT AUC:             {roc_auc_score(y_te, sk_gbdt.predict_proba(X_te)[:, 1]):.4f}")
```

#### Line-by-Line Walkthrough
- **`impurity_score(y, criterion="gini" | "entropy")`**: Implements both CART Gini $1 - \sum p_k^2$ and Shannon Entropy $-\sum p_k \log_2 p_k$ directly from first principles.
- **`ScratchDecisionTreeRegressor._best_split`**: Computes exact within-node variance `np.var(y)` and picks the midpoint threshold maximizing **Variance Reduction** $\text{Var}(S) - \sum \frac{N_v}{N}\text{Var}(S_v)$.
- **`cost_complexity_pruning_path(X_tr, y_tr)`**: Computes the full sequence of effective $\alpha$ values where weakest subtrees collapse sequentially. Note `path.ccp_alphas[:-1]` removes the maximum $\alpha$ that prunes the entire tree down to a 1-leaf constant!
- **`dt_pre_gini = DecisionTreeClassifier(max_depth=5, min_samples_split=10, min_samples_leaf=5, min_impurity_decrease=1e-3)`**: Demonstrates all four **Pre-Pruning** guardrails simultaneously.
- **`RandomForestClassifier(..., max_features="sqrt", oob_score=True)`**: Caps split candidates at $\sqrt{D}$ to decorrelate trees ($\rho \downarrow$) and computes free validation accuracy on the 36.8% Out-of-Bag residuals!
- **`HistGradientBoostingClassifier(max_leaf_nodes=31, l2_regularization=1.0)`**: Scikit-learn's LightGBM-inspired native Cython/OpenMP histogram GBDT supporting native `NaN`s, `categorical_features`, and `monotonic_cst`!

### 5. Shortcomings & 6. FAANG Interview POV (Chapter 7)

> [!warning] Shortcomings: Fatal Tree & GBDT Traps
> 1. **Zero Extrapolation Outside Training Range (Time-Series Disaster!):** If training home prices span `$200k–$900k` (`2015–2023`) and inflation pushes 2026 homes to `$1.2M`, **a Decision Tree / Random Forest / XGBoost can NEVER predict above the highest training leaf average (`$900k`)**! Always detrend/difference time-series targets or combine Linear trend + Tree residuals!
> 2. **Impurity Feature Importance Bias:** Default `feature_importances_` (Mean Decrease in Impurity) heavily over-ranks high-cardinality continuous/random ID noise because those columns get split opportunities everywhere! Always use **Validation Permutation Importance** or **SHAP**!

> [!quote] Interview Gold — Q1 (Banking & FinTech / Capital One & Stripe):
> **Q: Why do banks and fintechs overwhelmingly deploy XGBoost/LightGBM with `monotonic_constraints` for loan underwriting instead of a Deep Neural Network?**
> **Ideal Senior Answer:** Three reasons: (1) **Tabular Superiority:** GBDTs handle mixed scales, missing `NaN`s, and sharp irregular threshold rules (`credit_score < 640`) far better than smooth MLPs (*Grinsztajn et al., 2022*); (2) **Regulatory Adverse-Action Compliance (ECOA):** Banks must legally give an applicant exact reasons why they were rejected—**TreeSHAP** computes exact polynomial-time Shapley attributions! (3) **Monotonic Constraints:** Regulators forbid paradoxes where increasing `annual_income` *increases* predicted default probability due to overfitting noise; setting `monotone_cst=-1` on `income` enforces strict non-increasing risk mathematically!

> [!quote] Interview Gold — Q2 (Theory / Meta):
> **Q: Why does XGBoost use BOTH gradients ($g_i$) AND Hessians ($h_i$), and what happens to `min_child_weight` in logistic loss vs. MSE?**
> **Ideal Senior Answer:** Using 2nd-order Hessians acts like **Newton–Raphson step scaling**: leaf weight $w_j^* = -\frac{G_j}{H_j + \lambda}$ automatically scales updates inversely by local curvature! For MSE ($\ell = \frac{1}{2}(\hat{y}-y)^2$), $h_i = 1$ identically everywhere, so $H_j = \text{leaf sample count}$. For Binary Log Loss, $h_i = \hat{p}_i(1 - \hat{p}_i) \le 0.25$! That means a leaf full of super-confident samples ($\hat{p} = 0.99 \implies h_i = 0.0099$) needs **$100+$ samples** just to satisfy `min_child_weight = 1`—preventing overfitting on confident outliers!

> [!quote] Interview Gold — Q3 (Hyperparameters / Amazon):
> **Q: Compare Random Forest's `n_estimators` vs. XGBoost's `n_estimators` with respect to overfitting.**
> **Ideal Senior Answer:** Increasing `n_estimators` in **Random Forest** averages more independent bootstrapped trees, strictly reducing Variance without increasing overfitting risk (asymptoting at $\rho \sigma^2$). In **XGBoost/GBDT**, every new tree actively chases residual training errors—if `n_estimators` is too large without a small `learning_rate` and **Early Stopping on a validation set**, GBDT **overfits training noise** and test error climbs!

> [!quote] Interview Gold — Q4 (Tree Theory / Google & Apple):
> **Q: Compare CART Gini Impurity vs. Entropy Information Gain vs. C4.5 Gain Ratio, and explain when Post-Pruning (`ccp_alpha`) beats Pre-Pruning (`max_depth`).**
> **Ideal Senior Answer:** Gini ($2p(1-p)$) and Entropy ($-p\log_2 p - (1-p)\log_2(1-p)$) share identical symmetry peaking at $p=0.5$ and produce ~98% identical splits, with Gini faster because it skips $\log_2$. Raw Information Gain favors multi-way splits on high-cardinality IDs like `account_id`, which **Gain Ratio** cures by dividing by `SplitInfo`. **Post-Pruning (`ccp_alpha`)** beats **Pre-Pruning** whenever features have XOR-like 2-step interactions (**Horizon Effect**): pre-pruning (`max_depth` / `min_impurity_decrease`) halts before discovering a deep interaction, whereas post-pruning grows the full tree first and trims strictly non-generalizing subtrees via weakest-link cost-complexity!


> [!tip] Chapter Navigation
> [[#📊 Classical Machine Learning: Zero to Principal ML Engineer Dashboard]] · Prev: [[#Chapter 6: Support Vector Machines (SVM)]] · Next: [[#Chapter 8: Unsupervised Learning & Dimensionality Reduction]]

---

# Chapter 8: Unsupervised Learning & Dimensionality Reduction

> [!info] Chapter Focus
> When labels don't exist—or when 500 correlated banking features choke compute and memory—unsupervised algorithms discover latent cohorts, detect anomalous fraud rings, and compress noise. You will master **[[K-Means]]**, **[[DBSCAN]]**, Hierarchical Clustering, derive **[[PCA (Principal Component Analysis)]]** via Lagrange multipliers, and understand why **[[t-SNE and UMAP]]** belong in notebooks rather than real-time serving pipelines.

---

## 8.1 Clustering: [[K-Means]], Hierarchical & [[DBSCAN]]

### 1. Core Intuition, Algorithms & Visual Failure Modes

1. **[[K-Means]] (Lloyd's Algorithm — Hard Spherical Centroid Partitioning):**
   - Minimizes Within-Cluster Sum of Squares (Inertia): $J = \sum_{k=1}^K \sum_{\mathbf{x}_i \in C_k} \lVert \mathbf{x}_i - \boldsymbol{\mu}_k \rVert_2^2$.
   - Alternates two guaranteed-decreasing steps (special case of Expectation–Maximization):
     1. **Assign:** Map each $\mathbf{x}_i$ to nearest centroid $\arg\min_k \lVert \mathbf{x}_i - \boldsymbol{\mu}_k \rVert_2^2$.
     2. **Update:** Recompute $\boldsymbol{\mu}_k = \frac{1}{\lvert C_k \rvert}\sum_{\mathbf{x}_i \in C_k} \mathbf{x}_i$ (exact mean minimizes squared Euclidean error!).
   - **K-Means++ Initialization (Arthur & Vassilvitskii, 2007):** Random initialization frequently traps K-Means in terrible local minima! K-Means++ picks the first centroid uniformly, then picks each subsequent centroid with probability proportional to **$D(\mathbf{x})^2$** (squared distance to nearest existing centroid), spreading seeds evenly and guaranteeing $O(\log K)$-competitive clustering!
   - **Choosing $K$:** Plot **Elbow Inertia Curve** (`J vs K`, looking for the kink) alongside **Silhouette Score** peaks.

2. **Hierarchical Clustering (Agglomerative Bottom-Up):**
   - Starts with $N$ singleton clusters and iteratively merges closest cluster pairs into a **Dendrogram** ($O(N^2\text{–}N^3)$—fails above $N \sim 20\text{k}$!).
   - *Linkage criteria:* **Single** ($\min$ dist $\to$ handles elongated shapes, suffers chaining noise), **Complete** ($\max$ dist $\to$ tight spheres), **Average**, and **Ward's** (minimizes merged variance increase—most balanced!).

3. **[[DBSCAN]] (Density-Based Spatial Clustering of Applications with Noise):**
   - Requires **NO $K$** upfront! Controlled by neighborhood radius **`eps` ($\varepsilon$)** and **`min_samples`**:
     - **Core Point:** Has $\ge \text{min\_samples}$ within radius $\varepsilon$.
     - **Border Point:** Within $\varepsilon$ of a Core Point, but $< \text{min\_samples}$ neighbors.
     - **Noise / Outlier (`label = -1`):** Neither! Automatically flags anomalies (**Banking Anti-Money Laundering rings, anomalous server telemetry**).

![Clustering Diagnostics: K-Means Elbow vs. Spherical Failure vs. DBSCAN](assets/kmeans_elbow_and_dbscan_moons.png)

### 2. Worked Numerical Example: K-Means Local Minimum Trap

> [!example] Worked Numerical: 2 Iterations of K-Means Showing Initialization Sensitivity
> 4 points: $P_1=(0,0),\ P_2=(0,2),\ P_3=(4,0),\ P_4=(5,2)$. (Obviously $P_1, P_2$ form Left cluster and $P_3, P_4$ form Right cluster!).
> Suppose bad random init picks $C_1 = (0, 0)$ and $C_2 = (0, 2)$:
> - **Iteration 1 Assignment:**
>   - $P_1(0,0), P_3(4,0)$ have $y=0 \implies$ closer to $C_1(0,0)$! Group 1 $= \{(0,0), (4,0)\} \implies C_1^{\text{new}} = \mathbf{(2.0, 0.0)}$.
>   - $P_2(0,2), P_4(5,2)$ have $y=2 \implies$ closer to $C_2(0,2)$! Group 2 $= \{(0,2), (5,2)\} \implies C_2^{\text{new}} = \mathbf{(2.5, 2.0)}$.
> - **Iteration 2 Assignment:**
>   - Check $P_1(0,0)$: $d^2(C_1)=4,\ d^2(C_2)=4+4=8 \implies$ stays Group 1.
>   - **Converged prematurely to horizontal bands** instead of true left/right groups! That is why **K-Means++** and `n_init=10` restarts are mandatory!

---

## 8.2 Dimensionality Reduction: [[PCA (Principal Component Analysis)]] & [[t-SNE and UMAP]]

### 1. First-Principles Derivation of [[PCA (Principal Component Analysis)]]

> [!info] Derivation: PCA Variance Maximization $\implies$ Covariance Eigenvectors
> Given zero-mean centered data $\mathbf{X} \in \mathbb{R}^{N \times D}$ (standardize first so large-unit features don't dominate!), let $\mathbf{\Sigma} = \frac{1}{N-1}\mathbf{X}^T\mathbf{X}$ be the $D \times D$ sample covariance matrix.
> We seek a unit projection vector $\mathbf{u} \in \mathbb{R}^D$ ($\mathbf{u}^T\mathbf{u} = 1$) maximizing the variance of projected scalars $z_i = \mathbf{x}_i^T \mathbf{u}$:
> $$\max_{\mathbf{u}} \text{Var}(\mathbf{X}\mathbf{u}) = \mathbf{u}^T \mathbf{\Sigma} \mathbf{u} \qquad \text{subject to } \mathbf{u}^T \mathbf{u} = 1$$
> Form the Lagrangian with multiplier $\lambda$:
> $$\mathcal{L}(\mathbf{u}, \lambda) = \mathbf{u}^T\mathbf{\Sigma}\mathbf{u} - \lambda(\mathbf{u}^T\mathbf{u} - 1)$$
> Differentiate wrt $\mathbf{u}$ and set to zero:
> $$\nabla_{\mathbf{u}}\mathcal{L} = 2\mathbf{\Sigma}\mathbf{u} - 2\lambda\mathbf{u} = \mathbf{0} \implies \mathbf{\Sigma}\mathbf{u} = \lambda\mathbf{u}$$
> **Result:** The optimal orthogonal directions (Principal Components) are strictly the **eigenvectors $\mathbf{u}_k$ of $\mathbf{\Sigma}$** ordered by largest eigenvalues $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_D$, and substituting back shows $\mathbf{u}_k^T\mathbf{\Sigma}\mathbf{u}_k = \lambda_k$ (**each eigenvalue equals exact captured variance!**).
> - **Explained Variance Ratio (EVR):** $\frac{\lambda_k}{\sum_{j=1}^D \lambda_j}$.
> - *(Note: In practice, `sklearn` computes PCA via **SVD** $\mathbf{X} = \mathbf{U}\mathbf{S}\mathbf{V}^T$ where $\lambda_k = \frac{s_k^2}{N-1}$, avoiding explicit $O(N D^2)$ covariance computation!)*

### 2. Worked Numerical Example: 2D PCA by Hand

> [!example] Worked Numerical: Exact Covariance Eigenvalues & EVR
> Centered data ($N=4$): $\mathbf{X} = [(-2, -1),\ (-1, -1),\ (1, 1),\ (2, 1)]$.
> Sample Covariance ($\div (N - 1) = 3$):
> - $\Sigma_{11} = \frac{(-2)^2+(-1)^2+1^2+2^2}{3} = \frac{10}{3} = \mathbf{3.3333}$, $\Sigma_{22} = \frac{1+1+1+1}{3} = \frac{4}{3} = \mathbf{1.3333}$, $\Sigma_{12} = \frac{2+1+1+2}{3} = \mathbf{2.0000}$.
> - Solve $\det(\mathbf{\Sigma} - \lambda \mathbf{I}) = (3.3333 - \lambda)(1.3333 - \lambda) - 2^2 = \lambda^2 - 4.6667\lambda + 0.4444 = 0$:
>   $$\lambda_{1,2} = \frac{4.6667 \pm \sqrt{4.6667^2 - 4(0.4444)}}{2} \implies \lambda_1 = \mathbf{4.5694}, \quad \lambda_2 = \mathbf{0.0973}$$
> - **EVR of PC1:** $\frac{4.5694}{4.5694 + 0.0973} = \mathbf{97.92\%}$! Compressing 2D down to 1D along PC1 keeps 97.92% of all variance!

### 3. [[t-SNE and UMAP]] (Non-Linear Manifold Visualization)
- **Why PCA Fails on Curved Manifolds:** PCA is strictly a **linear orthogonal projection**—if data lies on a 3D Swiss Roll or curved rings, linear projection crushes distinct strands on top of each other!
- **t-SNE (van der Maaten & Hinton, 2008):** Models pairwise local similarities as Gaussian probabilities in high-dim $D$ and **heavy-tailed Student-$t$ (1 dof)** probabilities in 2D, minimizing KL divergence. Student-$t$'s fat tails solve the **Crowding Problem** (moderate distances get pushed comfortably apart in 2D).
- **UMAP (McInnes et al., 2018):** Builds fuzzy topological neighbor graphs—runs **$10\times$ faster** than t-SNE and preserves more global inter-cluster structure.
- **Cardinal Rules for Interviews:** (1) Cluster **sizes** and **distances between separated blobs** in t-SNE mean *nothing* (depends on `perplexity`!), and (2) **Never** use t-SNE embeddings as inputs to a downstream production classifier (t-SNE has no parametric `transform(X_new)` mapping!).

---

### 4. Mermaid Decision Flow & 5. Python Code (Scratch NumPy K-Means & PCA + Scikit-Learn)

```mermaid
flowchart TD
    Unsup["Unsupervised Task"] --> Goal{"Clustering or Dimensionality Reduction?"}
    Goal -->|"Clustering"| Shape{"Convex spherical blobs + known K?"}
    Shape -->|"Yes, scales to millions"| KM["K-Means++ (requires StandardScaler!)"]
    Shape -->|"No, arbitrary shapes + outliers (AML rings)"| DBS["DBSCAN / HDBSCAN (tune eps, min_samples)"]
    Goal -->|"Dimensionality Reduction"| Purpose{"Downstream ML features / Compression OR 2D Plot?"}
    Purpose -->|"Linear features / decorrelation / serving"| PCA["StandardScaler -> PCA (keep 95% EVR)"]
    Purpose -->|"2D/3D Exploratory Visualization ONLY"| UMAP["UMAP / t-SNE (do NOT feed to prod models!)"]
```

```python
import numpy as np
from sklearn.datasets import make_moons
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans, DBSCAN
from sklearn.decomposition import PCA

# ============================================================
# A. FROM-SCRATCH NUMPY: K-Means & PCA (Eigendecomposition)
# ============================================================
def scratch_kmeans(X: np.ndarray, k: int = 2, max_iters: int = 50, seed: int = 42):
    rng = np.random.default_rng(seed)
    centroids = X[rng.choice(len(X), size=k, replace=False)].copy()
    for _ in range(max_iters):
        # Compute squared Euclidean distances: (N, k)
        dists = np.sum((X[:, None, :] - centroids[None, :, :]) ** 2, axis=-1)
        labels = np.argmin(dists, axis=1)
        new_centroids = np.array([
            X[labels == c].mean(axis=0) if np.any(labels == c) else centroids[c]
            for c in range(k)
        ])
        if np.allclose(centroids, new_centroids):
            break
        centroids = new_centroids
    return labels, centroids

def scratch_pca(X: np.ndarray, n_components: int = 1):
    X_centered = X - X.mean(axis=0)                            # Mandatory centering!
    cov = np.cov(X_centered, rowvar=False)                     # (D, D) covariance matrix
    eigvals, eigvecs = np.linalg.eigh(cov)                     # Symmetric eigendecomposition (ascending)
    idx = np.argsort(eigvals)[::-1]                            # Sort descending by variance
    eigvals, eigvecs = eigvals[idx], eigvecs[:, idx]
    evr = eigvals[:n_components] / np.sum(eigvals)
    X_proj = X_centered @ eigvecs[:, :n_components]
    return X_proj, evr

# Verify PCA matches exact worked 2x2 numerical & sklearn!
X_2d = np.array([[-2.0, -1.0], [-1.0, -1.0], [1.0, 1.0], [2.0, 1.0]])
proj_np, evr_np = scratch_pca(X_2d, n_components=1)
pca_sk = PCA(n_components=1).fit(X_2d)
assert np.isclose(evr_np[0], pca_sk.explained_variance_ratio_[0])
print(f"PCA PC1 Explained Variance Ratio: {evr_np[0]:.4f}")

# Compare K-Means vs. DBSCAN on Crescent Moons (after mandatory StandardScaler!)
X_m, _ = make_moons(n_samples=300, noise=0.06, random_state=42)
X_ms = StandardScaler().fit_transform(X_m)
km_labels = KMeans(n_clusters=2, init="k-means++", n_init=10, random_state=42).fit_predict(X_ms)
db_labels = DBSCAN(eps=0.30, min_samples=5).fit_predict(X_ms)
print("DBSCAN clusters found (excluding noise -1):", len(set(db_labels) - {-1}), "| Noise points:", np.sum(db_labels == -1))
```

#### Line-by-Line Walkthrough
- **`np.linalg.eigh(cov)`**: Uses Hermitian/symmetric eigensolver (faster and guaranteed real eigenvalues without tiny complex `1e-16j` artifacts compared to general `np.linalg.eig`).
- **`X_centered = X - X.mean(axis=0)`**: Centering is non-negotiable in PCA; without subtracting the mean, PC1 points toward the data's mean offset from the origin instead of the direction of maximum spread!
- **`StandardScaler().fit_transform(X_m)` before `DBSCAN`**: Because `eps=0.30` is a fixed Euclidean radius across all axes simultaneously, unscaled features make `eps` either swallow the whole dataset along small features or treat every point as noise along large features!

### 6. Shortcomings & 7. FAANG Interview POV (Chapter 8)

> [!warning] Shortcomings: Unsupervised Traps
> - **K-Means:** Fails on non-spherical moons, varying cluster sizes/densities, categorical data, and extreme outliers (one extreme point drags the centroid away!).
> - **DBSCAN:** Breaks when Cluster A is dense (`eps=0.2`) and Cluster B is sparse (`eps=1.5`)—use **HDBSCAN**! Struggles in high dimensions ($D > 30$) where Euclidean spheres fail.
> - **PCA:** Captures only **linear** orthogonal variance and destroys human feature interpretability (every PC blends all 50 features!).

> [!quote] Interview Gold — Q1 (ML Fundamentals / Google):
> **Q: Explain mathematically why you MUST standardize features before PCA, and name one rare scenario where you would NOT standardize before PCA.**
> **Ideal Senior Answer:** PCA maximizes variance $\mathbf{u}^T\mathbf{\Sigma}\mathbf{u}$. Variance scales **quadratically** with feature units ($\text{Var}(100x) = 10,000\,\text{Var}(x)$!). If Feature 1 is `annual_income` in dollars ($\sigma \sim 50,000$) and Feature 2 is `credit_utilization` ($\sigma \sim 0.2$), PC1 aligns 100% with `annual_income` simply due to unit scale! Standardizing sets every feature's variance to `1.0`, making PCA analyze the correlation matrix equitably. **Exception:** When all features already share the exact same physical unit and scale IS signal (e.g., pixel intensities `[0, 255]` in Eigenfaces or identical-unit acoustic/sensor channels where scaling tiny noisy background channels up to `var=1` would amplify pure noise!).

> [!quote] Interview Gold — Q2 (Fraud / AML Banking):
> **Q: Why does DBSCAN catch Money-Laundering ring clusters far better than K-Means, and what does `label == -1` mean?**
> **Ideal Senior Answer:** Fraud/AML networks often form irregular chain/ring patterns alongside scattered noise anomalies. K-Means forces *every* outlier inside the nearest Voronoi cell (distorting centroids) and fails on non-convex shapes. **DBSCAN** groups dense connected behaviors regardless of shape and explicitly labels isolated unclustered points as **`-1` (Noise/Anomalies)**—giving analysts high-signal anomaly leads without needing to guess $K$!


> [!tip] Chapter Navigation
> [[#📊 Classical Machine Learning: Zero to Principal ML Engineer Dashboard]] · Prev: [[#Chapter 7: Tree-Based Models & Ensemble Learning (FAANG Tabular Favorites)]] · Next: [[#Chapter 9: Production ML Pipelines, Testing Parameters, Master Model Comparison & Deployment]]

---

# Chapter 9: Production ML Pipelines, Testing Parameters, Master Model Comparison & Deployment

> [!info] Chapter Focus
> Passing a FAANG/MANGO Senior ML interview requires bridging clean math to **bulletproof production engineering**. This final chapter covers leak-free **`[[Scikit-Learn Pipelines]]`**, **`[[Cross-Validation]]`** strategies for grouped/temporal data, **Testing Parameters & Diagnostic Curves**, **Banking & FAANG End-to-End Case Studies**, the **[[Master ML Comparison Table]]** across all 12 core algorithms, a visual **Algorithm Selection Flowchart**, and **Production MLOps Monitoring**.

---

## 9.1 Leak-Free [[Scikit-Learn Pipelines]] & [[Cross-Validation]] Strategies

### 1. Why `Pipeline` + `ColumnTransformer` Is Mandatory in Production
Whenever you run `StandardScaler().fit_transform(X_train)` *outside* CV and then pass `X_train` into `cross_val_score`, **each validation fold leaks statistics from the other 4 folds**. Wrapping every imputer, encoder, scaler, and estimator inside a **`Pipeline`** guarantees `.fit()` executes strictly inside each training fold!

### 2. Choosing the Exact Cross-Validation Splitter

| Splitter | Mechanism | Mandatory When | Fatal Mistake If Wrong |
|---|---|---|---|
| **`KFold`** | Random equal $K$ splits | Balanced regression / clean i.i.d. data | Breaks class ratios on imbalanced classification |
| **`StratifiedKFold`** | Preserves exact class ratio $P(Y)$ in every fold | **All imbalanced binary/multi-class classification** | Rare `1%` fraud fold might end up with `0` frauds! |
| **`GroupKFold` / `StratifiedGroupKFold`** | Keeps all rows sharing `group_id` (`customer_id`) in **same** fold | **Repeated entity rows** (bank customer loans, patient visits) | Model memorizes Customer ID traits across train & val! |
| **`TimeSeriesSplit`** | Strictly expanding historical window (`train < t`, `val = t+1`) | **Financial fraud, demand forecasting, churn** | Random shuffling leaks *future* market regimes into past training! |

### 3. Hyperparameter Tuning: Grid vs. Random vs. Bayesian (`Optuna`)
- **Grid Search:** Exhaustively evaluates Cartesian grid ($O(M^D)$ exponential blowup!). Wastes 80% of compute testing trivial axes.
- **Random Search (Bergstra & Bengio, 2012):** Samples $N$ random hyperparameter points. Statistically, **just 60 random samples find a configuration inside the top 5% optimum with 95% probability** regardless of dimensionality, because most ML problems depend heavily on only 1–2 sensitive hyperparameters (`learning_rate`, `max_depth`)!
- **Bayesian Optimization (`Optuna` TPE):** Builds a probabilistic surrogate model $P(\text{score} \mid \text{params})$ from completed trials to focus future trials on high-Expected-Improvement regions (`~3–5x` fewer trials than Random Search!).

---

## 9.2 Model Testing Parameters, Diagnostics & Robustness Checks

### 1. Model Parameters vs. Hyperparameters
- **Learned Model Parameters:** Estimated automatically from data during `.fit()` (`coef_`, `intercept_`, tree split thresholds, K-Means `cluster_centers_`, PCA `components_`).
- **Tunable Hyperparameters:** Set manually *before* `.fit()` (`alpha`, `C`, `max_depth`, `n_estimators`, `learning_rate`, `eps`, `n_clusters`).

### 2. [[Threshold Tuning]] & [[Model Calibration]]
- Never leave classification thresholds blindly at `0.50`! Sweep $\tau \in [0.01, 0.99]$ on out-of-fold validation predictions to optimize business utility: $\min_\tau \big(C_{\text{FP}} \cdot \text{FP}(\tau) + C_{\text{FN}} \cdot \text{FN}(\tau)\big)$.
- **[[Model Calibration]] (Reliability Diagram):** Trees, Random Forests, Naive Bayes, and SVMs distort raw probabilities (`Random Forest` pushes away from `0` and `1` due to variance averaging; `Naive Bayes` pushes toward `0` and `1`!).

  ![Probability Calibration Reliability Curve](assets/calibration_reliability_diagram.png)

  - **Platt Scaling (`method='sigmoid'`):** Fits a 2-parameter Logistic Regression on model outputs—best for small calibration sets (`< 1000` samples) or SVMs with S-shaped distortion.
  - **Isotonic Regression (`method='isotonic'`):** Fits a flexible non-parametric monotonic step curve—best when calibration data is abundant (`> 2,000` samples); overfits tiny datasets!
  - *(Critical Rule: ALWAYS fit `CalibratedClassifierCV(..., cv='prefit')` on a **separate calibration split**, never the training split!)*

### 3. Diagnostic Curves (Learning Curves & Validation Curves)

![Model Diagnostics: Learning Curve & Validation Curve](assets/learning_and_validation_curves.png)

```python
# Reproducible Scikit-Learn Plotting Code for Jupyter Notebooks
import matplotlib.pyplot as plt
from sklearn.model_selection import LearningCurveDisplay, ValidationCurveDisplay
from sklearn.calibration import CalibrationDisplay
from sklearn.metrics import RocCurveDisplay, PrecisionRecallDisplay

def plot_diagnostic_suite(estimator, X, y, X_te, y_te):
    fig, axes = plt.subplots(1, 3, figsize=(15, 4))
    LearningCurveDisplay.from_estimator(estimator, X, y, cv=5, scoring="average_precision", ax=axes[0])
    RocCurveDisplay.from_estimator(estimator, X_te, y_te, ax=axes[1])
    PrecisionRecallDisplay.from_estimator(estimator, X_te, y_te, ax=axes[2])
    plt.tight_layout()
    plt.show()
```

### 4. Pre-Deployment Robustness & Rollout Protocol
1. **Slice-Based Evaluation:** Measure `PR-AUC` and `FPR` separately across critical sub-populations (`state`, `credit_grade`, `new_users vs. VIPs`, `mobile vs. web`)—never ship a model with great global metrics that breaks 100% on a minority demographic or high-revenue tier!
2. **Perturbation & OOD Stress Tests:** Inject `±10%` sensor noise, missing columns, or synthetic `$0` / `$10M` edge inputs to confirm graceful fallback without `NaN` crashes.
3. **Rollout Ladder:** **Shadow Mode** (log live predictions silently with zero user impact) $\to$ **Canary (`1–5%`)** (monitor p99 latency, memory, and crash rates) $\to$ **Online A/B Test** (verify business KPIs: fraud loss saved, approval lift, revenue).

---

## 9.3 Banking & FAANG/MANGO Real-World ML Case Studies Playbook

| Scenario | Formulation & Key Signals | Best Models & Critical Constraints | Evaluation & Pitfalls |
|---|---|---|---|
| **1. Credit Card Fraud Detection** | Binary Classification (`0.1%` imbalance); **Velocity features** (`tx_count_10m`, `amt_vs_card_30d_avg`, `geo_distance_delta`) | **LightGBM / XGBoost** (`scale_pos_weight`, quantized ONNX/Treelite `<15 ms` p99!) | **PR-AUC + Dollar-Cost Threshold**. **Pitfall:** Delayed chargeback labels (fraud takes 30–60 days to be reported—never train on unmatured recent negatives!). |
| **2. Bank Loan Underwriting (PD / Credit Risk)** | Binary Classification (`Default`); **DTI, Credit Utilization, WoE/IV binned FICO & history** | **Regularized Logistic Regression (WoE)** or **XGBoost + `monotonic_constraints` + TreeSHAP** | **PR-AUC, KS Statistic, Calibration (Brier)**. **Pitfall:** **Reject Inference Bias** (you never observe whether *rejected* applicants would have defaulted!). |
| **3. Bank Customer Churn & Uplift Modeling** | **CATE / Uplift:** $\tau(\mathbf{x}) = P(\text{stay}\mid T=1,\mathbf{x}) - P(\text{stay}\mid T=0,\mathbf{x})$ (Two-Model / X-Learner) | **Causal Forest / LightGBM T-Learner** on A/B randomized campaign data | **Qini / AUUC curve**. **Pitfall:** Raw churn prediction wastes retention bonuses on **"Sure Things"** and wakes up **"Sleeping Dogs"** who churn *when reminded*! |
| **4. FAANG Ads CTR / E-Commerce Search** | Multi-stage **Two-Tower Retrieval** $\to$ **GBDT / DLRM Ranker** | **LightGBM / DCN-v2 + Calibration** | **Log Loss (Calibration), NDCG@10**. **Pitfall:** Training strictly on raw clicks inherits **Position Bias** (fix via IPS propensity weights!). |

---

## 9.4 [[Master ML Comparison Table]] (All 12 Classical ML Algorithms)

| Algorithm | Task Type | Linearity Assumption? | Requires Feature Scaling? | Sensitive to Outliers? | Handles Missing Values Natively? | Interpretability | Train & Inference Complexity ($N$ rows, $D$ feats) | Exact Best Use Case / Scenario |
|---|---|---|---|---|---|---|---|---|
| **[[Linear Regression]]** | Regression | **Yes** (linear in weights) | Recommended (mandatory for GD!) | **Very High** (squared MSE blowup) | No | **Very High** (exact feature weights) | Train: $O(ND^2 + D^3)$ or $O(ND\cdot\text{ep})$<br>Infer: $O(D)$ | Clean linear relationships, econometric trend baselines |
| **[[Ridge]] / [[Lasso]]** | Regression | **Yes** | **YES (Mandatory!)** | High | No | **Very High** (Lasso zeros irrelevant feats) | Train: $O(ND^2 + D^3)$ / Coord. Desc.<br>Infer: $O(D)$ | Multicollinear tabular data (`Ridge`) or sparse feature selection (`Lasso`) |
| **[[Logistic Regression]]** | Classification | **Yes** (linear log-odds hyperplane) | **YES** (for GD/regularization) | Moderate (bounded $\sigma$, pulled by wrong-side outliers) | No | **Very High** (log-odds ratios) | Train: $O(ND\cdot\text{iters})$<br>Infer: $O(D)$ | **Fast baseline, Ads CTR calibration, Regulatory Banking Credit Scorecards** |
| **[[K-Nearest Neighbors (KNN)]]** | Classif. & Regression | **No** (non-parametric) | **YES (Mandatory!)** | High (distorts distances & small-$K$ votes) | No | Moderate (show $K$ nearest examples) | Train: $O(1)$<br>Infer: $O(ND)$ brute / $O(D\log N)$ low-$D$ tree | Small low-dimensional ($D < 15$) non-linear local lookup; imputation |
| **[[Naive Bayes]]** | Classification | Linear in log-probability space | No | Low (Gaussian NB variance affected slightly) | Partially (can ignore missing feat in product) | High (per-word log-likelihood ratios) | Train: $O(ND)$<br>Infer: $O(CD)$ | **Ultra-fast high-dim sparse text/spam baseline (`<1ms`), tiny datasets** |
| **[[Support Vector Machines (SVM)]]** | Classif. & Regression | Linear (`LinearSVC`); **No** (`RBF`) | **YES (Mandatory!)** | Moderate (support vectors ignore far points; sensitive if outlier is misclassified) | No | Low (for RBF kernel); High (`LinearSVC`) | Train: $O(N^2D\text{–}N^3D)$ kernel<br>Infer: $O(N_{\text{sv}} D)$ | Medium-sized ($N < 50\text{k}$) high-margin non-linear boundaries (`RBF`) or sparse text (`LinearSVC`) |
| **[[Decision Trees]]** | Classif. & Regression | **No** (axis-aligned splits) | **No** | **Low** (rank-threshold split!) | Partially (CART surrogate; native in modern Hist splits) | **Very High** (exact `IF-ELSE` rules) | Train: $O(ND\log N)$<br>Infer: $O(\text{depth})$ | Rule extraction, visual decision trees, building block for ensembles |
| **[[Random Forest]]** | Classif. & Regression | **No** | **No** | **Low** | No (classic `sklearn`); Yes (`XGBoost` RF mode) | Moderate (Permutation / SHAP) | Train: $O(B \cdot m N\log N)$<br>Infer: $O(B \cdot \text{depth})$ | Low-tuning strong baseline robust to overfitting and noisy labels |
| **[[XGBoost]] / [[LightGBM]]** | Classif., Reg. & Ranking | **No** | **No** | Moderate (MSE gradients pull leaves unless Huber/L1!) | **YES (Native learned default branch!)** | Moderate–High (**TreeSHAP** + Monotonic Constraints) | Train: $O(M \cdot D \cdot N_{\text{bins}})$<br>Infer: $O(M \cdot \text{depth})$ | **#1 Production Choice for Tabular Banking, Fraud, Search Ranking & Structured ML!** |
| **[[K-Means]]** | Clustering | Convex spherical Voronoi boundaries | **YES (Mandatory!)** | **Very High** (mean centroids pulled hard) | No | High (inspect cluster centroids) | Train: $O(I \cdot K N D)$<br>Infer: $O(K D)$ | Large-scale ($1\text{M}+$) spherical customer/cohort segmentation |
| **[[DBSCAN]]** | Clustering & Anomaly | **No** (arbitrary dense shapes) | **YES (Mandatory!)** | **Robust** (labels outliers `-1` Noise!) | No | Moderate (dense core vs `-1` anomalies) | Train: $O(N\log N)$ low-$D$ / $O(N^2)$ high-$D$<br>Infer: Transductive | Arbitrary-shape spatial/AML ring clustering & automatic noise outlier detection |
| **[[PCA (Principal Component Analysis)]]** | Dim. Reduction | **Yes** (orthogonal linear projection) | **YES (Mandatory!)** | **Very High** (maximizes squared variance!) | No | Low (PCs mix all raw features) | Train: $O(\min(ND^2, N^2D))$<br>Infer: $O(D \cdot k)$ | Decorrelating collinear features, noise compression, faster downstream linear/KNN models |

---

## 9.5 Algorithm Selection Flowchart (FAANG Interview Cheat Sheet)

```mermaid
flowchart TD
    Start["Select Classical ML Model"] --> Lab{"Labeled Target y?"}
    Lab -->|"No (Unsupervised)"| Unsup{"Clustering or Dim Reduction?"}
    Unsup -->|"Clustering"| Shape{"Known K + Spherical OR Arbitrary + Outliers?"}
    Shape -->|"Known K, Large N"| KM["StandardScaler -> K-Means++"]
    Shape -->|"Unknown K, Outliers / AML"| DBS["StandardScaler -> DBSCAN / HDBSCAN"]
    Unsup -->|"Dim Reduction"| Vis{"2D Plot OR Downstream ML Features?"}
    Vis -->|"2D Plot ONLY"| UMAP["UMAP / t-SNE"]
    Vis -->|"Downstream Features"| PCA["StandardScaler -> PCA"]

    Lab -->|"Yes (Supervised)"| DataType{"Data Structure?"}
    DataType -->|"High-Dim Sparse Text (BoW / TF-IDF)"| FastText{"Speed / Complexity?"}
    FastText -->|"Ultra-fast baseline"| NB["Multinomial Naive Bayes"]
    FastText -->|"Strong discriminative"| LinClf["LogisticRegression / LinearSVC"]

    DataType -->|"Tabular Structured Data (Banking / Ads / Recs)"| ScaleSize{"Need Strict Linear Interpretability OR Max Accuracy?"}
    ScaleSize -->|"Strict Scorecard / Linear Odds"| RegLin["Pipeline + Scaler + WoE/OHE + Logistic/Ridge/Lasso"]
    ScaleSize -->|"Max Predictive Performance"| NRows{"Dataset Size N?"}
    NRows -->|"N < 10k, complex smooth curves"| SVMRBF["StandardScaler -> RBF SVM or Random Forest"]
    NRows -->|"10k - 100M+ rows, mixed types, NaNs"| GBDT["XGBoost / LightGBM / CatBoost (+ Calibration + Threshold Tuning)"]
```

---

## 9.6 Production ML Pitfalls (`MLOps`)

1. **Train / Serve Skew:** Offline Python Pandas computes `30d_avg_spend` using inclusive timestamps and `float64` median fill, while online Java microservices read slightly stale Redis windows or cast `null -> 0.0`! **Fix:** Use a unified **Feature Store** (`Feast` / `Tecton`) and log serving-time feature vectors directly to create zero-skew training backfills!
2. **Data Drift vs. Concept Drift:**
   - **Data (Covariate) Drift:** Input distribution $P(X)$ shifts (detected via **PSI — Population Stability Index** $> 0.2$ or **KS-Test**!).
   - **Concept Drift:** True conditional rule $P(Y \mid X)$ changes (e.g., inflation makes `$80k` salary riskier than in 2019, or fraudsters adapt tactics!). Detected via delayed label monitoring & shadow evaluations.

---

## 9.7 Complete Production Code Lab: Tuning, Calibration, Cost-Thresholding & Slice Evaluation

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.model_selection import StratifiedKFold, RandomizedSearchCV, train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.calibration import CalibratedClassifierCV
from sklearn.metrics import average_precision_score, brier_score_loss, confusion_matrix

# 1. Simulate imbalanced banking fraud/default data (3% positives) + synthetic region slice
X, y = make_classification(n_samples=4000, n_features=12, n_informative=7, weights=[0.97, 0.03], random_state=42)
regions = np.where(X[:, 0] > 0, "NorthAmerica", "APAC")

# Split into: Train+CV (70%), Calibration Holdout (15%), Locked Final Test (15%)
X_tr, X_tmp, y_tr, y_tmp, reg_tr, reg_tmp = train_test_split(X, y, regions, test_size=0.30, stratify=y, random_state=42)
X_cal, X_te, y_cal, y_te, reg_cal, reg_te = train_test_split(X_tmp, y_tmp, reg_tmp, test_size=0.50, stratify=y_tmp, random_state=42)

# 2. Leak-free Pipeline + StratifiedKFold RandomizedSearchCV
pipe = Pipeline([
    ("scaler", StandardScaler()),  # Included to demonstrate leak-free pipeline swap capability
    ("clf", HistGradientBoostingClassifier(class_weight="balanced", random_state=42)),
])

param_dist = {
    "clf__learning_rate": [0.02, 0.05, 0.1],
    "clf__max_leaf_nodes": [15, 31, 63],
    "clf__l2_regularization": [0.1, 1.0, 5.0],
    "clf__min_samples_leaf": [10, 20, 50],
}

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
search = RandomizedSearchCV(
    pipe, param_distributions=param_dist, n_iter=10,
    scoring="average_precision", cv=cv, n_jobs=-1, random_state=42
)
search.fit(X_tr, y_tr)
best_model = search.best_estimator_
print("Best Hyperparameters:", search.best_params_)

# 3. Post-Hoc Probability Calibration on Held-Out Calibration Split!
# Note: class_weight='balanced' skews raw probabilities upward -> Platt/Sigmoid restores true odds!
cal_model = CalibratedClassifierCV(best_model, method="sigmoid", cv="prefit")
cal_model.fit(X_cal, y_cal)

uncal_probs = best_model.predict_proba(X_te)[:, 1]
cal_probs = cal_model.predict_proba(X_te)[:, 1]
print(f"Brier Score -> Uncalibrated: {brier_score_loss(y_te, uncal_probs):.4f} | Calibrated: {brier_score_loss(y_te, cal_probs):.4f}")
print(f"Locked Test PR-AUC: {average_precision_score(y_te, cal_probs):.4f}")

# 4. Cost-Optimal Threshold Tuning (Suppose FN costs $500, FP costs $25)
thresholds = np.linspace(0.01, 0.80, 80)
best_tau, min_cost = 0.50, float("inf")
for tau in thresholds:
    preds = (cal_probs >= tau).astype(int)
    tn, fp, fn, tp = confusion_matrix(y_te, preds).ravel()
    total_cost = 25 * fp + 500 * fn
    if total_cost < min_cost:
        min_cost, best_tau = total_cost, float(tau)
print(f"Cost-Optimal Threshold tau*={best_tau:.3f} -> Min Test Loss=${min_cost:,}")

# 5. Pre-Deployment Slice-Based Fairness/Robustness Audit
for region_name in np.unique(reg_te):
    mask = (reg_te == region_name)
    slice_auc = average_precision_score(y_te[mask], cal_probs[mask])
    print(f"Slice Audit [{region_name:12s}] n={mask.sum()} | PR-AUC: {slice_auc:.4f}")
```

#### Line-by-Line Walkthrough
- **3-Way Split (`Train / Calibration / Locked Test`):** Because `class_weight="balanced"` artificially up-weights the 3% minority class (`~16x`), raw predicted probabilities are pushed way above true base rates! Fitting `CalibratedClassifierCV(..., cv="prefit")` on a dedicated `X_cal` split restores true probabilities without overfitting `X_tr` or leaking `X_te`!
- **`scoring="average_precision"`:** Optimizes `PR-AUC` across all 5 stratified folds instead of misleading Accuracy or ROC-AUC on this 3% positive dataset.
- **`Brier Score` ($\frac{1}{N}\sum (\hat{p}_i - y_i)^2$):** Measures exact MSE of probability calibration—dropping sharply after Platt Calibration!
- **`total_cost = 25 * fp + 500 * fn`:** Sweeps thresholds to lock onto the true business cost minimum rather than arbitrary `0.50`.
- **Slice Audit loop:** Guarantees the calibrated threshold and ranking hold up equally across regional/demographic slices before Shadow Deployment!

---

## 9.8 FAANG / MANGO Interview POV (Chapter 9)

> [!quote] Interview Gold — Q1 (MLOps & Calibration / Stripe & Meta):
> **Q: You trained an XGBoost fraud model with `scale_pos_weight = 99` on a 1% fraud dataset. Your `PR-AUC` is great, so you deploy `p > 0.05` directly for cost thresholding—and block 40% of real users! Why?**
> **Ideal Senior Answer:** Setting `scale_pos_weight = 99` reweights positive gradients by $99\times$, shifting predicted log-odds upward by $\ln(99) \approx +4.6$ so raw `predict_proba()` outputs look like ~`0.50` even when true conditional fraud probability is `1%`! Using uncalibrated probabilities inside a dollar-cost threshold formula (`tau = 25 / 525 = 0.048`) triggers massive false positives! **Fix:** Either train unweighted + tune threshold, OR apply **Platt/Isotonic Calibration** on an unweighted calibration holdout (or analytical log-odds prior shift $\text{logit}(p_{\text{true}}) = \text{logit}(p_{\text{weighted}}) - \ln(99)$) before deploying!

> [!quote] Interview Gold — Q2 (Tuning / Google):
> **Q: Prove intuitively why Random Search beats Grid Search in hyperparameter tuning.**
> **Ideal Senior Answer:** Consider tuning 2 hyperparameters over 9 total runs: Grid Search tests a $3 \times 3$ lattice, meaning each hyperparameter gets tested at **only 3 distinct values**! If Parameter 2 barely affects accuracy while Parameter 1 is ultra-sensitive, Grid Search wasted 6 of 9 runs testing duplicate values of Parameter 1! Random Search tests **9 distinct unique values** of Parameter 1 simultaneously—giving exponentially higher effective resolution along whichever hyperparameters actually drive model performance (Bergstra & Bengio, 2012).

> [!quote] Interview Gold — Q3 (Data Leakage / Netflix & Amazon):
> **Q: Name 4 subtle forms of Data Leakage that slip past `train_test_split` in real banking/FAANG systems.**
> **Ideal Senior Answer:** (1) **Group/Entity Leakage:** Same customer/session split across train & test without `GroupKFold`; (2) **Temporal / Lookahead Leakage:** Random split leaking future macro events or post-outcome columns (like `late_fee_charged` predicting `loan_default`!); (3) **Preprocessing / SMOTE Leakage:** Fitting `StandardScaler`, `TargetEncoder`, `PCA`, or `SMOTE` before CV splitting; (4) **Label Maturity Leakage:** Treating transactions from yesterday as `"Non-Fraud"` before the 30-day customer chargeback window completes!

---

## 9.9 Final Classical ML Mastery Checklist

- [ ] Can I build a leak-free `Pipeline` + `ColumnTransformer` handling MNAR missing flags, `log1p`, `Ordinal`, `OneHot`, and out-of-fold `TargetEncoder`?
- [ ] Can I design and defend end-to-end banking fraud, loan underwriting (`WoE` + `Monotonicity` + `SHAP`), and uplift modeling systems?
- [ ] Can I compare all 12 classical ML models instantly on **Scaling**, **Outliers**, **Missing Values**, **Complexity**, and **Exact Use Case**?
- [ ] Can I diagnose High Bias vs. High Variance, apply Calibration (`Platt` vs. `Isotonic`), tune dollar-cost thresholds, and catch PSI/KS drift in production?

---

> [!tip] Chapter Navigation
> [[#📊 Classical Machine Learning: Zero to Principal ML Engineer Dashboard]] · Prev: [[#Chapter 8: Unsupervised Learning & Dimensionality Reduction]] · Top: [[#Chapter 1: ML Foundations, Learning Paradigms & Evaluation Metrics]]
