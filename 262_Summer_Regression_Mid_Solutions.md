# DS 3881: Regression and Time Series Analysis — Summer 2026 Midterm Solutions

Source Question Paper: `262_Summer_Regression_Mid.pdf` (Total Marks: 30, Time: 1 Hour 30 Minutes)

প্রতিটি প্রশ্নে প্রথমে **Short Intuition (সহজ কথায় কী করতে হবে)** এবং তারপর **Exam-Ready Standard Answer (পরীক্ষার খাতায় ঠিক যেভাবে লিখবে)** দেওয়া হয়েছে। সব সূত্র প্রশ্নপত্রের **Formula Sheet** অনুযায়ী লেখা।

---

## Question 1 [Total: 8 Marks]

> A university researcher wants to study the relationship between the number of hours a student studies per week ($X$) and the student's performance score ($Y$).
>
> | $X$ | 1 | 2 | 3 | 4 |
> |---|---|---|---|---|
> | $Y$ | 4 | 5 | 7 | 8 |
>
> Consider the simple linear regression model $Y_i = b_0 + b_1 X_i + e_i$.

### Short Intuition (Question 1)
- **(a)** প্রথমে $\bar{X}$ আর $\bar{Y}$ বের কর। তারপর $(X_i - \bar{X})$, $(Y_i - \bar{Y})$, তাদের গুণফল এবং $(X_i - \bar{X})^2$-এর টেবিল বানিয়ে যোগফল দিয়ে $b_1$ ও $b_0$ বের কর।
- **(b)** $\hat{Y} = b_0 + b_1 X$ সমীকরণ লিখে $X = 5$ বসাও।
- **(c)** $b_1$-এর মানে হলো $X$ এক একক বাড়লে $\hat{Y}$ কত বাড়ে।
- **(d)** Residual মানে `Actual (Y) - Predicted (Ŷ)`।

### Exam-Ready Answer

#### a) Estimated slope $b_1$ and intercept $b_0$ using OLS [4]

Here, number of observations $n = 4$.

**Step 1: Calculate sample means**
$$\bar{X} = \frac{1}{n}\sum_{i=1}^{n} X_i = \frac{1 + 2 + 3 + 4}{4} = \frac{10}{4} = 2.5$$
$$\bar{Y} = \frac{1}{n}\sum_{i=1}^{n} Y_i = \frac{4 + 5 + 7 + 8}{4} = \frac{24}{4} = 6.0$$

**Step 2: Construct the deviation table**

| $X_i$ | $Y_i$ | $X_i - \bar{X}$ | $Y_i - \bar{Y}$ | $(X_i - \bar{X})(Y_i - \bar{Y})$ | $(X_i - \bar{X})^2$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 4 | $-1.5$ | $-2.0$ | $3.0$ | $2.25$ |
| 2 | 5 | $-0.5$ | $-1.0$ | $0.5$ | $0.25$ |
| 3 | 7 | $0.5$ | $1.0$ | $0.5$ | $0.25$ |
| 4 | 8 | $1.5$ | $2.0$ | $3.0$ | $2.25$ |
| **Sum** | | | | **$\sum = 7.0$** | **$\sum = 5.00$** |

**Step 3: Compute $b_1$ and $b_0$**
$$b_1 = \frac{\sum_{i=1}^{n}(X_i - \bar{X})(Y_i - \bar{Y})}{\sum_{i=1}^{n}(X_i - \bar{X})^2} = \frac{7.0}{5.0} = 1.4$$
$$b_0 = \bar{Y} - b_1 \bar{X} = 6.0 - 1.4(2.5) = 6.0 - 3.5 = 2.5$$

**Answer:** The estimated slope is **$b_1 = 1.4$** and the estimated intercept is **$b_0 = 2.5$**.

---

#### b) Estimated regression equation and prediction for $X = 5$ [2]

The estimated simple linear regression equation is:
$$\hat{Y} = 2.5 + 1.4X$$

For a student who studies $X = 5$ hours per week:
$$\hat{Y} = 2.5 + 1.4(5) = 2.5 + 7.0 = 9.5$$

**Answer:** Estimated equation is **$\hat{Y} = 2.5 + 1.4X$**, and the predicted performance score for 5 study hours is **$9.5$**.

