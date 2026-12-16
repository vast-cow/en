---
title: "How should coarse graining of empirical distributions be determined? — Guidelines considering multidimensional distributions and correlation structures"
description: "If the coarse-graining width is too small, sampling noise becomes prominent, and if it is too large, the structure of the distribution is lost. In multiple dimensions, the number of dimensions and the correlation structure must also be taken into account, and this article organizes theoretical and practical guidelines based on the number of data points and the dimensionality."
pubDatetime: 2026-12-16T20:08:00+09:00
---
When visualizing data sampled from a probability distribution, histograms and kernel density estimation (KDE) are widely used.

The issue here is how wide the coarse graining should be set.

If the width is too small, sampling noise becomes prominent, while if it is too large, the structure of the original probability distribution is lost. Furthermore, in the case of multidimensional distributions, it is necessary to consider the number of dimensions and the correlation structure between variables.

In this article, letting the number of data points be \(N\) and the dimension of the distribution be \(d\), we organize theoretical and practical guidelines for determining the coarse graining width.

## 1. Empirical Distribution and Coarse Graining

Consider \(N\) data points

\[
\boldsymbol{x}_1,\ldots,\boldsymbol{x}_N
\in\mathbb{R}^d
\]

sampled independently from a true probability distribution \(p(\boldsymbol{x})\).

The empirical distribution is expressed using the Dirac delta function as

\[
\hat p_N(\boldsymbol{x})
=
\frac{1}{N}
\sum_{i=1}^{N}
\delta^{(d)}(\boldsymbol{x}-\boldsymbol{x}_i)
\]

This distribution is a set of discrete points, and as it stands, it is difficult to grasp the structure of a continuous probability density.

Therefore, we divide the space into cells with widths \(h_1,\ldots,h_d\) in each direction. The volume of a cell is

\[
\Delta V=\prod_{j=1}^{d}h_j
\]

and letting the number of data points contained in cell \(\alpha\) be \(n_\alpha\), the coarse-grained probability density is

\[
\boxed{
\hat p_\alpha
=
\frac{n_\alpha}{N\Delta V}
}
\]

When using a common width \(h\) in all directions,

\[
\hat p_\alpha=\frac{n_\alpha}{Nh^d}
\]

The question is how to determine this width \(h\).

## 2. Bias–variance trade-off

The determination of the coarse graining width can be understood as the bias–variance trade-off in statistics.

- **When the width is small**: spatial resolution is high, but the number of data points contained in each cell decreases, and statistical fluctuations become large.
- **When the width is large**: statistical fluctuations are suppressed, but details of the distribution such as peaks and correlation structures are lost.

To quantify this trade-off, consider the Mean Integrated Squared Error (MISE) between the true probability density and the estimated probability density.

\[
\mathrm{MISE}(h)
=
\mathbb{E}\left[
\int_{\mathbb{R}^d}
\left(
\hat p_h(\boldsymbol{x})
-p(\boldsymbol{x})
\right)^2
d^dx
\right]
\]

For a sufficiently smooth probability density, the MISE of a histogram with hypercubes of side \(h\), keeping only the leading terms, is expressed as

\[
\mathrm{MISE}(h)
\simeq
\underbrace{
\frac{1}{Nh^d}
}_{\text{Variance}}
+
\underbrace{
\frac{h^2}{12}
\int_{\mathbb{R}^d}
|\nabla p(\boldsymbol{x})|^2d^dx
}_{\text{Squared bias}}
\]

The first term corresponds to statistical fluctuations due to finite sampling, and the second term corresponds to information loss due to coarse graining.

Increasing the width \(h\) decreases the first term but increases the second term.

## 3. Dependence of the Optimal Width on Data Count and Dimension

Differentiating the MISE with respect to \(h\) gives

\[
\frac{\partial\mathrm{MISE}}{\partial h}
=
-\frac{d}{Nh^{d+1}}
+
\frac{h}{6}
\int_{\mathbb{R}^d}
|\nabla p|^2d^dx
\]

