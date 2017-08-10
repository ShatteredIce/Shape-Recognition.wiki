The goal is to be able to identify shapes in an image.  
Currently, the program loads an image and tries to identify simple polygons in the image.  
This is done in five major steps.

**Step 1:** Load the image + apply a gaussian blur (optional)  
**Step 2:** Store pixels that have a high color contrast to its surrounding pixels to get outlines of the shapes in the image  
**Step 3:** Dilate, then erode the image containing the shape outline to smooth out the outlines  
**Step 4:** Identify the vertices for each shape in the outline  
**Step 5:** Process data about the shape using its vertices

