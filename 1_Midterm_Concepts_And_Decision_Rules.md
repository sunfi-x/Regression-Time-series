# Midterm Master Guide: Concepts, Interpretations & Decision Rules (L1–L11)

> **Exam Mindset (Mam's Instructions):**
> - **Formulas মুখস্থ করতে হবে না** — Formula Sheet দেওয়া থাকবে। কিন্তু প্রতিটি symbol কী বোঝায় এবং result দেখে কী decision/interpretation লিখতে হয়, সেটাই আসল।
> - **বড় প্রশ্ন দেখে panic করবে না** — বেশিরভাগ প্রশ্নের উত্তর **২–৩ লাইনে** শেষ করা যায়।

---

## 1. Model & Parameter Acceptability Rules (Mam's Point #2 — MUST KNOW)

পরীক্ষায় যদি বলে *"Is the model acceptable / statistically significant?"* অথবা *"Are the parameters/predictors acceptable?"* — নিচের rule গুলো দিয়ে **২–৩ লাইনে** উত্তর লিখবে:

### A. Overall Model Acceptability (পুরো মডেলটা কাজের কিনা)

| Metric / Test | Null & Alt Hypothesis | Decision Rule (Accept / Reject $H_0$) | Exam-Ready 2-Line Conclusion |
|---|---|---|---|
| **Overall $F$-test (ANOVA)** | $H_0: \beta_1 = \beta_2 = \dots = \beta_p = 0$<br>$H_1:$ At least one $\beta_j \neq 0$ | **Compare $F$ with $F_{\text{critical}}$:**<br>If $F > F_{\text{critical}}$ $\Rightarrow$ Reject $H_0$.<br><br>**OR compare $p$-value with $\alpha$ (default $0.05$):**<br>If $p < \alpha$ $\Rightarrow$ Reject $H_0$. | *"Since $F = \dots > F_{\text{critical}} = \dots$ (or $p = \dots < 0.05$), we reject $H_0$. Therefore, the overall regression model is statistically significant and acceptable."* |
| **$R^2$ (Coefficient of Determination)** | Measures proportion of total variation in $Y$ explained by the model: $R^2 = \frac{SSR}{SST} = 1 - \frac{SSE}{SST}$ | Range $0 \le R^2 \le 1$. Higher $R^2$ means better fit on training data.<br>**Caution (L11):** Adding predictors never decreases $R^2$, so **high $R^2$ alone does NOT guarantee a good model** (check assumptions, residual plots, $F$-test, AIC/BIC, or test MSE). | *"The model has $R^2 = 0.80$, meaning $80\%$ of the variation in $Y$ is explained by the predictors, while $20\%$ remains unexplained."* |
| **AIC & BIC (Model Comparison)** | $\text{AIC} = 2k - 2\ln(L)$<br>$\text{BIC} = k\ln(n) - 2\ln(L)$ | **Lower AIC / Lower BIC is preferred.**<br>BIC penalizes complexity ($k\ln n$) more strictly than AIC ($2k$) for larger $n$. | *"Model X is preferred because it has the lowest AIC/BIC, achieving the best balance between goodness-of-fit and model simplicity."* |
| **Test MSE / Cross-Validation** | Compare models on unseen test / CV folds | **Lower Test MSE / CV Error is preferred.**<br>Low train MSE + High test MSE = **Overfitting**.<br>High train MSE + High test MSE = **Underfitting**. | *"Model X generalizes best to unseen data because it achieves the lowest test/cross-validation MSE."* |

---

### B. Individual Parameter / Predictor Acceptability (একটা নির্দিষ্ট $b_j$ / $X_j$ রাখা উচিত কিনা)

| Check | Formula / Condition | Decision Rule | Exam-Ready 2-Line Conclusion |
|---|---|---|---|
| **$t$-test** | $H_0: \beta_j = 0$ vs $H_1: \beta_j \neq 0$<br>$t = \dfrac{b_j}{SE(b_j)}$ | Reject $H_0$ if **$\lvert t \rvert > t^*$** (often $t^* \approx 2.0$)<br>OR if **$p\text{-value} < \alpha$** (usually $0.05$). | *"Since $\lvert t \rvert = \dots > t^*$, we reject $H_0$. Predictor $X_j$ is statistically significant after controlling for other predictors."* |
| **95% Confidence Interval** | $b_j \pm t^* SE(b_j)$ | **Does the interval contain $0$?**<br>• **0 NOT in CI** $\Rightarrow$ Significant (reject $H_0$).<br>• **0 IS in CI** (e.g. $-0.09$ to $0.39$) $\Rightarrow$ Not significant; true $\beta_j$ could reasonably be $0$. | *"Since $0$ lies outside the 95% CI $(\dots, \dots)$, the population coefficient $\beta_j$ cannot reasonably be zero; thus $X_j$ is statistically significant."* |
| **Standard Error $SE(b_j)$** | $SE(b_j)$ relative to $b_j$ | Small $SE$ $\Rightarrow$ precise, stable estimate.<br>Large $SE$ $\Rightarrow$ uncertain estimate (widens CI, shrinks $\lvert t \rvert$). | *"Because $SE(b_j)$ is large relative to $b_j$, the estimate is imprecise and may fail to reach statistical significance."* |
| **Multicollinearity (VIF / Tolerance)** | $VIF_k = \dfrac{1}{1 - R_k^2}$<br>$T_k = 1 - R_k^2$ | • Pairwise $\lvert r \rvert > 0.9$ $\Rightarrow$ problem<br>• $VIF = 1$ (no corr), $1\text{--}5$ (low), $5\text{--}10$ (moderate), **$VIF > 10$ (serious/problematic)**<br>• **Tolerance $T_k < 0.1$** $\Rightarrow$ multicollinearity exists | *"Since $VIF > 10$ (or $T < 0.1$), serious multicollinearity exists. OLS coefficients remain unbiased, but SE increases, CI widens, and $t$-statistics shrink, making inference unreliable."* |

---

### C. Diagnostic Acceptability (Observation & Assumption Checks — L10)

| Diagnostic | Formula / Rule | Meaning & Decision |
|---|---|---|
| **Residual** | $e_i = Y_i - \hat{Y}_i$ | $e_i > 0 \Rightarrow$ model **underestimated** $Y_i$.<br>$e_i < 0 \Rightarrow$ model **overestimated** $Y_i$. |
| **Residual vs. Fitted Plot** | Plot $e_i$ (y-axis) vs $\hat{Y}_i$ (x-axis) | • **Random scatter around 0 with constant spread** $\Rightarrow$ Linearity & Homoscedasticity hold.<br>• **U-shaped / curved pattern** $\Rightarrow$ Nonlinearity (incorrect functional form).<br>• **Funnel / fan shape** $\Rightarrow$ Heteroscedasticity (non-constant variance $\Rightarrow$ SE, $t$, $p$, CI become unreliable; remedy: $\log(Y)$, robust SE, WLS). |
| **Q-Q Plot / Normality** | Points along reference line | • Points close to line $\Rightarrow$ Normal errors.<br>• Deviation at tails $\Rightarrow$ Heavy tails / outliers. (Normality not needed for OLS point estimates, but needed for exact small-sample inference.) |
| **Standardized Residual** | $r_i = \dfrac{e_i}{s\sqrt{1 - h_{ii}}}$ | $\lvert r_i \rvert > 2 \Rightarrow$ investigate.<br>$\lvert r_i \rvert > 3 \Rightarrow$ potentially strong **outlier** (unusual $Y$ given $X$). |
| **Leverage ($h_{ii}$)** | SLR: $h_{ii} = \frac{1}{n} + \frac{(X_i - \bar{X})^2}{\sum (X_j - \bar{X})^2}$ | Unusual in **$X$** (predictor space).<br>Cutoff: **$h_{ii} > \frac{2(p+1)}{n}$** (or conservative $\frac{3(p+1)}{n}$).<br>*High leverage $\neq$ bad observation* — it just has *potential* to pull the line. |
| **Cook's Distance ($D_i$)** | $D_i = \dfrac{e_i^2}{(p+1)MSE}\left(\dfrac{h_{ii}}{(1-h_{ii})^2}\right)$ | Combines **Residual Size + Leverage** to measure **Influence**.<br>Cutoff: **$D_i > \frac{4}{n}$** (or traditional $D_i > 1$).<br>*High $D_i \neq$ auto-delete* — investigate for data/measurement error or incomplete model. |

---

## 2. How to Interpret Every Type of Coefficient (Exam Templates)

### 1) Simple Linear Regression ($\hat{Y} = b_0 + b_1 X$)
- **Intercept ($b_0$):** *"The predicted value of $Y$ is $b_0$ when $X = 0$."*
- **Slope ($b_1$):** *"For every one-unit increase in $X$, the predicted (or expected/average) $Y$ increases (or decreases if negative) by $\lvert b_1 \rvert$ units."*

### 2) Multiple Linear Regression ($\hat{Y} = b_0 + b_1 X_1 + b_2 X_2 + \dots + b_p X_p$)
- **CRITICAL PHRASE:** **"Holding all other predictors constant (fixed)"**! (এটা না লিখলে মার্কস কাটবে!)
- **Template:** *"Holding all other predictors constant, a one-unit increase in $X_j$ is associated with an estimated increase (or decrease) of $\lvert b_j \rvert$ units in the predicted $Y$."*

### 3) Dummy Variable ($D \in \{0, 1\}$)
- For $K$ categories, use **$K - 1$ dummy variables** (to avoid the **Dummy Variable Trap**, i.e., perfect multicollinearity where the sum of all $K$ dummies equals $1$, matching the intercept column).
- Example: $\widehat{\text{Salary}} = 30{,}000 + 2{,}000(\text{Experience}) + 5{,}000\,D$ where $D = 1$ for Manager, $0$ for Non-manager.
  - When $D=0$: $\widehat{\text{Salary}} = 30{,}000 + 2{,}000(\text{Experience})$
  - When $D=1$: $\widehat{\text{Salary}} = 35{,}000 + 2{,}000(\text{Experience})$
  - **Interpretation:** *"Holding experience constant, managers have an estimated salary \$5,000 higher than non-managers (the baseline group)."*

### 4) Interaction Term ($\hat{Y} = b_0 + b_1 A + b_2 D + b_3 (A \times D)$)
- **Meaning:** The effect of one predictor ($A$) **depends on** the value of another predictor ($D$).
- Example: $\widehat{\text{Sales}} = 10 + 4A + 3D + 2(A \times D)$ ($D=1$ online campaign, $0$ otherwise).
  - If $D = 0$: $\widehat{\text{Sales}} = 10 + 4A$ (slope of $A$ is $4$).
  - If $D = 1$: $\widehat{\text{Sales}} = 13 + 6A$ (slope of $A$ is $4 + 2 = 6$).
  - **Interpretation:** *"The effect of advertising ($A$) is stronger by $2$ units per unit of $A$ when the online campaign is active ($D=1$) compared to when it is inactive ($D=0$)."*

### 5) Quadratic / Polynomial Regression ($\hat{Y} = b_0 + b_1 X + b_2 X^2$)
- **Is it linear regression?** **YES!** Linear regression means **linear in the parameters ($\beta_0, \beta_1, \beta_2$)**, even though it is nonlinear in $X$.
- **Why can't we interpret $b_1$ alone?** Because the slope $\frac{d\hat{Y}}{dX} = b_1 + 2b_2 X$ changes with $X$.
- **Direction of curvature:**
  - $b_2 > 0 \Rightarrow$ parabola opens **upward ($\cup$)** $\Rightarrow$ turning point is a **Minimum**.
  - $b_2 < 0 \Rightarrow$ parabola opens **downward ($\cap$)** $\Rightarrow$ turning point is a **Maximum**.
- **Turning Point:** Set $\frac{d\hat{Y}}{dX} = b_1 + 2b_2 X = 0 \implies X^* = -\frac{b_1}{2b_2}$, then substitute $X^*$ into $\hat{Y}$ to get $Y^*$.
- **Extrapolation Warning:** If $X^*$ lies far outside the observed range of $X$ in the dataset, **do not** trust $X^*$ as the true optimum!

---

## 3. Quick Concept Comparisons (Frequently Asked 2-Line Theory Questions)

1. **Inference vs. Prediction (L1):**
   - *Inference:* Understanding relationships/causes between predictors and response ("Does attendance significantly affect GPA?").
   - *Prediction:* Estimating $\hat{Y}$ for new unseen data ("What will John's GPA be?").
2. **OLS vs. Gradient Descent (L2, L4, L5):**
   - *OLS:* Exact closed-form formula; fast for small datasets, expensive/infeasible for huge datasets or non-linear/deep learning models.
   - *Gradient Descent:* Iterative optimization ($\mathbf{b}^{(t+1)} = \mathbf{b}^{(t)} - \eta \nabla J$); scales to huge datasets/many features.
   - *Learning rate $\eta$:* Too small $\Rightarrow$ slow convergence; too large $\Rightarrow$ overshoots minimum / diverges.
   - *Batch vs. Stochastic vs. Mini-batch GD:* Batch uses all $n$ observations per update (stable, used in manual calculations); SGD uses 1 observation (fast, noisy); Mini-batch uses a small batch.
3. **Confidence Interval vs. Prediction Interval (L4):**
   - *Confidence Interval:* Estimates the **mean response** for a given $X$.
   - *Prediction Interval:* Estimates **one individual future observation**; always **wider** because a single future observation includes random error $\varepsilon$.
4. **Statistical vs. Practical Significance (L6):**
   - With a huge sample size $n$, a tiny effect ($b = 0.0001$) can have $p < 0.001$ (statistically significant) yet be too small to matter in practice. Also, significance $\neq$ causation.
5. **Feature Selection: Forward vs. Backward Elimination (L8):**
   - *Forward:* Start with intercept-only model $\rightarrow$ add the most helpful predictor one by one until no sufficient improvement.
   - *Backward:* Start with full model $\rightarrow$ **remove the single predictor with the largest $p$-value $> \alpha$, refit, and re-evaluate** (never drop all $p > 0.05$ predictors at once!).
6. **Ridge ($L_2$) vs. Lasso ($L_1$) Regularization (L11):**
   - *Ridge ($L_2$, penalty $\lambda \sum b_j^2$):* Shrinks coefficients toward zero, **does not** make them exactly zero.
   - *Lasso ($L_1$, penalty $\lambda \sum \lvert b_j \rvert$):* Can shrink some coefficients to **exact zero ($b_j = 0$)**, thereby performing automatic **feature selection**.
   - **Feature Scaling before GD / Ridge / Lasso:** Features on large scales dominate gradients and distort regularization penalties. **Standardization** ($z = \frac{x - \mu}{\sigma}$, mean $0$, std $1$) is preferred for regression/regularization because **Min-Max Normalization** ($\frac{x - x_{\min}}{x_{\max} - x_{\min}} \in [0,1]$) is sensitive to extreme outliers.

---

## 4. Exam Formula Traps (দেখে সতর্ক থাকবে!)

1. **Gradient Descent Cost Function Trap:**
   - **Version A (Midterm & L4/L5 Slides):** $J = \frac{1}{n}\sum (Y_i - \hat{Y}_i)^2 \implies \frac{\partial J}{\partial b_0} = -\frac{2}{n}\sum (Y_i - \hat{Y}_i)$
   - **Version B (Practice Sheet):** $J = \frac{1}{2n}\sum (\hat{Y}_i - Y_i)^2 \implies \frac{\partial J}{\partial b_0} = +\frac{1}{n}\sum (\hat{Y}_i - Y_i)$
   - *Rule:* **Always check the exact formula printed on the exam paper!** Notice both give the same direction of update, differing only by a factor of $2$.
2. **Error Variance $df$ Trap:**
   - For SLR ($p = 1$): $df_{\text{Error}} = n - 2$
   - For MLR ($p$ predictors): $df_{\text{Error}} = n - p - 1$ (since $p+1$ parameters including intercept are estimated).
3. **Matrix Gradient Order of Columns (L5 vs L7):**
   - Usually $\mathbf{X}$ has `1`s in the **first** column corresponding to $b_0$ first in $\mathbf{b} = [b_0, b_1, \dots]^T$. Always keep $\mathbf{X}$ columns and $\mathbf{b}$ entries in the same order!
