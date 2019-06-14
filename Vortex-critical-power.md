[<< Back to Home](https://github.com/VasilyevEvgeny/self-focusing/wiki/Home)

To check the correctness of optical vortex implementation in the program in context of self-focusing, a [Marburger formula](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.96.133901) was tested that describes the critical power of vortex self-focusing in units of the critical power of self-focusing of a Gaussian beam with the same spatial parameters. In the program, the function that implements the formula is:

```python
def calculate_p_vortex(m, p_gauss):
    """Calculates critical power of self-focusing for vortex beam"""

    return p_gauss * 2**(2 * m + 1) * gamma(m + 1) * gamma(m + 2) / (2 * gamma(2 * m + 1))
```

