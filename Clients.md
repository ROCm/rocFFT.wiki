## Benchmarking through rider client
rider is in the directory `~/rocFFT-build/clients-build/rider-build/staging`. To get help information
```bash
cd ~/build/release/clients/staging
./rocfft-rider -h
```
The following is an example for running a particular a FFT of length 1024 benchmark:
```bash
./rocfft-rider -x 1024
```

## Unit tests through googletest
Run tests with the following:
```bash
cd ~/build/release/clients/staging
./rocfft-test-correctness
```

## Known issues:
* error: downloading 'http://sourceforge.net/projects/boost/files/boost/1.61.0/boost_1_61_0.tar.bz2/download' failed
That is a server issue. Please try it later or you manually download and install it as instructed above.

* "./build/release/clients/staging/rocfft-rider-d -h" gives
"rocfft error condition reported:
character conversion failed"

Root: You may have another boost version installed (maybe system boost).
Solution: rebuild and reinstall boost with clang compiler

