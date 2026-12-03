---
type: concept
tags: [optimization, regularization, model-development, overfitting]
---

# Regularization and Optimization for Trading Systems

Parameter optimization is unavoidable in most trading systems: moving average lookbacks, threshold levels, model weights. But naive optimization maximizes in-sample performance, which almost always means overfitting. Regularization is the principled approach to optimization that controls model complexity while still fitting genuine patterns.

[[testing-and-tuning-market-trading-systems]] covers two distinct optimization tools: elastic net regularization for linear predictive models, and differential evolution for general nonlinear optimization.

## Regularized Linear Models (Elastic Net)

### The Problem with Ordinary Linear Regression

Standard OLS regression finds the set of predictor weights that minimizes squared prediction error on training data. With many predictors and moderate data, OLS tends to:
- Assign large positive weights to some correlated predictors and large negative weights to others, creating an unstable, finely balanced model
- Fit noise patterns alongside genuine patterns
- Include all predictors even when most are irrelevant

### The Regularized Objective

Instead of minimizing squared error alone, minimize squared error *plus* a penalty term that grows with the size and number of the coefficients:

```
Regularized Error = Mean Squared Error + 2λ × Pα(β)
```

Where the penalty function Pα is the elastic net:

```
Pα(β) = (1-α)/2 × Σβ²  +  α × Σ|β|
         (ridge penalty)      (LASSO penalty)
```

Two hyperparameters control the model:
- **λ (lambda):** Controls the strength of regularization. λ=0 gives ordinary OLS; λ→∞ forces all weights to zero (always-predict-the-mean).
- **α (alpha):** Controls the type of penalty. α=0 is pure ridge; α=1 is pure LASSO; 0 < α < 1 is the elastic net.

### Ridge vs. LASSO Behavior

**Ridge (α=0):** With correlated predictors, distributes weights roughly equally across all of them. No predictor is excluded; all receive small, similar weights. Good when you believe most predictors contribute something.

**LASSO (α=1):** With correlated predictors, picks one representative from each correlated group and zeroes out the others. Produces sparse models with automatic variable selection. Good for the "spaghetti-on-the-wall" situation with many candidate indicators — LASSO will identify which handful are genuinely useful.

**Elastic net (0 < α < 1):** Best of both worlds in most trading applications. The amount of sparsity (how many predictors are zeroed out) increases monotonically as α increases from 0 to 1. Developers can set α to get the desired degree of sparsity.

One caution: pure LASSO (α=1) becomes numerically unstable when two predictors are perfectly correlated (it cannot choose between them). Setting α=0.95 or similar produces nearly identical results without instability.

### The Lambda Path

Rather than choosing λ in advance, compute solutions across a descending path from λ_max (all weights zero) down to some small λ. As λ decreases, predictors enter the model one by one (in LASSO-like behavior) or gradually increase their weights (in ridge-like behavior). This produces a "regularization path" that reveals:
- Which predictors enter the model first (most robust)
- Which predictors only appear at low regularization (likely fitting noise)

### Choosing Lambda via Cross-Validation

With the lambda path computed, use k-fold cross-validation to select the λ that minimizes OOS prediction error. This is the one place where cross-validation is appropriate: we are selecting a hyperparameter, not evaluating final system performance, so there is no data contamination issue as long as final performance evaluation is done on a truly separate holdout set.

### Making Linear Models Nonlinear

Regularized linear regression can handle nonlinear relationships by adding polynomial terms, interaction terms, or other nonlinear transformations of the original predictors as additional inputs. With LASSO-style regularization (high α), only the genuinely useful nonlinear terms will survive with nonzero weights — the model performs automatic nonlinear feature selection.

## Differential Evolution

For trading systems that cannot be expressed as linear models — arbitrary rule-based systems, complex thresholds, combinatorial logic — differential evolution (DE) provides a universal nonlinear optimizer.

### How It Works

DE is a population-based evolutionary algorithm:

1. **Initialize:** Create a population of random parameter vectors (candidate solutions)
2. **Mutate:** For each candidate, create a trial vector by combining three randomly chosen other candidates with a scaling factor
3. **Crossover:** Mix the trial vector with the original candidate at a specified mixing rate
4. **Select:** Replace the original candidate with the trial vector if the trial vector has better performance
5. **Repeat** until convergence or a maximum iteration count

DE requires no gradient information, no continuity, no convexity. It can optimize any function that can be evaluated, making it applicable to:
- Traditional rule-based trading systems with arbitrary parameter combinations
- Systems with discrete parameters (e.g., lookback periods that must be integers)
- Systems with many local optima where gradient methods would get stuck

### DE vs. Grid Search and Exhaustive Optimization

Grid search evaluates all combinations on a fixed grid. With K parameters each taking N values, grid search requires N^K evaluations. For K=10 parameters and N=20 values, this is 20^10 ≈ 10^13 evaluations — computationally infeasible.

DE converges in far fewer evaluations by intelligently exploring the parameter space, guided by information from the current population about which regions are promising.

### Regularization in Nonlinear Systems

Unlike linear models, there is no analytic regularization for nonlinear systems. The practical equivalent is:
- Limiting the number of optimizable parameters
- Using wide, coarse parameter grids
- Requiring minimum performance on multiple OOS folds before accepting parameters
- Using [[permutation-tests]] to verify the optimization is finding genuine patterns, not noise

## Post-Optimization: Bias Estimation and Parameter Sensitivity

After optimization, two diagnostic tools help assess system quality:

**Stochastic bias estimation (StocBias):** During the optimization search, records the IS performance of every parameter set tried, along with the OOS performance. After optimization, compares the distribution of IS performances to the distribution of corresponding OOS performances. The gap is an estimate of training bias — how much the optimized IS performance overstates genuine future performance.

**Parameter sensitivity curves:** Plot system performance as a function of each individual parameter while holding the others fixed at their optimal values. A robust system shows a broad, smooth performance peak — the optimum is in the center of a wide flat region. A fragile system shows a sharp, narrow peak that quickly deteriorates. Sharp peaks indicate the system has been precisely tuned to historical noise. The sensitivity analysis also reveals which parameters matter most (steep curves) and which are essentially irrelevant (flat curves).

## See Also

- [[overfitting]] — the problem regularization solves
- [[data-snooping]] — why model selection must be based on OOS performance
- [[performance-metrics]] — profit factor as the preferred optimization criterion
- [[permutation-tests]] — validating that optimization finds genuine patterns
