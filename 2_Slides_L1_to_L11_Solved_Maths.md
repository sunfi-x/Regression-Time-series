# Slides (L1–L11) Complete Solved Maths: Intuition + Exam Format

প্রতিটি অংকের জন্য প্রথমে **Short Intuition (সহজ কথায় কী করছি)** এবং তারপর **Exam-Ready Standard Answer (পরীক্ষার খাতায় যেভাবে লিখবে)** দেওয়া হলো।

---

## Math 1 (L3 Slide 11–14): OLS Estimation, Prediction & Residual

**Problem:**
Given Study Hours ($X$) and Marks ($Y$):

| $X$ | 2 | 3 | 5 | 6 | 8 |
|---|---|---|---|---|---|
| $Y$ | 50 | 55 | 65 | 70 | 80 |

1. Estimate slope $b_1$ and intercept $b_0$ using OLS.
2. Predict marks for $X = 7$ hours. If actual marks is $78$, find the residual.

### Short Intuition
প্রথমে $X$ আর $Y$-এর গড় ($\bar{X}, \bar{Y}$) বের করব। তারপর ছোট্ট একটা টেবিল বানিয়ে $(X_i - \bar{X})(Y_i - \bar{Y})$ ও $(X_i - \bar{X})^2$ যোগ করব। ভাগ করলেই $b_1$, আর $\bar{Y} - b_1 \bar{X}$ করলেই $b_0$। Residual মানে `Actual - Predicted`।

### Exam-Ready Answer
**Step 1: Compute sample means ($n = 5$)**
$$\bar{X} = \frac{2+3+5+6+8}{5} = \frac{24}{5} = 4.8$$
$$\bar{Y} = \frac{50+55+65+70+80}{5} = \frac{320}{5} = 64$$

**Step 2: Deviation table**

| $X_i$ | $Y_i$ | $X_i - \bar{X}$ | $Y_i - \bar{Y}$ | $(X_i - \bar{X})(Y_i - \bar{Y})$ | $(X_i - \bar{X})^2$ |
|---|---|---|---|---|---|
| 2 | 50 | $-2.8$ | $-14$ | $39.2$ | $7.84$ |
| 3 | 55 | $-1.8$ | $-9$ | $16.2$ | $3.24$ |
| 5 | 65 | $0.2$ | $1$ | $0.2$ | $0.04$ |
| 6 | 70 | $1.2$ | $6$ | $7.2$ | $1.44$ |
| 8 | 80 | $3.2$ | $16$ | $51.2$ | $10.24$ |
| **Sum** | | | | **$\sum = 114$** | **$\sum = 22.8$** |

**Step 3: Calculate $b_1$ and $b_0$**
$$b_1 = \frac{\sum_{i=1}^n (X_i - \bar{X})(Y_i - \bar{Y})}{\sum_{i=1}^n (X_i - \bar{X})^2} = \frac{114}{22.8} = 5$$
$$b_0 = \bar{Y} - b_1\bar{X} = 64 - 5(4.8) = 64 - 24 = 40$$

**Estimated Regression Equation:**
$$\hat{Y} = 40 + 5X$$

**Step 4: Prediction & Residual for $X = 7$, Actual $Y = 78$**
$$\hat{Y} = 40 + 5(7) = 75$$
$$e = Y - \hat{Y} = 78 - 75 = 3$$
*Interpretation:* The model underestimated the actual marks by $3$ marks.

---

## Math 2 (L4 Slide 11–12): Gradient Descent (Direct Formula)

**Problem:**
Dataset: $(1, 2), (2, 4), (3, 5)$. Initial $b_0 = 0, b_1 = 1$, learning rate $\eta = 0.1$, cost $J(b_0,b_1) = \frac{1}{n}\sum (Y_i - \hat{Y}_i)^2$. Perform 1 iteration.

### Short Intuition
৪টা ফিক্সড ধাপ: (1) $\hat{Y}_i$ বের কর $\rightarrow$ (2) Residual $r_i = Y_i - \hat{Y}_i$ বের কর $\rightarrow$ (3) Gradient $\frac{\partial J}{\partial b_0}, \frac{\partial J}{\partial b_1}$ বের কর $\rightarrow$ (4) $b^{\text{new}} = b^{\text{old}} - \eta \cdot \text{grad}$ দিয়ে আপডেট কর।

### Exam-Ready Answer
Given $n = 3$, $b_0^{(0)} = 0$, $b_1^{(0)} = 1$, $\eta = 0.1$.

**Step 1: Predictions and Residuals**

