# The Complete Machine Learning, Deep Learning & AI Guide
### (With Math, Intuition, and FAANG/MAANG Interview Notes)

---

## Table of Contents
1. [The Big Picture: AI vs ML vs DL](#1-the-big-picture)
2. [Math Foundations You Actually Need](#2-math-foundations)
3. [Core ML Concepts (Bias-Variance, Loss, Regularization)](#3-core-ml-concepts)
4. [Supervised Learning Algorithms](#4-supervised-learning)
5. [Unsupervised Learning Algorithms](#5-unsupervised-learning)
6. [Ensemble Methods](#6-ensemble-methods)
7. [Model Evaluation & Metrics](#7-evaluation-metrics)
8. [Deep Learning Fundamentals](#8-deep-learning-fundamentals)
9. [CNNs (Convolutional Neural Networks)](#9-cnns)
10. [RNNs, LSTM, GRU](#10-rnns-lstm-gru)
11. [Attention Mechanism & Transformers](#11-attention--transformers)
12. [Word Embeddings & NLP Evolution](#12-embeddings--nlp)
13. [Large Language Models (LLMs)](#13-llms)
14. [RAG (Retrieval-Augmented Generation)](#14-rag)
15. [Generative Models (GANs, VAEs, Diffusion)](#15-generative-models)
16. [Reinforcement Learning Basics](#16-reinforcement-learning)
17. [MLOps / System Design for ML](#17-mlops--system-design)
18. [FAANG/MAANG Interview Playbook](#18-interview-playbook)
19. [Study Roadmap](#19-study-roadmap)

---

## 1. The Big Picture

```
Artificial Intelligence (AI)
   └── Machine Learning (ML)
          └── Deep Learning (DL)
                 ├── CNNs (vision)
                 ├── RNN/LSTM/GRU (sequences)
                 ├── Transformers (sequences, vision, everything now)
                 │      └── LLMs (GPT, Claude, Llama...)
                 ├── GANs / VAEs / Diffusion (generative)
                 └── RL + Deep RL (AlphaGo, RLHF)
```

- **AI**: Any technique that lets machines mimic intelligent behavior (includes rule-based systems, search, logic — not just learning).
- **ML**: Systems that learn patterns from data instead of being explicitly programmed. Optimizes a function to minimize error on data.
- **DL**: ML using multi-layered neural networks that learn hierarchical representations automatically (no manual feature engineering).

**Interview soundbite:** "AI is the goal, ML is one approach (learning from data), DL is a subset of ML using deep neural nets to auto-extract features instead of hand-crafting them."

---

## 2. Math Foundations

### 2.1 Linear Algebra
- **Vectors, matrices, dot product**: $\mathbf{a}\cdot\mathbf{b} = \sum_i a_i b_i$
- **Matrix multiplication**: used in every layer: $Z = XW + b$
- **Eigenvalues/Eigenvectors**: $Av = \lambda v$ — core to PCA.
- **Norms**: L1 $\|x\|_1=\sum|x_i|$, L2 $\|x\|_2=\sqrt{\sum x_i^2}$ — core to regularization.

### 2.2 Calculus
- **Derivative/Gradient**: rate of change; $\nabla f$ points in direction of steepest ascent.
- **Chain rule**: backbone of backpropagation:
  $$\frac{dy}{dx} = \frac{dy}{du}\cdot\frac{du}{dx}$$
- **Partial derivatives** for multivariable functions (loss w.r.t. each weight).

### 2.3 Probability & Statistics
- **Bayes' Theorem**:
  $$P(A|B) = \frac{P(B|A)P(A)}{P(B)}$$
  (basis of Naive Bayes, Bayesian ML)
- **Expectation & Variance**: $E[X]=\sum x P(x)$, $Var(X)=E[X^2]-(E[X])^2$
- **Gaussian/Normal distribution**:
  $$f(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$$
- **MLE (Maximum Likelihood Estimation)**: most loss functions (like cross-entropy) come from MLE.
- **Entropy & KL Divergence**:
  $$H(p) = -\sum p(x)\log p(x)$$
  $$D_{KL}(p\|q) = \sum p(x)\log\frac{p(x)}{q(x)}$$
  (used in cross-entropy loss, VAEs, distillation)

### 2.4 Optimization
- **Gradient Descent**: $\theta \leftarrow \theta - \eta \nabla_\theta J(\theta)$
- **Convexity**: why some losses (linear/logistic regression) have guaranteed global minima, and neural nets don't.

**Interview tip:** You will rarely be asked to derive things from scratch at junior/mid levels, but you WILL be asked "why cross-entropy over MSE for classification" or "derive gradient of sigmoid" — know the derivations below.

---

## 3. Core ML Concepts

### 3.1 Bias-Variance Tradeoff
$$\text{Total Error} = \text{Bias}^2 + \text{Variance} + \text{Irreducible Error}$$
- **High bias** → underfitting (model too simple).
- **High variance** → overfitting (model memorizes training data, fails on test).
- Interview Q: "How do you diagnose overfitting?" → train/val loss gap, learning curves, cross-validation.

### 3.2 Loss Functions
| Task | Loss | Formula |
|---|---|---|
| Regression | MSE | $\frac{1}{n}\sum(y_i-\hat y_i)^2$ |
| Regression | MAE | $\frac{1}{n}\sum\|y_i-\hat y_i\|$ |
| Binary Classification | Binary Cross-Entropy | $-\frac{1}{n}\sum [y_i\log\hat y_i + (1-y_i)\log(1-\hat y_i)]$ |
| Multi-class | Categorical Cross-Entropy | $-\sum_i \sum_c y_{i,c}\log\hat y_{i,c}$ |
| Ranking | Hinge Loss (SVM) | $\max(0, 1-y\cdot f(x))$ |

### 3.3 Regularization
- **L1 (Lasso)**: adds $\lambda\sum\|w_i\|$ → drives weights to exactly zero (feature selection).
- **L2 (Ridge)**: adds $\lambda\sum w_i^2$ → shrinks weights smoothly, doesn't zero them out.
- **Elastic Net**: combines both.
- **Dropout** (DL): randomly zeroes neurons during training to prevent co-adaptation.
- **Early Stopping**: stop training when validation loss stops improving.
- **Batch Normalization**: normalizes layer inputs, indirectly regularizes.

### 3.4 Gradient Descent Variants
- **Batch GD**: uses full dataset per step — accurate but slow.
- **SGD**: one sample per step — noisy but fast, escapes local minima.
- **Mini-batch GD**: the practical default.
- **Momentum**: $v_t = \beta v_{t-1} + (1-\beta)\nabla J(\theta)$, $\theta \leftarrow \theta - \eta v_t$
- **RMSProp**: adapts learning rate per parameter using moving avg of squared gradients.
- **Adam** (most used): combines momentum + RMSProp:
  $$m_t = \beta_1 m_{t-1} + (1-\beta_1)g_t,\quad v_t = \beta_2 v_{t-1}+(1-\beta_2)g_t^2$$
  $$\hat m_t = \frac{m_t}{1-\beta_1^t},\quad \hat v_t = \frac{v_t}{1-\beta_2^t}$$
  $$\theta \leftarrow \theta - \eta\frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon}$$

**Interview Q:** "Why Adam over plain SGD?" → faster convergence, adaptive per-parameter LR, but SGD+momentum sometimes generalizes better (common in vision SOTA training).

---

## 4. Supervised Learning

### 4.1 Linear Regression
Model: $\hat y = w^Tx + b$
Loss: MSE. Closed-form (Normal Equation): $w = (X^TX)^{-1}X^Ty$
Assumptions: linearity, homoscedasticity, no multicollinearity, normally distributed residuals.

### 4.2 Logistic Regression
Model: $\hat y = \sigma(w^Tx+b)$, where $\sigma(z)=\frac{1}{1+e^{-z}}$
Loss: Binary Cross-Entropy.
Decision boundary: linear in feature space.
**Derivation nugget**: gradient of BCE w.r.t. weights simplifies beautifully to $(\hat y - y)x$ — a very common interview derivation.

### 4.3 k-Nearest Neighbors (KNN)
- Lazy learner (no training phase). Classify by majority vote of k closest points (Euclidean/Manhattan/Minkowski distance).
- Sensitive to feature scaling and curse of dimensionality.
- Time complexity at inference: $O(n\cdot d)$ naive, improved with KD-trees/Ball-trees.

### 4.4 Naive Bayes
Based on Bayes theorem with a **naive** conditional independence assumption:
$$P(y|x_1,...,x_n) \propto P(y)\prod_i P(x_i|y)$$
Variants: Gaussian NB (continuous features), Multinomial NB (text/word counts), Bernoulli NB (binary features).
Great baseline for spam filters, text classification.

### 4.5 Decision Trees
- Splits data recursively to maximize "purity".
- **Gini Impurity**: $Gini = 1-\sum_i p_i^2$
- **Entropy**: $H = -\sum_i p_i\log_2 p_i$
- **Information Gain** = Entropy(parent) − weighted Entropy(children)
- Prone to overfitting → pruning, max_depth, min_samples_leaf.

### 4.6 Support Vector Machines (SVM)
- Finds the hyperplane that maximizes margin between classes.
- Objective (soft margin):
  $$\min_{w,b}\frac{1}{2}\|w\|^2 + C\sum_i \xi_i \quad \text{s.t. } y_i(w^Tx_i+b)\ge 1-\xi_i$$
- **Kernel trick**: maps data to higher dimensions without explicit computation:
  - Linear: $K(x,x')=x^Tx'$
  - Polynomial: $K(x,x')=(x^Tx'+c)^d$
  - RBF/Gaussian: $K(x,x')=e^{-\gamma\|x-x'\|^2}$
- Interview Q: "Why does the kernel trick work?" → Mercer's theorem, avoids computing feature map explicitly, only needs inner products.

### 4.7 Neural Networks (classic feed-forward) — see Section 8.

---

## 5. Unsupervised Learning

### 5.1 K-Means Clustering
- Objective: minimize within-cluster variance:
  $$J = \sum_{k}\sum_{x_i\in C_k}\|x_i-\mu_k\|^2$$
- Algorithm: initialize centroids → assign points → recompute centroids → repeat until convergence.
- Choosing k: Elbow method, Silhouette score.
- Weakness: assumes spherical clusters, sensitive to init (→ use k-means++).

### 5.2 Hierarchical Clustering
- Agglomerative (bottom-up) or divisive (top-down).
- Linkage criteria: single, complete, average, Ward's.
- Output: dendrogram.

### 5.3 DBSCAN
- Density-based; finds arbitrarily shaped clusters and marks outliers as noise.
- Params: `eps` (neighborhood radius), `min_samples`.

### 5.4 PCA (Principal Component Analysis)
- Dimensionality reduction via eigen-decomposition of the covariance matrix.
- Steps: standardize data → compute covariance matrix $\Sigma$ → eigen-decompose → project onto top-k eigenvectors (principal components) that capture max variance.
- $\Sigma v = \lambda v$; keep eigenvectors with largest eigenvalues.
- Interview Q: "PCA vs t-SNE vs UMAP?" → PCA is linear & fast (good for preprocessing); t-SNE/UMAP are non-linear, better for visualization, not for feeding into downstream models due to non-deterministic/non-parametric nature.

### 5.5 Anomaly Detection
- Isolation Forest, One-Class SVM, Autoencoder reconstruction error.

---

## 6. Ensemble Methods

### 6.1 Bagging (Bootstrap Aggregating)
- Train multiple models on random bootstrapped subsets, average/vote predictions.
- **Random Forest** = bagging + random feature subsets at each split → reduces variance, robust to overfitting.

### 6.2 Boosting
- Sequentially train weak learners, each correcting previous errors.
- **AdaBoost**: reweights misclassified samples.
- **Gradient Boosting**: fits new model to the *residual gradient* of the loss:
  $$F_m(x) = F_{m-1}(x) + \eta \cdot h_m(x)$$
  where $h_m$ approximates $-\nabla_F L(y,F_{m-1}(x))$.
- **XGBoost / LightGBM / CatBoost**: optimized gradient boosting with regularization, second-order (Newton) approximations, and handling of categorical features (CatBoost) — extremely common in real-world tabular data interviews & take-homes.

### 6.3 Stacking
- Train a meta-model on the outputs (predictions) of several base models.

**Interview Q:** "Bagging vs Boosting?" → Bagging reduces variance (parallel, independent models); Boosting reduces bias (sequential, focuses on hard examples) but is more prone to overfitting/noise sensitivity.

---

## 7. Evaluation Metrics

### Classification
- **Confusion Matrix**: TP, FP, TN, FN
- **Accuracy** = $(TP+TN)/Total$ — misleading on imbalanced data.
- **Precision** = $TP/(TP+FP)$ — "of predicted positives, how many correct."
- **Recall (Sensitivity)** = $TP/(TP+FN)$ — "of actual positives, how many found."
- **F1 Score** = $2\cdot\frac{Precision\cdot Recall}{Precision+Recall}$
- **ROC-AUC**: True Positive Rate vs False Positive Rate across thresholds.
- **PR-AUC**: better than ROC for highly imbalanced datasets.

### Regression
- **RMSE**, **MAE**, **R²** (proportion of variance explained): $R^2 = 1-\frac{SS_{res}}{SS_{tot}}$

### Interview favorite:
"You have 99% accuracy on a fraud dataset with 1% fraud rate — is your model good?" → No, a dumb "always predict not-fraud" model also hits 99%. Use precision/recall/F1/PR-AUC instead.

---

## 8. Deep Learning Fundamentals

### 8.1 The Neuron / Perceptron
$$z = w^Tx + b, \quad a = \phi(z)$$
where $\phi$ is an activation function.

### 8.2 Activation Functions
| Function | Formula | Notes |
|---|---|---|
| Sigmoid | $\frac{1}{1+e^{-z}}$ | vanishing gradients, used in output for binary |
| Tanh | $\frac{e^z-e^{-z}}{e^z+e^{-z}}$ | zero-centered, still vanishes |
| ReLU | $\max(0,z)$ | default for hidden layers, avoids vanishing gradient (mostly), but "dying ReLU" |
| Leaky ReLU | $\max(\alpha z, z)$ | fixes dying ReLU |
| GELU | $z\cdot\Phi(z)$ | used in Transformers (BERT/GPT) |
| Softmax | $\frac{e^{z_i}}{\sum_j e^{z_j}}$ | multi-class output layer |

### 8.3 Forward & Backpropagation
Forward pass: compute activations layer by layer.
Backward pass: apply chain rule to compute $\frac{\partial L}{\partial w}$ for every weight, propagating error gradients backward from output to input.

For a layer: $\delta^{(l)} = (W^{(l+1)T}\delta^{(l+1)})\odot \phi'(z^{(l)})$, then $\frac{\partial L}{\partial W^{(l)}} = \delta^{(l)}a^{(l-1)T}$

**Vanishing/Exploding Gradients**: deep networks multiply many small (or large) numbers through the chain rule → gradients shrink to ~0 or blow up. Fixes: ReLU, batch norm, residual connections, gradient clipping, better init (Xavier/He).

### 8.4 Weight Initialization
- **Xavier/Glorot**: for tanh/sigmoid, variance $= \frac{1}{n_{in}}$
- **He initialization**: for ReLU, variance $=\frac{2}{n_{in}}$

### 8.5 Batch Normalization
Normalizes activations per mini-batch:
$$\hat x = \frac{x-\mu_B}{\sqrt{\sigma_B^2+\epsilon}}, \quad y = \gamma\hat x + \beta$$
Speeds up training, allows higher LR, acts as regularizer.

### 8.6 Regularization in DL
Dropout, weight decay (L2), data augmentation, early stopping, label smoothing.

---

## 9. CNNs

### 9.1 Why CNNs for Images
Fully connected nets don't scale to images (too many params) and ignore spatial structure. CNNs exploit **local connectivity**, **parameter sharing**, and **translation invariance**.

### 9.2 The Convolution Operation
$$S(i,j) = (I * K)(i,j) = \sum_m\sum_n I(i+m, j+n)K(m,n)$$
- **Filter/Kernel**: small learnable matrix (e.g., 3x3) slid across the image.
- **Stride**: step size of the sliding window.
- **Padding**: 'same' (preserve size) vs 'valid' (shrink).
- Output size formula:
  $$O = \frac{W - K + 2P}{S} + 1$$
  (W=input size, K=kernel size, P=padding, S=stride)

### 9.3 Pooling
- **Max Pooling**: takes max value in a window — retains strongest features, adds translation invariance.
- **Average Pooling**: smooths out.

### 9.4 CNN Architecture Building Blocks
Conv → BatchNorm → ReLU → Pool, repeated, followed by fully-connected layers + softmax.

### 9.5 Famous Architectures (know these for interviews)
- **LeNet-5**: earliest CNN (digit recognition).
- **AlexNet**: introduced ReLU + Dropout, won ImageNet 2012.
- **VGG**: deep, uniform 3x3 conv stacks.
- **ResNet**: introduced **skip/residual connections**: $y = F(x) + x$ — solves vanishing gradients in very deep nets, enabling 100+ layer networks.
- **Inception/GoogLeNet**: parallel conv filters of different sizes ("inception module").
- **EfficientNet**: compound scaling of depth/width/resolution.

### 9.6 Receptive Field
The region of the input image that affects a given output neuron — grows with depth and stride; important for tasks like segmentation/detection.

### 9.7 Applications
Image classification, object detection (YOLO, Faster R-CNN), segmentation (U-Net, Mask R-CNN).

**Interview Q:** "Why do ResNets work?" → Residual connections let gradients flow directly through identity shortcuts, mitigating vanishing gradients and allowing the network to learn an identity mapping easily if deeper layers aren't helpful.

---

## 10. RNNs, LSTM, GRU

### 10.1 Why RNNs
For sequential data (text, time-series, speech) where order matters and inputs have variable length. RNNs maintain a **hidden state** that carries information across time steps.

### 10.2 Vanilla RNN
$$h_t = \tanh(W_{hh}h_{t-1} + W_{xh}x_t + b_h)$$
$$y_t = W_{hy}h_t + b_y$$
Trained via **Backpropagation Through Time (BPTT)** — unroll the network across time steps and apply standard backprop.

**Problem**: vanishing/exploding gradients over long sequences — RNNs "forget" long-range dependencies.

### 10.3 LSTM (Long Short-Term Memory)
Introduces a **cell state** $C_t$ (a "memory highway") and three gates that control information flow:

- **Forget gate**: $f_t = \sigma(W_f[h_{t-1},x_t]+b_f)$ — decides what to discard from cell state.
- **Input gate**: $i_t = \sigma(W_i[h_{t-1},x_t]+b_i)$, candidate: $\tilde C_t = \tanh(W_C[h_{t-1},x_t]+b_C)$
- **Cell state update**: $C_t = f_t \odot C_{t-1} + i_t \odot \tilde C_t$
- **Output gate**: $o_t = \sigma(W_o[h_{t-1},x_t]+b_o)$, $h_t = o_t \odot \tanh(C_t)$

The additive cell-state update (rather than repeated multiplication) is why LSTMs preserve gradients over long sequences much better than vanilla RNNs.

### 10.4 GRU (Gated Recurrent Unit)
Simplified LSTM — merges cell state and hidden state, uses 2 gates instead of 3:
- **Update gate**: $z_t = \sigma(W_z[h_{t-1},x_t])$
- **Reset gate**: $r_t = \sigma(W_r[h_{t-1},x_t])$
- $\tilde h_t = \tanh(W[r_t\odot h_{t-1}, x_t])$
- $h_t = (1-z_t)\odot h_{t-1} + z_t\odot \tilde h_t$

GRU trains faster (fewer params), often performs comparably to LSTM.

### 10.5 Bidirectional RNNs
Process the sequence forward AND backward, concatenate hidden states — useful when full context (past+future) is available (e.g., NER, not for real-time generation).

### 10.6 Seq2Seq
Encoder RNN compresses input sequence into a context vector; decoder RNN generates output sequence from it. Used in early machine translation. Weakness: single fixed-size context vector is a bottleneck for long sequences → motivated **Attention**.

**Interview Q:** "LSTM vs GRU vs Transformer?" → LSTM/GRU process sequentially (slow, hard to parallelize, but low memory); Transformers process all tokens in parallel via attention (fast, parallelizable, but O(n²) memory in sequence length) and better capture long-range dependencies.

---

## 11. Attention & Transformers

### 11.1 The Problem Attention Solves
Seq2Seq's fixed context vector bottlenecks long sequences. **Attention** lets the decoder "look back" at all encoder hidden states and dynamically weigh which parts of the input matter most for each output step.

### 11.2 Attention Mechanism (general form)
Given a **Query (Q)**, **Keys (K)**, **Values (V)**:
$$\text{Attention}(Q,K,V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$
- $QK^T$: computes similarity (dot product) between query and each key.
- Divide by $\sqrt{d_k}$: scales to prevent large dot products pushing softmax into tiny-gradient regions (this is why it's called **Scaled Dot-Product Attention**).
- Softmax: converts scores into weights summing to 1.
- Multiply by V: weighted sum of values = context vector.

### 11.3 Self-Attention
Q, K, V are all derived from the *same* input sequence (via learned projection matrices $W_Q, W_K, W_V$), letting each token attend to every other token in the sequence — this captures long-range dependencies in O(1) path length (vs O(n) in RNNs).

### 11.4 Multi-Head Attention
Instead of one attention function, run $h$ attention "heads" in parallel with different learned projections, then concatenate and project:
$$\text{MultiHead}(Q,K,V) = \text{Concat}(head_1,...,head_h)W^O$$
$$head_i = \text{Attention}(QW_i^Q, KW_i^K, VW_i^V)$$
Each head can learn to focus on different types of relationships (syntax, coreference, position, etc.)

### 11.5 The Transformer Architecture (Vaswani et al., "Attention Is All You Need", 2017)
**Encoder block** (xN): Multi-Head Self-Attention → Add & LayerNorm (residual) → Feed-Forward Network → Add & LayerNorm.
**Decoder block** (xN): Masked Multi-Head Self-Attention (prevents attending to future tokens) → Encoder-Decoder Cross-Attention → Feed-Forward → residuals + LayerNorm at each step.

### 11.6 Positional Encoding
Since attention has no inherent notion of order (unlike RNNs), inject position info:
$$PE_{(pos,2i)} = \sin\left(\frac{pos}{10000^{2i/d}}\right), \quad PE_{(pos,2i+1)} = \cos\left(\frac{pos}{10000^{2i/d}}\right)$$
(Modern LLMs often use **RoPE** — Rotary Positional Embeddings — instead, which encodes relative position by rotating Q/K vectors.)

### 11.7 Layer Norm vs Batch Norm
LayerNorm normalizes across the feature dimension per sample (not across the batch) — better suited to variable-length sequences and small batch sizes typical in NLP.

### 11.8 Why Transformers Won
- Fully parallelizable training (no sequential dependency like RNNs) → scales to huge datasets/compute.
- Long-range dependencies handled directly (attention = O(1) path between any two tokens).
- Trade-off: quadratic compute/memory in sequence length ($O(n^2)$) — active research area (Flash Attention, sparse attention, linear attention, sliding-window attention).

### 11.9 Encoder-only vs Decoder-only vs Encoder-Decoder
- **Encoder-only** (BERT): bidirectional context, great for classification/embedding tasks.
- **Decoder-only** (GPT, Claude, Llama): autoregressive, generates text left-to-right, masked self-attention only.
- **Encoder-Decoder** (T5, original Transformer, translation models): good for seq2seq tasks like translation/summarization.

**Interview Q:** "Why scale by √d_k?" → Dot products grow large in magnitude as dimension increases, pushing softmax into regions with vanishingly small gradients; scaling keeps values in a reasonable range for stable training.

---

## 12. Embeddings & NLP

### 12.1 Classical Text Representations
- **Bag of Words / TF-IDF**: sparse, ignores order & semantics.
  $$TFIDF(t,d) = TF(t,d)\times \log\frac{N}{DF(t)}$$

### 12.2 Word Embeddings (dense vectors)
- **Word2Vec**: 
  - *CBOW*: predict word from context.
  - *Skip-gram*: predict context from word. Trained via negative sampling for efficiency.
- **GloVe**: factorizes global word co-occurrence statistics.
- Key property: semantic relationships captured via vector arithmetic (e.g., king − man + woman ≈ queen).

### 12.3 Contextual Embeddings
- **ELMo**: bidirectional LSTM-based contextual embeddings.
- **BERT**: Transformer encoder, trained with **Masked Language Modeling (MLM)** (predict randomly masked tokens) + **Next Sentence Prediction** — produces deeply bidirectional contextual embeddings.
- **Sentence embeddings** (Sentence-BERT, etc.): used heavily in semantic search/RAG.

### 12.4 Tokenization
- **BPE (Byte Pair Encoding)**, **WordPiece**, **SentencePiece/Unigram**: subword tokenization schemes that balance vocabulary size and handling of rare/unknown words — standard in modern LLMs.

---

## 13. LLMs

### 13.1 What Makes an LLM
Decoder-only Transformers trained on massive text corpora to predict the next token (autoregressive language modeling):
$$P(x_1,...,x_n) = \prod_{t=1}^n P(x_t | x_1,...,x_{t-1})$$

### 13.2 Training Stages
1. **Pre-training**: next-token prediction on huge unlabeled corpora — learns grammar, facts, reasoning patterns.
2. **Supervised Fine-Tuning (SFT)**: trained on curated instruction-response pairs to follow instructions.
3. **RLHF (Reinforcement Learning from Human Feedback)**: a reward model is trained on human preference rankings, then the LLM is fine-tuned (commonly with **PPO**, or newer methods like **DPO** — Direct Preference Optimization, which skips the separate reward model) to maximize human-preferred outputs.

### 13.3 Key LLM Concepts for Interviews
- **Context window**: max tokens model can attend to at once.
- **Temperature/Top-k/Top-p (nucleus) sampling**: control randomness/creativity of generation.
- **Hallucination**: model generates plausible-sounding but false content — a core motivation for RAG.
- **In-context learning / Few-shot prompting**: model adapts to a task from examples in the prompt without weight updates.
- **Fine-tuning vs Prompting vs RAG**: fine-tuning changes weights (expensive, static knowledge update); prompting/RAG inject knowledge/behavior at inference time without retraining.
- **LoRA (Low-Rank Adaptation)**: efficient fine-tuning — freezes original weights, injects small trainable low-rank matrices ($\Delta W = BA$, with $B,A$ much smaller than $W$), drastically reducing trainable parameters.
- **Quantization**: reducing model weight precision (FP32 → INT8/INT4) to shrink memory/compute footprint with minimal accuracy loss — critical for deployment.
- **Mixture of Experts (MoE)**: only a subset of "expert" sub-networks activate per token, allowing huge total parameter counts with lower inference compute (used in models like Mixtral, some GPT-4-class models).

### 13.4 LMM (Large Multimodal Models)
Models that process/generate across modalities (text, image, audio). Typically combine a vision encoder (e.g., a ViT — Vision Transformer, which treats image patches as tokens) with a language model, often connected via a projection layer, so image "tokens" and text tokens share the same attention space. Examples: GPT-4V/4o, Claude with vision, Gemini, LLaVA.

### 13.5 Vision Transformer (ViT) — quick note
Splits image into fixed-size patches, linearly embeds each as a "token," adds positional encoding, and feeds through a standard Transformer encoder — showing that the same attention mechanism generalizes beyond text.

---

## 14. RAG

### 14.1 The Problem
LLMs have frozen knowledge (cutoff date) and hallucinate. Fine-tuning for every new fact is expensive and impractical for fast-changing info.

### 14.2 RAG Pipeline
1. **Indexing**: split documents into chunks → embed each chunk into a vector (via an embedding model) → store in a **vector database** (e.g., FAISS, Pinecone, Weaviate, Chroma).
2. **Retrieval**: embed the user's query → find top-k most similar chunks via similarity search (commonly **cosine similarity**: $\cos(\theta)=\frac{A\cdot B}{\|A\|\|B\|}$, or approximate nearest neighbor methods like **HNSW**).
3. **Augmentation**: insert retrieved chunks into the LLM's prompt as context.
4. **Generation**: LLM generates an answer grounded in the retrieved context.

### 14.3 Why RAG Matters (interview framing)
- Reduces hallucination by grounding answers in real, retrievable, and citable sources.
- Allows up-to-date knowledge without retraining.
- Much cheaper than fine-tuning for knowledge injection.
- Trade-offs: retrieval quality is a bottleneck (garbage in → garbage out); adds latency; requires good chunking strategy (chunk size/overlap tuning) and sometimes re-ranking (a second, more precise scoring step on retrieved candidates, e.g. with a cross-encoder).

### 14.4 Advanced RAG concepts
- **Hybrid search**: combining dense (embedding) retrieval with sparse (BM25/keyword) retrieval.
- **Re-ranking**: using a more expensive but accurate cross-encoder model to reorder the top retrieved chunks before final generation.
- **Chunking strategy**: fixed-size vs semantic/recursive chunking; overlap to preserve context across chunk boundaries.
- **Agentic RAG**: LLM iteratively decides what/when to retrieve, potentially issuing multiple queries or tool calls.

---

## 15. Generative Models

### 15.1 Autoencoders
Encoder compresses input to a latent representation; decoder reconstructs input from it. Loss = reconstruction error.

### 15.2 VAEs (Variational Autoencoders)
Encoder outputs a *distribution* (mean, variance) over latent space rather than a fixed vector; sample from it (via the **reparameterization trick**: $z = \mu + \sigma\odot\epsilon$, $\epsilon\sim N(0,1)$, to allow backprop through sampling). Loss = reconstruction loss + KL divergence term regularizing the latent space to be close to a standard normal distribution.

### 15.3 GANs (Generative Adversarial Networks)
Two networks compete: **Generator** creates fake samples from noise; **Discriminator** tries to distinguish real vs fake. Trained via a minimax game:
$$\min_G\max_D \; E_{x}[\log D(x)] + E_z[\log(1-D(G(z)))]$$
Known issues: mode collapse, training instability.

### 15.4 Diffusion Models
Learn to reverse a gradual noising process — forward process adds Gaussian noise step by step; the model is trained to predict/remove noise at each step, enabling generation by starting from pure noise and iteratively denoising. Basis of Stable Diffusion, DALL-E 2/3, Midjourney.

---

## 16. Reinforcement Learning

### 16.1 Core Framework (MDP)
Agent interacts with environment: state $s$, action $a$, reward $r$, next state $s'$. Goal: learn a **policy** $\pi(a|s)$ maximizing cumulative discounted reward $G_t = \sum_k \gamma^k r_{t+k}$.

### 16.2 Key Concepts
- **Value function** $V(s)$: expected return from state s.
- **Q-function** $Q(s,a)$: expected return from taking action a in state s.
- **Bellman Equation**: $Q(s,a) = r + \gamma \max_{a'}Q(s',a')$
- **Q-Learning / Deep Q-Networks (DQN)**: learn Q-function via neural net (used in Atari-playing agents).
- **Policy Gradient methods**: directly optimize the policy (e.g., **PPO** — Proximal Policy Optimization, widely used in RLHF for LLMs).

### 16.3 RL in Modern AI
RLHF/PPO/DPO for LLM alignment; AlphaGo/AlphaZero (MCTS + deep RL); robotics control.

---

## 17. MLOps & System Design

Common in senior/MAANG system-design rounds:
- **Data pipeline**: ingestion → cleaning → feature store → training → validation → deployment → monitoring.
- **Train/serve skew**: mismatch between training and production data/features — a very common real-world bug source.
- **A/B testing** for model rollout; **shadow deployment** (run new model silently alongside old one).
- **Model monitoring**: data drift, concept drift, performance decay over time.
- **Batch vs online inference**; **latency vs throughput trade-offs**.
- **Feature stores** (e.g., Feast) for consistent features across training/serving.
- **Scaling**: model/data parallelism for training large models across GPUs; quantization/distillation for efficient serving.

---

## 18. Interview Playbook

### 18.1 Interview Format at FAANG/MAANG(+Netflix/Meta/OpenAI/Amazon/Apple/Google-class companies)
1. **Coding round(s)**: DSA (arrays, trees, graphs, DP) — same as SWE, sometimes ML-flavored (e.g., implement k-means from scratch).
2. **ML Breadth round**: rapid-fire concept questions across the topics above — expect "explain X and when you'd use it."
3. **ML Depth / Case Study round**: deep dive into a project or a given business problem ("design a fraud detection system," "design YouTube's recommendation system," "how would you detect duplicate listings").
4. **ML System Design round**: end-to-end pipeline design — data collection, labeling, feature engineering, model choice, training infra, serving, monitoring, retraining cadence.
5. **Applied/Coding ML round**: implement/debug a model in Python (often pandas/numpy/sklearn/PyTorch), sometimes take-home.
6. **Behavioral round**: leadership principles (Amazon), collaboration/conflict stories (STAR method).

### 18.2 High-Frequency Concept Questions
- Explain bias-variance tradeoff with an example.
- L1 vs L2 regularization — when would you use each?
- How does backpropagation work? Derive it for a simple 2-layer net.
- Why ReLU over sigmoid in hidden layers?
- Explain precision/recall trade-off; when do you optimize for one over the other?
- How would you handle class imbalance? (resampling, SMOTE, class weights, focal loss, threshold tuning)
- Explain the attention mechanism and why scaling by √d_k matters.
- Compare CNN vs RNN vs Transformer for a given task.
- What is overfitting and how do you detect/prevent it?
- Explain how gradient boosting differs from random forest.
- What's the difference between generative and discriminative models?
- Explain RAG and why it reduces hallucination.
- How does LoRA make fine-tuning cheaper?
- Explain cross-validation and why it matters.
- How do you evaluate an LLM's output quality? (BLEU/ROUGE for older NLP tasks, human eval, LLM-as-judge, task-specific metrics)

### 18.3 System Design Questions (practice these end-to-end)
- Design a recommendation system (e.g., for a streaming/e-commerce platform).
- Design a fraud/anomaly detection system.
- Design a search ranking system.
- Design a content moderation pipeline.
- Design a RAG-based customer support chatbot.
- Design an ad click-through-rate (CTR) prediction system.

**Framework to answer these**: Clarify requirements & scale → data sources & labeling strategy → feature engineering → model choice (with justification & alternatives considered) → training pipeline → offline evaluation metrics → online evaluation (A/B test) → serving/latency constraints → monitoring & retraining → discuss trade-offs throughout.

### 18.4 Coding Round Tips (ML-specific)
- Be comfortable implementing from scratch (no library): linear/logistic regression with gradient descent, k-means, k-NN, a basic neural net forward/backward pass, decision tree split logic.
- Know numpy/pandas well — vectorize instead of looping.
- Practice explaining time/space complexity of ML algorithms (e.g., KNN inference is O(nd), training a decision tree is roughly O(n log n · d)).

### 18.5 Common Behavioral/Project Questions
- "Walk me through your most impactful ML project." → Use STAR (Situation, Task, Action, Result), emphasize business impact/metrics, and be ready for deep technical follow-ups on every claim you make.
- "Tell me about a time a model failed in production." → Emphasize debugging process, root cause (data drift? label leakage? train/serve skew?), and what you changed afterward.

---

## 19. Study Roadmap

**Phase 1 — Foundations (2-3 weeks)**
Linear algebra, probability/stats, Python + numpy/pandas, core ML algorithms (regression → trees → SVM), evaluation metrics.

**Phase 2 — Classical ML Mastery (2-3 weeks)**
Ensemble methods (RF, XGBoost), unsupervised learning, feature engineering, a couple of Kaggle-style projects end-to-end.

**Phase 3 — Deep Learning (3-4 weeks)**
Neural net fundamentals, backprop from scratch, CNNs + a vision project, RNN/LSTM/GRU + a sequence project.

**Phase 4 — Modern NLP / Transformers (3-4 weeks)**
Attention mechanism math, build a mini-transformer from scratch (highly recommended, e.g., Karpathy's "nanoGPT"/"makemore" style exercises), fine-tune a pretrained model (HuggingFace), build a RAG pipeline end-to-end.

**Phase 5 — Interview Prep (ongoing, 3-4 weeks before interviews)**
- DSA practice (LeetCode) alongside ML concept review.
- Mock ML system design interviews.
- Rebuild 2-3 of your resume projects' explanations until you can defend every design decision.
- Read/skim key papers: AlexNet, ResNet, "Attention Is All You Need", BERT, GPT-3, LoRA, RLHF/InstructGPT paper.

**Key resources to search for (not linked here, but worth finding):**
- Andrew Ng's ML/DL Specializations (Coursera)
- "Hands-On Machine Learning" by Aurélien Géron
- "Deep Learning" by Goodfellow, Bengio, Courville (the math-heavy reference)
- CS231n (Stanford, CNNs/vision), CS224n (Stanford, NLP)
- Jay Alammar's "The Illustrated Transformer" blog
- Karpathy's "Neural Networks: Zero to Hero" video series
- HuggingFace NLP course (for practical Transformers/RAG work)

---

### Final Interview Mindset
Interviewers care less about memorized formulas and more about **why** — why this algorithm over that one, what breaks it, and how you'd debug it in production. For every technique in this guide, be able to answer: *what problem does it solve, what are its assumptions/limits, and what would you use instead if those assumptions broke?*

Good luck. 🚀
