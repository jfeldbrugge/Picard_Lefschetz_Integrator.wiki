# Picard-Lefschetz Integrator
The integrator is implemented in two steps

1. We flow the integration domain to the thimble 
2. We evaluate the integral along the thimble

The algorithm depends on the variables

* The bounds of and stepsize of the tesselation of the integration domain <a href="https://www.codecogs.com/eqnedit.php?latex=x_{min},&space;x_{max},&space;\delta" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_{min},&space;x_{max},&space;\delta" title="x_{min}, x_{max}, \delta" /></a>
* The stepsize of the flow <a href="https://www.codecogs.com/eqnedit.php?latex=\tau" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\tau" title="\tau" /></a>
* The threshold of the real part of the exponent <a href="https://www.codecogs.com/eqnedit.php?latex=h_t" target="_blank"><img src="https://latex.codecogs.com/gif.latex?h_t" title="h_t" /></a>
* The domain of the integral <a href="https://www.codecogs.com/eqnedit.php?latex=\mu_{min},&space;\mu_{max},&space;\Delta\mu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_{min},&space;\mu_{max},&space;\Delta\mu" title="\mu_{min}, \mu_{max}, \Delta\mu" /></a>
* The accuracy goal of the integrator <a href="https://www.codecogs.com/eqnedit.php?latex=p" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p" title="p" /></a>

## Flowing the integration domain
We represent the real line by a number of line segments <a href="https://www.codecogs.com/eqnedit.php?latex=(x_0,x_1),&space;(x_1,x_2),&space;\dots,&space;(x_{n-1},x_n)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(x_0,x_1),&space;(x_1,x_2),&space;\dots,&space;(x_{n-1},x_n)" title="(x_0,x_1), (x_1,x_2), \dots, (x_{n-1},x_n)" /></a> ranging from <a href="https://www.codecogs.com/eqnedit.php?latex=x_{min}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_{min}" title="x_{min}" /></a> to <a href="https://www.codecogs.com/eqnedit.php?latex=x_{max}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_{max}" title="x_{max}" /></a> with steps <a href="https://www.codecogs.com/eqnedit.php?latex=\delta" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\delta" title="\delta" /></a>. We implement the flow of the thimble 

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\partial&space;\gamma_\lambda(x)}{\partial&space;\lambda}&space;=&space;-&space;\nabla_x&space;h[\gamma_\lambda(x))]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\partial&space;\gamma_\lambda(x)}{\partial&space;\lambda}&space;=&space;-&space;\nabla_x&space;h[\gamma_\lambda(x))]" title="\frac{\partial \gamma_\lambda(x)}{\partial \lambda} = - \nabla_x h[\gamma_\lambda(x))]" /></a>

by displacing the points <a href="https://www.codecogs.com/eqnedit.php?latex=x_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_i" title="x_i" /></a> using the Euler method

<a href="https://www.codecogs.com/eqnedit.php?latex=x_i&space;\mapsto&space;x_i&space;-&space;\nabla_x&space;h[x_i]&space;\tau" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_i&space;\mapsto&space;x_i&space;-&space;\nabla_x&space;h[x_i]&space;\tau" title="x_i \mapsto x_i - \nabla_x h[x_i] \tau" /></a>

Note that this naive implemenation of the flow does not suffice to flow the original integration domain to the thimble. We ammend the flow with the following rule:

* When the distance between neighboring points <a href="https://www.codecogs.com/eqnedit.php?latex=|x_i-x_{i&plus;1}|" target="_blank"><img src="https://latex.codecogs.com/gif.latex?|x_i-x_{i&plus;1}|" title="|x_i-x_{i+1}|" /></a> exeed the distance <a href="https://www.codecogs.com/eqnedit.php?latex=\delta" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\delta" title="\delta" /></a>, we replace the segment  <a href="https://www.codecogs.com/eqnedit.php?latex=(x_i,x_{i&plus;1})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(x_i,x_{i&plus;1})" title="(x_i,x_{i+1})" /></a> by the two segments 

   <a href="https://www.codecogs.com/eqnedit.php?latex=\left(x_i,&space;\frac{x_i&plus;x_{i&plus;1}}{2}\right)&space;,&space;\left(\frac{x_i&plus;x_{i&plus;1}}{2}&space;,x_{i&plus;1}\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\left(x_i,&space;\frac{x_i&plus;x_{i&plus;1}}{2}\right)&space;,&space;\left(\frac{x_i&plus;x_{i&plus;1}}{2}&space;,x_{i&plus;1}\right)" title="\left(x_i, \frac{x_i+x_{i+1}}{2}\right) , \left(\frac{x_i+x_{i+1}}{2} ,x_{i+1}\right)" /></a>

