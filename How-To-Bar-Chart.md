# How To Create a Bar Chart
Here is a short example on how to create and display a bar chart.

[[images/howto_barchart.png]]

```java
// have some data
String[] cases = {"A","B","C","D1","D2*"};
double[] scores = IntStream.range(0, cases.length)
      .mapToDouble(i->Math.random()).toArray();
// make helper function to create the bars
BiFunction<Integer,Double,Triangles> makeBar = (row, val)->{
   Triangles bar = new Triangles();
   bar.addQuad(new Rectangle2D.Double(0, row-0.4, val, 0.8));
   bar.getTriangleDetails().forEach(tri->{
      int red=0xff_e41a1c, blue=0xff_377eb8;
      tri.setColor(val < 0.5 ? red:blue);
   });
   return bar;
};
// We want to display Triangles, so we need the appropriate renderer.
TrianglesRenderer barRenderer = new TrianglesRenderer();
// add the bar for each case to the renderer
for(int i=0; i<cases.length; i++){
   Triangles bar = makeBar.apply(i, scores[i]);
   barRenderer.addItemToRender(bar);
}
// use a coordinate system for display
CoordSysRenderer coordsys = new CoordSysRenderer();
coordsys.setCoordinateView(0, -1, 1, cases.length);
// set the content renderer of the coordinate system 
coordsys.setContent(barRenderer);
// we need to change the tick marks labeling for the y axis
TickMarkGenerator oldTickGen = coordsys.getTickMarkGenerator();
coordsys.setTickMarkGenerator((min,max,desired,vert)->{
   if(!vert){
      return oldTickGen.genTicksAndLabels(min,max,desired,vert);
   }
   // make ticks at integer values (0,1,2,...)
   double[] ticks = IntStream.range(0, cases.length)
         .mapToDouble(i -> (double)i)
         .toArray();
   // use case names as tick mark labels
   return Pair.of(ticks, cases);
});
// set axis labels
coordsys.setxAxisLabel("Score");
coordsys.setyAxisLabel("");

// display within a JFrame
JFrame frame = new JFrame();
BlankCanvas canvas = new BlankCanvas().setRenderer(coordsys);
canvas.setPreferredSize(new Dimension(500, 300));
canvas.setBackground(Color.WHITE);
frame.getContentPane().add(canvas);
frame.setTitle("barchart");
frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
frame.addWindowListener(new WindowAdapter() {
   @Override
   public void windowClosing(WindowEvent e) {
      // code to clean up opengl resources
      canvas.runInContext(()->canvas.close());
   }
});
// make visible on AWT event dispatch thread
SwingUtilities.invokeLater(()->{
   frame.pack();
   frame.setVisible(true);
});
```
