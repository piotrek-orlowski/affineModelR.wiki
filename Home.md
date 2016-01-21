### affineModelR

The package provides functions which build affine jump-diffusion model specifications, and which allow to evaluate the system's moment generating function (or characteristic function) along with its derivative in the first argument.

### purpose

The package was built for the purpose of working with equity option price modeling. The most important consequence of this choice is that the when specifying a model, it is assumed that the first factor takes values in R (logarithm of the stock price), while the other factors (arbitrary number) take values in R+, i.e. they are stochastic volatility factors. If the first factor is ignored, the package can be used to work with term structure models.

New specifications can be added by modifying the `ODEstructs.R` file, which transforms model parameters to a collection of vectors and matrices compatible with the ODE solver. Adding different jump specifications requires the addition of `C++` code for the value and derivatives of the jump transform (see DPS(2000)).

### sources
Duffie, Pan and Singleton (2000), Econometrica, Transform Analysis and Asset Pricing for Affine Jump-Diffusions,

Duffie, Filipović and Schachermayer (2003), Annals of Applied Probability, Affine Processes and Applications in Finance.

