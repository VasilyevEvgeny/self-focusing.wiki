[<< Back to Home](https://github.com/VasilyevEvgeny/self-focusing/wiki/Home)

The visualization module contains a class `BeamVisualizer` that allows you to display the propagating laser beam in different representations:
* In profile
* In flat
* In volume

Example of visualization of a ring beam in different approximations and representations:

| | **Profile**  | **Flat**  | **Volume**
|:-: | :------------------------------: | :------------------------------: |  :------------------------------: |
|`BeamX`| ![x_profile](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/x_profile.png) | ![x_flat](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/x_flat.png)| ![x_volume](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/x_volume.png)|
|`BeamR`| ![r_profile](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/r_profile.png) | ![r_flat](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/r_flat.png)| ![r_volume](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/r_volume.png)|
|`BeamXY`| ![xy_profile](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/xy_profile.png) | ![xy_flat](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/xy_flat.png)| ![xy_volume](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/xy_volume.png)|

Such visual content as `title`, `ticks`, `labels` and `colorbar` can be removed by setting appropriate flags when plotting.

The intensity in each figure can be both normalized to zero intensity `I_0`, and presented in TW/cm^2. The maximum intensity value can also be set rigidly, or correspond to the maximum in the current picture:

|  1  |  2  |  3  |
| :-: | :-: | :-: |
|![1](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/1.png) | ![2](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/2.png) | ![3](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/3.png) |
|  4  |  5  |  6  |
|![4](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/4.png) | ![5](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/5.png) | ![6](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/visualization/6.png) |
