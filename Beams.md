[<< Back to Home](https://github.com/VasilyevEvgeny/self-focusing/wiki/Home)

The program allows to simulate the propagation in the medium of beams in different approximations:
* 2D-beams with only 1 spatial transversal coordinate `x`
* 3D-beams in axisymmetric approximation with 1 radial transversal coordinate `r`
* 3D-beams with 2 transversal coordinates `x` and `y`

In accordance with the above, the structure of classes of beams is organized as the next:

![beam_classes](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/beam/beams.png)

Classes **Beam**, **Beam2D** and **Beam3D** are abstract, classes **BeamX**, **BeamR** and **BeamXY** can be directly instantiated.

The program supports several types of initial conditions (see more details in [mathematical model](https://github.com/VasilyevEvgeny/self-focusing/blob/master/math_model/math_model.pdf)) depending on parameters `M` (degree of polynomial) and `m` (topological charge):
* `M=0, m=0` - collimated Gaussian beam
* `M=0, m>0` - *not allowed!*
* `M>0, m=0` - collimated ring beam 
* `M>0, m>0` - optical vortex (ring beam with helical phase)