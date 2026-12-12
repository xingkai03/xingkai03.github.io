---
title: Statistics CM2018
description: KTH-CM2018
pubDate: 2026-11-12
---

ref: https://adamsdarwich.github.io/stat4medeng/

## L1 Basics

### 1.1 Introduction

Experiment: a procedure that will produce an outcome

Confirmatory data analysis (CDA): aim to confirm or refute an a priori formulated hypothesis (or a set of hypotheses) using an a priori defined statistical analysis method.

Exploratory data analysis (EDA), once we conduct EDA on a dataset, we cannot use the same datasets for a strict CDA approach, we cannot draw any firm conclusions based on this analysis.

==P-hacking==: find the optimal analytical methods to get the best possible p-value.

==Fishing==: conduct multiple statistical analyses across the dataset and present only those that are statistically significant

==HARKing==: hypothesising after the results are already known.

Two key uses
- Samples $\xrightarrow{infer}$ population features
- Handle measurement variability & uncertainty

Causation vs association

Experiment

Sample outcome (s): each potential outcome is a sample outcome.

Sample space (S): the totality of outcomes is the sample space.

Event: a collection of sample outcomes. An event can occur if an experimental outcome is a member of an event.

### 1.2 Data types

Data
- Numerical
	- Interval
		- Continuous: Celcius temperature
		- Discrete: calendar year
	- Ratio
		- Continuous: Kelvin temperature
		- Discrete: number of children
- Categorical
	- Ordinal: Likert scale ratings in psychology
	- Nominal: gender

### 1.3 Distributions

Notation
- Discrete: $p_X(k)=P(X=k)$ is the probability mass function (PMF), sometimes write P(k) as shorthand.
- Continuous: $f_Y(y)$ is the probability density function (PDF), for continuous distribution, P(Y=y)=0.

Lognormal: right-skewed and non-negative, common for biomarkers.

#### 1.3.1 Poisson

Definition: it describes the number of events occurring in a fixed interval of time, assuming events occur **independently**, with the same expected number of events per unit of time (if the fixed interval is one unit of time, then the expected number is $\lambda$).

Generally, the rate is $r$ events per unit time, for an interval of length $t$, $\lambda=rt$

Derivation: split the time interval into n equal segments, if n goes to infinity, the events should occur at different segments, which is a binomial distribution, the probability of event occurring is $p=\lambda /n$

$$
P(y;\lambda)=\lim_{n\to \infty} \binom{n}{k}p^k(1-p)^{n-k}=\frac{\lambda^ye^{-\lambda}}{y!}
$$

Take logarithmic scale and the math is easy.

#### 1.3.2 Gamma

If the events happen randomly at an average rate $\lambda$ (a **Poisson process**), the time until the k-th event follows a gamma distribution.

When k = 1, it's the exponential distribution $f(y)=\lambda e^{-\lambda}$

$$
f(y)=\frac{r^\alpha}{\Gamma(\alpha)}y^{\alpha-1}e^{-ry}
$$


#### 1.3.3 Weibull

When fitting, Weibull is sensitive to starting values.

$$
f(x;\lambda, k)=
\begin{cases}
\frac{k}{\lambda}(\frac{x}{\lambda})^{k-1}\exp[-(\frac{x}{\lambda})^k], x\geq 0 \\
0, x < 0
\end{cases}
$$

#### 1.3.4 Beta

$$
f(x;\alpha, \beta)=\text{constant} \cdot x^{\alpha-1}(1-x)^{\beta-1}
$$

$$
\text{constant}=\frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\beta)}=\frac{1}{B(\alpha, \beta)}
$$

### 1.4 Transformations

Log transformation

Box-Cox transformation: use log-likelihood calculation to get the optimal $\lambda$

$$
y^{(\lambda)} = 
\begin{cases}
\ln y, \lambda=0 \\
\frac{y^{\lambda}-1}{\lambda}, \lambda \neq 0
\end{cases}
$$
### 1.5 Law and theorem

==Law of large numbers==: as the sample size increases, the sample mean tends to get closer to the true population mean

==Central limit theorem==: if we repeatedly take sufficiently large samples of **independent and identically distributed** observations from a population with a finite mean and variance, the distribution of the sample means will approach a normal distribution as the sample size increases—even if the original data are not normally distributed.

### 1.6 Sampling from distributions

Sampling underpins design, sample size estimation and Monte Carlo simulation.

Maximum likelihood has a closed form for normal and lognormal. Other distributions need numerical optimisation.

Methods: inverse transform sampling and Box–Muller.

Box-Muller: uniform -> normal
1. Draw two independent uniforms $U_1, U_2$ on (0, 1)
2. Compute
	1. $Z_1=\sqrt{-2\ln U_1}\cdot \cos(2\pi U_2)$
	2. $Z_2=\sqrt{-2\ln U_1}\cdot \sin(2\pi U_2)$
3. $Z_1$ and $Z_2$ are two independent standard normal N(0, 1) values. For $N(\mu, \sigma^2)$, use $\mu+\sigma Z$

### 1.7 Hypothesis testing

P-value: probability of a result at least as extreme, assuming H0

Parametric t-tests
- Normality: check with Q–Q plots, box plots, histograms and skewness/kurtosis. Shapiro–Wilk is generally unnecessary.
- Equal variances: conventional Student's t-test; unequal variances: Welch's t-test. In practice, Welch is always sensible.
- Paired vs unpaired is set by the design, and pairing often gives more power.

Type I error is $\alpha$, Type II error is $\beta$. Power $=1-\beta$

Family-wise error

A 95% CI captures the true value in about 95% of repeated samples.

Statistical significance does not imply clinical significance.

### 1.8 Nonparametric statistical tests

Nonparametric tests are distribution-free but still carry other assumptions. Classical methods use **signs or ranks**. Modern ones are **permutation tests and bootstrapping**.

Sign test: `binom.test`

Wilcoxon signed rank test (paired data): `wilcox.test(x, y, paired = TRUE)`

Wilcoxon rank-sum / Mann-Whitney U test (two independent groups): `wilcox.test(x, y)`

Test of proportions
- Exact version (`binom.test`): parametric, use binomial distribution directly
- Normal-approximation version (`prop.test`, the z-test): approximates the binomial with a normal distribution, which needs a large enough sample, usually np and n(1-p) both $\geq 5$

