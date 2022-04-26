#  Statistical modeling in `pymc3` 

## Modeling timeseries with measurement noise

`pymc3` has a `timeseries` [module](https://docs.pymc.io/en/v3/api/distributions/timeseries.html) with models for various kinds of stochastic processes, including Gaussian random walks and autoregressive processes.  The distributions can be used either as likelihood functions or priors.  To model timeseries with measurement noise, you can use a hierarchical model in which you specify the timeseries as a _prior_ (rather than a likelihood), and then specify your likelihood function based on your measurement noise.  For example, to model an AR(1) process in `pymc3` _without_ measurement noise, you would use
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

# emcee

# Editing the wiki:

- GitHub wiki [strips the html download attribute](https://stackoverflow.com/a/46938081) from links, so while you can link to the raw content of a file in the repository, clicking on the link will generally display the file in the user's browser.  The user then has to manually save the file or right click the link and choose "Save as..." One way to get around this problem is to create a new release, upload the files to be linked as assets, and link to each asset using the relative link format `../releases/latest/download/[filename]`.

- Note also that the relative link format above won't resolve when using the Preview, but it will resolve when the page is published.