| $X_i$ | $Y_i$ | $\hat{Y}_i = 0 + 1 \cdot X_i$ | $r_i = Y_i - \hat{Y}_i$ | $X_i r_i$ |
|---|---|---|---|---|
| 1 | 2 | $1$ | $2 - 1 = 1$ | $1 \times 1 = 1$ |
| 2 | 4 | $2$ | $4 - 2 = 2$ | $2 \times 2 = 4$ |
| 3 | 5 | $3$ | $5 - 3 = 2$ | $3 \times 2 = 6$ |
| **Sum** | | | **$\sum r_i = 5$** | **$\sum X_i r_i = 11$** |

**Step 2: Calculate Gradients**
$$\frac{\partial J}{\partial b_0} = -\frac{2}{n}\sum_{i=1}^n r_i = -\frac{2}{3}(5) = -3.333$$
$$\frac{\partial J}{\partial b_1} = -\frac{2}{n}\sum_{i=1}^n X_i r_i = -\frac{2}{3}(11) = -7.333$$

**Step 3: Update Parameters**
$$b_0^{(1)} = b_0^{(0)} - \eta \frac{\partial J}{\partial b_0} = 0 - 0.1(-3.333) = 0.333$$
$$b_1^{(1)} = b_1^{(0)} - \eta \frac{\partial J}{\partial b_1} = 1 - 0.1(-7.333) = 1.733$$

Updated model: $\hat{Y} = 0.333 + 1.733X$.

---

## Math 3 (L4 Slide 18–19): Gradient Descent in Matrix Form (SLR)

**Problem:**
Data: $(3,180), (4,360), (5,540), (10,1440), (12,1800)$. Initial $\mathbf{b}_0 = \begin{bmatrix} 50 \\ 100 \end{bmatrix}$, $\eta = 0.001$, $J = \frac{1}{n}\sum (Y_i - \hat{Y}_i)^2$. Perform 1 iteration using matrix form.

### Short Intuition
$\mathbf{X}$-এর প্রথম কলামে সব `1` (intercept-এর জন্য) আর দ্বিতীয় কলামে $x_i$ বসাব। তারপর $\hat{\mathbf{y}} = \mathbf{X}\mathbf{b}_0$, $\mathbf{r}_0 = \mathbf{y} - \hat{\mathbf{y}}$, $\nabla J = -\frac{2}{n}\mathbf{X}^T\mathbf{r}_0$, এবং $\mathbf{b}_1 = \mathbf{b}_0 - \eta \nabla J$।

### Exam-Ready Answer
Given $n = 5$, $\eta = 0.001$:
$$\mathbf{X} = \begin{bmatrix} 1 & 3 \\ 1 & 4 \\ 1 & 5 \\ 1 & 10 \\ 1 & 12 \end{bmatrix}, \quad \mathbf{y} = \begin{bmatrix} 180 \\ 360 \\ 540 \\ 1440 \\ 1800 \end{bmatrix}, \quad \mathbf{b}_0 = \begin{bmatrix} 50 \\ 100 \end{bmatrix}$$

**Step 1: Calculate Predictions ($\hat{\mathbf{y}}_0 = \mathbf{X}\mathbf{b}_0$)**
$$\hat{\mathbf{y}}_0 = \begin{bmatrix} 50 + 100(3) \\ 50 + 100(4) \\ 50 + 100(5) \\ 50 + 100(10) \\ 50 + 100(12) \end{bmatrix} = \begin{bmatrix} 350 \\ 450 \\ 550 \\ 1050 \\ 1250 \end{bmatrix}$$

**Step 2: Calculate Residuals ($\mathbf{r}_0 = \mathbf{y} - \hat{\mathbf{y}}_0$)**
$$\mathbf{r}_0 = \begin{bmatrix} 180 - 350 \\ 360 - 450 \\ 540 - 550 \\ 1440 - 1050 \\ 1800 - 1250 \end{bmatrix} = \begin{bmatrix} -170 \\ -90 \\ -10 \\ 390 \\ 550 \end{bmatrix}$$

**Step 3: Calculate Matrix Gradient ($\nabla J = -\frac{2}{n}\mathbf{X}^T\mathbf{r}_0$)**
$$\mathbf{X}^T\mathbf{r}_0 = \begin{bmatrix} 1 & 1 & 1 & 1 & 1 \\ 3 & 4 & 5 & 10 & 12 \end{bmatrix} \begin{bmatrix} -170 \\ -90 \\ -10 \\ 390 \\ 550 \end{bmatrix} = \begin{bmatrix} -170 - 90 - 10 + 390 + 550 \\ 3(-170) + 4(-90) + 5(-10) + 10(390) + 12(550) \end{bmatrix} = \begin{bmatrix} 670 \\ 9580 \end{bmatrix}$$
$$\nabla J(\mathbf{b}_0) = -\frac{2}{5} \begin{bmatrix} 670 \\ 9580 \end{bmatrix} = \begin{bmatrix} -268 \\ -3832 \end{bmatrix}$$