Permutation test: `perm`

Bootstrapping: resample with replacement to get CIs

## 2 Linear regression

### 2.1

==Covariance==

==Correlation== is a standardised measure of ==association==: Pearson's r, Spearman's rho, Kendall's tau

==Regression== models a dependent variable as a function of one or more predictors.

Assumptions of Linear Regression:
1. Validity
2. Additivity and linearity
3. Independence of errors
4. ==Homoscedasticity==
5. Normality of the residuals (not of the outcome)



## 3 Generalised Linear Model (GLM)

A simple linear model assumes the outcome follows a normal distribution, given x:

$$
Y \mid x \sim \mathcal{N}(\beta_0 + \beta_1 x, \sigma^2)
$$

It can seem unfamiliar, the same thing is:

$$
Y=\beta_0+\beta_1 x+\varepsilon, \varepsilon \sim \mathcal{N}(0,\sigma^2)
$$

So the mean changes linearly with x, and the variance is constant for all x. This constant variance is called ==homoscedasticity==.

the model does **not** assume that Y itself, or x, is normally distributed overall. Only the **residuals** (Y given x) should be normal. That is why you check normality with a residual Q–Q plot, not a histogram of Y.

There are different families of distribution. In one family, the distributions share a common mathematical form. Here we are only talking about 
The whole idea is to link 

### 3.1 Link between exponential family

==Exponential family== (normal, binomial, Poisson, gamma, exponential): a set of **distributions** whose probability formula can all be rewritten in ==one common shape==:

$$
f(y)=\exp[\frac{y\cdot \theta − b(\theta)}{\phi} + c(y, \phi)]
$$

#### 3.1.1 Parameters

$$
\text{Normal:}
\begin{cases}
f(y)=\frac{1}{\sqrt{2\pi} \sigma}\exp[-\frac{(y-\mu)^2}{2\sigma^2}]=\exp[\frac{y\cdot \mu - \mu^2/2}{\sigma^2}-\frac{y^2}{2\sigma^2}-\frac{1}{2}\ln(2\pi\sigma^2)] \\
\theta=\mu, b(\theta)=\frac{\theta^2}{2}, \phi=\sigma^2, c=-\frac{y^2}{2\sigma^2}-\frac{1}{2}\ln(2\pi\sigma^2)
\end{cases}
$$

(binary distribution is not a formal name, people mostly refer it to Bernoulli or Binomial)

$$
\text{Bernoulli:}
\begin{cases} 
P(y)=p^y\cdot (1-p)^{1-y}=\exp[y\ln p + (1-y)\ln(1-p)] \\
\theta=\ln \frac{p}{1-p}, b(\theta)=\ln(1+e^\theta)=-\ln(1-p),\phi=1, c=0
\end{cases}
$$

$$
\text{Binomial:}
\begin{cases} 
P(y)=\frac{n!}{y!(n-y)!}p^y \cdot (1-p)^{1-y}=\exp[y\ln p + (1-y)\ln(1-p)+] \\
\theta=\ln \frac{p}{1-p}, b(\theta)=\ln(1+e^\theta)=-\ln(1-p),\phi=1, c=0
\end{cases}
$$

$$
\text{Poisson:}
\begin{cases} 
P(y)=\frac{\lambda^y e^{-\lambda}}{y!}=\exp[y\ln \lambda -\lambda -\ln (y!)] \\
\theta=\ln \lambda, b(\theta)=e^\theta=\lambda,\phi=1, c=-\ln(y!)
\end{cases}
$$

$$
\text{Gamma:}
\begin{cases}
f(y)=\frac{1}{}
\end{cases}
$$

**Gamma**, y>0, parameter

$\theta$: ==natural parameter==

$b(\theta)$: function that differs by distribution. Everything important comes from it.
- Mean: $\mu = b'(\theta)$, the first derivative
- Variance: $Var(Y)=\phi \times b''(\theta)$, the second derivative

$\phi$: a ==scale or dispersion parameter==. 

Think of $\phi$ as a volume knob for the spread.

$c(y, \phi)$ is the leftover bit that doesn't involve $\theta$, it doesn't matter for fitting

#### 3.1.2 Canonical link

==Canonical link==: link that sets the linear predictor equal to the distribution's natural parameter: $\eta = \theta$


#### 3.1.3 Analysis

Normal: $c=-\frac{y^2}{2\sigma^2}-\frac{1}{2}\ln(2\pi\sigma^2)$, which has no $\mu$, so it can be ignored in the fitting.

Gamma: mean = $b'=-1/\theta=\mu$, var = $\phi\cdot b''=(1/\nu)\cdot(1/\theta^2)=\mu^2/\nu$, so SD grows in proportion with mean



a known relationship between the mean and the variance, and straightforward calculations of the log-likelihood derivative



**5. Why this gives “one common framework”**

- **Same fitting algorithm.** The equations at the peak are always Σx(y − μ) = 0 for the canonical link. You saw this for logistic (y − p) and Poisson (y − λ), and least squares gives the same equations.
- **Same weights.** The iterative fit weights each observation by 1/Var: p(1 − p) for logistic and λ for Poisson. Those are the weights from the information-matrix answer, and they’re just the variance column of the table.
- **Same deviance, same SEs, same tests** (LR, Wald), so one function, `glm(family = ...)`, does all of them.
- **A built-in check.** Because the variance is _assumed_ from the mean, you can test it. Overdispersion in Poisson is exactly “the real variance is bigger than μ”, and the dispersion ratio of 3.20 in the worked file measured that.

**Not in the family** (with an unknown shape parameter): Weibull, the t-distribution, the negative binomial when θ is estimated. That’s why those need their own functions, such as `MASS::glm.nb()`, rather than plain `glm()`.

Discrete distribution






Any linear re-labelling of $\theta$ works, as long as $b,\phi, c$ are adjusted to compensate: $\theta \to \theta + 1, \theta \to 2\theta$

Everything that matters (mean, variance) stay the same (easy to verify).

normal, binomial, Poisson, gamma, exponential. They share a known mean–variance relationship, which allows one common framework.

## 4
### 4.1 Mixed-Effect Modelling

Linear regression

## L6 Statistics of Agreement

### 6.1 Multiple Categories and Weighted Kappa

https://adamsdarwich.github.io/stat4medeng/part_06.html#multiple-categories-and-weighted-kappa

