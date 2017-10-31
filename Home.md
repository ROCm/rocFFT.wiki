The right column "Pages" contains information about rocFFT building and design

Initially, rocFFT includes the following transformation features
* 1D transformation
* float and double precisions
* power of 2 from 1 to size 2^27.
* power of 3 < 4096
* power of 5 < 4096
* Complex to Complex transforms
* In-place and out-of-place transforms
* unit (=1) and non-unit strides

