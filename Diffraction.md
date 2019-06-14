[<< Back to Home](https://github.com/VasilyevEvgeny/self-focusing/wiki/Home)

This module tests the correct diffraction implementation for beams of different approximations and different types. There is an analytical formula that describes the distribution of the complex amplitude of the beam during diffraction in space

```python
    def __calculate_max_intensity(self, z, spatial_coord=0.0):
        z_rel = z / (self._medium.k_0 * self._radius**2)
        a_0 = exp(-spatial_coord**2 / (self._radius**2 * (1 + z_rel**2))) / sqrt(1.0 + z_rel**2) ** self._p
        k_psi = (spatial_coord / self._radius)**2 * z_rel / (1 + z_rel**2) ** self._p - arctan(z_rel)

        return norm(a_0 * exp(1j * k_psi))**2
```
