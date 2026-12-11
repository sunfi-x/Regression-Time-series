# Previous Midterm & Practice Sheet — Complete Solved Solutions

প্রতিটি প্রশ্নে আগে **Short Intuition** (সহজভাবে কী করতে হবে), তারপর **Standard Exam Answer** (পরীক্ষার খাতায় ঠিক যেভাবে লিখবে) দেওয়া আছে। সব হিসাব যাচাই করা।

---

# PART 1: Previous Midterm Exam (`262_Summer_Regression_Mid.pdf`)

## Question 1 [8 Marks]: OLS Simple Linear Regression

**Given:**

| $X$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| $Y$ | 4 | 5 | 7 | 8 |

Model: $Y_i = b_0 + b_1 X_i + e_i$.

### Short Intuition
- (a) $\bar{X}, \bar{Y}$ বের করে deviation table বানিয়ে $b_1$ ও $b_0$ বের করো।
- (b) Equation লিখে $X=5$ বসিয়ে $\hat{Y}$ বের করো।
- (c) ১ লাইনে slope $b_1$ মানে প্রতি $1$ ঘন্টা বাড়লে score কত বাড়ে সেটা লেখো।
- (d) $e = Y - \hat{Y}$ করো।

### Exam-Ready Answer

**a) Estimated slope $b_1$ and intercept $b_0$ [4]:**

Here $n = 4$.
$$\bar{X} = \frac{1+2+3+4}{4} = \frac{10}{4} = 2.5, \qquad \bar{Y} = \frac{4+5+7+8}{4} = \frac{24}{4} = 6$$

| $X_i$ | $Y_i$ | $X_i - \bar{X}$ | $Y_i - \bar{Y}$ | $(X_i - \bar{X})(Y_i - \bar{Y})$ | $(X_i - \bar{X})^2$ |
|---|---|---|---|---|---|
| 1 | 4 | $-1.5$ | $-2$ | $3.0$ | $2.25$ |
| 2 | 5 | $-0.5$ | $-1$ | $0.5$ | $0.25$ |
| 3 | 7 | $0.5$ | $1$ | $0.5$ | $0.25$ |
| 4 | 8 | $1.5$ | $2$ | $3.0$ | $2.25$ |
| **Total** | | | | **$\sum = 7.0$** | **$\sum = 5.00$** |

$$b_1 = \frac{\sum_{i=1}^n (X_i - \bar{X})(Y_i - \bar{Y})}{\sum_{i=1}^n (X_i - \bar{X})^2} = \frac{7.0}{5.0} = 1.4$$
$$b_0 = \bar{Y} - b_1 \bar{X} = 6 - 1.4(2.5) = 6 - 3.5 = 2.5$$

Therefore, $b_1 = 1.4$ and $b_0 = 2.5$.

**b) Estimated regression equation and prediction for $X = 5$ [2]:**

Estimated regression equation:
$$\hat{Y} = 2.5 + 1.4X$$

For $X = 5$ hours per week:
$$\hat{Y} = 2.5 + 1.4(5) = 2.5 + 7.0 = 9.5$$
The predicted performance score is **$9.5$**.

**c) Interpretation of $b_1$ [1]:**
For every additional $1$ hour of study per week, the student's predicted performance score increases by **$1.4$ points** on average.

**d) Residual when $X = 5$ and actual $Y = 10$ [1]:**
$$e = Y - \hat{Y} = 10 - 9.5 = 0.5$$
The residual is **$0.5$** (the model underestimated the actual score by $0.5$).

---

## Question 2 [8 Marks]: Gradient Descent & SLR Inference

**Given:** $(X, Y) = \{(1, 3), (2, 5)\}$, initial $b_0 = 0, b_1 = 1$, $\eta = 0.1$, cost $J(b_0, b_1) = \frac{1}{n}\sum_{i=1}^n (Y_i - \hat{Y}_i)^2$.

### Short Intuition
- (a) Formula sheet-এ দেওয়া gradients ব্যবহার করো (এখানে $-\frac{2}{n}$ আছে!)।
- (b) CI = $b_1 \pm t^* SE(b_1)$।
- (c) $t = b_1 / SE(b_1)$ বের করে $\lvert t \rvert > t^* = 2.0$ হলে $H_0$ reject করো।