---

#### c) Interpretation of the estimated slope $b_1$ [1]

**Answer:** The slope $b_1 = 1.4$ means that for every additional $1$ hour a student studies per week, their predicted performance score increases by **$1.4$ points** on average.

---

#### d) Residual for $X = 5$ with actual score $Y = 10$ [1]

From part (b), for $X = 5$, the predicted score is $\hat{Y} = 9.5$. Given actual score $Y = 10$:
$$e = Y - \hat{Y} = 10 - 9.5 = 0.5$$

**Answer:** The residual is **$0.5$** (the regression model underestimated the student's actual score by $0.5$).

---

## Question 2 [Total: 8 Marks]

> Spider-Man is testing an AI-assisted web-shooter calibration system ($\hat{Y} = b_0 + b_1 X$).
> Observations: $(X, Y) = \{(1, 3), (2, 5)\}$.
> Initial values: $b_0 = 0$, $b_1 = 1$, learning rate $\eta = 0.1$, cost function $J(b_0, b_1) = \frac{1}{n}\sum_{i=1}^n (Y_i - \hat{Y}_i)^2$.

### Short Intuition (Question 2)
- **(a)** ৪টা ধাপ: $\hat{Y}_i$ বের কর $\rightarrow$ $e_i = Y_i - \hat{Y}_i$ বের কর $\rightarrow$ Formula Sheet-এর $\frac{\partial J}{\partial b_0}, \frac{\partial J}{\partial b_1}$ বসাও (লক্ষ্য রাখবে এখানে $-\frac{2}{n}$ আছে) $\rightarrow$ $b_j^{\text{new}} = b_j^{\text{old}} - \eta \frac{\partial J}{\partial b_j}$ দিয়ে আপডেট কর।
- **(b)** Confidence Interval: $b_1 \pm t^* SE(b_1)$।
- **(c)** $t = \frac{b_1}{SE(b_1)}$ বের করে $\lvert t \rvert > t^* = 2.0$ হলে $H_0$ reject করবে।

### Exam-Ready Answer

#### a) One iteration of Gradient Descent [4]

Given $n = 2$, $b_0^{\text{old}} = 0$, $b_1^{\text{old}} = 1$, and $\eta = 0.1$.

**i. Predicted values $\hat{Y}_i$ and residuals $e_i$:**

Using $\hat{Y}_i = b_0^{\text{old}} + b_1^{\text{old}} X_i = 0 + 1 \cdot X_i$ and $e_i = Y_i - \hat{Y}_i$:
- For $(X_1, Y_1) = (1, 3)$:
  $$\hat{Y}_1 = 0 + 1(1) = 1, \qquad e_1 = Y_1 - \hat{Y}_1 = 3 - 1 = 2$$
- For $(X_2, Y_2) = (2, 5)$:
  $$\hat{Y}_2 = 0 + 1(2) = 2, \qquad e_2 = Y_2 - \hat{Y}_2 = 5 - 2 = 3$$

**ii. Gradients for $b_0$ and $b_1$:**
$$\frac{\partial J}{\partial b_0} = -\frac{2}{n}\sum_{i=1}^{n}(Y_i - \hat{Y}_i) = -\frac{2}{2}(2 + 3) = -1(5) = -5$$
$$\frac{\partial J}{\partial b_1} = -\frac{2}{n}\sum_{i=1}^{n}X_i(Y_i - \hat{Y}_i) = -\frac{2}{2}\big(1(2) + 2(3)\big) = -1(2 + 6) = -8$$

**iii. Updated values of $b_0$ and $b_1$:**
$$b_0^{\text{new}} = b_0^{\text{old}} - \eta \frac{\partial J}{\partial b_0} = 0 - 0.1(-5) = 0 + 0.5 = 0.5$$
$$b_1^{\text{new}} = b_1^{\text{old}} - \eta \frac{\partial J}{\partial b_1} = 1 - 0.1(-8) = 1 + 0.8 = 1.8$$

**Answer:** After one iteration, **$b_0^{\text{new}} = 0.5$** and **$b_1^{\text{new}} = 1.8$**.

---

#### b) 95% Confidence Interval for $\beta_1$ [2]

Given $b_1 = 2.40$, $SE(b_1) = 0.50$, and $t^* = 2.0$:
$$CI = b_1 \pm t^* SE(b_1) = 2.40 \pm 2.0(0.50) = 2.40 \pm 1.00 = (1.40,\; 3.40)$$

**Answer:** The 95% confidence interval for the population slope $\beta_1$ is **$(1.40,\; 3.40)$**.

---

#### c) Hypothesis Test for $\beta_1$ [2]

Hypotheses: $H_0: \beta_1 = 0$ vs. $H_1: \beta_1 \neq 0$.

**Test statistic:**
$$t = \frac{b_1}{SE(b_1)} = \frac{2.40}{0.50} = 4.80$$

**Decision & Justification:** Since $\lvert t \rvert = 4.80 > t^* = 2.0$, we **reject $H_0$**. There is strong statistical evidence that distance to a target ($X$) has a significant linear effect on the required web-shooting force ($Y$).

---

## Question 3 [Total: 7 Marks]

> Fitted model: $\hat{Y} = 35 + 4X_1 + 2X_2 - 3X_3$, where $X_1 =$ study hours per week, $X_2 =$ tutorial sessions attended, $X_3 =$ average recreational hours per day.
>
> | Variable | Estimated Coefficient | Standard Error |
> |---|---|---|
> | Intercept | $35$ | $5.00$ |
> | $X_1$ | $4$ | $1.00$ |
> | $X_2$ | $2$ | $1.25$ |
> | $X_3$ | $-3$ | $1.00$ |
>
> Critical value $t^* = 2$.

### Short Intuition (Question 3)
- **(a)** শুধু $X_1=6, X_2=4, X_3=2$ বসিয়ে হিসাব কর।
- **(b)** প্রতিটি predictor-এর জন্য $t = b_j / SE(b_j)$ বের কর; যার $\lvert t \rvert > 2$ সেই predictor significant।
- **(c)** $X_3$-এর 95% CI বের করে দেখ $0$ interval-এর ভেতরে আছে কি না। না থাকলে $\beta_3$ শূন্য হতে পারে না।
- **(d)** Multiple regression-এ slope ব্যাখ্যার সময় অবশ্যই **"holding $X_2$ and $X_3$ constant"** লিখতে হবে!

### Exam-Ready Answer

#### a) Predict score for $X_1 = 6, X_2 = 4, X_3 = 2$ [1]
$$\hat{Y} = 35 + 4(6) + 2(4) - 3(2) = 35 + 24 + 8 - 6 = 61$$

**Answer:** The predicted final examination score is **$61$**.

---

#### b) $t$-statistics and statistical significance ($\lvert t \rvert > 2$) [3]

Using $t = \dfrac{b_j}{SE(b_j)}$ for $H_0: \beta_j = 0$:

- **For $X_1$:** $t_1 = \dfrac{4}{1.00} = 4.00$. Since $\lvert 4.00 \rvert > 2$, **$X_1$ is statistically significant**.
- **For $X_2$:** $t_2 = \dfrac{2}{1.25} = 1.60$. Since $\lvert 1.60 \rvert = 1.60 \ngtr 2$, **$X_2$ is NOT statistically significant**.
- **For $X_3$:** $t_3 = \dfrac{-3}{1.00} = -3.00$. Since $\lvert -3.00 \rvert = 3.00 > 2$, **$X_3$ is statistically significant**.

**Answer:** **$X_1$** (study hours) and **$X_3$** (recreational hours) are statistically significant predictors, whereas $X_2$ is not.

---

#### c) 95% Confidence Interval for coefficient of $X_3$ [2]

Given $b_3 = -3$, $SE(b_3) = 1.00$, $t^* = 2$:
$$CI = b_3 \pm t^* SE(b_3) = -3 \pm 2(1.00) = -3 \pm 2 = (-5.00,\; -1.00)$$

**Conclusion:** Since **$0$ does not lie inside the 95% confidence interval $(-5.00, -1.00)$**, the corresponding population coefficient $\beta_3$ could **not** reasonably be zero.

---

#### d) Interpretation of the coefficient of $X_1$ ($b_1 = 4$) [1]

**Answer:** Holding the number of tutorial sessions attended ($X_2$) and average recreational hours per day ($X_3$) constant, each additional hour of study per week ($X_1$) is associated with an estimated increase of **$4$ points** in the final examination score.

---

## Question 4 [Total: 7 Marks]

> Multiple linear regression with $p = 3$ predictors and $n = 24$ observations.
> Given: $SSR = 360$, $SSE = 200$, $F_{\text{critical}} = 3.10$.

### Short Intuition (Question 4)
- **(a)** $df_{\text{Reg}} = p = 3$, $df_{\text{Error}} = n - p - 1 = 20$, $df_{\text{Total}} = n - 1 = 23$, $SST = 360 + 200 = 560$। এরপর $MSR = SSR / df_{\text{Reg}}$, $MSE = SSE / df_{\text{Error}}$, $F = MSR / MSE$।
- **(b)** $R^2 = SSR / SST$। মানে কত শতাংশ variance মডেল ব্যাখ্যা করতে পারছে।
- **(c)** $F > F_{\text{critical}}$ হলে $H_0$ reject এবং মডেল overall significant।
- **(d)** Cook's Distance-এর সূত্র দেখ—এটা residual ($e_i^2$) আর leverage ($h_{ii}$) দুটোর ওপরই নির্ভর করে।
- **(e)** একটা observation বাদ দিলে coefficients অনেক বদলে যায় + high Cook's $D$ মানে সেটা একটা **influential observation**।

### Exam-Ready Answer

#### a) Complete ANOVA table, $MSR$, $MSE$, and $F$-statistic [3]

Given $n = 24$ and $p = 3$:
- $df_{\text{Reg}} = p = 3$
- $df_{\text{Error}} = n - p - 1 = 24 - 3 - 1 = 20$
- $df_{\text{Total}} = n - 1 = 24 - 1 = 23$
- $SST = SSR + SSE = 360 + 200 = 560$
- $MSR = \dfrac{SSR}{p} = \dfrac{360}{3} = 120$
- $MSE = \dfrac{SSE}{n - p - 1} = \dfrac{200}{20} = 10$
- $F = \dfrac{MSR}{MSE} = \dfrac{120}{10} = 12.0$

**Completed ANOVA Table:**

| Source | $df$ | $SS$ | $MS$ | $F$ |
| :--- | :---: | :---: | :---: | :---: |
| Regression | $3$ | $360$ | $120$ | $12.0$ |
| Error | $20$ | $200$ | $10$ | |
| Total | $23$ | $560$ | | |

---

#### b) Coefficient of determination $R^2$ and interpretation [1]
$$R^2 = \frac{SSR}{SST} = \frac{360}{560} \approx 0.6429 \quad (64.29\%)$$

**Interpretation:** Approximately **$64.29\%$** of the total variation in university students' academic performance is explained by the 3 predictors in the regression model (while $35.71\%$ remains unexplained).

---

#### c) Overall regression hypothesis test [1]

Hypotheses: $H_0: \beta_1 = \beta_2 = \beta_3 = 0$ vs. $H_1: \text{At least one } \beta_j \neq 0$.

Since $F = 12.0 > F_{\text{critical}} = 3.10$, we **reject $H_0$**. Therefore, the regression model is **statistically significant overall** (at least one predictor contributes meaningfully to explaining academic performance).

---

#### d) Why residual size alone cannot determine Cook's Distance [1]

**Answer:** Cook's Distance is given by
$$D_i = \frac{e_i^2}{(p+1)MSE}\left(\frac{h_{ii}}{(1-h_{ii})^2}\right)$$
which depends on **both** the residual size ($e_i$) and the leverage ($h_{ii}$). An observation with a large residual but very low leverage may have little pull on the regression line, whereas an observation with a moderate residual and very high leverage (making $\frac{h_{ii}}{(1-h_{ii})^2}$ very large) can result in a larger Cook's Distance.

---

#### e) What substantial coefficient change + high Cook's Distance indicates [1]

**Answer:** This indicates that the observation is an **influential observation** that strongly pulls the fitted regression line and disproportionately affects the estimated coefficients. It should be carefully investigated (for possible data-entry/measurement errors or model misspecification) rather than deleted automatically.
