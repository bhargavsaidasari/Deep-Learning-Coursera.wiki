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

Classic CNN case study:

1)LeNet-5[1]: Used for Recognizing HandWritten Digits.

2)AlexNet[2]: Local Response Normalization Layer. Obsolete now.

3)VGG-16[3] : 16 layers have weights. Convolution Filters and Pooling Filters across the entire architectr identical.

"Very Very Deep Neural Networks" have the problem of vanishing and exploding gradients.Gradient Descent performs sub optimally. Solution is to use Residual layers. Can replicate the identity function without any hassle. Therefore promised to work atleast as good as the implementations that contain less layers.

Network in Network- One by One Convolution. Useful to decrease the number of channels.

Data Augmentation Techniques:

    1)Mirroring
 
    2)Random Cropping

    3)Colour Shifting

Object Classification: Only one object in a image. Either exists or doesn't

Object Localization: Bounding Box information along with the Object Classification Information

Landmark Detection: A set of descriptors corresponding to an object

Object Detection: Sliding Window Approach: Object Classification + Slide Window Across the Image.Expensive Computationally. 

Bounding Box with Sliding Window .YOLO algorithm is the way over it.

**Face Recognition:** One Shot Learning. Conventional CNN's with image as the input and multiple class output won't work. Learn a  Similarity Function. Input two faces and find out how similar or different they are.



References:

     [1]LeCun, Yann, et al. "Gradient-based learning applied to document recognition." Proceedings of the IEEE 86.11 (1998): 2278-2324.

    [2] Krizhevsky, Alex, Ilya Sutskever, and Geoffrey E. Hinton. "Imagenet classification with deep convolutional neural networks." Advances in neural information processing systems. 2012.

    [3]Simonyan, Karen, and Andrew Zisserman. "Very deep convolutional networks for large-scale image recognition." arXiv preprint arXiv:1409.1556 (2014).