### Exam-Ready Answer

**a) One iteration of Gradient Descent [4]:**

*i. Predicted values $\hat{Y}_i$ and residuals $e_i = Y_i - \hat{Y}_i$:*
- For $(X_1, Y_1) = (1, 3)$: $\hat{Y}_1 = 0 + 1(1) = 1$, $\quad e_1 = 3 - 1 = 2$
- For $(X_2, Y_2) = (2, 5)$: $\hat{Y}_2 = 0 + 1(2) = 2$, $\quad e_2 = 5 - 2 = 3$

*ii. Gradients for $b_0$ and $b_1$ ($n = 2$):*
$$\frac{\partial J}{\partial b_0} = -\frac{2}{n}\sum_{i=1}^n (Y_i - \hat{Y}_i) = -\frac{2}{2}(2 + 3) = -5$$
$$\frac{\partial J}{\partial b_1} = -\frac{2}{n}\sum_{i=1}^n X_i(Y_i - \hat{Y}_i) = -\frac{2}{2}\big(1(2) + 2(3)\big) = -(2 + 6) = -8$$

*iii. Updated values of $b_0$ and $b_1$ ($\eta = 0.1$):*
$$b_0^{\text{new}} = b_0^{\text{old}} - \eta \frac{\partial J}{\partial b_0} = 0 - 0.1(-5) = 0.5$$
$$b_1^{\text{new}} = b_1^{\text{old}} - \eta \frac{\partial J}{\partial b_1} = 1 - 0.1(-8) = 1 + 0.8 = 1.8$$

**b) 95% Confidence Interval for $\beta_1$ ($b_1 = 2.40, SE(b_1) = 0.50, t^* = 2.0$) [2]:**
$$CI = b_1 \pm t^* SE(b_1) = 2.40 \pm 2.0(0.50) = 2.40 \pm 1.00 = (1.40,\; 3.40)$$
The 95% confidence interval for $\beta_1$ is **$(1.40, 3.40)$**.

**c) Hypothesis Test ($H_0: \beta_1 = 0$ vs. $H_1: \beta_1 \neq 0$) [2]:**
$$t = \frac{b_1}{SE(b_1)} = \frac{2.40}{0.50} = 4.80$$
*Decision & Justification:* Since $\lvert t \rvert = 4.80 > t^* = 2.0$, we **reject $H_0$**. There is statistically significant evidence that target distance ($X$) has a linear relationship with required web-shooting force ($Y$).

---

## Question 3 [7 Marks]: Multiple Linear Regression Inference

**Given:** $\hat{Y} = 35 + 4X_1 + 2X_2 - 3X_3$, $t^* = 2$.
Coefficients & SEs: Intercept ($35, 5.00$), $X_1$ ($4, 1.00$), $X_2$ ($2, 1.25$), $X_3$ ($-3, 1.00$).

### Short Intuition
- (a) মান বসিয়ে যোগ-বিয়োগ।
- (b) প্রতিটি $X_j$-এর জন্য $t = b_j / SE(b_j)$ বের করে $\lvert t \rvert > 2$ চেক করো।
- (c) $X_3$-এর CI বের করে দেখো $0$ ভেতরে আছে কিনা (নেই, তাই $0$ হতে পারে না)।
- (d) **"holding $X_2$ and $X_3$ constant"** কথাটা অবশ্যই লিখবে!

### Exam-Ready Answer

**a) Prediction for $X_1 = 6, X_2 = 4, X_3 = 2$ [1]:**
$$\hat{Y} = 35 + 4(6) + 2(4) - 3(2) = 35 + 24 + 8 - 6 = 61$$
The predicted final examination score is **$61$**.

