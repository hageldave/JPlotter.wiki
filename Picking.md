# Picking - What did I just click?
While you know exactly what object or element is being drawn to the framebuffer during rendering, a little more complicated thing is to know what element or object a pixel in the final render belongs to. 

Imagine having rendered a set of points and lines which are displayed in your UI. Now you click on one of the points in your UI and want to get some more detailed information about it or highlight it. How do you know what you just clicked? There are different approaches to deal with this, you could for example back transform the mouse coordinates from screen space into 'world' or 'object' space and find the elements that contain the click coordinates. However this can become a quite complicated task depending on the number of elements and the complexity of the  displayed objects.

A way easier technique (that JPlotter supports out of the box) is called **picking**. In this technique every element that is drawn can have a custom color assigned to it with which it is being drawn. Using the color of a pixel you can lookup what object or element it corresponds to since you assigned the color earlier. Of course this picking color is not the same color that you want the element to appear in, for example you want to have 20 green lines and still be able to differentiate between them, which is why the element is rendered twice. Once with the actual color you want it to appear in, and again with the picking color that serves as an ID for the element. The picking color image is never shown and only used to look up IDs from pixels. Fortunately this type of double rendering can be done very efficiently in one go by OpenGL so that it does not affect rendering performance at all.

| visible render | picking color render |
| --- | --- |
| [[images/scatter_color.png]] | [[images/scatter_pick.png]] |
