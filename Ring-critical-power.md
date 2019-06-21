[<< Back to Home](https://github.com/VasilyevEvgeny/self-focusing/wiki/Home)

There is no formula describing the value of the critical power of self-focusing of an annular beam without in phase singularity in units of Gaussian critical power. This module is designed to obtain the dependence of the specified power on the degree of the polynomial with the exponent `M` in the ring distribution of the beam. 

For the selected degrees `M`, self-focusing is simulated with different exceedances of the critical power over Gaussian, which change with some small step. The dependences of the peak intensity on the track are obtained. The minimum power at which the peak intensity during the calculation period has reached a value that is considered to be sufficiently large is considered critical:

|**m=1**|**m=2**|
|:---:|:---:|
|![m=1](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/vortex_critical_power/i_max(z)_m=1.png)|![m=2](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/vortex_critical_power/i_max(z)_m=2.png)|
|**m=3**|**m=4**|
|![m=3](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/vortex_critical_power/i_max(z)_m=3.png)|![m=4](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/vortex_critical_power/i_max(z)_m=4.png)|

As a result, we obtain the dependence of the critical powers in units of the Gaussian critical power `p_g` on the degree of the polynomial `M`. Dependence is approximated by a polynomial of the first degree:

![vortex_critical_power_r](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/vortex_critical_power/vortex_critical_power_r.png)
