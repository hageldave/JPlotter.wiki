# Sample Visualizations
Impressions on what can be done with JPlotter and how it looks like.
Most of the visualizations shown here are from the [test directory](https://github.com/hageldave/JPlotter/tree/master/jplotter/src/test/java/hageldave/jplotter) 
of JPlotter which contains examples and proof of concept code. Feel free to run these little programs yourself, if possible a maven exec command is supplied.

_Notice for Wayland display server users_:
When your display server is Wayland, LWJGL switches to a different GL function provider (by default) than under an X11 server. 
When this happens, AWT/Swing cannot communicate with the OpenGL context. 
To prevent this, the system property `org.lwjgl.opengl.contextAPI` has to be set to `native`. This property can be provided to the JVM like so:
```bash
java -Dorg.lwjgl.opengl.contextAPI=native ....`
```

### [Iris Dataset](https://archive.ics.uci.edu/ml/datasets/iris) - Scatter Plot Matrix
```mvn test exec:java -D"exec.classpathScope"="test" -D"exec.mainClass"="hageldave.jplotter.IrisViz"```

optionally add: ```-Dexec.args="jplotter_fallback=true"``` for fallback rendering mode (e.g. MacOS)  
with Wayland add: ```-Dorg.lwjgl.opengl.contextAPI=native```

[[images/iris_viz.png]]\
[_SVG export_](https://raw.githubusercontent.com/wiki/hageldave/JPlotter/svg/iris_export.svg?sanitize=true)

### 2D Vector Field
```mvn test exec:java -D"exec.classpathScope"="test" -D"exec.mainClass"="hageldave.jplotter.VectorFieldViz"```

optionally add: ```-Dexec.args="jplotter_fallback=true"``` for fallback rendering mode (e.g. MacOS)  
with Wayland add: ```-Dorg.lwjgl.opengl.contextAPI=native```

[[images/vectorfield_viz.png]]\
[_SVG export_](https://raw.githubusercontent.com/wiki/hageldave/JPlotter/svg/vectorfield_export.svg?sanitize=true)

### Contour (Iso) Lines
```mvn test exec:java -D"exec.classpathScope"="test" -D"exec.mainClass"="hageldave.jplotter.IsolinesViz"```

optionally add: ```-Dexec.args="jplotter_fallback=true"``` for fallback rendering mode (e.g. MacOS). **!Decreases performance notably!**  
with Wayland add: ```-Dorg.lwjgl.opengl.contextAPI=native```

[[images/isolines_viz.png]]\
[_SVG export (1.3MB)_](https://raw.githubusercontent.com/wiki/hageldave/JPlotter/svg/contour_export.svg?sanitize=true)


# Projects/Prototypes
Impressions of projects and prototypes that use JPlotter, but cannot be executed as demos.

### Hurricane Isabel Dataset
The Hurricane Isabel Dataset has been introduced with the [IEEE Visualization 2004 Contest](http://vis.computer.org/vis2004contest/data.html). It is a simulation of hurricane Isabel with data points on a 3D grid with time varying attributes (such as temperature, velocity, pressure,...).
This data has been embedded into a 2D projection with tSNE (for the purpose of [this paper](https://arxiv.org/abs/2408.04129)).
Shown in the video below, is an application to explore the embeddings per time step and relate regions in the embedding to their related spatial context. 
There are 25 million points in the scatter plot that shows the tSNE embedding. 
Brushing over areas with less than 1 million points and linking to the other view is possible, but larger selections have longer refresh rates that result in stuttering.
 
[[videos/tsne-isabel-explorer.mp4]]

https://raw.githubusercontent.com/wiki/hageldave/JPlotter/videos/tsne-isabel-explorer.mp4

https://github.com/user-attachments/assets/15b21cc0-4b9e-4bfb-b208-1826687297da


