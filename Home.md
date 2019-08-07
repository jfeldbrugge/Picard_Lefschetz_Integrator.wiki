# Picard-Lefschetz Integrator
The integrator is implemented in two steps:

1. We flow the integration domain to the thimble 
2. We evaluate the integral along the thimble

The algorithm depends on a number of variables:

* The bounds of and stepsize of the tesselation of the integration domain <a href="https://www.codecogs.com/eqnedit.php?latex=x_{min},&space;x_{max},&space;\delta" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_{min},&space;x_{max},&space;\delta" title="x_{min}, x_{max}, \delta" /></a>
* The stepsize of the flow <a href="https://www.codecogs.com/eqnedit.php?latex=\tau" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\tau" title="\tau" /></a>
* The threshold of the real part of the exponent <a href="https://www.codecogs.com/eqnedit.php?latex=h_t" target="_blank"><img src="https://latex.codecogs.com/gif.latex?h_t" title="h_t" /></a>
* The domain of the integral <a href="https://www.codecogs.com/eqnedit.php?latex=\mu_{min},&space;\mu_{max},&space;\Delta\mu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_{min},&space;\mu_{max},&space;\Delta\mu" title="\mu_{min}, \mu_{max}, \Delta\mu" /></a>
* The accuracy goal of the integrator <a href="https://www.codecogs.com/eqnedit.php?latex=p" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p" title="p" /></a>

## Flowing the integration domain
We consider an example of a lens described in the Readme page, 

<a href="https://www.codecogs.com/eqnedit.php?latex=\Psi(\mu;\nu)=\sqrt{\frac{\nu}{\pi}}\int&space;e^{i\phi(x;\mu)\nu}\mathrm{d}x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\Psi(\mu;\nu)=\sqrt{\frac{\nu}{\pi}}\int&space;e^{i\phi(x;\mu)\nu}\mathrm{d}x" title="\Psi(\mu;\nu)=\sqrt{\frac{\nu}{\pi}}\int e^{i\phi(x;\mu)\nu}\mathrm{d}x" /></a>

with the exponent 

<a href="https://www.codecogs.com/eqnedit.php?latex=i\phi(x;\mu)\nu&space;=&space;i&space;\left[(x-\mu)^2&space;&plus;&space;\frac{\alpha}{1&plus;x^2}&space;\right&space;]\nu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?i\phi(x;\mu)\nu&space;=&space;i&space;\left[(x-\mu)^2&space;&plus;&space;\frac{\alpha}{1&plus;x^2}&space;\right&space;]\nu" title="i\phi(x;\mu)\nu = i \left[(x-\mu)^2 + \frac{\alpha}{1+x^2} \right ]\nu" /></a>

where <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha&space;=&space;2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha&space;=&space;2" title="\alpha = 2" /></a>. We write the exponent in terms of a real and an imaginary part

<a href="https://www.codecogs.com/eqnedit.php?latex=i\phi(x;\mu)&space;=&space;h(x;\mu)&space;&plus;&space;i&space;H(x;\mu)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?i\phi(x;\mu)&space;=&space;h(x;\mu)&space;&plus;&space;i&space;H(x;\mu)" title="i\phi(x;\mu) = h(x;\mu) + i H(x;\mu)" /></a>

and start the analysis by approximating the real line by a number of line segments <a href="https://www.codecogs.com/eqnedit.php?latex=(x_0,x_1),&space;(x_1,x_2),&space;\dots,&space;(x_{n-1},x_n)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(x_0,x_1),&space;(x_1,x_2),&space;\dots,&space;(x_{n-1},x_n)" title="(x_0,x_1), (x_1,x_2), \dots, (x_{n-1},x_n)" /></a> ranging from <a href="https://www.codecogs.com/eqnedit.php?latex=x_0=x_{min}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_0=x_{min}" title="x_0=x_{min}" /></a> to <a href="https://www.codecogs.com/eqnedit.php?latex=x_n=x_{max}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_n=x_{max}" title="x_n=x_{max}" /></a> with steps <a href="https://www.codecogs.com/eqnedit.php?latex=\delta" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\delta" title="\delta" /></a>. We implement the flow of the thimble 

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\partial&space;\gamma_\lambda(x)}{\partial&space;\lambda}&space;=&space;-&space;\nabla_x&space;h[\gamma_\lambda(x))]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\partial&space;\gamma_\lambda(x)}{\partial&space;\lambda}&space;=&space;-&space;\nabla_x&space;h[\gamma_\lambda(x))]" title="\frac{\partial \gamma_\lambda(x)}{\partial \lambda} = - \nabla_x h[\gamma_\lambda(x))]" /></a>