**b) $t$-statistics and significance ($\lvert t \rvert > 2$) [3]:**
- For $X_1$: $t_1 = \dfrac{4}{1.00} = 4.00$. Since $\lvert 4.00 \rvert > 2$, **$X_1$ is statistically significant**.
- For $X_2$: $t_2 = \dfrac{2}{1.25} = 1.60$. Since $\lvert 1.60 \rvert \ngtr 2$, **$X_2$ is not statistically significant**.
- For $X_3$: $t_3 = \dfrac{-3}{1.00} = -3.00$. Since $\lvert -3.00 \rvert = 3.00 > 2$, **$X_3$ is statistically significant**.

Therefore, **$X_1$ and $X_3$** are statistically significant predictors.

**c) 95% Confidence Interval for coefficient of $X_3$ [2]:**
$$CI = b_3 \pm t^* SE(b_3) = -3 \pm 2(1.00) = -3 \pm 2 = (-5.00,\; -1.00)$$
Since **$0$ is not contained in the interval $(-5.00, -1.00)$**, the corresponding population coefficient $\beta_3$ could **not** reasonably be zero.

**d) Interpretation of $X_1$ coefficient ($b_1 = 4$) [1]:**
Holding tutorial sessions ($X_2$) and recreational hours ($X_3$) constant, each additional hour of study per week ($X_1$) is associated with an estimated increase of **$4$ points** in the final examination score.

---

## Question 4 [7 Marks]: ANOVA, $R^2$, Overall $F$-test & Cook's Distance

**Given:** $p = 3$ predictors, $n = 24$ observations, $SSR = 360$, $SSE = 200$, $F_{\text{critical}} = 3.10$.

### Short Intuition
- (a) $df_{\text{Reg}}=p=3$, $df_{\text{Error}}=24-3-1=20$, $df_{\text{Total}}=23$, $SST=360+200=560$, $MSR=360/3=120$, $MSE=200/20=10$, $F=120/10=12$।
- (b) $R^2 = 360/560 \approx 0.6429$ (64.29%)।
- (c) $F = 12 > 3.10 \Rightarrow$ Reject $H_0$, model is statistically significant overall।
- (d) Cook's $D_i$ সূত্রের দিকে তাকাও: এটা **residual ($e_i^2$)** এবং **leverage ($h_{ii}/(1-h_{ii})^2$)** দুটোর গুণফল!
- (e) High Cook's $D$ + coefficients change substantially $\Rightarrow$ **influential observation** (investigate, do not blindly delete)।

### Exam-Ready Answer

**a) Missing df, $MSR$, $MSE$, and $F$ [3]:**
- $df_{\text{Reg}} = p = 3$
- $df_{\text{Error}} = n - p - 1 = 24 - 3 - 1 = 20$
- $df_{\text{Total}} = n - 1 = 24 - 1 = 23$
- $SST = SSR + SSE = 360 + 200 = 560$
- $MSR = \dfrac{SSR}{df_{\text{Reg}}} = \dfrac{360}{3} = 120$
- $MSE = \dfrac{SSE}{df_{\text{Error}}} = \dfrac{200}{20} = 10$
- $F = \dfrac{MSR}{MSE} = \dfrac{120}{10} = 12.0$

Completed ANOVA Table:

| Source | $df$ | $SS$ | $MS$ | $F$ |
|---|---|---|---|---|
| Regression | $3$ | $360$ | $120$ | $12.0$ |
| Error | $20$ | $200$ | $10$ | |
| Total | $23$ | $560$ | | |

**b) Coefficient of Determination $R^2$ [1]:**
$$R^2 = \frac{SSR}{SST} = \frac{360}{560} \approx 0.6429 \text{ (or } 64.29\%\text{)}$$
*Interpretation:* Approximately **$64.29\%$** of the total variation in students' academic performance is explained by the 3 predictors in the regression model.

**c) Overall Regression Hypothesis Test [1]:**
Since $F = 12.0 > F_{\text{critical}} = 3.10$, we **reject $H_0$**. Therefore, the regression model is **statistically significant overall** (at least one predictor has a non-zero relationship with academic performance).

**d) Why residual size alone is insufficient for Cook's Distance [1]:**
Cook's Distance is defined as $D_i = \frac{e_i^2}{(p+1)MSE}\left(\frac{h_{ii}}{(1-h_{ii})^2}\right)$, which combines **both residual size ($e_i$) and leverage ($h_{ii}$)**. Even with a very large residual, an observation with low leverage may have limited pull on the fitted line, whereas an observation with a moderate residual and very high leverage (making $\frac{h_{ii}}{(1-h_{ii})^2}$ very large) can produce a much larger Cook's Distance.