**Step 4: Update Parameters ($\mathbf{b}_1 = \mathbf{b}_0 - \eta \nabla J$)**
$$\mathbf{b}_1 = \begin{bmatrix} 50 \\ 100 \end{bmatrix} - 0.001 \begin{bmatrix} -268 \\ -3832 \end{bmatrix} = \begin{bmatrix} 50 + 0.268 \\ 100 + 3.832 \end{bmatrix} = \begin{bmatrix} 50.268 \\ 103.832 \end{bmatrix}$$

Updated model: $\hat{Y} = 50.268 + 103.832X$.

---

## Math 4 (L5 Slide 11–16): Multiple Linear Regression Gradient Descent (Matrix Form)

**Problem:**
$X_1$ (Area): $[1.2, 1.5, 1.8]$, $X_2$ (Bedrooms): $[2, 3, 4]$, $Y$ (Price): $[250, 330, 390]$.
Initial $\mathbf{b}_0 = [0, 0, 0]^T$, $\eta = 0.001$. Perform 1 iteration.

### Short Intuition
একই matrix সূত্র! শুধু $\mathbf{X}$-এ ৩টা কলাম (`1`, $x_1$, $x_2$) থাকবে এবং $\mathbf{b}_0$ জিরো ভেক্টর হওয়ায় $\hat{\mathbf{y}} = \mathbf{0}$, ফলে $\mathbf{e} = \mathbf{y}$ হয়ে যায়।

### Exam-Ready Answer
Given $n = 3$, $\eta = 0.001$:
$$\mathbf{X} = \begin{bmatrix} 1 & 1.2 & 2 \\ 1 & 1.5 & 3 \\ 1 & 1.8 & 4 \end{bmatrix}, \quad \mathbf{y} = \begin{bmatrix} 250 \\ 330 \\ 390 \end{bmatrix}, \quad \mathbf{b}_0 = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}$$

**Step 1: Predictions & Residuals**
$$\hat{\mathbf{y}} = \mathbf{X}\mathbf{b}_0 = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}, \quad \mathbf{e} = \mathbf{y} - \hat{\mathbf{y}} = \begin{bmatrix} 250 \\ 330 \\ 390 \end{bmatrix}$$

**Step 2: Matrix Gradient**
$$\mathbf{X}^T\mathbf{e} = \begin{bmatrix} 1 & 1 & 1 \\ 1.2 & 1.5 & 1.8 \\ 2 & 3 & 4 \end{bmatrix}\begin{bmatrix} 250 \\ 330 \\ 390 \end{bmatrix} = \begin{bmatrix} 250+330+390 \\ 1.2(250)+1.5(330)+1.8(390) \\ 2(250)+3(330)+4(390) \end{bmatrix} = \begin{bmatrix} 970 \\ 1497 \\ 3050 \end{bmatrix}$$
$$\nabla J = -\frac{2}{3}\begin{bmatrix} 970 \\ 1497 \\ 3050 \end{bmatrix} = \begin{bmatrix} -646.67 \\ -998.00 \\ -2033.33 \end{bmatrix}$$

**Step 3: Parameter Update**
$$\mathbf{b}_1 = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix} - 0.001\begin{bmatrix} -646.67 \\ -998.00 \\ -2033.33 \end{bmatrix} = \begin{bmatrix} 0.6467 \\ 0.9980 \\ 2.0333 \end{bmatrix}$$

Updated model: $\hat{Y} = 0.6467 + 0.9980X_1 + 2.0333X_2$.

---

## Math 5 (L5 Slide 25–26 & L6 Slide 11, 16): Error Variance & Standard Error with $R_j^2$

**Problem A (L6 Slide 11):** $RSS = 180$, $n = 20$, $p = 3$. Find $df_{\text{Error}}$, $s^2$, and Residual Standard Error $s$.
**Problem B (L6 Slide 16):** $s^2 = 16$, $\sum (X_j - \bar{X}_j)^2 = 100$, and $R_j^2 = 0.60$. Find $SE(b_j)$.

### Short Intuition
MLR-এ error degrees of freedom হলো $n - p - 1$। আর $SE(b_j) = \sqrt{\dfrac{s^2}{\sum (X_{ij}-\bar{X}_j)^2 (1 - R_j^2)}}$ — এখানে $(1 - R_j^2)$ হলো predictor $X_j$-এর unique information অংশ।