by displacing the points <a href="https://www.codecogs.com/eqnedit.php?latex=x_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_i" title="x_i" /></a> using the Euler method

<a href="https://www.codecogs.com/eqnedit.php?latex=x_i&space;\mapsto&space;x_i&space;-&space;\|\nabla_x&space;h[x_i]&space;\|&space;\tau" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_i&space;\mapsto&space;x_i&space;-&space;\|\nabla_x&space;h[x_i]&space;\|&space;\tau" title="x_i \mapsto x_i - \|\nabla_x h[x_i] \| \tau" /></a>

Note that this naive implementation of the flow does not suffice to flow the original integration domain to the thimble, as the points flow towards the poles of the exponent. We amend the flow with the following rules:

* When the distance between neighboring points <a href="https://www.codecogs.com/eqnedit.php?latex=|x_i-x_{i&plus;1}|" target="_blank"><img src="https://latex.codecogs.com/gif.latex?|x_i-x_{i&plus;1}|" title="|x_i-x_{i+1}|" /></a> exceed the distance <a href="https://www.codecogs.com/eqnedit.php?latex=\delta" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\delta" title="\delta" /></a>, we replace the segment  <a href="https://www.codecogs.com/eqnedit.php?latex=(x_i,x_{i&plus;1})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(x_i,x_{i&plus;1})" title="(x_i,x_{i+1})" /></a> by the two segments 

   <a href="https://www.codecogs.com/eqnedit.php?latex=\left(x_i,&space;\frac{x_i&plus;x_{i&plus;1}}{2}\right)&space;,&space;\left(\frac{x_i&plus;x_{i&plus;1}}{2}&space;,x_{i&plus;1}\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\left(x_i,&space;\frac{x_i&plus;x_{i&plus;1}}{2}\right)&space;,&space;\left(\frac{x_i&plus;x_{i&plus;1}}{2}&space;,x_{i&plus;1}\right)" title="\left(x_i, \frac{x_i+x_{i+1}}{2}\right) , \left(\frac{x_i+x_{i+1}}{2} ,x_{i+1}\right)" /></a>

* When the real part of the point <a href="https://www.codecogs.com/eqnedit.php?latex=x_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_i" title="x_i" /></a> lies outside the interval <a href="https://www.codecogs.com/eqnedit.php?latex=[x_{min},x_{max}]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?[x_{min},x_{max}]" title="[x_{min},x_{max}]" /></a>, we remove the corresponding line segment.

* When the real part of the exponent evaluated in the point <a href="https://www.codecogs.com/eqnedit.php?latex=x_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_i" title="x_i" /></a> drops below the threshold, <a href="https://www.codecogs.com/eqnedit.php?latex=h(x_i)&space;<&space;h_{t}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?h(x_i)&space;<&space;h_{t}" title="h(x_i) < h_{t}" /></a>, we remove the corresponding line segment. 

This algorithm flows the original integration domain to the Lefschetz thimble, as we see in the figure.

[[figures/Flow.gif]]

## Integrating along the thimble
Given a coarse approximation of the Lefschetz thimble, we approximate the integral with the finite sum, using the trapezoidal rule