**e) What substantial coefficient change + high Cook's Distance indicates [1]:**
It indicates that the observation is a **strongly influential observation** (it heavily pulls the regression line/estimates). It should be investigated (e.g., for data-entry/measurement errors or missing model terms) before deciding how to handle it.

---
---

# PART 2: Practice Sheet (`Regression_Practice_Problems.pdf`)

## Section 1: ANOVA Table Completion & Model Decision ($\alpha = 0.05$)

### Problem 1
**Given:** Regression ($df=2, SS=180$, $p = 0.002$), Error ($df=17, SS=85$), Total ($df=19, SS=265$).

**Short Intuition:** $MSR = 180/2 = 90$, $MSE = 85/17 = 5$, $F = 90/5 = 18$। $p = 0.002 < 0.05$ হওয়ায় মডেল significant।

**Exam-Ready Answer:**
- $MSR = \dfrac{180}{2} = 90$
- $MSE = \dfrac{85}{17} = 5$
- $F = \dfrac{MSR}{MSE} = \dfrac{90}{5} = 18$

| Source | $df$ | $SS$ | $MS$ | $F$ | $p$-value |
|---|---|---|---|---|---|
| Regression | $2$ | $180$ | $90$ | $18$ | $0.002$ |
| Error | $17$ | $85$ | $5$ | | |
| Total | $19$ | $265$ | | | |

*Decision:* Since $p = 0.002 < \alpha = 0.05$, we reject $H_0$. The overall regression model is **statistically significant (acceptable)**.

---

### Problem 2
**Given:** Regression ($df=2, SS=96$), Error ($df=12, SS=72$), Total ($df=14$), $F_{\text{critical}} = 3.89$.

**Short Intuition:** $SST = 96+72 = 168$, $MSR = 96/2 = 48$, $MSE = 72/12 = 6$, $F = 48/6 = 8$। $8 > 3.89 \Rightarrow$ significant।

**Exam-Ready Answer:**
- $SST = SSR + SSE = 96 + 72 = 168$
- $MSR = \dfrac{96}{2} = 48$
- $MSE = \dfrac{72}{12} = 6$
- $F = \dfrac{MSR}{MSE} = \dfrac{48}{6} = 8$

| Source | $df$ | $SS$ | $MS$ | $F$ | $F_{\text{critical}}$ |
|---|---|---|---|---|---|
| Regression | $2$ | $96$ | $48$ | $8$ | $3.89$ |
| Error | $12$ | $72$ | $6$ | | |
| Total | $14$ | $168$ | | | |

*Decision:* Since $F = 8 > F_{\text{critical}} = 3.89$, we reject $H_0$. The overall regression model is **statistically significant (acceptable)**.

---

## Section 2: Gradient Descent (2 Complete Iterations)

**Important Note:** Practice sheet uses $J = \frac{1}{2n}\sum (\hat{y}_i - y_i)^2$, so:
$$\frac{\partial J}{\partial b_0} = \frac{1}{n}\sum (\hat{y}_i - y_i), \qquad \frac{\partial J}{\partial b_1} = \frac{1}{n}\sum (\hat{y}_i - y_i)x_i$$
(No factor of $2$, and error is $\hat{y}_i - y_i$!)

### Problem 1
**Given:** Data $(1, 2), (2, 3)$, initial $b_0 = 0, b_1 = 0$, $\eta = 0.1$, $n = 2$.

#### Iteration 1
1. **Predictions ($\hat{y}_i = b_0 + b_1 x_i$):**
   - $x_1 = 1$: $\hat{y}_1 = 0 + 0(1) = 0$
   - $x_2 = 2$: $\hat{y}_2 = 0 + 0(2) = 0$
2. **Errors ($\hat{y}_i - y_i$):**
   - $e_1 = 0 - 2 = -2$
   - $e_2 = 0 - 3 = -3$
