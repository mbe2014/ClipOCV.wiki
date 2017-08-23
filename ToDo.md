This is a general TODO and Good to Have List.

## Revise Explore new C++ options
CLIP was originally written in 1996-7. The C++ standard and compiler have been greatly evolved since then and it is possible that new and modern C++ features that can make clip more efficient:

### Move semantics 

**Added May 2017**

### Capture `this` and fixed parameter during map called with lambda expression.
Some of CLIP map functions transfer base class pointer (self pointer), and also transfer option parameter. 
These can be captured by the lambda capture close making the code simpler and potentially more efficient.
However, because the map function can be called with any C-library function, making it lambda function only, may
limit its application. Currently CLIP can use lambda functions, but with empty capture close.


## Add operators to Byte Images
The Original CLIP did not allow operator on byte images, because there was no good ways to avoid overflow (saturation) and underflow from happening. This is now changed and the underling OpenCV can protects from saturation (on some architectures) so this may be changed.

**Added Aug 2017**

## Add the following basic data types and fully integrate with the rest
* 16 bit signed
* 16 / 32 bit fixed point

## Add at least the following Color spaces and fully integrate with the rest
* YUV
* Lab
* support non linear color spaces (sRGB?)

## Add image display and graphics
* OpenCV HighGUI - [update] imshow added, still in writing in a separate branch
* other?

## Add Native Matrix support
Including operation between image and matrices which can be
* operation on individual pixel values (such as color conversion)
* operation on image coordinate (such as affine transform)
* operation on image data (such as linear operator on pixels)

## Add region of interest
CLIP already support origin and separate (effective) dimensions, these can be used to implement region of interest.

## Extend CLIP to support more of OpenCV features.
Much of OpenCV has no native CLIP interface (as a wrapper).
These should be added in a way that is coherent with the rest 
of CLIP.

## Use CMake for compilation

**Added Aug 2017**

