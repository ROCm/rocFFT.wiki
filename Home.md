The right column "Pages" contains information about rocFFT building and design

Initially, rocFFT includes the following transformation features
* 1D, with 2D & 3D having some bugs for small sizes
* power of 2, 3, 5 and mix of them, from size 1 to 2^27.
* Complex to Complex transforms for complex float and double
* In-place and out-of-place transforms
* Interleaved layout, planar layout is not supported currently
* unit (=1) and non-unit strides