3. **Gradients:**
   - $\dfrac{\partial J}{\partial b_0} = \dfrac{1}{2}(-2 + (-3)) = \dfrac{-5}{2} = -2.5$
   - $\dfrac{\partial J}{\partial b_1} = \dfrac{1}{2}\big((-2)(1) + (-3)(2)\big) = \dfrac{-8}{2} = -4$
4. **Update Parameters:**
   - $b_0^{(1)} = 0 - 0.1(-2.5) = 0.25$
   - $b_1^{(1)} = 0 - 0.1(-4) = 0.40$

#### Iteration 2
1. **Predictions ($\hat{y}_i = 0.25 + 0.40 x_i$):**
   - $x_1 = 1$: $\hat{y}_1 = 0.25 + 0.40(1) = 0.65$
   - $x_2 = 2$: $\hat{y}_2 = 0.25 + 0.40(2) = 1.05$
2. **Errors ($\hat{y}_i - y_i$):**
   - $e_1 = 0.65 - 2 = -1.35$
   - $e_2 = 1.05 - 3 = -1.95$
3. **Gradients:**
   - $\dfrac{\partial J}{\partial b_0} = \dfrac{1}{2}(-1.35 + (-1.95)) = \dfrac{-3.30}{2} = -1.65$
   - $\dfrac{\partial J}{\partial b_1} = \dfrac{1}{2}\big((-1.35)(1) + (-1.95)(2)\big) = \dfrac{-1.35 - 3.90}{2} = \dfrac{-5.25}{2} = -2.625$
4. **Update Parameters:**
   - $b_0^{(2)} = 0.25 - 0.1(-1.65) = 0.25 + 0.165 = 0.415$
   - $b_1^{(2)} = 0.40 - 0.1(-2.625) = 0.40 + 0.2625 = 0.6625$

**Final after 2 iterations:** $b_0 = 0.415,\; b_1 = 0.6625$.

---

### Problem 2
**Given:** Data $(0, 1), (2, 5)$, initial $b_0 = 0.5, b_1 = 0.5$, $\eta = 0.1$, $n = 2$.

#### Iteration 1
1. **Predictions ($\hat{y}_i = 0.5 + 0.5 x_i$):**
   - $x_1 = 0$: $\hat{y}_1 = 0.5 + 0.5(0) = 0.5$
   - $x_2 = 2$: $\hat{y}_2 = 0.5 + 0.5(2) = 1.5$
2. **Errors ($\hat{y}_i - y_i$):**
   - $e_1 = 0.5 - 1 = -0.5$
   - $e_2 = 1.5 - 5 = -3.5$
3. **Gradients:**
   - $\dfrac{\partial J}{\partial b_0} = \dfrac{1}{2}(-0.5 + (-3.5)) = \dfrac{-4.0}{2} = -2.0$
   - $\dfrac{\partial J}{\partial b_1} = \dfrac{1}{2}\big((-0.5)(0) + (-3.5)(2)\big) = \dfrac{-7.0}{2} = -3.5$
4. **Update Parameters:**
   - $b_0^{(1)} = 0.5 - 0.1(-2.0) = 0.70$
   - $b_1^{(1)} = 0.5 - 0.1(-3.5) = 0.85$

#### Iteration 2
1. **Predictions ($\hat{y}_i = 0.70 + 0.85 x_i$):**
   - $x_1 = 0$: $\hat{y}_1 = 0.70 + 0.85(0) = 0.70$
   - $x_2 = 2$: $\hat{y}_2 = 0.70 + 0.85(2) = 2.40$
2. **Errors ($\hat{y}_i - y_i$):**
   - $e_1 = 0.70 - 1 = -0.30$
   - $e_2 = 2.40 - 5 = -2.60$
3. **Gradients:**
   - $\dfrac{\partial J}{\partial b_0} = \dfrac{1}{2}(-0.30 + (-2.60)) = \dfrac{-2.90}{2} = -1.45$
   - $\dfrac{\partial J}{\partial b_1} = \dfrac{1}{2}\big((-0.30)(0) + (-2.60)(2)\big) = \dfrac{-5.20}{2} = -2.60$
