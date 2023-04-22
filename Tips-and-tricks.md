#  Statistical modeling in `pymc` 

## Fitting multidimensional data sets

Sometimes you have data that is a function of more than one independent variable.  For example, the data could be a function of space and time.  You can put the data in a `DataFrame` and then pass it (converted to an array) as the `observed` parameter for your likelihood function.  You can fit an array of parameters to the data using the `shape` parameter when you specify the prior, like this (taken from the [documentation](https://docs.pymc.io/en/v3/Probability_Distributions.html#probability-distributions-in-pymc3)):
```python
with pm.Model():
    p = pm.Beta('p', 1, 1, shape=(3, 3))
```

## Variable number of observations per independent data point

If you have data in which there are a variable number of observations at each value of the independent variable (say 5 measurements at time 0, then 10 measurements at time 1, etc.) you can follow the advice [here](https://discourse.pymc.io/t/passing-observations-of-varying-size-to-a-likelihood-function/3315/2) on using an index array.


## Modeling fluctuating systems

Sometimes you want to analyze data that comes from a stochastic process like Brownian motion.  You might want to infer the decay time of the fluctuations or the diffusion coefficient.  The usual approach is to calculate some function like the autocorrelation function or mean-square displacement from the data, then fit that function.  But this approach makes it tricky to calculate the uncertainties, and it bins or averages over most of the data.  A more effective approach is to model the fluctuations and fit that model directly to the data.  `pymc` has a `timeseries` [module](https://docs.pymc.io/en/v3/api/distributions/timeseries.html) that you can use to model various kinds of stochastic processes, including Gaussian random walks and autoregressive processes. 

Say you want to calculate the decay time for a fluctuating process. If the process has a single decay time, you can model it as an autoregressive process of order 1 (see [example](https://docs.pymc.io/en/v3/pymc-examples/examples/time_series/AR.html)). Or say you want to calculate a diffusion coefficient from a trajectory of a particle.  You can model the trajectory as a [`GaussianRandomWalk`](https://docs.pymc.io/en/latest/api/distributions/generated/pymc.GaussianRandomWalk.html).

## Modeling fluctuations with measurement noise

The distributions in the `timeseries` [module](https://docs.pymc.io/en/v3/api/distributions/timeseries.html) can be used either as likelihood functions or priors.  To model a fluctuating timeseries with measurement noise, you can use a hierarchical model in which you specify the timeseries as a _prior_ (rather than a likelihood), and then specify your likelihood function based on your measurement noise.  For example, to model an AR(1) process in `pymc` _without_ measurement noise, you would use
```python
with pm.Model() as ar1:
    # AR(1) coefficient (if less than 1, process is stationary)
    phi = pm.Normal("theta", 0.0, 1.0)
    # precision (1/variance) of the AR(1) noise
    tau = pm.Exponential("tau", 0.5)

    likelihood = pm.AR1("y", k=phi, tau_e=tau, observed=data)
```
With measurement noise (here, Gaussian), you would do
```python
with pm.Model() as ar1:
    # AR(1) coefficient (if less than 1, process is stationary)
    phi = pm.Normal("theta", 0.0, 1.0)
    # precision (1/variance) of the AR(1) noise
    tau = pm.Exponential("tau", 0.5)

    y = pm.AR1("y", k=phi, tau_e=tau)
    likelihood = pm.Normal("likelihood", mu=y, sigma=noise_level, observed=data)
```
This revision of the model turns the timeseries into a _latent_ variable (a vector of values) which you sample from, then marginalize over.  You can adapt this _latent-variable_ approach to other types of timeseries models and other types of noise.

## Multimodal posteriors

You can check for multimodality by using the [sequential Monte Carlo sampler](https://docs.pymc.io/en/v3/pymc-examples/examples/samplers/SMC2_gaussians.html).

## Model comparison

The [sequential Monte Carlo sampler](https://docs.pymc.io/en/v3/pymc-examples/examples/samplers/SMC2_gaussians.html) is a tempered sampler that can be used to calculate Bayes factors, marginal likelihoods, and odds ratios.  The sampler automatically calculates the log of the marginal likelihood, as explained in [the documentation notebook](https://docs.pymc.io/en/v3/pymc-examples/examples/diagnostics_and_criticism/Bayes_factor.html#Sequential-Monte-Carlo).

## Models that rely on existing python code

When your model relies on functions from other packages or codebases, these functions will often be written using `numpy` functions, and you may not want to re-implement the entire codebase in your `pymc` model.  You can instead use a [black-box likelihood function](https://www.pymc.io/projects/examples/en/latest/case_studies/blackbox_external_likelihood_numpy.html). Here you defined a `PyTensor Op` that wraps the function, so that you can use it with `pymc`.  The downside is that automatic differentiation won't work if you don't rewrite the function using `PyTensor` instead of `numpy` operations. But you will still be able to sample, albeit with a slower sampler than the NUTS sampler.

# `emcee`

## Model comparison

You can do model comparison in `emcee` through thermodynamic integration using the [parallel tempered sampler](https://emcee.readthedocs.io/en/v2.2.1/user/pt/).  The sampler was removed in version 3 but is available in version 2.2.1, which is installed by default in the `phys201` environment.

# Editing the wiki

- GitHub wiki [strips the html download attribute](https://stackoverflow.com/a/46938081) from links, so while you can link to the raw content of a file in the repository, clicking on the link will generally display the file in the user's browser.  The user then has to manually save the file or right click the link and choose "Save as..." One way to get around this problem is to create a new release, upload the files to be linked as assets, and link to each asset using the relative link format `../releases/latest/download/[filename]`.

- Note also that the relative link format above won't resolve when using the Preview, but it will resolve when the page is published.



