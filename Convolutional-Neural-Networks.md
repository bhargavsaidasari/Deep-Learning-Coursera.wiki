Separate Weights for each Input Unit is replaced with an Image Kernel to be convoluted across the entire image.
In Deep Learning , convolution <=> cross-correlation
Valid Convolutions: No padding 
Same Convolutions: Input and the Output are of the same size
Strided Convolutions
Filter length is odd numbered to avoid Asymmetric Padding.

_**Notation Convention:**_ Layer L Convolution Layer:

    1)filter        - f[l] x f[l] x nfilt[l-1]

    2)activations   - nH[l] x nW[l] x nfilt[l]

    3)Weights       - f[l] x f[l] x nfilt[l-1] x nfilt[l]

    4)bias          -  (1,1,1,nfilt[l])

    5)output(minibatch) - m x nH[l] x nW[l] x nfilt[l]

There are three types of layers in a CNN:

     1)Convolutional 

     2)Pooling

     3)FullyConnected

