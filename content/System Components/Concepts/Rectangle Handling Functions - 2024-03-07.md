---
type: 
created: 2024-03-07 12:06
tags:
---
# Rectangle Handling Functions
I deal with point lists of rectangles quite a bit. It's kinda almost everything I do.
It would be nice to wrap up some of the functionality that I use all the time and make it easier to create rectangles from points.

Defining a rectangle:
- Starting point
- Size
	- Width
	- Height
- Corner Radius


The absolute easiest way would be to generate the rectangle at Origin and growing to the right and up, and offset the points based upon that.


```LISP
(setq rectPts (Rect:MakePoints (list rWidth rHeight)))
```
This function returns a list of 4 points that represent the corners of the rectangle.


You can take this group of points and apply fillet offsets to the corners:
```LISP
(setq framePts (Rect:FilletPoints rectPts Radius))
```
Remember that these are just points, they don't represent an actual polyline with fillets applied, bulge values will need to be added during polyline creation.

You can _also_ provide the Size argument to the Rect:FilletOffset function:
```LISP
(setq framePts (Rect:FilletPoints (list rWidth rHeight) Radius)
```
Rect:FilletOffset will recognize that it's received a Size as opposed to a pointlist, and will compose a pointlist automatically. 

Recall that in either of these examples, the return value is a list of un-offset points.



Any list of points can be offset en-masse 
```LISP
(setq InsPt (getpoint))
(setq OffsetPts (PtList:Add framePts InsPt))
```


So now the power of something like this is I can make functions that generate commonly used rectangle sizes:
```LISP
(defun Connector:Size () (list (Func:ConnXDim) (Func:ConnYDim)))

(defun PtsForConnector () (GenerateRectanglePoints (Connector:Size)))
```

This list of points may be stored in a local variable for re-use within a function:
```LISP
...
...
(setq baseConnPts (PtsForConnector))
...
...
(setq ThisConnPts (PtList:Add baseConnPts #CurrentPoint#))
...
```




