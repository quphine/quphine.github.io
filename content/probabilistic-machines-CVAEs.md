---
title: Probabilistic Machines - CVAEs
date: 2025-12-14
tags:
  - probabilistic-DL
  - probabilistic-machines
---
## Introduction
Probabilistic machines are those that are equipped with methods that enable them to help us approach ill-posed problems (Where one input may have multiple solutions) better. In contrast to a deterministic machine, where we are guaranteed to get the exact same output for a given input, a probabilistic machine has a stochastic element, which when utilized properly realizes one solution from the set of multiple solutions in each draw (The event of an inference being drawn). 

## The Problem 
Suppose we intend to solve an ill-posed problem and the dataset we've been given is a collection of $(x_{i},y_{ik})$ pairs where we only have one correct solution and it is not an exhaustive collection of all possible solutions. This poses a significant problem, as classical and deterministic machines do not try to understand the existence of multiple solutions, rather they just return a blurry average (test case: RMSE) of all the correct solutions. This is described in [[mode-averaging]]. To address this problem, this article describes the base idea of a simple probabilistic machine, a Conditional Variational Autoencoder. 

> Throughout this article we consider the example problem where each $x_{i}$ corresponds to exactly four $y_{ik}$, i.e. $\{y_{i1}, y_{i2}, y_{i3}, y_{i4}\}$ 
---
## Establishing an Aim
Our ultimate aim is to design a machine that is capable of distinguishing between the four plausible solutions for a given $x_{i}$, and return exactly one solution among the four. We call this machine the decoder ($f_{\theta}$). The decoder takes in a stochastic latent representation vector ($z$) and the input ($x$) and returns one of the plausible outputs ($y_{k}$). 
$$
(x, z) \xrightarrow{f_\theta} y_k \tag{1}
$$
The random latent vector ($z$) has a zero mean, unit variance Gaussian PDF (Probability density function - $p(z)$) at the time of inference. The ideology is simple. Consider the graph of the PDF. Divide the graph into four segments such that each segment has equal area. Define an injection between the four segments and the four possible solutions. 

>Our updated aim is to design a machine that takes in a sampled random vector $z$ ∼ $\mathcal{N}(0,1)$ and an input $x$, and outputs $y$ (One solution among the many) depending on the region from which $z$ is sampled from its PDF. 

## CVAE - Training
To achieve our aim, we will have to train our machine ($f_{\theta}$) in such a way that it warps a single Gaussian ($z$) into a multi-modal (here a tetra-modal) Gaussian mixture that represents $y$. If $p(z)$ is a rubber sheet that covers a vacuum surface with an incompressible fluid of unit volume, then $f_{\theta}$ tends to pinch select points (that correspond to the four solutions) and increase the probability density at those points to 1/4 (or 1/k if there were k possible solutions). In the process the density depletes at all other points and approaches zero. 

In fact the ideal graph of $p(y|x)$ is four Dirac deltas of weight 1/4, at the points where $y$ corresponds to any of $\{y_{i1}, y_{i2}, y_{i3}, y_{i4}\}$. This ensures that whenever we sample from $p(y|x)$, we have a 1/4 chance that it is one among the four solutions. 

### A Guide - Scaffold
To tune $f_{\theta}$ such that it does what is expected, we require a guiding mechanism that teaches it the injective mapping between the different regions of $q_{\phi}(z|x_{i},y_{ik})$ and the solutions. The following consequences are bestowed, if we proceed without any guidance.
- If we blindly sample values of $z$, feed it along with a training sample $x_{i}$, then there is no clear region learnt for the four forms of solutions. 
- Therefore, it may once again result in mode averaging as a sample from one region may be fed with an irrelevant sample.

Hence, a guiding mechanism effectively distinguishes and allocates different regions for different solutions and prevents mode averaging. 

We introduce a scaffold (A temporary mechanism that helps during training), the Encoder ($g_{\phi}$). This takes in ($x_{i}, y_{ik}$) as its inputs and outputs a PDF that describes the random vector $z$, i.e. $\mathcal{N}(\mu, \Sigma)$ - The outputs are the mean and the variance ($q_{\phi}(z|x_{i},y_{ik})$). Because $g_{\phi}$ has access to both $x_{i}$ and $y_{ik}$, it can efficiently generate $q_{\phi}(z|x_{i},y_{ik})$, that are limited to a certain region and is different for the four solutions.  

### The Loss Function
Consider $p_{\theta}(y_{k}|x)$. During inference, we only include $f_{\theta}$ in our machine and discard the encoder (scaffold). So it is only correct for our loss function to be set such that it correctly optimises $\theta$. Our primary target is to maximise probability density $p_{\theta}(y|x) \,\, \forall y\in \{y_{i1}, y_{i2}, y_{i3}, y_{i4}\}$ ($p_{\theta}(y_{ik} |x_{i})$)

