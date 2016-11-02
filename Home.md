#Introduction
NBNN_Memory is an open source code to perform image classification using NBNN classifier.

#Requirements
- opencv 2.4.9
- vlfeat 0.9.20
- [Spherical Hashing](http://sglab.kaist.ac.kr/projects/Spherical_Hashing/)(source code included)

#How to run
for MS VS2010

1. Set the include directories with your libraries(For VS2010, Property Pages->Configuration Properties->C/C++->General->Additional Include Directories)

2. Set the library directories(For VS2010, Property Pages->Configuration Properties->Linker->General->Additional Library Directories).

3. Set the library list(For VS2010, Property Pages->Configuration Properties->Linker->Input->Additional Dependencies).

4. Prepare your image dataset

5. Extract image descriptor using "nbnn_feature" project

6. Run "NBNN_basic" project for image classification
