---
title: "APT in Practice: Engineering Factor Models for Quant Trading"
date: 2024-09-29
slug: en/posts/uncategory/weekly-0929
tags: [Arbitrage Pricing Theory, Factor Models, Quantitative Trading, Numpy]
excerpt: "How arbitrage pricing theory works in quant trading: factor-exposure estimation, portfolio optimization, cost constraints, A-share use cases, weekly news, and a Numpy regression tutorial."
lang: en
translation_of: posts/uncategory/weekly-0929
auto_translated: true
source_sha: 1998a75673ae21d28a9ed3901c7bd24192fc062a
cover: "stamp_width: 60%"
---

## Engineering Practice of Arbitrage Pricing Theory and Quantitative Trading Use Cases

Arbitrage pricing theory (APT) holds that asset returns are linearly driven by multiple common factors, and that if a portfolio has no net exposure to those factors, it should not earn predictable excess returns. Putting APT into production usually involves three steps:

1. **Factor-exposure estimation**: Use regression and rolling windows to estimate the portfolio's exposures to style factors such as size, momentum, volatility, and sector.
2. **Portfolio optimization**: Formulate factor-exposure constraints, return targets, and turnover and cost constraints as a convex optimization problem to solve for weights.
3. **Trading and capacity control**: Execute under trading constraints and use attribution reviews to confirm that returns are not coming from hidden factor exposures.

In China A-shares, common use cases include market-neutral and statistical arbitrage portfolios (using factor models to strip out beta), the pricing relationship between a basket of stocks and index futures, and weight optimization for multi-factor stock selection. To systematically learn factor analysis and regression methods, start with the [Factor Machine Learning course FAQ](/articles/course/factor-ml/faq/); the accompanying Numpy linear regression walkthrough appears in the second half of this article.

### This Week's Headlines
* Big rally! The Shanghai Composite surged 12.8% this week, while the CSI 300 gained 15.7%.
* The first market-value management guideline was released, clarifying market-value management requirements for index constituents and stocks trading below book value.
* Changjiang Securities: sectors such as banks, real estate, construction, and non-bank financials may be more likely to benefit from valuation-enhancement plans for below-book companies.


### Next Week's Watchlist
* Monday: Caixin releases September PMI data.
* OpenAI holds its 2024 DevDay event starting Oct 1.
* Tuesday (Oct 1) through Oct 7: market closed.

### This Week's Picks

* Series! Numpy Programming Every Quant Must Know (5)

---

* China A-shares rallied across the board this week. On the news front, the State Council Information Office held a press conference on Tuesday to brief on financial support for high-quality economic development. Pre-market RRR cuts and reductions in existing mortgage rates boosted market confidence. During the session, capital markets released a dense series of major positive measures: the CSRC is studying and drafting the "Six M&A Measures," launching a first-phase RMB 300 billion relending facility for stock buybacks and increased holdings, a first-phase RMB 500 billion swap facility for securities, fund, and insurance companies, supporting the entry of medium- and long-term funds such as Central Huijin into the market, and studying the creation of a stabilization fund.
<claimer>Source: East Money</claimer>
* Cailian Press, Sept 28: A-shares' first market-value management guideline was recently released, setting specific market-value management requirements for index constituents and stocks trading below book value. Industry insiders say the new policy helps reprice undervalued quality assets; in particular, central and state-owned enterprises that trade well below book value but have stable profitability may offer revaluation upside and investment opportunities. Other analysts say stocks that are both below book value and offer high dividend yields deserve even more attention from investors.
* The PBOC adjusted the rate on its 7-day reverse repurchase operations in the open market to 1.5%. This week, the central bank also cut the reserve requirement ratio by 0.5 percentage points.

<claimer>Source: Cailian Press</claimer>

---

# Numpy in Quantitative Finance: A Case Study [2]


Momentum and reversal are among the most important quantitative factors. There are many ways to characterize momentum, but the slope of a fitted line is arguably the most intuitive.