4. **Update Parameters:**
   - $b_0^{(2)} = 0.70 - 0.1(-1.45) = 0.70 + 0.145 = 0.845$
   - $b_1^{(2)} = 0.85 - 0.1(-2.60) = 0.85 + 0.26 = 1.11$

**Final after 2 iterations:** $b_0 = 0.845,\; b_1 = 1.11$.

---

## Section 3: $R^2$ Calculation

### Problem 1
**Given:** $SST = 250$, $SSE = 50$.
$$R^2 = 1 - \frac{SSE}{SST} = 1 - \frac{50}{250} = 1 - 0.20 = 0.80 \text{ (or } 80\%\text{)}$$
*Interpretation:* $80\%$ of the total variation in the response variable is explained by the regression model.

### Problem 2
**Given:** $SSR = 360$, $SSE = 90$.
$$SST = SSR + SSE = 360 + 90 = 450$$
$$R^2 = \frac{SSR}{SST} = \frac{360}{450} = 0.80 \text{ (or } 80\%\text{)}$$
*Interpretation:* The predictors collectively explain $80\%$ of the variation in the response variable (while $20\%$ remains unexplained).

---

## Section 4: Hypothesis Testing in Multiple Linear Regression

### Problem 1
**Given:** $b_1 = 2.40$, $SE(b_1) = 0.80$, critical values $= \pm 2.05$.

- **a) Hypotheses:**
  $$H_0: \beta_1 = 0 \quad \text{vs.} \quad H_1: \beta_1 \neq 0$$
- **b) $t$-statistic:**
  $$t = \frac{b_1}{SE(b_1)} = \frac{2.40}{0.80} = 3.00$$
- **c) Decision & Interpretation:**
  Since $\lvert t \rvert = 3.00 > 2.05$, we **reject $H_0$**. Holding product price ($X_2$) and number of sales staff ($X_3$) constant, advertising expenditure ($X_1$) has a statistically significant positive effect on monthly sales.

---

### Problem 2
**Given table ($\alpha = 0.05$):**
$X_1$: $b_1 = 1.80, SE = 0.60, p = 0.006$
$X_2$: $b_2 = -0.50, SE = 0.40, p = 0.224$
$X_3$: $b_3 = 3.20, SE = 1.00, p = 0.003$

- **(a) Statistically significant predictors ($\alpha = 0.05$):**
  - $X_1$: $p = 0.006 < 0.05 \Rightarrow$ **Significant**
  - $X_2$: $p = 0.224 > 0.05 \Rightarrow$ **Not significant**
  - $X_3$: $p = 0.003 < 0.05 \Rightarrow$ **Significant**
  So **$X_1$ and $X_3$** are statistically significant.

- **(b) $t$-statistics and meaning of $X_2$:**
  - $t_1 = \dfrac{1.80}{0.60} = 3.00$
  - $t_2 = \dfrac{-0.50}{0.40} = -1.25$
  - $t_3 = \dfrac{3.20}{1.00} = 3.20$
  *Meaning for $X_2$:* Since $\lvert t_2 \rvert = 1.25$ is small and $p = 0.224 > 0.05$, we fail to reject $H_0: \beta_2 = 0$. There is insufficient statistical evidence that $X_2$ has a linear relationship with the response after controlling for $X_1$ and $X_3$.

---

### Problem 3
**Given:** $p = 3$, $n = 24$, $R^2 = 0.60$, $F_{\text{critical}} = 3.10$. Formula: $F = \frac{R^2/p}{(1-R^2)/(n-p-1)}$.

- **a) Hypotheses:**
  $$H_0: \beta_1 = \beta_2 = \beta_3 = 0 \quad \text{vs.} \quad H_1: \text{At least one } \beta_j \neq 0$$
- **b) Calculate $F$:**
  $$F = \frac{0.60 / 3}{(1 - 0.60) / (24 - 3 - 1)} = \frac{0.20}{0.40 / 20} = \frac{0.20}{0.02} = 10.0$$
- **c) Decision:**
  Since $F = 10.0 > F_{\text{critical}} = 3.10$, we **reject $H_0$**. The overall regression model is statistically significant.