Here is an example:

two radiologists grade the same 100 polyps as Low, Medium or High risk.

|A \ B|Low|Med|High|Total|
|---|---|---|---|---|
|Low|30|8|2|40|
|Med|6|25|4|35|
|High|2|5|18|25|
|Total|38|38|24|100|

**Ordinary (unweighted) kappa** treats every disagreement the same. Low vs Medium counts as just as wrong as Low vs High.

- Observed agreement p₀ = (30+25+18)/100 = 0.73
- Chance agreement pₑ = (40·38 + 35·38 + 25·24)/100² = 0.345
- κ = (0.73 − 0.345)/(1 − 0.345) = **0.59**

**Weighted kappa** gives partial credit for near misses, because the categories are ordered. With linear weights, an exact match scores 1, one category apart scores 0.5, and two apart scores 0.

- Weighted p₀ = 0.73 + 0.5 × (8+6+4+5)/100 = 0.845
- Weighted pₑ = 0.345 + 0.5 × (40·38 + 35·38 + 35·24 + 25·38)/100² = 0.577
- κw = (0.845 − 0.577)/(1 − 0.577) = **0.63**

**How to read it:** κw is higher than κ because most of the disagreements are only one step apart. The 4 Low vs High cases still get no credit. Use weighted kappa only for **ordinal** categories, never for nominal ones such as tumour type. Quadratic weights (1, 0.75, 0) penalise big misses even more.

In R: `irr::kappa2(ratings, weight = "equal")` for linear weights, `"squared"` for quadratic.


### 6.2 Receiver operating characteristic (ROC) Curve

