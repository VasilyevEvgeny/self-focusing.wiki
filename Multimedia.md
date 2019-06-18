[<< Back to Home](https://github.com/VasilyevEvgeny/self-focusing/wiki/Home)

The module is designed to create animations and video propagation of laser beams in self-focusing mode. It allows you to compile any supported visualization in a matrix of arbitrary size. Since the creation of a matrix generally implies the execution of several calculations, one so-called multidirectory is created, where the results of all calculations are stored. The folder structure will look like this:

![folders_multidir](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/multimedia/folders_multidir.png)

It is assumed that a separate class is created to create the next demonstration, which is inherited from the class `MultimediaBase`. In this child class, the method `_get_data` in which the matrix of calculation results is organized is redefined.

Examples of demonstrations created using the module `Multimedia`:
* Two-dimensional beam  in 3 different representations

[![beams_x_video](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/multimedia/beams_x_screenshot.png)](https://www.youtube.com/watch?v=aKNSuox60rs)

![beams_x](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/multimedia/beams_x.gif)