From the condition that this equals zero, the asymptotic optimal width is obtained as

\[
\boxed{
h_{\mathrm{opt}}
=
\left(
\frac{6d}{
N\displaystyle\int_{\mathbb{R}^d}
|\nabla p|^2d^dx
}
\right)^{1/(d+2)}
}
\]

Therefore, the most important scaling law in coarse graining by histograms is

\[
\boxed{
h_{\mathrm{opt}}\propto N^{-1/(d+2)}
}
\]

This is an asymptotic result at a fixed dimension \(d\), assuming independent sampling and sufficient smoothness of the probability density.

The scaling in each dimension is as follows.

| Dimension \(d\) | Scaling of the optimal width |
|---:|---:|
| 1 | \(N^{-1/3}\) |
| 2 | \(N^{-1/4}\) |
| 3 | \(N^{-1/5}\) |
| 5 | \(N^{-1/7}\) |
| 10 | \(N^{-1/12}\) |
| 100 | \(N^{-1/102}\) |
| General \(d\) | \(N^{-1/(d+2)}\) |

It can be seen that the higher the dimension, the more gradual the improvement in spatial resolution becomes with increasing data count.

## 4. Methods for Determining the Width from Actual Data

The theoretical optimal width contains the gradient of the true probability density \(p\). However, in general, the true probability density is unknown.

Therefore, in practice, characteristic length scales that can be estimated from data are used.

### 4.1 Freedman–Diaconis rule

A representative determination rule in one dimension is the Freedman–Diaconis rule.

\[
h=2\,\mathrm{IQR}\,N^{-1/3}
\]

Here, IQR (Interquartile Range) is defined as

\[
\mathrm{IQR}=Q_{0.75}-Q_{0.25}
\]

The IQR is the width of the range occupied by the central 50% of the distribution, and compared to the standard deviation, it is less susceptible to the influence of outliers and distribution tails.

Naturally extending this to the \(d\)-dimensional case gives

\[
\boxed{
h_j
=
2\,\mathrm{IQR}_j\,N^{-1/(d+2)}
}
\]

Here, \(\mathrm{IQR}_j\) is the IQR calculated by extracting only the \(j\)-th coordinate.

For example, in the two-dimensional case,

\[
\begin{aligned}
h_x&=2\,\mathrm{IQR}_x\,N^{-1/4}\\
h_y&=2\,\mathrm{IQR}_y\,N^{-1/4}
\end{aligned}
\]

However, the extension to multiple dimensions is a practical heuristic and does not guarantee strict MISE minimization for arbitrary distributions.

### 4.2 Scott's rule

There is also a method that uses the standard deviation as the characteristic length scale.

The one-dimensional Scott's rule is

\[
h=3.49\,\sigma N^{-1/3}
\]

Generalizing this using an independent multivariate normal distribution as the reference distribution gives

\[
\boxed{
h_j=C_d\sigma_jN^{-1/(d+2)}
}
\]

Here,

\[
C_d=
\left[
12(4\pi)^{d/2}
\right]^{1/(d+2)}
\]

Since this coefficient does not change greatly with dimension, in practice one may use

\[
h_j\simeq3.5\,\sigma_jN^{-1/(d+2)}
\]

Note that for a normal distribution, the relationship

\[
\mathrm{IQR}\simeq1.349\sigma
\]

holds. Therefore, the Freedman–Diaconis type determination rule corresponds to

\[
h_j\simeq2.698\,\sigma_jN^{-1/(d+2)}
\]

| Determination rule | Characteristic length scale | Features |
|---|---|---|
| Freedman–Diaconis | IQR | Robust to outliers |
| Scott | Standard deviation | Determination rule referencing a normal distribution |

When the shape of the distribution is unknown, the Freedman–Diaconis type determination rule is easy to use as a starting point.

