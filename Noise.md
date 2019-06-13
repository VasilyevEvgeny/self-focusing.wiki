[<< Back to Home](https://github.com/VasilyevEvgeny/self-focusing/wiki/Home)

In the program, when considering three-dimensional beams, accounting for complex [multiplicative](https://en.wikipedia.org/wiki/Multiplicative_noise) [Gaussian noise](https://en.wikipedia.org/wiki/Gaussian_noise) is supported (see more details in [mathematical model](https://github.com/VasilyevEvgeny/self-focusing/blob/master/math_model/math_model.pdf)). In the initial condition, the complex noise is added in field amplitude with a certain percentage, which is described by the parameter `C`. If the parameter `C>0`, i.e. the noise contribution is present, then a picture is generated that describes the noise characteristics, namely it builds the real and imaginary parts of noise field, and also considers the [autocorrelation functions](https://en.wikipedia.org/wiki/Autocorrelation) averaged along each coordinate:

| `variance=1, r_corr=10 microns`  |
| :------------------------------: |
| ![noise_example_1](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/noise/gaussian_noise_var=1_r=10.png)|

| `variance=2, r_corr=50 microns`  |
| :------------------------------: |
| ![noise_example_2](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/noise/gaussian_noise_var=2_r=50.png)|

Under the influence of noise, the initial intensity distribution can change dramatically. Consider a Gaussian beam without noise:
![gaussian_beam](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/noise/C=0.png)

The presence of Gaussian noise with different radius of correlation `r_corr` and different percentage contribution to the field `C` may lead to the following changes in the spatial intensity distribution:

| | `r_corr=10 microns`  | `r_corr=50 microns`  |
|:-: | :------------------------------: | :------------------------------: |
|**`C=1%`**| ![C=1_r=10](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/noise/C=1_var=1_r=10.png) | ![C=1_r=50](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/noise/C=1_var=1_r=50.png)|
|**`C=3%`**| ![C=3_r=10](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/noise/C=3_var=1_r=10.png) | ![C=3_r=50](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/noise/C=3_var=1_r=50.png)|
