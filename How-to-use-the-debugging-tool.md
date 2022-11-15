# The idea behind the debugging tool

The idea behind the debugging tool is to provide an easy way to manipulate and view the properties of the renderers/renderables used in a JPlotter application.  
The debugger should be both easy to use and extendable for possibly new or modified renderers/renderables.  
How this goal is achieved will be described later on.

# How to instantiate the debugging tool 

Here is a short example on how to use the debugging tool in JPlotter.

![image](https://user-images.githubusercontent.com/52721603/201929928-248642b7-e414-4710-81ad-c34f9a5e024f.png)

### Instantiating the debugger with a single canvas

It can be used in any chart, as it just needs its underlying canvas object:

```java
// instantiating the debugger
DebuggerUI debugger = new DebuggerUI(canvas);
```

In the case of the image above the usage of the debugger looks like this (ContourPlot.java):

```java
// formulate bivariate function that defines the 2D surface
DoubleBinaryOperator bivariateFn = (x,y)->(x*y + x*x - y*y -.01);
// sample the function
int hsamples=100, vsamples=100;
double[][] X = new double[vsamples][hsamples];
double[][] Y = new double[vsamples][hsamples];
double[][] Z = new double[vsamples][hsamples];
for(int i=0; i<vsamples; i++){
	for(int j=0; j<hsamples; j++){
		double x=j*1.0/(hsamples-1), y=i*1.0/(vsamples-1);
		x=x*2-1; y=y*2-1; /* range[-1,1] */
		X[i][j]=x; 
		Y[i][j]=y;
		Z[i][j]=bivariateFn.applyAsDouble(x,y);
	}
}
// define colors for isoline levels (3 levels)
ColorMap colormap = DefaultColorMap.D_COOL_WARM;
int[] colors = colormap.resample(3, 0, 1).getColors();
// calculate contour lines from samples for iso values -0.5, 0.0 and 0.5
List<SegmentDetails> contourA = Contours.computeContourLines(
		X,Y,Z, -0.5, colors[0]);
List<SegmentDetails> contourB = Contours.computeContourLines(
		X,Y,Z,  0.0, colors[1]);
List<SegmentDetails> contourC = Contours.computeContourLines(
		X,Y,Z,  0.5, colors[2]);
// put the contour segments into a Lines object
Lines contourlines = new Lines();
contourlines.getSegments().addAll(contourA);
contourlines.getSegments().addAll(contourB);
contourlines.getSegments().addAll(contourC);
// calculate contour bands in between lines
List<TriangleDetails> bandAB = Contours.computeContourBands(
		X,Y,Z, -0.5,0.0, colors[0],colors[1]);
List<TriangleDetails> bandBC = Contours.computeContourBands(
		X,Y,Z,  0.0,0.5, colors[1],colors[2]);
// put the band triangles into a Triangles object
Triangles contourbands = new Triangles();
contourbands.setGlobalAlphaMultiplier(0.3);
contourbands.getTriangleDetails().addAll(bandAB);
contourbands.getTriangleDetails().addAll(bandBC);
// use a coordinate system for display
CoordSysRenderer coordsys = new CoordSysRenderer();
coordsys.setCoordinateView(-1,-1,1,1);
// set the content renderer of the coordinate system 
// we want to render Lines and Triangles objects
CompleteRenderer content = new CompleteRenderer();
content.addItemToRender(contourbands).addItemToRender(contourlines);
coordsys.setContent(content);

Points p = new Points();
PointsRenderer pr = new PointsRenderer();
pr.addItemToRender(p);
content.addItemToRender(p);

// display within a JFrame
JFrame frame = new JFrame();
boolean useOpenGL = false;
JPlotterCanvas canvas = useOpenGL ? new BlankCanvas() : new BlankCanvasFallback();
canvas.setRenderer(coordsys);
canvas.asComponent().setPreferredSize(new Dimension(400, 400));
canvas.asComponent().setBackground(Color.WHITE);
frame.getContentPane().add(canvas.asComponent());
frame.setTitle("contourplot");
frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
canvas.addCleanupOnWindowClosingListener(frame);
// make visible on AWT event dispatch thread
SwingUtilities.invokeAndWait(()->{
	frame.pack();
	frame.setVisible(true);
});


/* we cheated a bit before when creating the contour bands,
 * we assumed the colormap to be linear and just used the
 * 3 colors we extracted. Since the color map is not linear
 * we need to calculate bands for each step of the map so that
 * its color scheme is preserved.
 */
double loIso=-0.5, hiIso=0.5;
List<TriangleDetails> tris = new LinkedList<>();
for(int i=0; i<colormap.numColors()-1; i++){
	double m1 = colormap.getLocation(i);
	double m2 = colormap.getLocation(i+1);
	// calc iso values corresponding to locations in color map
	double iso1 = loIso+m1*(hiIso-loIso);
	double iso2 = loIso+m2*(hiIso-loIso);
	int color1 = colormap.getColor(i);
	int color2 = colormap.getColor(i+1);
	tris.addAll(Contours.computeContourBands(X,Y,Z, iso1, iso2, color1, color2));
}
// replace triangles
contourbands.removeAllTriangles();
contourbands.getTriangleDetails().addAll(tris);
canvas.scheduleRepaint();


long t=System.currentTimeMillis()+2000;
while(t>System.currentTimeMillis());
if("true".equals("true")) {
	SwingUtilities.invokeAndWait(()->{
		Img img = new Img(frame.getSize());
		img.paint(g2d->frame.paintAll(g2d));
		ImageSaver.saveImage(img.getRemoteBufferedImage(), "howto_contourplot.png");
	});
	SwingUtilities.invokeLater(()->{
		try (PDDocument doc = canvas.paintPDF())
		{
			doc.save(new File("howto_contourplot.pdf"));
			doc.close();
		} catch (IOException e) {
			e.printStackTrace();
		}
		System.out.println("exported pdf");
	});
}

// instantiating the debugger (this is the interesting part)
DebuggerUI debugger = new DebuggerUI(canvas);
```
### Instantiating the debugger with multiple canvases at once

The debugger also supports handling multiple canvases in one window. Therefore, an array containing the canvases has to be passed to the DebuggerUIs' constructor.

```java
DebuggerUI debuggerUI = new DebuggerUI(canvasCollection.toArray(new JPlotterCanvas[0]));
```

![image](https://user-images.githubusercontent.com/52721603/201947401-34b2369d-c94d-4f99-853e-ab99b943086f.png)


# How to use the debugging tool 

![image](https://user-images.githubusercontent.com/52721603/201948173-43e41908-a781-46bd-9700-57513ef19a8c.png)

The debuggers window is basically split into two sections. The tree menu on the left, and the "manipulation" area on the right.
The section on the right will be updated when a new renderer/renderable is selected, where its properties can then be manipulated.  
There's also a "additional information" section at the bottom where properties are displayed that can't be manipulated in a useful way.

# How it works internally

See more information about the technical background in the corresponding [issue #35](https://github.com/hageldave/JPlotter/issues/35).  
There it is also described how to extend the debugger so it takes additional properties into account.