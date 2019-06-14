[<< Back to Home](https://github.com/VasilyevEvgeny/self-focusing/wiki/Home)

To verify the correctness of the implementation of the Kerr nonlinearity, tests related to self-focusing of Gaussian beams were implemented. There is a [Marburger formula](https://www.sciencedirect.com/science/article/pii/0079672775900038), which describes the dependence of the self-focusing distance on the excess of the Gaussian beam above the critical power. According to this formula, the greater the excess of power over the critical, the faster the beam will self-focus. The function that calculates this distance in the program is:

```python
@staticmethod
def __marburger(p_rel):
    return 0.367 / sqrt((sqrt(p_rel) - 0.852)**2 - 0.0219)
```

The formula was tested for Gaussian beams in `BeamR` and `BeamXY` classes. Test results are presented in the following graph:

![example_marburger](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/marburger/example_marburger.png) 