* When the real part of the real part of the point <a href="https://www.codecogs.com/eqnedit.php?latex=x_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_i" title="x_i" /></a> lies outside the domain <a href="https://www.codecogs.com/eqnedit.php?latex=[x_{min},x_{max}]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?[x_{min},x_{max}]" title="[x_{min},x_{max}]" /></a>, we remove the corresponding line segment.

* When the real part of the exponent evaluated in the point <a href="https://www.codecogs.com/eqnedit.php?latex=x_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_i" title="x_i" /></a> drops below a theshold <a href="https://www.codecogs.com/eqnedit.php?latex=h(x_i)&space;<&space;h_{t}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?h(x_i)&space;<&space;h_{t}" title="h(x_i) < h_{t}" /></a>, we remove the corresponding line segment. 

This algorithm flows the original integration domain to the Lefschetz thimble, as we see in the figure.

[[figures/Flow.gif]]

## Integrating along the thimble
Given a convergent thimble, we can for a given frequency <a href="https://www.codecogs.com/eqnedit.php?latex=\nu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\nu" title="\nu" /></a>, approximate the integral along the thimble evaluating the sum

<a href="https://www.codecogs.com/eqnedit.php?latex=\sqrt{\frac{\nu}{\pi}}\sum_{i}&space;\frac{1}{2}&space;\left(e^{i\phi(x_i;\mu)}&space;&plus;&space;e^{i\phi(x_{i&plus;1};\mu)}&space;\right&space;)(x_{i&plus;1}-x_i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sqrt{\frac{\nu}{\pi}}\sum_{i}&space;\frac{1}{2}&space;\left(e^{i\phi(x_i;\mu)}&space;&plus;&space;e^{i\phi(x_{i&plus;1};\mu)}&space;\right&space;)(x_{i&plus;1}-x_i)" title="\sqrt{\frac{\nu}{\pi}}\sum_{i} \frac{1}{2} \left(e^{i\phi(x_i;\mu)} + e^{i\phi(x_{i+1};\mu)} \right )(x_{i+1}-x_i)" /></a>

Note that for a given <a href="https://www.codecogs.com/eqnedit.php?latex=\nu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\nu" title="\nu" /></a>, the thimble is typically to course. We for this reason refine the tesselation of the thimble 

* by removing segments for which <a href="https://www.codecogs.com/eqnedit.php?latex=h(x_i;\mu)&space;\nu&space;<&space;h_t" target="_blank"><img src="https://latex.codecogs.com/gif.latex?h(x_i;\mu)&space;\nu&space;<&space;h_t" title="h(x_i;\mu) \nu < h_t" /></a>
* by subdividing the segments <a href="https://www.codecogs.com/eqnedit.php?latex=(x_i,&space;x_{i&plus;1})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(x_i,&space;x_{i&plus;1})" title="(x_i, x_{i+1})" /></a> by 

<a href="https://www.codecogs.com/eqnedit.php?latex=\left(x_i,&space;\frac{x_i&plus;x_{i&plus;1}}{2}\right)&space;,&space;\left(\frac{x_i&plus;x_{i&plus;1}}{2}&space;,x_{i&plus;1}\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\left(x_i,&space;\frac{x_i&plus;x_{i&plus;1}}{2}\right)&space;,&space;\left(\frac{x_i&plus;x_{i&plus;1}}{2}&space;,x_{i&plus;1}\right)" title="\left(x_i, \frac{x_i+x_{i+1}}{2}\right) , \left(\frac{x_i+x_{i+1}}{2} ,x_{i+1}\right)" /></a> 

till the integral has reached a given accuracy. The resulting thimbles for various <a href="https://www.codecogs.com/eqnedit.php?latex=\nu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\nu" title="\nu" /></a> are plotted in the figure

[[figures/Thimble.gif]]
[[figures/Thimble_nu=50.gif]]
[[figures/Thimble_nu=100.gif]]
[[figures/Thimble_nu=500.gif]]

The resulting integral matches the known interference pattern

[[figures/Interference.png]]