### Exam-Ready Answer
**Part A:**
1. Error degrees of freedom: $df_{\text{Error}} = n - p - 1 = 20 - 3 - 1 = 16$.
2. Estimated error variance: $s^2 = \dfrac{RSS}{n - p - 1} = \dfrac{180}{16} = 11.25$.
3. Residual Standard Error: $s = \sqrt{11.25} \approx 3.35$.
*Interpretation:* Observed response values typically differ from model predictions by about $3.35$ response units.

**Part B:**
1. Unique proportion of predictor variation: $1 - R_j^2 = 1 - 0.60 = 0.40$.
2. Effective predictor variation: $100 \times 0.40 = 40$.
3. Standard Error:
$$SE(b_j) = \sqrt{\frac{s^2}{\sum (X_{ij} - \bar{X}_j)^2 (1 - R_j^2)}} = \sqrt{\frac{16}{40}} = \sqrt{0.4} \approx 0.632$$

---

## Math 6 (L6 Slide 30–31): ANOVA & Overall $F$-Test

**Problem:** Given $SSR = 600$, $SSE = 200$, $n = 25$, $p = 2$. Construct the ANOVA table and compute $F$.

### Short Intuition
$df_{\text{Reg}} = p$, $df_{\text{Error}} = n - p - 1$, $df_{\text{Total}} = n - 1$। তারপর $MS = SS / df$, আর $F = MSR / MSE$।

### Exam-Ready Answer
- $df_{\text{Reg}} = p = 2$, $df_{\text{Error}} = 25 - 2 - 1 = 22$, $df_{\text{Total}} = 25 - 1 = 24$.
- $SST = SSR + SSE = 600 + 200 = 800$.
- $MSR = \dfrac{SSR}{p} = \dfrac{600}{2} = 300$.
- $MSE = \dfrac{SSE}{n - p - 1} = \dfrac{200}{22} \approx 9.09$.
- $F = \dfrac{MSR}{MSE} = \dfrac{300}{9.09} \approx 33.00$.

| Source | $df$ | $SS$ | $MS$ | $F$ |
|---|---|---|---|---|
| Regression | $2$ | $600$ | $300.00$ | $33.00$ |
| Error | $22$ | $200$ | $9.09$ | |
| Total | $24$ | $800$ | | |

---

## Math 7 (L8 Slide 20–26 & 33): VIF, Tolerance & Backward Elimination

**Problem A:** If regressing $X_1$ on other predictors gives $R_1^2 = 0.92$, calculate VIF and Tolerance and interpret.
**Problem B (L8 Slide 33):** At $\alpha = 0.05$, predictors have $p$-values: Age ($0.42$), Experience ($0.003$), Education ($0.018$), CGPA ($0.21$). What is the first step in Backward Elimination?

### Short Intuition
$VIF = 1/(1 - R^2)$, $T = 1 - R^2$। $VIF > 10$ বা $T < 0.1$ হলে serious multicollinearity। আর Backward Elimination-এ একসাথে সব বড় $p$-value না ফেলে **সবচেয়ে বড়** $p$-value টা আগে ফেলে refit করতে হয়।

### Exam-Ready Answer
**Part A:**
$$T_1 = 1 - R_1^2 = 1 - 0.92 = 0.08$$
$$VIF_1 = \frac{1}{1 - R_1^2} = \frac{1}{0.08} = 12.5$$
*Conclusion:* Since $VIF_1 = 12.5 > 10$ (and $T_1 = 0.08 < 0.1$), there is **serious multicollinearity** for $X_1$.

**Part B:**
Using $\alpha = 0.05$, `Age` has the largest insignificant $p$-value ($0.42 > 0.05$). Therefore, we **remove `Age` first**, **refit the model**, and **re-evaluate** the remaining predictors' $p$-values (we do *not* remove `CGPA` simultaneously without refitting).

---

## Math 8 (L9 Slide 8 & 13–15): Quadratic Regression — Turning Point & Max/Min

**Problem A (L9 Slide 13–15):** Fitted model: $\hat{Y} = 50 + 20X - 2X^2$, where $X =$ advertising expenditure (\$000s) and $Y =$ sales (000s units).
1. Is the curve upward or downward? Does it have a max or min?
2. At what advertising level are predicted sales maximized?
3. What are the maximum predicted sales?

### Short Intuition
$b_2$-এর চিহ্ন দেখব: $b_2 < 0$ মানে $\cap$ (Maximum), $b_2 > 0$ মানে $\cup$ (Minimum)। তারপর $X^* = -\frac{b_1}{2b_2}$ দিয়ে optimal $X$, এবং সেটা সমীকরণে বসিয়ে $Y^*$ বের করব। **একক (unit) লিখতে ভুলবে না** (যেমন thousand dollars / thousand units)!

