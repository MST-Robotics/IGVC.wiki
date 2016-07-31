To detect obstacles we use something called [OpenCV](http://opencv.org/).  OpenCV is an image processing program that can be used for real time imaging and static image analysis.  What this basically means is that it provides an easy interface to perform things like edge detection in an image, or motion tracking etc.  This is important for our cameras which we use on our robot, we use these primarily to detect lines.

In fact the application of OpenCV for the most part is pretty easy to describe.   We need to have a way to see white lines, thus we use OpenCV to perform line detection.  Unfortunately this alone is not all that simple. 

Lets consider our environment and the tools we have at our disposal.  First, ignoring cones, and other obstacles, we find that we are on a roughly flat plane (this will be important later).  The plane is made up of grass and lines.  If this was it, actually detecting the lines would be trivial, we would just look at what is white/what ever color the lines are, and we simply avoid those lines. But lets think about the real world for a second

In the real world we have the sun, which can obscure lines that we can clearly see (but a robot may not) due to reflection off of due on the grass, or other natural phenomena.  Additionally though we can safely assume that our terrain is roughly flat, grass is not, and may induce a lot of noise even with out extra environmental factors. Thus we can't simply extract the white from an image with even close to 100% accuracy in most common conditions. 

Take a look at these examples: 

![](http://4.bp.blogspot.com/_QI1gRwFYn-k/THGJANoYqdI/AAAAAAAACX4/ZotsDvuk-pU/s400/sat210810_20.jpg)

What a wimpy white line. 

![](https://tse2.mm.bing.net/th?id=OIP.M7d317c0001b26a470b59101da402b99fo0&pid=15.1)

and look at this one, even for a human it gets hard to tell what color the line is at the extremes of perspective. 

This phenomena in Image Processing a lot of the time is referred to as noise.  The most common way to get rid of noise in an image? Smooth the image out (smooth out the "bumps" in the image).  To this end we apply something you all know called a "blur", any one whose ever used any paint program more advanced than Microsoft's probably knows what this is.  In most cases [Guassian Blur](https://en.wikipedia.org/wiki/Gaussian_blur) will do fine, however OpenCV offers a variety of other blurs that may work better under certain noise condition.  Additionally lets say you are looking for colors of a certain saturation (for example the lines may be yellow in our circumstance) we could transform the image color space from [RGB](https://en.wikipedia.org/wiki/RGB_color_model) (red green blue) to [HSV](https://en.wikipedia.org/wiki/HSL_and_HSV) (Hue Saturation Value) or to [YCbCr](https://en.wikipedia.org/wiki/YCbCr)(way more complicated, used in lossy image compression).   If we were to use HSV we would be able to change the color range we are looking for to be in terms of saturation and value, basically the amount of color in an image and the amount of "lightness" in an image.  This way we ignore the dark green grass and only look at light line colors. 

What that looks like in pseudo code is as follows. 

    image get_light_colors(image source)
	{	
		image source_hsv = convert_to_hsv(source)
		image dest_hsv(source_hsv.dimensions)
		scalar min_bound(0, 0, 250)
		scalar max_bound(0, 20, 255)
		InRangeS(souce_hsv, min_bound, max_bound, dest_hsv)
		return dest_hsv
	}

