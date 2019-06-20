[<< Back to Home](https://github.com/VasilyevEvgeny/self-focusing/wiki/Home)

To check the correctness of optical vortex implementation in the program in context of self-focusing, a [formula](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.96.133901) was tested that describes the critical power of vortex self-focusing in units of the critical power of self-focusing of a Gaussian beam with the same spatial parameters. In the program, the function that implements the formula is:

```python
def calculate_p_vortex(m, p_gauss):
    """Calculates critical power of self-focusing for vortex beam"""

    return p_gauss * 2**(2 * m + 1) * gamma(m + 1) * gamma(m + 2) / (2 * gamma(2 * m + 1))
```

This test module was implemented to verify the specified formula. For a number of topological charges `m`, the critical self-focusing power of the beam `p_v` in units of gaussian self-focusing power is found numerically. For this purpose, the nature of self-action is investigated in the vicinity of the power values given by the indicated formula. The smallest power at which for the distance of calculations the peak intensity reached a value which is considered sufficient is considered critical power. For each topological charge, a graph of peak intensity dependence on a path was generated at different critical power exceeding. The black thick line highlighted the critical power of self-focusing according to the analytical formula:

|**m=1**|**m=2**|
|:---:|:---:|
|![m=1](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/vortex_critical_power/i_max(z)_m=1.png)|![m=2](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/vortex_critical_power/i_max(z)_m=2.png)|
|**m=3**|**m=4**|
|![m=3](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/vortex_critical_power/i_max(z)_m=3.png)|![m=4](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/vortex_critical_power/i_max(z)_m=4.png)|

Then, a graph was plotted of the obtained numerically critical powers of vortices with different topological charges in units of critical powers according to an analytical formula. In the case of a perfect match between the numerical experiment and the analytics, the points corresponding to the calculations should lie on the horizontal line with the ordinate equal to 1. However, in reality there is some deviation, which is approximated by polynomial regression of degree 2. The corresponding regression coefficients are given in the legend of the graph.
![vortex_critical_power_r](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/vortex_critical_power/vortex_critical_power_r.png)