### Exam-Ready Answer
Here $b_0 = 50$, $b_1 = 20$, $b_2 = -2$.

1. **Curvature & Nature of Turning Point:** Since $b_2 = -2 < 0$, the parabola opens **downward ($\cap$)**, so the turning point represents a **Maximum**.
2. **Optimal Advertising Level ($X^*$):** Setting $\frac{d\hat{Y}}{dX} = b_1 + 2b_2 X = 0$:
   $$X^* = -\frac{b_1}{2b_2} = -\frac{20}{2(-2)} = \frac{-20}{-4} = 5$$
   Predicted sales are maximized when advertising expenditure is **$5$ thousand dollars (\$5,000)**.
3. **Maximum Predicted Sales ($\hat{Y}^*$):** Substitute $X^* = 5$ into the fitted equation:
   $$\hat{Y}^* = 50 + 20(5) - 2(5)^2 = 50 + 100 - 50 = 100$$
   The maximum predicted sales are **$100$ thousand units (100,000 units)**.

*(Extra note from L9 Slide 8: For $\hat{Y} = 20 + 12X - X^2$, the slope at any $X$ is $\frac{d\hat{Y}}{dX} = 12 - 2X$. At $X=2$, slope $= 8$ (increasing); at $X=6$, slope $= 0$ (turning point); at $X=8$, slope $= -4$ (decreasing).)*

---

## Math 9 (L10 Slide 18 & 20): Leverage ($h_{ii}$) & Thresholds

**Problem A (L10 Slide 18):** Given $X = \{1, 2, 3, 4, 10\}$. Calculate the leverage $h_{55}$ for $X_5 = 10$ and interpret.
**Problem B (L10 Slide 20):** Given $n = 100$, $p = 4$, and an observation has $h_{ii} = 0.25$. Should it be investigated?

### Short Intuition
Leverage সূত্র: $h_{ii} = \frac{1}{n} + \frac{(X_i - \bar{X})^2}{\sum (X_j - \bar{X})^2}$। আর threshold হলো $\frac{2(p+1)}{n}$ (বা $\frac{3(p+1)}{n}$)।

### Exam-Ready Answer
**Part A:**
Here $n = 5$ ($p = 1$):
1. Mean: $\bar{X} = \frac{1+2+3+4+10}{5} = \frac{20}{5} = 4$.
2. Sum of squares: $\sum_{j=1}^5 (X_j - \bar{X})^2 = (1-4)^2 + (2-4)^2 + (3-4)^2 + (4-4)^2 + (10-4)^2 = 9 + 4 + 1 + 0 + 36 = 50$.
3. Leverage for $X_5 = 10$:
   $$h_{55} = \frac{1}{5} + \frac{(10 - 4)^2}{50} = 0.20 + \frac{36}{50} = 0.20 + 0.72 = 0.92$$
   Screening threshold: $\frac{2(p+1)}{n} = \frac{2(2)}{5} = 0.80$. Since $0.92 > 0.80$, $X_5 = 10$ has **very high leverage** because it lies far from the center of the predictor values.

**Part B:**
For $n = 100, p = 4$:
$$\text{Cutoff} = \frac{2(p+1)}{n} = \frac{2(4+1)}{100} = 0.10 \quad \left(\text{or } \frac{3(p+1)}{n} = 0.15\right)$$
Since $h_{ii} = 0.25 > 0.10$ (and $> 0.15$), the observation has **high leverage** and deserves investigation (note: high leverage alone does not automatically mean it is a bad observation).

---

## Math 10 (L11 Slide 20–21): Min-Max Normalization & Standardization

**Problem:** For data $\{10, 20, 30\}$, find the Min-Max normalized value and Standardized value for $x = 20$.

### Short Intuition
Min-Max $[0,1]$ স্কেলে নেয়: $\frac{x - \min}{\max - \min}$। আর Standardization গড় $0$ ও std $1$ বানায়: $\frac{x - \bar{x}}{s}$।

### Exam-Ready Answer
1. **Min-Max Normalization:**
   $$x_{\text{norm}} = \frac{x - x_{\min}}{x_{\max} - x_{\min}} = \frac{20 - 10}{30 - 10} = \frac{10}{20} = 0.5$$
2. **Standardization ($z$-score):**
   Here $\bar{x} = \frac{10+20+30}{3} = 20$:
   $$z = \frac{x - \bar{x}}{s} = \frac{20 - 20}{s} = 0$$
   (So $x = 20$ lies exactly at the mean, $0$ standard deviations away.)
