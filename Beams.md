[<< Back to Home](https://github.com/VasilyevEvgeny/self-focusing/wiki/Home)

The program allows to simulate the propagation in the medium of beams in different approximations:
* 2D-beams with only 1 spatial transversal coordinate `x`
* 3D-beams in axisymmetric approximation with 1 radial transversal coordinate `r`
* 3D-beams with 2 transversal coordinates `x` and `y`

In accordance with the above, the structure of classes of beams is organized as the next:

![beam_classes](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/beam/beams.png)

Classes **Beam**, **Beam2D** and **Beam3D** are abstract, classes **BeamX**, **BeamR** and **BeamXY** can be directly instantiated.