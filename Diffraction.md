[<< Back to Home](https://github.com/VasilyevEvgeny/self-focusing/wiki/Home)

This module tests the correctness of diffraction implementation for beams of different approximations and different types. There is an analytical formula that describes the distribution of the complex amplitude of the beam during diffraction in space. This formula is applicable for both two-dimensional and three-dimensional beams. The function that implements the calculation of the maximum intensity of the beam according to the specified formula is:
```python
    def __calculate_max_intensity(self, z, spatial_coord=0.0):
        z_rel = z / (self._medium.k_0 * self._radius**2)
        a_0 = exp(-spatial_coord**2 / (self._radius**2 * (1 + z_rel**2))) / sqrt(1.0 + z_rel**2) ** self._p
        k_psi = (spatial_coord / self._radius)**2 * z_rel / (1 + z_rel**2) ** self._p - arctan(z_rel)

        return norm(a_0 * exp(1j * k_psi))**2
```
The type of beam is controlled by the parameter `_p`: for `BeamX` -> `_p=0.5`, for `BeamR` and `BeamXY` -> `_p=1.0`. From the formula it follows that at the diffraction length the peak intensity of a two-dimensional Gaussian beam falls to the root from two times, and a three-dimensional Gaussian beam and an optical vortex - 2 times. Accordingly, the diffraction of the following beams was tested for the next beams:

|Beam class| Beam type | On the diffraction length the peak intensity decreases in `n` times|
|:-------:|:--------:|:----------------------------:|
|`BeamX`| Gaussian  | `sqrt(2)` |
|`BeamR`| Gaussian  | `2` |
|`BeamXY`| Gaussian  | `2` |
|`BeamR`| optical vortex  | `2` |
|`BeamXY`| optical vortex | `2` |

At the end of the calculations, a picture was generated with the dependence of the peak intensity in units of the initial `I_max` (but not `I_0`) on the distance along propagation coordinate in units of the diffraction length `z_diff`. The results pictures take the forms:

| Two-dimensional Gaussian beam |
|:--------------------:|
| ![example_diffraction_2D](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/diffraction/example_diffraction_2D.png) |

| Three-dimensional Gaussian and vortex beams |
|:--------------------:|
| ![example_diffraction_3D](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/diffraction/example_diffraction_3D.png) |