"We can compare two ROC curves using **DeLong’s test**" this line here is imprecise. DeLong's test compares the overall AUCs of two ROC curves instead the the ROC curve shapes. 2 different ROCs can share the same AUC.
- Test A rises steeply on the far left (high sensitivity even when false positives are kept very low) but flattens out later. This is great when you need high specificity (e.g., avoiding unnecessary invasive surgeries).  
- Test B starts slowly on the left but climbs sharply toward the top-right (reaches ~99% sensitivity quickly once you allow moderate false positives). This is great when you need high sensitivity (e.g., initial screening so you don't miss a deadly disease).

DeLong's test evaluates:  
- $H_0$: $\text{AUC}_A = \text{AUC}_B$ (both tests have the same discrimination)  
- $H_a$: $\text{AUC}_A \neq \text{AUC}_B$ (one test discriminates better than the other)

Here's the 3 steps with example

| Patient | Status   | Biomarker A | Biomarker B |
| ------- | -------- | ----------- | ----------- |
| D1      | Diseased | 8           | 6           |
| D2      | Diseased | 6           | 5           |
| D3      | Diseased | 5           | 4           |
| H1      | Healthy  | 7           | 4           |
| H2      | Healthy  | 4           | 4           |
| H3      | Healthy  | 2           | 2           |

First, AUC as a Pairwise Win-Rate (Mann–Whitney U-Statistic)
AUC is simply the **probability that a randomly chosen diseased patient ($X_i$) receives a higher test score than a randomly chosen healthy patient ($Y_j$).**

$$
\psi(X_i, Y_j) = \begin{cases} 1 & \text{if } X_i > Y_j \\ 0.5 & \text{if } X_i = Y_j \\ 0 & \text{if } X_i < Y_j \end{cases}
$$

The empirical AUC is the average over all $m \times n$ pairs.

We calculate two vectors for both A and B: $V_{10}^A, V_{01}^A, V_{10}^{B},V_{01}^B$, in the example:
$$
V_{10}^A = (1,2/3,2/3)\\
V_{01}^A = (1/3,1, 1)\\
V_{10}^{B} = (1,1,2/3)\\
V_{01}^B=(5/6,5/6,1)
$$

$$
\widehat{AUC_A}=mean(\psi_A(X_i,Y_j))=mean(V_{10}^A)=mean(V_{01}^A)
$$


Second, Accounting for Paired (Correlated) Tests and DeLong's "Structural Components"

- $S_{10}$: the $2 \times 2$ sample covariance matrix of $(V_{10}^A, V_{10}^B)$ across the $m$ diseased patients.  
- $S_{01}$: the $2 \times 2$ sample covariance matrix of $(V_{01}^A, V_{01}^B)$ across the $n$ healthy patients.
- $S = \frac{1}{m} S_{10} + \frac{1}{n} S_{01}$

$$\text{Var}(\widehat{\text{AUC}}_A - \widehat{\text{AUC}}_B) = \text{Var}(\widehat{\text{AUC}}_A) + \text{Var}(\widehat{\text{AUC}}_B) - 2\,\text{Cov}(\widehat{\text{AUC}}_A, \widehat{\text{AUC}}_B)
$$
$$
SE=\sqrt{0.0617+0.0154-2\times 0.0123} \approx 0.229
$$

Third, Compute Z-score and p-value

$$Z = \frac{0.889 - 0.778}{0.229} \approx 0.485 \implies p \approx 0.63$$

Possible options regarding the problem we mentioned above:
- Plot the curves
- Partial AUC (pAUC)
- Compare at a fixed threshold (McNemar's, exact binomial)

We can also use bootstrapping for the AUC's test.

### 6.3 Bland-Altman Plot


### Intraclass Correlation Coefficient (ICC)

https://adamsdarwich.github.io/stat4medeng/part_06.html#the-intraclass-correlation-coefficient

> The ICC concentrates reliability information into one number. Before calculating it, we need to make some choices:
> 1. Are all cases judged by the same raters? If so, we use a **two-way model**, which is the most common situation. If each case is assessed by a different set of raters, we use a **one-way model**.
> 2. Are we interested in **consistency** or **agreement**? Consistency concerns whether the relative ordering is consistent across raters. Agreement also reflects systematic differences between raters.
> 3. Is the unit of analysis a **single** rating or the **average** of several ratings?

On **consistency** and **agreement**, here is an example:
- Rater A: 10, 20, 30
- Rater B: 15, 25, 35

`type = "consistency"`: Checks whether the relative ordering/differences between patients match across raters, ignoring any constant shift. 

Two physical therapists scoring patients' mobility on a 0–100 scale for a research correlation study. Even if Therapist B is consistently 5 points stricter than Therapist A, they rank patients in the exact same order, so the scores are still consistent for studying trends or correlations. In this case, $ICC(C,1)=1$.

`type = "agreement"`: Penalizes systematic differences between raters because the exact numerical value matters.

Two physical therapists measuring the tumour size when a fixed clinical cutoff determines surgery. A consistent +5 mm offset could cause an unnecessary surgery or miss a high-risk patient, so you must test for absolute agreement. In this case, between-patient variance $\hat{\sigma_a}^2=100$, between-rater variance $\hat{\sigma_b}^2=12.5$, residual (random) variance $\hat{\sigma_{\epsilon}}^2=0$, $ICC(A,1)=0.889$

On **single** and **average**:
- `unit = "single"`: Estimates the reliability of one rater's measurement. In normal hospital workflow only one radiologist reads a patient's X-ray to determine the tumour size.
- `unit = "average"`: Estimates the reliability of the mean of all k raters' measurements. A clinical trial protocol where every patient's CT scan is independently measured by a panel of 3 radiologists and their average is recorded as the final value. Because averaging cancels out random error, the `average` ICC is always higher than the `single` ICC, but **it is only valid if you actually plan to average k raters in practice.**

So for the example above, $ICC(A,3)=\frac{100}{100+\frac{12.5}{3}+0}=0.960$

### Lin’s concordance correlation coefficient (CCC)

Here I will calculate the CCC with a simple example.

| Patient | Method X (mm) | Method Y (mm) | $x_i - \bar{x}$ | $y_i - \bar{y}$ | $y_i - x_i$ | $(y_i - x_i)^2$ |
| ------- | ------------- | ------------- | --------------- | --------------- | ----------- | --------------- |
| 1       | 13            | 14            | -7              | -10             | 1           | 1               |
| 2       | 19            | 26            | -1              | +2              | 7           | 49              |
| 3       | 21            | 26            | +1              | +2              | 5           | 25              |
| 4       | 27            | 30            | +7              | +6              | 3           | 9               |
| Mean    | 20            | 24            | 0               | 0               | +4          | 21              |

$\frac{1}{2} \cdot \frac{1}{n}\sum(y_i-x_i)^2$ is the mean squared distance of the point to the line $y=x$

Step 1: Basic stats

Here in Lin's standard plug-in CCC estimator divides variances and covariance by $n$_, rather than_ $n - 1$, so that all three formulas below match exactly. $s_x=5, s_y=6, s_{xy}=28$

Pearson's correlation: $r=\frac{s_{xy}}{s_x s_y}=\frac{28}{30}=0.9333$

Step 2: Standard CCC's formula

$$\hat{\rho}_c = \frac{2\,s_{xy}}{s_x^2 + s_y^2 + (\bar{x} - \bar{y})^2} = \frac{2(28)}{25 + 36 + 16} = \frac{56}{77} = \frac{8}{11} \approx \mathbf{0.7273}$$

Look at the gap between Pearson's r (0.9333) and Lin's CCC (0.7273): Pearson's correlation looks very strong because the points follow a linear trend, but CCC drops substantially because the new device has a +4 mm bias and a wider spread.

Step 3: Distance to the Identity Line (y = x) Formula

$$\frac{1}{n}\sum_{i=1}^{4}(y_i - x_i)^2 = 21=(\bar{x} - \bar{y})^2 + s_x^2 + s_y^2 - 2s_{xy}$$

Plus this into the distance version of CCC:

$$\hat{\rho}_c = 1 - \frac{\frac{1}{n}\sum (y_i - x_i)^2}{(\bar{x} - \bar{y})^2 + s_x^2 + s_y^2} = 1 - \frac{21}{16 + 25 + 36} = 1 - \frac{21}{77} = \frac{56}{77} \approx \mathbf{0.7273}$$

Step 4: "Precision $\times$ Accuracy" Breakdown

$$
\rho_c=r\times C_b
$$
Pearson's r is precision. $r=0.9333$ is fairly high precision (only modest random scatter around the best-fit line)

Accuracy / Bias Correction Factor ($C_b$):

$$
$$

## S4: Colorectal Cancer

Colorectal cancer is often diagnosed at late stages, which limits treatment options and worsens survival. Earlier detection could improve outcomes. Healthcare data combined with statistical modelling and/or machine learning has shown much promise for early detection from a patient's medical history and biochemistry data. Your job is to carry out the clinical evaluations needed before such a model can be implemented for ==clinical decision support==.

### T1: Detection of colorectal cancer in primary care

Regarding "Comparing Two Diagnostic Tests" and "McNemar’s Test"

You are designing a clinical study to evaluate a statistical model for colorectal cancer screening in ==primary care== (everyday healthcare that serves as your first point of contact in the health system for routine checkups, common illnesses, injuries, and ongoing health needs).

The control is how accurately general practitioners in primary care refer suspected cases to specialist care for further diagnostic tests. So you run a study on electronic health record data to investigate ==between-physician agreement== in referral practice.

`data_t1.csv`: the referral decisions of two primary care physicians, and whether each patient was diagnosed with colorectal cancer. Both physicians assessed the same 100 patients.

- Investigate and analyse different aspects of the agreement.


#### Agreement between physicians

| Rater 1 \ Rater 2 | Refer | No refer | Total |
| ----------------- | ----- | -------- | ----- |
| Refer             | 39    | 8        | 47    |
| No refer          | 13    | 40       | 53    |
| Total             | 52    | 48       | 100   |

##### Cohen's Kappa
$$
p_e=0.52\times 0.47+0.48\times 0.53=0.4988 \\
\kappa=\frac{p_o-p_e}{1-p_e}=\frac{0.79-0.4988}{1-0.4988}\approx 0.581 \\
SE(\kappa)=\sqrt{\frac{p_o(1-p_o)}{n(1-p_e)^2}}
$$

Prevalence is close to 50%, and the two GPs refer at similar rates, so kappa is not distorted by prevalence or bias here. 

| Measure                               | Value                       |
| ------------------------------------- | --------------------------- |
| Cohen's κ                             | 0.58 (95% CI 0.42 to 0.74)  |
| Test of κ = 0                         | z = 5.84, p < 0.001         |
| McNemar, continuity corrected         | χ² = 0.76, df = 1, p = 0.38 |
| Exact McNemar (binom.test on 8 vs 13) | p = 0.38                    |

##### McNemar's test

McNemar's test asks whether two paired ratings give a "yes" at different rates. Here that means whether the two GPs refer different proportions of the same patients.

**Why it's needed:** Both GPs rated the same 100 patients, so their decisions aren't independent samples. An ordinary chi-squared test or two-proportion test would be wrong because it ignores the pairing.

**The key idea:** Only the disagreements matter. If neither GP refers more often, each of the 21 disagreements is equally likely to go either way, like a coin flip.

|                     | Rater 2 refers | Rater 2 doesn't |
| ------------------- | -------------- | --------------- |
| **Rater 1 refers**  | 39             | **b=8**         |
| **Rater 1 doesn't** | **c=13**       | 40              |

- Exact: `binom.test(c(8, 13))`, p=0.38
- Chi-squared approximation: `mcnemar.test(table12)`, $\chi^2=\frac{(|b-c|-1)^2}{b+c}=0.76$, df=1, p=0.38

There's no evidence that one GP refers more often than the other.

#### Agreement with the diagnosis

| Referral vs diagnosis | Rater 1: cancer | Rater 1: no cancer | Rater 2: cancer | Rater 2: no cancer |
| --------------------- | --------------- | ------------------ | --------------- | ------------------ |
| Refer                 | 43 (TP)         | 4 (FP)             | 43 (TP)         | 9 (FP)             |
| No refer              | 4 (FN)          | 49 (TN)            | 4 (FN)          | 44 (TN)            |

| Measure        | Rater 1 (95% CI)       | Rater 2 (95% CI)       |
| -------------- | ---------------------- | ---------------------- |
| Sensitivity    | 0.915 (0.796 to 0.976) | 0.915 (0.796 to 0.976) |
| Specificity    | 0.925 (0.818 to 0.979) | 0.830 (0.702 to 0.919) |
| PPV            | 0.915 (0.796 to 0.976) | 0.827 (0.697 to 0.918) |
| NPV            | 0.925 (0.818 to 0.979) | 0.917 (0.800 to 0.977) |
| Accuracy       | 0.920 (0.848 to 0.965) | 0.870 (0.788 to 0.929) |
| κ vs diagnosis | 0.84 (0.73 to 0.95)    | 0.74 (0.61 to 0.87)    |

None of the difference is significant.

Sensitivity and specificity can be compared by **paired discordant-pairs test**.

- sensitivity, among 47 cancers, 4 was only caught by rater 1 and 4 only be rater 2, `binom.test(c(4, 4))` gives p=1.00
- specificity, among 53 non-cancers, 4 was wrongly referred by rater 1 and 9 by rater 2, `binom.test(c(4, 9))` give p=0.27

#### Conclusions

- Errors look independent between GPs rather than driven by patients who are hard to judge.
- In practice, a second opinion would have caught every error here: referring when either GP refers gives sensitivity 47/47, and referring only when both agree gives specificity 53/53.

#### Limitations

- The **GP differences** (specificity 0.93 vs 0.83) are not significant with 100 patients. Showing a difference of this size would need a larger sample.
- Cancer prevalence here is 47%, far above primary care. Sensitivity and specificity carry over to the clinic, but PPV would be much lower at real prevalence.



### T2: Cyfra 21-1 as a biomarker of colorectal cancer

==Cyfra 21-1== is a circulating tumour biomarker that looks promising for detecting colorectal cancer. Colleagues built a preliminary statistical model for detecting colorectal cancer that includes Cyfra 21-1 among other variables.

You want to test the ==reliability== of Cyfra 21-1 measurements between two ==chemiluminescence kits== (the emission of light caused by a chemical reaction, usually with very little or no heat) from two different manufacturers, both currently used in healthcare. 

`data_t2.csv` has Cyfra 21-1 measurements (ng/mL) for the two kits.

- Explore methods for analysing the agreement and compare them.
- Which method suits the data best?

| Kit   | Median (ng/mL) | Range (ng/mL) | SD (ng/mL) |
| ----- | -------------- | ------------- | ---------- |
| Kit 1 | 3.18           | 0.47 to 7.38  | 1.65       |
| Kit 2 | 3.02           | 0.010 to 8.82 | 2.32       |

##### Floor of Kit 2

Twelve Kit 2 results are exactly 0.010 ng/mL, and the next lowest is 0.13. Kit 1 samples reads 0.47 to 3.14 ng/mL (median 1.81) without this problem. So 0.010 looks like a below detection, not a real concentration. Every analysis below is run twice, on all 100 samples and on the 88 with a real Kit 2 value.




##### Bland-Altman analysis

To check whether two methods measuring the same thing give the same answer.

- x-axis: mean of two readings
- y-axis: difference of two readings

Horizontal lines:
- Bias = average difference, tell whether one kit is systematically higher
- 95% limits of agreement = bias $\pm$ 1.96 $\times$ SD of the difference

![https://res.cloudinary.com/aiigdmpw/image/upload/v1796739347/0175c6b1-0d40-4fea-8bf8-1b8ec69063a4.png](https://res.cloudinary.com/aiigdmpw/image/upload/v1796739347/0175c6b1-0d40-4fea-8bf8-1b8ec69063a4.png)

#### Intraclass Correlation Coefficient (ICC)

range: 0 to 1, where 1 means perfect agreement

$$
ICC =\frac{\sigma^2(samples)}{\sigma^2(samples)+\sigma^2(kits)+\sigma^2(errors)}
$$

It measures the share of the total variation in the difference the comes from the real difference between patients.

A rough guide often used for ICC (Koo & Li 2016) is below 0.5 poor, 0.5 to 0.75 moderate, 0.75 to 0.9 good, and above 0.9 excellent.




#### Lin's concordance correlation coefficient (CCC)

$$
CCC=\frac{2\cdot Cov(x,y)}{Var(x)+Var(y)+(\bar{x}-\bar{y})^2}
$$


| Method                                                | What it answers                                                   | All 100 samples                         | 88 samples (Kit 2 > 0.010)         |
| ----------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------- | ---------------------------------- |
| Pearson r (95% CI)                                    | Are the kits linearly associated?                                 | 0.59 (0.44 to 0.70)                     | 0.52 (0.35 to 0.66)                |
| Spearman ρ                                            | Do the kits rank samples alike?                                   | 0.59                                    | 0.52                               |
| Paired t-test                                         | Do the kits differ on average?                                    | mean diff 0.02, p = 0.92                | −0.23, p = 0.27                    |
| Wilcoxon signed-rank                                  | Same question, without assuming normality                         | p = 0.46                                | p = 0.53                           |
| Bland-Altman bias (95% CI)                            | Average systematic difference                                     | 0.02 (−0.36 to 0.40)                    | −0.23 (−0.62 to 0.18)              |
| Bland-Altman 95% limits of agreement                  | Range covering 95% of single-sample differences                   | −3.72 to 3.76                           | −3.92 to 3.47                      |
| Slope of difference on mean                           | Does the bias change with level?                                  | −0.43 (p < 0.001)                       | −0.33 (p = 0.006)                  |
| Mean absolute difference / RMSE                       | Typical size of a disagreement                                    | 1.49 / 1.90                             | 1.44 / 1.89                        |
| ICC(A,1), two-way, agreement (95% CI)                 | Share of variance due to real sample differences, penalising bias | 0.55 (0.40 to 0.68)                     | 0.50 (0.33 to 0.64)                |
| ICC(C,1), two-way, consistency                        | Same, ignoring bias                                               | 0.55 (0.40 to 0.68)                     | 0.50 (0.33 to 0.64)                |
| Lin's CCC (95% CI)                                    | Closeness to the line y = x                                       | 0.55 (0.41 to 0.67)                     | 0.50 (0.33 to 0.63)                |
| CCC split: precision r × accuracy Cb                  | Is the loss from scatter or from shift?                           | 0.59 × 0.94                             | 0.52 × 0.96                        |
| Mixed model (lmer) variances: sample / kit / residual | Where the variation comes from                                    | 2.25 / 0.00 / 1.80 (ICC 0.55)           | 1.78 / 0.01 / 1.77 (ICC 0.50)      |
| Deming regression: Kit 2 = a + b × Kit 1              | Systematic constant and proportional difference                   | a = −2.55, b = 1.76 (1.28 to 2.25)      | a = −1.95, b = 1.62 (1.07 to 2.16) |
| Passing-Bablok regression                             | Same, robust to outliers and non-normality                        | a = −1.86, b = 1.53 (1.25 to 1.88)      | a = −1.30, b = 1.39 (1.10 to 1.74) |
| Cohen's kappa at 3.3 ng/mL                            | Do the kits make the same high/normal call?                       | 74/100 agree, κ = 0.48, McNemar p = 1.0 | not run                            |




### Minimal Detectable Change (MDC)

Something mentioned at the seminar by the teacher.



### Task 3: Carcinoembryonic antigen (CEA) as a biomarker of colorectal cancer

==Carcinoembryonic antigen (CEA)== has shown great potential as a biomarker for many cancers. It is measured with quantitative ==ELISA== (enzyme-linked immunosorbent assay). `data_t3.csv` has 100 CEA measurements across five different ELISA assays.

- Investigate the agreement of the CEA measurements across the five assays.

### T4: Evaluating a model for early detection of colorectal cancer

Regarding "Finding an Optimal Threshold"

A ==classification model== for early detection of colorectal cancer was developed from primary care data, then validated on an external, retrospectively collected dataset of 1,000 matched patients with and without a colorectal cancer diagnosis. Data: `data_t4.csv`.

- Examine the data.
- Analyse the model's performance.
- What conclusions can you draw?
- Explore and discuss ways to choose an appropriate ==threshold== value, considering the severity of the disease and the serious consequences of missing real colorectal cancer cases.

One caveat: 

The patients are **matched**: for each CRC case the researchers selected a control with similar characteristics, typically age and sex, which gives roughly one control per case. This design has three consequences for the analysis:

- The **prevalence** isn’t set by nature. Here it is 50.7%, while the proportion of primary care patients who actually have CRC is much lower. Sensitivity, specificity, likelihood ratios and AUC do not depend on prevalence and can be carried over to another population, but **PPV, NPV and accuracy cannot.**
- **Spectrum bias**. In a retrospective case-control sample the controls are often clearly healthy and the cases may include advanced cancers. The model may therefore look better here than on the borderline, early-stage patients it is meant for.
- **Fewer variables can be judged.** The matching variables cannot be assessed, because cases and controls were selected to be similar on them.


## S1: Human Prion Disease

### Background: Human Prion Disease

Human prion diseases are a group of potentially transmissible diseases. The host protein misfolds into an abnormal, pathogenic protein rich in ==$\beta$-pleated sheets==, which aggregates in the brain and causes neurological damage. They are rare (an estimated 1-2 deaths per million per year, with a similar incidence), but the outcome is severe: progressive and fatal neurodegeneration.

Prion diseases such as ==Creutzfeldt-Jakob disease (CJD)== were first recognised in the 1920s, but the protein folding hypothesis was only proposed in the 1980s. After the widely publicised mad cow disease outbreak in the 1990s (which led to human CJD cases), the World Health Organization (WHO) set up a global surveillance programme. This drove research into better diagnosis and new medicines. Still, these diseases are thought to be underdiagnosed, have increased over the past decades, and have no existing treatment.

Prion disease is thought to depend on the presence of cellular prion protein. In mice, completely removing the ==*Prnp* gene== gives resistance to prion disease. This led to a candidate human therapy based on ==small interfering RNA (siRNA)==: molecules that cut up the RNA encoding the prion protein.

> Figure: the prion pathogenic cascade targeted by the candidate drug. Source: Dimopoulos et al. 2026, https://www.sciencedirect.com/science/article/pii/S0306452226003696

A small biotech startup is developing the siRNA candidate drug, currently at the ==preclinical animal testing== stage. You and your team support the researchers with the data analysis.

### Task 1: Investigating Prion Disease Biomarkers

Researchers are investigating potential biomarkers of human prion disease, measured in a cohort of prion disease patients and matched healthy controls (N study participants = 40). Biomarkers, both indicative of neurodegeneration:

- Plasma ==neurofilament light chain (NfL)==, unit: [pg/mL]
- Plasma tau [pg/mL]

Data: `T1_data.csv`, also with participant id (`ID`) and `Group` (Healthy, Disease).

- Explore the dataset visually and with appropriate statistical analyses.
- What conclusions can you draw?
- Describe your statistical approach. Discuss its strengths and weaknesses in the context of ==confirmatory vs exploratory data analysis==.

### Task 2: Clinical Study

In preclinical studies in mouse and sheep models of prion disease, the siRNA candidate showed promising results. It slows the accumulation of misfolded prion protein, giving less neurological damage and lower expression of neural damage biomarkers. After three months of treatment, animals showed stabilised or lowered NfL compared with untreated disease.

A ==parallel design== clinical study will be run in two matched groups of prion disease patients: one on the experimental treatment, one treatment control group. NfL is measured three months after treatment.

- Suggest the number of study participants needed to detect a ==20% reduction in the geometric mean of NfL==, based on the NfL variability seen in the Task 1 dataset.
- Develop a statistical data analysis plan.
- Comment on the feasibility and timeline of the design, assuming:
	- a single centre study recruiting in a region of 10 million inhabitants
	- an estimated incidence of 1-2 cases per million per year
	- 20-80% of human prion disease patients meet the inclusion criteria
- Extract data at your suggested sample size with `hpd_trial_data(nsamplesize_per_arm)` from the library `CM2018rpackage` (you may need to reinstall the course package, see below).
- Run the analysis according to your plan. What conclusions can be drawn? Investigate and comment on what could happen if the study were replicated.
- Comment on this approach and contrast it with the approach in Task 1.

Installing the CM2018 R package:

```r
install.packages("devtools")
library(devtools)
install_github("adamdarwichkth/CM2018rpackage")
library(CM2018rpackage)
```

### Task 3: The Dose Finding Study

Given the promising results and favourable safety profile, a rudimentary ==multi-centre dose finding study== was run. NfL was measured in human prion disease patients across four arms: control, and experimental treatment at low, medium and high dose. 120 patients in total (30 per arm).

- Define a research question and propose an analysis for ==multiple comparisons==.
- Run the analysis on `T3_data.csv`.
- Visualise the data, interpret and comment on the results.

### Task 4: Clinical Outcomes

The NfL data from the dose finding study looked potentially promising, but the primary clinical outcomes for this indication are survival time and functional ability. Researchers therefore also collected the ==Medical Research Council (MRC) Prion Disease Rating Scale (PDRS)==. Data: `T4_data.csv`.

- Explore and present ways of visualising the questionnaire data across the four study arms.
- Develop visualisations of the PDRS results given the biomarker data in Task 3.

## Seminar 2: Targeting the Gut-Brain Axis for Therapeutics

Due: Sun 1 Nov 2026, 23:59

### Background: The Gut-Brain Axis

The two-way signalling between the gastrointestinal (GI) tract and the brain (the ==gut-brain axis==) has attracted a lot of interest in recent decades. GI hormones (and gut microbiota) are now believed to play an important role in regulating digestion, appetite, metabolism, the immune system, neurological function and much more. This research has produced novel therapies for ==Type II Diabetes Mellitus (T2DM)==, metabolic disease and obesity, and several novel compounds exploiting these mechanisms are under investigation.

> Figure 1: The Microbiota Gut-Brain Axis. Source: Loh et al. 2024, https://www.nature.com/articles/s41392-024-01743-1

You lead the statistical analysis and data modelling at a research institution investigating GI hormone levels and their impact on ==gastric motility== and weight management. The institution's end goal is novel candidate compounds for weight maintenance as a treatment for T2DM.

### Task 1: DiGeHormone - Investigating Factors Influencing Gastric Emptying in Type II Diabetes Mellitus

A large cross-sectional study, ==DiGeHormone== (the digestive hormones study), was carried out in people with T2DM. It aims to investigate the association between a set of endogenous GI hormones, T2DM disease factors and ==gastric emptying (GE)==.

The dataset `Data_T1.csv` has basic demographics, T2DM related factors and GI biomarkers for 560 individuals with a T2DM diagnosis. Variables are in Table 1.

- Explore the dataset with summary statistics and visualisations.
- Model the data to assess the impact of biomarkers on GE half-life ($t_{1/2}$).
- Examine the model output(s), diagnose and assess model performance.
- Explore the behaviour of the model.
- What conclusions can you draw?

Table 1

| Variable | Unit |
| --- | --- |
| GE: gastric emptying half-life ($t_{1/2}$) | minutes |
| Sex | 0: female, 1: male |
| Age | years |
| BW: body weight | kg |
| BMI: body mass index | kg/m2 |
| Glucose, fasting | mmol/L |
| Insulin, fasting | mU/L |
| HbA1c: haemoglobin A1c | % |
| Matsuda Index | n/a |
| HOMA-B: homeostasis model assessment of Beta-cell function | n/a |
| Diabetes complications | 0: none reported, 1: yes, reported. |
| Metformin | 0: no metformin, 1: metformin prescription. |
| Gastrin | pg/mL |
| CCK: cholecystokinin | pmol/L |
| Total Ghrelin | pg/mL |
| Amylin, fasting | pmol/L |
| Glucagon | pmol/L |
| GLP-1: glucagon-like peptide 1 | pmol/L |
| PYY: peptide YY | ng/L |
| CRP: C-reactive protein | mg/L |
| IL-6: interleukin-6 | pg/mL |
| Calcprotectin, fecal | ug/g |
| I-FABP: intestinal fatty acid-binding protein | pg/mL |
| Leptin | ng/mL |

### Task 2: The Time Dynamics of Fasted vs. Fed Gastric Emptying in Rat

Biomedical engineers studied gastric retention over time in rats, to better understand the DiGeHormone findings and upcoming studies. GE time dynamics were measured with ==scintigraphy==, a nuclear medicine imaging technique regarded as the gold standard for measuring GE.

Two experiments:

1. Fasted state: scintigraphy of the stomach after radio-labelled water.
2. Fed state: scintigraphy of the stomach after a radio-labelled high-calorie, high-fat meal.

#### 2A: Scintigraphy

`Data_T2A.csv` has three variables: time [minutes], and volume of gastric content over time for the fasted state (`GE_fasted`) and fed state (`GE_fed`).

- Model fasted gastric emptying (`GE_fasted`) to find the rate and half-life of gastric emptying.
- Model the fed state gastric emptying profile.
- Larger studies usually rely on ==secondary parameters== (such as half-life) rather than the time-dynamic profiles.
	- For the fed state profile, how informative is half-life about the time dynamics?
	- Can you propose alternative secondary parameters?

#### 2B: 13C-octanoic acid breath test as a surrogate of gastric emptying

Researchers explored whether GE $t_{1/2}$ can be measured with the ==$^{13}$C-octanoic acid breath test==, a less invasive, ==surrogate measurement== of GE, which makes experiments more ethical and cheaper. `Data_T2B.csv` has simultaneous GE $t_{1/2}$ measurements in rats by scintigraphy (`GE_ref`; unit: minutes) and by the breath test (`GE_exp`; unit: minutes).

- Explore the dataset and model the relationship between the two methods of measuring GE.
- Using simulations or predictions, comment on study design implications of using the breath test instead of scintigraphy.

### Task 3: Dose-Response Curve in Rats

The institute's organic chemists developed a series of analogous ==GLP-1 receptor agonists==. After initial screening, ==DiGeMon-123== looks the most promising at delaying gastric emptying. Hypothesis: gastric retention gives higher satiety, which promotes weight loss or maintenance and improves metabolic disease biomarkers.

Preclinical pharmacologists studied DiGeMon-123's effect on gastric retention at 30 minutes in ==Zucker rats== (an animal model of obesity), at a low, medium and high dose (5, 10 and 20 mg). Gastric retention is the percentage of gastric content retained [%] at 30 minutes. Data: `Data_T3.csv` (one row per rat).

- From the dose-response data, predict the dose needed for 50% retention of gastric content at 30 minutes.
- Predict the dose that gives 80% gastric retention at 30 minutes.

Only continue after you have made and documented your model predictions. (The aim of the course is the learning journey and reasoning, not perfect models.)

- New study data is available for 50, 100 and 150 mg (`Data_T3B.csv`). Compare your predictions with the data.
- If needed, suggest how to refine your model, and update it.
- Considering only the pharmacological effect (gastric retention at 30 minutes) while keeping exposure as low as possible (lowest possible dose), which dose would you suggest for a follow-up experiment?

### Task 4: The Follow-up Study of DiGeMon-123 in Rats

The researchers ran a follow-up parallel study in obese Zucker rats, repeatedly given DiGeMon-123 according to your recommendations, and recorded their ==Lee index== (a measure of obesity in rats).

`Data_T4.csv` has treatment (`TRT` - 0: control, 1: treated with DiGeMon-123), `Time` (treatment time in weeks) and `LeeIdx` (Lee Index).

- Model the data to investigate whether the GLP-1 receptor agonist affects the Lee index.
- Present and discuss your findings.

## S3: Small Cell Lung Cancer

### Background: Small Cell Lung Cancer

==Small cell lung cancer== is one of the deadliest cancers, with far fewer modern treatment options than non-small cell lung cancer, so efforts to discover new treatments are needed. You are part of an EU-funded research consortium studying the epidemiology of small cell lung cancer and investigating ==drug repurposing== of existing cancer treatments for it.

### Task 1: The EUxThorax Cohort Study

A large cross-sectional study, ==EUxThorax==, studied the incidence of small cell lung cancer in five metropolitan regions across Europe, each with a population sample of about 2 million inhabitants.

`Data_T1.csv` variables:

| Variable | Description |
| --- | --- |
| NewCases | Number of new cases of small cell lung cancer over one year. |
| Npopulation | Population number of the subgroup (region-sex-age strata). |
| Region | 5 levels: regions 1 to 5. |
| AgeGroup | 3 levels: 20-39 years, 40-59 years, 60-79 years. |
| Sex | 2 levels: male, female |
| CLIstd | Standardised composite lifestyle index (CLI): accounting for e.g., physical activity, diet, sleep, stress management, alcohol consumption, etc. |
| SmokingPrevalence | [fraction smokers] |
| BMImedian | Body Mass Index, median [kg/m2] |

- Explore the dataset.
- Develop a model of the trends in new small cell lung cancer cases across the recorded population variables.
- Analyse the model outputs and examine model performance.

### Task 2: Tumour Models in Mice for Studying Treatment Effect

Organic chemists and drug metabolism-pharmacokinetic researchers have identified an experimental small cell lung cancer treatment, provisionally named ==ATCL01X==. Preclinical data suggest it is mainly ==renally cleared== (eliminated through the kidneys), so few interactions with other treatments are expected and it could be easier to manage.

A parallel design preclinical ==pharmacodynamic (PD)== study (PD: the study of drug effect over time) of ATCL01X was carried out in mice with induced tumours and in ==xenograft mice== with human cancer, two different mouse disease models of cancer used in pharmaceutical research.

`Data_T2.csv` columns: `ID`: subject id; `Time`: time from start of study [days]; `DV`: tumour volume [mm3]; `Treatment`: treatment group = 1, control = 0; `Model`: 0 = mice with induced tumours, 1 = xenograft mice.

Study the effect of the experimental treatment on tumour growth:

- Explore the data visually.
- Propose and develop a statistical model for the treatment effects across the two mouse models.
- Analyse the model results.
- Make predictions to explore the impact of treatment and disease model.
- Comment on the model's ability to predict within and beyond the range of the data (==interpolation and extrapolation==).

### Task 3: Treatment Effect in Late-Stage Small Cell Lung Cancer Patients

After promising preclinical results, a clinical study in late-stage small cell lung cancer patients evaluated ATCL01X against the gold-standard treatment. Data: `Data_T3.csv`, with variables:

`ID`: patient ID; `TreatmentGroup`: Treatment/Control; `Age` [yrs]; `Sex`: Male/Female; `ECOG_PS`: ==ECOG Performance Status==; `GFR`: ==glomerular filtration rate== [mL/min/1.73m2]; `Time`: time of event [weeks]; `Event`: 1: deceased, 0: survived.

- Analyse the data visually.
- Choose a modelling approach to estimate the treatment effect.
- Analyse the data.
- Interpret and discuss how the different variables affect treatment response.

### Task 4: Adverse Effects following Treatment

Extra adverse effect data is available for the Task 3 treatment group. `Data_T4.csv` has IDs from the same treatment group and reported cases of ==neutropaenia== (a potentially serious adverse effect linked to the experimental treatment).

- Combine the Task 3 and Task 4 datasets.
- Analyse the factors associated with neutropaenia.
- Interpret the results and reason about possible causes of your findings.
- What extra information would you like to collect? How would you design a follow-up study?