All we have is one among the four solutions $y_{ik}$ and $x_{i}$, and we know that during inference $p(z)=\mathcal{N}(0,I)$. Also, we can obtain $q_{\phi}(z\,|\,y_{ik},x_{i})$ and $p_{\theta}(y_{ik}\,|\,z,x_{i})$ from the encoder and decoder during training. Therefore, the following holds true.
$$
p_\theta(y_{ik} \mid x_i) = \int p_\theta(y_{ik} \mid x_{i}, z)\,p(z)\,dz \tag{2}
$$
Now, we will have to express this integral in terms of known objects. This is accomplished using the [[evidence-lower-bound]], which provides us with a function that is always lesser than the logarithm of the integral. Hence, we have, 
$$
\log\left(p_{\theta}(y_{ik}|x_{i})\right)\ge\mathbb{E}_{q_{\phi}}\left[\log\left(p_{\theta}(y_{ik}\,|\,x_{i},z)\right)\right]-D_{KL}\left(q_{\phi}(z\,|\,x_{i}, y_{ik})\,||\,p(z)\right) \tag{3}
$$
This is evaluable and is a smooth function. Let us denote the RHS of the inequality as $\operatorname{ELBO}(\phi, \theta;\, x_i, y_{ik})$. Because our aim is to maximise the PDF at all solution points, we will have to sum this expression over all $k$ (If we know all the solutions). Our loss function (Ideal/hypothetical) can be finally stated as, 
$$
-\sum_{k=1}^{4} \operatorname{ELBO}(\phi, \theta;\, x_i, y_{ik}) \tag{4}
$$
with a negative sign as the loss function is minimised. (ELBO has to be maximised)

But obviously this is not possible in a real dataset, given the fact that we are unaware of the number of/all possible solutions to a given input. In such cases, we simply sum over all points in the mini-batch. This is described in [[space-warping & continuity]]. 

### Enforcing $p(z)$
It seems as if we haven't taught the decoder machine that its input will simply be a stochastic latent vector sampled from $\mathcal{N}(0,I)$. A question might arise, 

>"The encoder might return a distribution for $z$ with any mean and variance, but during inference, we only plan to use zero mean and unit variance. How is that logical? "

But here comes the catch, we did already enforce it in the loss function by specifying in the definition of $p_{\theta}(y_{ik}\,|\,x_{i})$. It is viewed as the marginal distribution after integrating out $z$, whose $p(z)=\mathcal{N}(0, I)$. If the encoder places, $z$ at say $\mu=-55, \sigma=1$ (say z is 1 dimensional), and the decoder learns it correctly relating it to one type of solution, it still would be greatly penalised (This follows from the KL divergence term). This is because, the loss has $p(z)$ in its expression evaluates to near zero (Gaussian, $\propto e^{-\frac{55^2}{2}}$) despite $p_{\theta}(y_{ik}\,|\,x_{i}, z)$ being a high value (which would indicate the decoder has associated that region of z space to a particular solution type). 

If we look at this from the loss function point of view, the second term (the [[kl-divergence]] loss) is responsible for constraining the encoder output to stay closer to the standard normal distribution $\mathcal{N}(0,I)$.

Therefore, it is correct for us to conclude that the encoder-decoder pair is penalised in a way that $g_{\phi}$ tends to produce $q_{\phi}(z\,|\,x_{i}, y_{ik})$, that are inside the bell curve $p(z)$. 

### The Intractability Of $p_{\theta}(y_{ik}\,|\,x_{i})$
One might think it is possible to directly calculate $p_{\theta}(y_{ik}\,|\,x_{i})$ without needing to involve the inequality. A valid thought might be,

>Given the integral expression in equation 2, we can approximate $p_{\theta}(y_{ik}\,|\,x_{i})$ by repeatedly sampling multiple $z$ from $p(z)$. This will reveal a histogram (With the frequency of occurrence in the y axis and the value of $y_{ik}$ in the x axis provided it is one dimensional) which when normalised with the number of samples times the bin width yields $p_{\theta}(y_{ik}\,|\,x_{i})$.

In fact the above mentioned method is very closely tied to Monte-Carlo Integration. But this method is not feasible owing to the following reasons, 
- It is computationally very intensive as the $z$ domain is huge
- The curse of dimensionality-We will have to sample multiple times and this number increases exponentially with the dimension of the stochastic latent vector
- The process is not differentiable-it is a counting process (Histogram) and is not 'smooth' and hence gradients cannot flow backwards

And that is why we rely on the lower bound for optimisation.
## CVAE - Inference
Unlike the training process, the inference does not involve complex underlying mechanics. We pack our trained decoder ($f_{\theta}$) into our final machine, that takes in the input $x$ and a stochastic vector $z$ sampled from $\mathcal{N}(0,I)$ and returns one among the many (if it exists) solutions that corresponds to the $x$. Note that we have discarded the Scaffold. 
## Architecture Summary
$$
(x_i, y_{ik}) \xrightarrow{g_\phi} z \,;\; (z, x_i) \xrightarrow{f_\theta} y_{ik} \quad (\text{Training})\\
(z, x) \xrightarrow{f_\theta} y_k \,;\; z \sim \mathcal{N}(0, I) \quad (\text{Inference})
$$
