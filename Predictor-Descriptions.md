Before calculating predictors on the images, these are the standardization steps that we took:
 1. resize image so that the smallest dimension is at least 64 pixels
 2. add a gaussian blur to smooth out color variations
 3. recalibrate colors so that the darkest becomes perfect black

***
***

colorX
- divide color scale into X ranges
- look at the percentage of an image's pixels that fall in each range

***

gradientX
- divide ? into X ranges
- consider the 8 pixels around one pixel, and find the greatest change in color with respect to the central pixel
- look at the percentage of an image's pixel gradient in each range

***

corecolorX
- remove ? couches d'oignons
- then proceed as with colorX

***

color_shape_BX
- keep colors from black up to X
- calculate shape on that

***

color_shape_WX
- keep colors from white up to X
- calculate shape on that

***

shapes
- IX: remove X couches d'oignon, then add X couches d'oignon
- OX: add X couches d'oignon, then remove X couches d'oignon
- calculate shape on that

***

shape
PA	CPA	CXPA	CPP	CXPP	CAA	CXAA
PA	RP	RA	RPA	XPA     RXP	RXA	RXPA

***

hwr
- height width ratio of central skeleton

***

mat_width
- divide ? into 5 sections
- look at proportion of skeleton's width that falls in each section

***

mat_curve
- connect the points of inflection of central skeleton
- for each chord, measure the furthest distance from the chord to the central skeleton
- MATCL: add up the distances on the left of the skeleton
- MATCR: add up the distances on the right of the skeleton
- RATIO: ?
- (note, make MATCR >= MATCL)

***

mat_local_max
- divide skeleton into 5 sections
- identifies local max width in each section