## 5. Is Correlation Information Lost When Using the IQR in Each Direction?

The method of independently calculating the IQR in each direction for a multidimensional distribution has one important problem.

That is, the correlation between variables is not reflected in the determination of the coarse graining width.

For example, \(\mathrm{IQR}_x\) and \(\mathrm{IQR}_y\) in a two-dimensional distribution \(p(x,y)\) are calculated for the marginal distributions

\[
p_x(x)=\int p(x,y)\,dy
\]

\[
p_y(y)=\int p(x,y)\,dx
\]

respectively.

Therefore, considering a two-dimensional normal distribution whose covariance matrix is

\[
\Sigma_\rho=
\begin{pmatrix}
1&\rho\\
\rho&1
\end{pmatrix}
\]

the marginal distribution in each direction is a standard normal distribution regardless of the value of the correlation coefficient \(\rho\).

Thus,

\[
\mathrm{IQR}_x
=
\mathrm{IQR}_y
\simeq1.349
\]

and is independent of the correlation coefficient.

In other words, the same coarse graining width is assigned to an uncorrelated circular distribution and to a strongly correlated elongated elliptical distribution.

However, here it is necessary to distinguish between the following two things.

- Not using correlation information in determining the coarse graining width.
- Removing correlation information from the empirical distribution itself.

In an ordinary multidimensional histogram, the coordinate pairs \((x_i,y_i)\) of each data point are retained, so correlation information itself is not being discarded.

The problem is that spatial resolution sufficient to properly resolve the correlation structure is not guaranteed.

## 6. Theory of Anisotropic Coarse Graining

For distributions with correlation or anisotropy, consider optimizing the width in each direction independently.

Let

\[
\boldsymbol{h}=(h_1,\ldots,h_d)
\]

and define

\[
A_j=
\int_{\mathbb{R}^d}
\left(
\frac{\partial p}{\partial x_j}
\right)^2
d^dx
\]

In this case, the leading term of the MISE is

\[
\mathrm{MISE}(\boldsymbol{h})
\simeq
\frac{1}{N\prod_{j=1}^{d}h_j}
+
\frac{1}{12}
\sum_{j=1}^{d}A_jh_j^2
\]

Minimizing this with respect to each \(h_j\) gives

\[
\boxed{
h_j^{\mathrm{opt}}
=
\left(\frac{6}{N}\right)^{1/(d+2)}
\frac{
\left(\prod_{k=1}^{d}A_k\right)^{1/[2(d+2)]}
}{
\sqrt{A_j}
}
}
\]

In particular, the ratio of the optimal widths in each direction is

\[
\boxed{
\frac{h_j^{\mathrm{opt}}}{h_k^{\mathrm{opt}}}
=
\sqrt{\frac{A_k}{A_j}}
}
\]

This result means that fine coarse graining should be applied in directions where the probability density changes rapidly, and coarse coarse graining should be applied in directions where it changes gradually.

It is not merely the spread of the marginal distribution in each direction but the spatial gradient of the entire joint distribution that originally determines the optimal width.

## 7. Coarse Graining Considering Correlation via PCA

For distributions with strong linear correlation, a method using Principal Component Analysis (PCA) is effective.

Let the mean of the data be

\[
\boldsymbol{\mu}
=
\frac{1}{N}\sum_{i=1}^{N}\boldsymbol{x}_i
\]

and the covariance matrix be

\[
\Sigma=
\frac{1}{N-1}
\sum_{i=1}^{N}
(\boldsymbol{x}_i-\boldsymbol{\mu})
(\boldsymbol{x}_i-\boldsymbol{\mu})^\top
\]

Eigendecomposing the covariance matrix gives

\[
\Sigma=U\Lambda U^\top
\]

Here,

\[
\Lambda=
\operatorname{diag}(\lambda_1,\ldots,\lambda_d)
\]

Defining the transformation to the principal component coordinate system as

