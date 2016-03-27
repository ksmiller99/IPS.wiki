As requested, Team High Five will be developing an Image Processing System (IPS), in accordance to the following. The IPS will allow for an image file (file type/s to be determined) to be transformed in various ways:
* Equalization -  The contrast of a grayscale image will be enhanced by histogram equalization. The system will find the minimum and maximum darkness values and then normalize all pixels to the 0 - 255 range.
Blending - The system will allow a user to select two images and blend them. The various ways to blend two images, such as morphing and overlay, will be selected by the user. 

* Mosaic - The user will select two or more images that overlap, and the system will use various techniques, such as edge feathering, resizing, etc. to produce a mosaic that appears to be one large image.
Sharpening - The system will allow the user to select an image and produce successive copies of an image where each image is sharper than its predecessor. 

* Feature Detection  - This will be accomplished by the Hough Transform, which can be used to isolate features of a particular shape within an image and detect regular curves such as lines, circles and ellipses and identify the parameter(s) of a curve which best fits a set of given edge points. This transformation has three steps: 
    + Edge Detection -  Produce a binary image based on the edges detected in an image.
    + Create Accumulator Space- Use an image produced during edge detection to enhance the input image to create a list describing the lines detected. The system will then map the image back from Hough transform space into cartesian space which will yield a set of line descriptions of the image subject.
    + Line Detection - Using the accumulator space, the system will detect lines and draw them onto a copy of the input image. The Hough transform can tolerate gaps in feature boundary descriptions and is relatively unaffected by image noise.
 
* Grayscale - Convert a “standard”, i.e. non-grayscale image, to a grayscale image. Depending on the type of the source image, various algorithms can be used. 
* Colorization -  IPS will be able to convert a grayscale image to a non-grayscale image. Prior to the conversion process, any existing pixel data will be normalized to the 0 to 255 scale. 

The original image files will not be modified in any way. Depending on which process is to be performed (as selected by the user) the IPS will produce one or more output files. In any instance where multiple input image files are used, all input image files must be of the same type. 
