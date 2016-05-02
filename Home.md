Welcome to the Grid wiki!
***

**UDEL Hackathon**

* Running on Metis

* How to build Grid
```
git clone https://github.com/chulwoo1/Grid  
cd Grid  
aclocal  
autoheader  
automake -f --add-missing  
autoconf  
cd ..  
mkdir build  
cd build  
../Grid/configure CXX=pgc++ \
CXXFLAGS="-I$BOOST_ROOT/include --c++11 -w -O3 -Mnounroll" \
LDFLAGS="-L$BOOST_ROOT/lib -lboost_random -lboost_system" \
--enable-precision=single --enable-simd=DEBUG  
make
```

**Alternative for generating Grid configure

```
automake --add-missing
autoreconf -f
```

**Single node CPU Benchmarking**

* [Ivy bridge](https://github.com/paboyle/Grid/wiki/Ivy-bridge--benchmarking-results)
* Haswell
* KNC
* KNL if someone gets me access!

***
**Thread Scaling**
***
**MPI scaling**
***
**Some compiler comparisons**
* clang++
* clang-omp++
* icpc
* icpc -fopenmp