\[
\boldsymbol{z}
=
U^\top(\boldsymbol{x}-\boldsymbol{\mu})
\]

we obtain

\[
\operatorname{Cov}(\boldsymbol{z})=\Lambda
\]

In this coordinate system, calculating the IQR in each principal component direction and setting

\[
\boxed{
h_j
=
2\,\mathrm{IQR}(z_j)\,
N^{-1/(d+2)}
}
\]

allows the anisotropy of the distribution caused by linear correlation to be reflected in the coarse graining.

Note that here all principal components are retained, and no dimensionality reduction is performed.

### Case of Multivariate Normal Distribution

For a multivariate normal distribution,

\[
\mathrm{IQR}(z_j)
\simeq1.349\sqrt{\lambda_j}
\]

and therefore

\[
\boxed{
h_j\simeq
2.698\sqrt{\lambda_j}
N^{-1/(d+2)}
}
\]

For example, for a two-dimensional distribution with strong correlation

\[
\Sigma=
\begin{pmatrix}
1&0.99\\
0.99&1
\end{pmatrix}
\]

the eigenvalues are

\[
\lambda_1=1.99,\qquad
\lambda_2=0.01
\]

Therefore, the ratio of the coarse graining widths in the principal component directions is

\[
\frac{h_1}{h_2}
=
\sqrt{\frac{1.99}{0.01}}
\simeq14.1
\]

In the original coordinate system, the IQRs in both directions are equal, but in the principal component coordinate system, widths differing by about a factor of 14 are assigned to the major-axis and minor-axis directions of the distribution.

This is the concrete meaning of reflecting the correlation structure in coarse graining.

## 8. Whitening and Mahalanobis Distance

As a method further extending PCA, there is whitening.

Assuming the covariance matrix is positive definite, transform as

\[
\boldsymbol{z}
=
\Lambda^{-1/2}
U^\top(\boldsymbol{x}-\boldsymbol{\mu})
\]

The covariance matrix after this transformation is

\[
\operatorname{Cov}(\boldsymbol{z})=I_d
\]

That is, a coordinate system is obtained in which the variance in each direction is normalized to 1 and linear correlation has been removed.

In this space, coarse graining is performed using a common width

\[
\boxed{
h=C N^{-1/(d+2)}
}
\]

If a multivariate normal distribution is used as the reference, \(C\simeq2.698\) for the Freedman–Diaconis type and \(C\simeq3.5\) for the Scott type are guidelines.

The Euclidean distance in the whitened space corresponds to the Mahalanobis distance in the original space

\[
D_{\mathrm M}^2
(\boldsymbol{x},\boldsymbol{y})
=
(\boldsymbol{x}-\boldsymbol{y})^\top
\Sigma^{-1}
(\boldsymbol{x}-\boldsymbol{y})
\]

Therefore, this method can be interpreted as a method of performing coarse graining based on a distance measure defined by the covariance structure.

When evaluating the probability density in the original coordinate system, it is necessary to account for the Jacobian of the coordinate transformation and set

\[
\boxed{
p_{\boldsymbol{x}}(\boldsymbol{x})
=
\frac{
p_{\boldsymbol{z}}(\boldsymbol{z})
}{
\sqrt{\det\Sigma}
}
}
\]

However, variables that have become uncorrelated through whitening are not necessarily statistically independent. Nonlinear correlations and higher-order statistical dependencies may remain.

Also, if the covariance matrix has very small eigenvalues, regularization or dimensionality reduction should be considered.

## 9. High-Dimensional Distributions and the Curse of Dimensionality

The scaling law of the optimal width

\[
h_{\mathrm{opt}}\propto N^{-1/(d+2)}
\]

shows that density estimation of high-dimensional distributions is intrinsically difficult.

