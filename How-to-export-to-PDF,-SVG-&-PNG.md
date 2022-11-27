# How to export to PDF & SVG

JPlotter also supports exporting to SVG and PDF.  
JPlotter can export two different types of objects: A JPlotterCanvas instance (e.g. BlankCanvas) or a Java Awt Container which may contain multiple subcomponents. Those subcomponents will be contained in the export.  
With the [Imaging Kit](https://github.com/hageldave/ImagingKit) library (which is included in JPlotter) it is also easily possible to export a frame (or a canvas) to png.

The file(s) will then be exported to the root folder of the project.

## Exporting a single canvas

### Exporting to PDF

```java
PDDocument doc = canvas.paintPDF(); 
doc.save("filename.pdf"); // specifies the filename of the export
doc.close(); // close resources
```

### Exporting to SVG

```java
Document doc = canvas.paintSVG();
SVGUtils.documentToXMLFile(doc, new File("filename.svg")); // specifies the filename of the export
```

### Exporting to PNG

```java
Img img = new Img(canvas.asComponent().getSize());
img.paint(g -> canvas.asComponent().paintAll(g));
ImageSaver.saveImage(img.getRemoteBufferedImage(), "canvas_export.png");
```

## Exporting a Java container

It is also possible to export a Container (JPanel, JFrame, ...) and its subcomponents (e.g. multiple canvases).  
This can be done as shown below: 

### Exporting to PDF

```java
PDDocument doc = PDFUtils.containerToPDF(frame.getContentPane()); // pass the container to be exported
doc.save("frame_export.pdf"); // specifies the filename of the export
doc.close();
```

### Exporting to SVG

```java
Document svg = SVGUtils.containerToSVG(frame.getContentPane()); // pass the container to be exported
SVGUtils.documentToXMLFile(svg, new File("frame_export.svg")); // specifies the filename of the export
```

### Exporting to PNG

```java
Img img = new Img(frame.getContentPane().getSize());
img.paint(g -> frame.getContentPane().paintAll(g));
ImageSaver.saveImage(img.getRemoteBufferedImage(), "frame_export.png");
```

A use case for an export like this would be the following frame:

![image](https://user-images.githubusercontent.com/52721603/203335898-11e741af-5fc1-4e5a-a531-968930600b06.png)

In an export both the slider at the bottom and the canvas will be contained.