![](https://gcore.jsdelivr.net/gh/zillionare/images@main/images/2024/05/two-crossed-line.jpg?1)

---

In the chart above, if the two lines represent the moving-average paths of two stocks, you would clearly prefer to buy the orange one: its slope is steeper, meaning it is rising faster.

Human vision is powerful at pattern discovery. We can easily see that the orange points have a stronger upward trend. But to make a computer recognize which dataset is better, we need to fit a straight line, identify the trend line, and compare slopes. Straight-line fitting, curve fitting, and polynomial fitting are all linear regression problems.

In this chapter, we discuss straight-line fitting, moving from the most basic implementation to a vectorized version that is a hundred times faster.

## Linear Regression and Least Squares

How do you find, among a pile of random numbers, the line that best captures the hidden trend? This problem has troubled scientists since the Age of Discovery.


In that era, sailors had to determine latitude from the stars (longitude was calculated from solar observations), which required accurately describing celestial behavior based on human observations.

---

While solving error problems in celestial observations, Frenchman Adrien Marie Legendre first discovered least squares (1805). Gauss later proposed the method in his 1809 work *Theory of the Motion of Heavenly Bodies*. Finally, in 1829, he provided a theoretical proof that least squares gives the best linear regression fit. This proof is known as the Gauss-Markov theorem.

!!! info
     There was a priority dispute between Legendre and Gauss over the discovery of least squares, no less fierce than the Newton-Leibniz dispute over calculus. However, when Legendre proposed least squares, it was still a conjecture; Gauss completed the theoretical proof. Legendre was a late-18th-century mathematician ranked alongside Lagrange and Laplace, known as one of the "three Ls" (from their surnames).

Straight-line fitting (or linear regression) means finding, among a set of (x, y) points, the line that minimizes the sum of squared distances from all points to the line. In Numpy, the most common approach is to fit with `Polynomial.fit`:

```python
from numpy.polynomial import Polynomial
import matplotlib.pyplot as plt


x = np.linspace(0, 100, 100)

```

---

```python

rng = np.random.default_rng(seed = 78)
y = 0.05 * x + 2 + rng.normal(scale = 0.3, size=len(x))

# 绘制这些随机点
plt.scatter(np.arange(100), y, s=5)

# 最小二乘法拟合出趋势线
fitted = Polynomial.fit(x, y, deg=1, domain=[])
y_pred = fitted(x)
plt.plot(y_pred)

# 我们关注的斜率
b, a = fitted.coef
print("slope is {a:.3f}")
```

Many tutorials use `polyfit` for polynomial regression in Numpy. But since version 1.4, we should use the classes and methods in the `polynomial` module. `polyfit` is considered a legacy interface. Note that although `polynomial` was designed as a replacement for functions such as `polyfit`, its behavior differs significantly.

<!--Polynomial.fit是进行最小二乘法进行直线拟合的方法，它得到的是一个Polynomial对象，该对象具有__call__属性，传入x坐标就能得到对就的y-->

With `Polynomial.fit`, note that we passed two parameters: `deg=1` and `domain=[]`.

We specify `deg=1` because we want to fit the (x, y) points with a straight line; for a quadratic curve, use `deg=2`, and so on for higher-degree curves.

---

`domain` is optional. If omitted, it does not affect the prediction line we later obtain via fitted(x), but it does affect the slope we want (line 19). If we omit `domain = []` here, the coefficients we get will be [2.47, 4.57], far from the [0.05, 2] used when generating the data. When we specify `domain = []`, the fitted line's coefficients return to the expected [0.05, 2].

!!! tip
    We can also call `fit` like this:
    ```python
    fitted = Polynomial.fit(x, y, deg=1, window=(min(x), max(x)))
    intercept, slope = fitted.coef
    print(f"slope is {slope:.3f}")
    ```

    Or:
    ```python
    fitted =  Polynomial.fit(x, y, deg=1)
    intercept, slope = fitted.convert().coef
    print(f"slope is {slope:.3f}")
    ```

    convert is a transformation function that shifts and scales domain and window.


<!--Polynomial.fit与polyfit在行为上有较大的不同。polyfit返回的是系数，残差等数据，Polynomial.fit返回的是一个对象，系数、残差等数据要通过这个对象的属性来进一步获取。二、系数的顺序不同。polyfit是降幂排列；Polynomial是升幂排列。三、系数不同。Polynomial.fit返回的对象，自动将作用域和窗口平移缩放到了[-1,1]区间-->


Linear regression is a very common technique, with similar implementations in libraries such as scipy, sklearn, and statsmodels.

---

For this reason, computing a slope factor from prices or moving averages is technically straightforward.

But what if we need rolling linear regression? That takes a bit more skill.

## Rolling Linear Regression

Rolling linear regression takes a time series $T$ and a rolling window $win$ and computes another time series $S$ such that

$$
S_i = Slope(T_{[i-win+1, i-win+2, ..., i]})
$$

The simplest, most direct implementation uses a loop:

```python
from numpy.polynomial import Polynomial
import matplotlib.pyplot as plt


x = np.linspace(0, 100, 100)
y = np.sin(x/10) + x/10

# 曲线拐点
flags = np.sign(np.diff(np.diff(y)))
pivots = np.argwhere(flags[1:] != flags[:-1]).flatten()

plt.plot(y)

win = 10
S = []
```

---

```python
for i in range(win, len(y)):
    xi = x[i-win:i]
    yi = y[i-win:i]
    fitted = Polynomial.fit(xi, yi, deg=1, domain=[])
    S.append(fitted.coef[1])

    if i in pivots:
        xj = x[i-win-10:i+10]
        y_pred = fitted(xj)
        plt.plot(xj, y_pred, '--')

print(S)
```

This code computes the slope of the fitted line over the past 10 points starting from the 10th period, and draws tangent lines at turning points of the curve. These tangents are generated from the parameters of the fitted lines.

![](https://gcore.jsdelivr.net/gh/zillionare/images@main/images/2024/05/xplussinx.jpg)

---

Here we generate the curve using the equation `x + sin(x)`. You will notice that the resulting curve looks somewhat like stock-price fluctuations. That is not surprising: price fluctuations can naturally be decomposed into a DC component plus a superposition of many sine waves. The DC component reflects the company's ability to continue operating, while the sine waves reflect the traces left by various short-term speculative funds operating in the stock.

Back to the main topic. Now let's remove the plotting and measure how long this code takes to run:

```python
x = np.linspace(0, 100, 100)
y = np.sin(x/10) + x/10

def moving_lsq(ts, win: int):
    x = np.arange(len(ts))
    S = []
    for i in range(win, len(ts)):
        xi = x[i-win:i]
        yi = ts[i-win:i]
        fitted = Polynomial.fit(xi, yi, deg=1, domain=[])
        S.append(fitted.coef[1])
    return S

%timeit moving_lsq(y, 10)
```

Ninety loop iterations took 25 ms in total. Given that China A-shares have more than 5,000 stocks, computing all of them once would take more than 2 minutes.

---

To speed up this computation, we must turn to vectorization. But this time there is no magic API to call; we have to roll up our sleeves, start by understanding the underlying mathematics, and build our own implementation.

## Vectorization

Consider a linear regression with `m` points. For each point, we have:

![](https://gcore.jsdelivr.net/gh/zillionare/images@main/images/2024/05/linear-regression-group.jpg)

If all points lie exactly on the same line, the following matrix equation holds:

$$
Y = A\beta + b
$$

Here $A$ is X, and $\beta$ is the coefficient to solve for:

$$
\beta = {(A^TA)}^{-1}A^TY
$$

---

For the derivation, see [Python Programming and Numerical Methods: A Guide for Engineers and Scientists](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter16.04-Least-Squares-Regression-in-Python.html)

We can verify this formula manually:

```python
x = np.linspace(0, 9, 10)
y = x + np.sin(x/10)

win = 10

A = np.arange(win).reshape((win,1))
pinv = np.dot(np.linalg.inv(np.dot(A.T, A)), A.T)
alpha_1 = np.dot(pinv, y[:, np.newaxis]).item()
alpha_2 = Polynomial.fit(x, y, deg=1, domain=[]).coef[1]

np.isclose(alpha_1, alpha_2, atol=1e-2)
```

We solved for the slope using two methods; the results show that, under an absolute error tolerance of 1e-2, they are the same.

Note that on line 7 we used the odd variable name `pinv`. This is because numpy.linalg has a function of the same name that computes exactly ${(A^TA)}^{-1}A^T$.

So far, however, we have only replicated what Polynomial.fit does. How can we compute the fitted-line slopes for all rolling windows in one go?

---

Note that we compute the slope through matrix multiplication. In Numpy, matrix multiplication is naturally vectorized. On line 7, `pinv` is a (1,10) matrix, while `y` is a (10,) vector. If we can stack the `pinv` matrices corresponding to each rolling window and also stack `y` into a matrix, we can compute all slopes at once via matrix multiplication.

Let's start with `y`. When we slide over `y = np.arange(5)` with a window of 3, we actually get the following matrix:

$$
\begin{bmatrix}0&1&2\\1&2&3\\2&3&4\\\end{bmatrix}
$$

To obtain this matrix, we can use fancy indexing:

```python
y[
    [0, 1, 2],
    [1, 2, 3],
    [2, 3, 4]
]
```

Therefore, to build the matrix of y values under a rolling window, we only need to construct this fancy-index matrix. The good news is that the fancy-index matrix is highly regular:

---

```python
def extract_windows_vectorized(array, win:int):
    start = 0
    max = len(array) - win + 1
    
    sub_windows = (
        start +
        # expand_dims are used to convert a 1D array to 2D array.
        np.expand_dims(np.arange(win), 0) +
        np.expand_dims(np.arange(max), 0).T
    )

    return array[sub_windows]

arr_1d = np.arange(10, 20)

extract_windows_vectorized(arr_1d, 4)
```

If this method seems hard to understand, Numpy already provides a function called `as_strided` that does exactly what we need in one step and is about twice as fast as the method above:

```python
from numpy.lib.stride_tricks import as_strided

y = np.arange(3, 10)
stride = y.strdies[0]

win = 4
shape = (len(y) - win + 1, win)
strides = (stride, stride)
as_strided(y, shape, strides)
```

The matrix `pinv` is generated from x. If the time series y is 100 periods long, then x ranges from 0 to 99.

---

Here $[x0, x1, ..., x_{win-1}]$ corresponds to $[y0, y1, ..., y_{win-1}]$, $[x1, x2, ..., x_{win}]$ corresponds to $[y1, y2, ..., y_{win}]$, and $[x_{-win}, x_{-win+1}, ... x_{-1}]$ corresponds to $[y_{-win}, y_{-win+1}, ..., y_{-1}]$.

Therefore, the coefficient matrix $A$ we need to construct is:

```python
A = as_strided(np.arange(len(y)), shape, strides)
pinv = np.linalg.pinv(A)
```

The regression calculation that follows is the same as before:

```python
alpha = pinv.dot(y).sum(axis = 0)
```

The complete code is as follows:

```python
def moving_lsq_vector(ts, win:int):
    stride = ts.strides[0]

    strides = (stride, stride)
    shape = (win,len(ts)-win+1)
    A = as_strided(np.arange(len(ts)), shape= shape, strides=strides)
    pinv = np.linalg.pinv(A)
    y = as_strided(ts, shape=shape, strides = strides)
    
    return pinv.dot(y).sum(axis=0)
```

This version is 100 times faster than the previous one using Polynomial.fit plus a loop. You may have guessed that 100x is roughly the number of loop iterations. That is the cost of looping.

---

Now, can we use the same approach to speed up other calculations? The answer is obviously yes. Suppose you want to quickly compute the 5-day average over the past 10 days for 5,000 stocks. After obtaining the last 14 days of prices for these stocks, you form a (5000, 14) matrix $A$. Now all we need to do is reshape this matrix into a 3D array and then multiply it by a convolution kernel:

```python
from numpy.typing import NDArray
def batch_move_mean(A: NDArray, win:int)->NDArray:
    """批量计算移动平均线

    Args:
        A: (m*n)的价格矩阵。m为股票支数
        win: 移动平均窗口
    Returns:
        （m * (n-win+1))的矩阵.
    """
    kernel = np.ones(win)/win
    
    s0, s1 = prices.strides
    m, n = prices.shape

    pm = as_strided(prices, shape=(m, n-win + 1, win), strides=(s0, s1, s1))
    return np.dot(pm, kernel.T).squeeze()
```

We test it with the following code:

```python
prices = np.array([
    np.arange(0, 14),
    np.arange(10, 24)
])

batch_move_mean(prices, 5)
```
---

The output is:

```
array([[ 2.,  3.,  4.,  5.,  6.,  7.,  8.,  9., 10., 11.],
       [12., 13., 14., 15., 16., 17., 18., 19., 20., 21.]])
```

Exactly as expected. But lightning fast.

## A Side Note

Should a fitted trend line be used as a momentum factor? This is a topic worth discussing in depth. The biggest problem with a slope factor is that not every time series has a clear trend. Mathematically, if the fitting residual is large, it means the time series has not yet formed a clear trend, so the slope factor should not be used. Another issue is the old problem of linear regression: individual outliers can strongly influence the fit. Should the fitted line minimize the sum of distances from all points to the line, or should it make the distances from most points smaller (even if the total is larger than the former)?

## Conclusion

We discussed how to perform linear regression (straight-line fitting) with numpy and introduced the latest polynomial API. Then we showed how to use matrix operations for vectorization.

---

The key idea is to use `as_strided` to raise the array's dimensionality and then perform matrix operations on the higher-dimensional array to achieve vectorization. We used the same idea to compute moving averages for 5,000 stocks in one pass. You also saw a practical example of fancy indexing. This chapter contains many techniques and serves as a summary of the preceding chapters.

<about/>

---

## "Factor Investing and Machine Learning Strategies" Course Is Now Open!

![](https://gcore.jsdelivr.net/gh/zillionare/images@main/images/hot/course/factor-ml/1.png)

---

## Clear Goals, Strong Sense of Achievement

![](https://gcore.jsdelivr.net/gh/zillionare/images@main/images/hot/course/factor-ml/2.png)

---

## Why QuanTide's Course Is Worth It

![](https://gcore.jsdelivr.net/gh/zillionare/images@main/images/hot/course/factor-ml/3.png)