<a href="https://www.codecogs.com/eqnedit.php?latex=\sqrt{\frac{\nu}{\pi}}\sum_i&space;\frac{1}{2}&space;\left(e^{i\phi(x_i;\mu)\nu}&plus;e^{i\phi(x_{i&plus;1};\mu)\nu}&space;\right&space;)(x_{i&plus;1}-x_i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sqrt{\frac{\nu}{\pi}}\sum_i&space;\frac{1}{2}&space;\left(e^{i\phi(x_i;\mu)\nu}&plus;e^{i\phi(x_{i&plus;1};\mu)\nu}&space;\right&space;)(x_{i&plus;1}-x_i)" title="\sqrt{\frac{\nu}{\pi}}\sum_i \frac{1}{2} \left(e^{i\phi(x_i;\mu)\nu}+e^{i\phi(x_{i+1};\mu)\nu} \right )(x_{i+1}-x_i)" /></a>

Note that for large frequencies, <a href="https://www.codecogs.com/eqnedit.php?latex=\nu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\nu" title="\nu" /></a>, the thimble is typically too coarse. We, for this reason, refine the tesselation of the thimble by:

* removing segments for which <a href="https://www.codecogs.com/eqnedit.php?latex=h(x_i;\mu)&space;\nu&space;<&space;h_t" target="_blank"><img src="https://latex.codecogs.com/gif.latex?h(x_i;\mu)&space;\nu&space;<&space;h_t" title="h(x_i;\mu) \nu < h_t" /></a>
* subdividing the segments <a href="https://www.codecogs.com/eqnedit.php?latex=(x_i,&space;x_{i&plus;1})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(x_i,&space;x_{i&plus;1})" title="(x_i, x_{i+1})" /></a> by 

    <a href="https://www.codecogs.com/eqnedit.php?latex=\left(x_i,&space;\frac{x_i&plus;x_{i&plus;1}}{2}\right)&space;,&space;\left(\frac{x_i&plus;x_{i&plus;1}}{2}&space;,x_{i&plus;1}\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\left(x_i,&space;\frac{x_i&plus;x_{i&plus;1}}{2}\right)&space;,&space;\left(\frac{x_i&plus;x_{i&plus;1}}{2}&space;,x_{i&plus;1}\right)" title="\left(x_i, \frac{x_i+x_{i+1}}{2}\right) , \left(\frac{x_i+x_{i+1}}{2} ,x_{i+1}\right)" /></a> 

    till the integral has reached the required accuracy <a href="https://www.codecogs.com/eqnedit.php?latex=p" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p" title="p" /></a>. 

The resulting thimbles for various <a href="https://www.codecogs.com/eqnedit.php?latex=\mu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu" title="\mu" /></a> and  <a href="https://www.codecogs.com/eqnedit.php?latex=\nu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\nu" title="\nu" /></a> ranging from <a href="https://www.codecogs.com/eqnedit.php?latex=\mu_{min}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_{min}" title="\mu_{min}" /></a> to <a href="https://www.codecogs.com/eqnedit.php?latex=\mu_{max}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_{max}" title="\mu_{max}" /></a> with steps <a href="https://www.codecogs.com/eqnedit.php?latex=\Delta\mu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\Delta\mu" title="\Delta\mu" /></a> are plotted in the figure below, with <a href="https://www.codecogs.com/eqnedit.php?latex=N_s" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_s" title="N_s" /></a> the number of line segments.

[[figures/Refined.gif]]

We approximate the integral for general <a href="https://www.codecogs.com/eqnedit.php?latex=\mu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu" title="\mu" /></a> by evaluating the sum along the refined thimble, corresponding to the frequency <a href="https://www.codecogs.com/eqnedit.php?latex=\nu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\nu" title="\nu" /></a> and closest in <a href="https://www.codecogs.com/eqnedit.php?latex=\mu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu" title="\mu" /></a>. We square the resulting approximation to obtain the normalized intensity map

<a href="https://www.codecogs.com/eqnedit.php?latex=I(\mu;\nu)&space;=&space;|\Psi(\mu;\nu)|^2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?I(\mu;\nu)&space;=&space;|\Psi(\mu;\nu)|^2" title="I(\mu;\nu) = |\Psi(\mu;\nu)|^2" /></a>

consisting of a single-image region and a triple-image region with an interference pattern. The single- and triple-image regions are separated by a cusp caustic.

[[figures/Interference.png]]