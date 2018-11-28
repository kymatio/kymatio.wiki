Welcome to the scattering_transform wiki!

# Roadmap for alpha release

Target release date: 31st

Outstanding issues that need to be addressed before release
- [x] make package installable, importable without pyfftw installed and without skcuda installed, on CPU
- [x] Scattering3D not working correctly (mike)
- [x] basic narrative documentation 
- [x] incorporate examples into documentation using sphinx-gallery
- [x] Merge PR for examples of 2d (Eugene)
- [x] Have an example plotting filters to start a sphinx-gallery (Edouard)

TO DO for release
- [x] rename to kymatio
- [x] make repo public
- [ ] register on pypi


# TO DO List (Post Release)
- [ ] investigate the use of fp16 (cuFFT supports this and might give speedup)
- [ ] Differentiable skcuda (sckcuda is faster but currently not differentiable)
- [ ] Example code for integration with tf and mxnet