Letting the number of data points required to halve the optimal width be \(N'\),

\[
\frac{1}{2}
=
\left(\frac{N'}{N}\right)^{-1/(d+2)}
\]

gives

\[
\boxed{
N'=2^{d+2}N
}
\]

| Dimension \(d\) | Factor by which the data count must increase to halve the width |
|---:|---:|
| 1 | 8× |
| 2 | 16× |
| 3 | 32× |
| 5 | 128× |
| 10 | 4,096× |
| 20 | 4,194,304× |
| 100 | \(5.07\times10^{30}\)× |

Furthermore, the number of cells within a region of fixed volume is

\[
N_{\mathrm{bin}}\propto h^{-d}
\]

and substituting the optimal width gives

\[
N_{\mathrm{bin}}\propto N^{d/(d+2)}
\]

If a constant fraction of the data is contained within the region, the average number of data points per cell is

\[
\boxed{
\overline n\propto N^{2/(d+2)}
}
\]

In high dimensions, even if the data count is increased, the number of data points contained in each cell does not readily increase.

This is one manifestation of the curse of dimensionality.

Although coarse graining suited to the correlation structure can be performed via PCA or whitening, as long as all dimensions are retained, this dimension dependence itself is not resolved.

## 10. Differences Between Histograms and KDE

If the goal is to estimate a smooth probability density, there is also a method using kernel density estimation instead of histograms.

KDE using an isotropic kernel is expressed as

\[
\hat p_h(\boldsymbol{x})
=
\frac{1}{Nh^d}
\sum_{i=1}^{N}
K\left(
\frac{\boldsymbol{x}-\boldsymbol{x}_i}{h}
\right)
\]

Assuming a sufficiently smooth distribution and a standard second-order kernel, the leading term of the MISE is

\[
\mathrm{MISE}(h)
\simeq
\frac{C_1}{Nh^d}+C_2h^4
\]

Therefore, the optimal bandwidth is

\[
\boxed{
h_{\mathrm{KDE}}\propto N^{-1/(d+4)}
}
\]

Comparing histograms and KDE gives the following.

| | Histogram | KDE |
|---|---|---|
| Variance | \(O(N^{-1}h^{-d})\) | \(O(N^{-1}h^{-d})\) |
| Squared bias | \(O(h^2)\) | \(O(h^4)\) |
| Optimal width | \(N^{-1/(d+2)}\) | \(N^{-1/(d+4)}\) |
| Minimum MISE | \(O(N^{-2/(d+2)})\) | \(O(N^{-4/(d+4)})\) |

KDE is suitable for smooth density estimation and, under standard conditions, has a faster MISE convergence rate than histograms. However, it does not avoid the curse of dimensionality itself.

## 11. Practical Guidelines for Determining Coarse Graining

Based on the above, when actually visualizing an empirical distribution, the following policy is reasonable.

### Step 1. Determine the dimension of the distribution to visualize

For determining the optimal width, use the dimension of the space in which density estimation is actually performed, not the dimension of the original data.

For example, when extracting two variables from 100-dimensional data and visualizing the marginal distribution, adopt

\[
h\propto N^{-1/4}
\]

It is necessary to distinguish this from the case of estimating the entire 100-dimensional joint distribution.

### Step 2. Investigate the scale and correlation structure of the distribution

Calculate the IQR in each direction, the standard deviation, the covariance matrix, and its eigenvalues.

If linear correlation is weak, use the IQR in each direction in the original coordinate system.

If linear correlation is strong, consider PCA or whitening.

However, if the coordinate system has physical meaning, there is no need to perform coordinate transformation solely for statistical efficiency.

### Step 3. Determine the reference coarse graining width

For histograms, use

\[
\boxed{
h_j^{(0)}
=
2\,\mathrm{IQR}_jN^{-1/(d+2)}
}
\]

as the reference width.

When using PCA, calculate the IQR in the principal component coordinate system.

For directions in which the IQR is zero, this determination rule cannot be applied as is, so consider the discreteness of the data, measurement resolution, and other scale indicators.

### Step 4. Confirm robustness with respect to the coarse graining width

Rather than regarding the reference width as the only correct answer, perform visualization with multiple widths such as

\[
h_j=\frac{1}{2}h_j^{(0)},\quad
h_j^{(0)},\quad
2h_j^{(0)}
\]

Then confirm whether the following structures are stably observed.

- The number and positions of peaks
- The spread and anisotropy of the distribution
- Correlation structure
- Multimodality
- Symmetry
- Tails of the distribution and rare events

For histograms, it is advisable to confirm whether the structure is preserved even when the positions of bin boundaries are shifted, not just the width.

For structures that appear only at a specific width or boundary, it is necessary to consider the possibility that they are artifacts due to sampling noise or binning.

### Step 5. Confirm the statistical precision of each cell

Letting the number of data points contained in each cell be \(n_\alpha\), when the probability of a cell is sufficiently small, a guideline for the relative statistical error is

\[
\frac{\delta\hat p_\alpha}{\hat p_\alpha}
\simeq\frac{1}{\sqrt{n_\alpha}}
\]

| Number of data points in a cell | Guideline for relative statistical error |
|---:|---:|
| 10 | about 32% |
| 25 | about 20% |
| 100 | about 10% |
| 400 | about 5% |
| 10,000 | about 1% |

Therefore, the required coarse graining width may differ between qualitative visualization and quantitative density estimation.

Also, since the probability density differs between the central region and the tails of the distribution, fixed-width binning makes statistical precision spatially nonuniform.

If tails or rare events are important, consider variable-width binning or adaptive density estimation.

## 12. Notes in Special Situations

The discussion so far has basically targeted sufficiently smooth continuous distributions sampled independently.

Depending on the situation, the following modifications may be necessary.

| Situation | Approach |
|---|---|
| Distributions with outliers or heavy tails | Determination rule based on IQR |
| Distributions with strong linear correlation | PCA, whitening |
| Distributions with strong nonlinear correlation | Adaptive binning, local density estimation |
| Multimodal distributions | Verification with multiple widths, local width adjustment |
| Distributions concentrated on low-dimensional manifolds | Estimation considering intrinsic dimension and manifold structure |
| MCMC / time-series data | Consideration of autocorrelation and effective sample size |
| Comparison of multiple distributions | Use common widths, boundaries, and coordinate transformations |
| Time-evolving distributions | Use a common grid across time points |
| When physical resolution exists | Consider physical length scales |

In particular, for correlated samples such as MCMC, using the effective sample size \(N_{\mathrm{eff}}\) instead of the data count \(N\) is one guideline.

However, strictly speaking, since this depends on the autocorrelation of the indicator function representing residence in each cell, a single effective sample size may not necessarily describe the statistical precision of the entire distribution.

## 13. Summary

When determining the coarse graining width of an empirical distribution, it is necessary to consider the data count, the number of dimensions, the characteristic length scale of the distribution, and the correlation structure.

The basic scaling law for histograms is

\[
\boxed{
h_{\mathrm{opt}}\propto N^{-1/(d+2)}
}
\]

In practice, the following three determination methods can be used as a basis.

**When correlation is weak: IQR in each coordinate direction**

\[
\boxed{
h_j=2\,\mathrm{IQR}(x_j)
N^{-1/(d+2)}
}
\]

**When linear correlation is strong: IQR in the PCA coordinate system**

\[
\boxed{
h_j=2\,\mathrm{IQR}(z_j)
N^{-1/(d+2)}
}
\]

**When normalizing based on the covariance structure: Whitening**

\[
\boxed{
h=C N^{-1/(d+2)}
}
\]

These determination rules are reasonable starting points for selecting the coarse graining width. However, minimizing the MISE is not necessarily optimal for every visualization purpose.

What is important is to confirm that the structure of the estimated distribution does not depend excessively on the coarse graining width or the choice of coordinate system.

**The purpose of coarse graining is not merely to obtain a smooth distribution, but to extract statistically reliable structure from finite sampling data.**
