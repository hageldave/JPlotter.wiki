# Welcome to the JPlotter wiki!

## Sample Visualizations

The source code to these visualizations is contained in the [test directory](https://github.com/hageldave/JPlotter/tree/master/jplotter/src/test/java/hageldave/jplotter) of JPlotter.

When your system's OpenGL implementation is **Mesa 3D** (as most likely with an AMD card in Ubuntu) you need to start any of the vsiualizations with a [GL version override](https://www.mesa3d.org/envvars.html) in order to setup the GL API type to be compatible with the GL version that is required by JPlotter. This can be done by prepending the environment variable definition ```MESA_GL_VERSION_OVERRIDE=3.3``` to the maven command.

### [Iris Dataset](https://archive.ics.uci.edu/ml/datasets/iris) - Scatter Plot Matrix
```mvn test exec:java -D"exec.classpathScope"="test" -D"exec.mainClass"="hageldave.jplotter.IrisViz"```

[[images/iris_viz.png]]
[**SVG export**](svg/iris_export.svg)

### 2D Vector Field
```mvn test exec:java -D"exec.classpathScope"="test" -D"exec.mainClass"="hageldave.jplotter.VectorFieldViz"```

[[images/vectorfield_viz.png]]
[**SVG export**](svg/vectorfield_export.svg)

### Contour (Iso) Lines
```mvn test exec:java -D"exec.classpathScope"="test" -D"exec.mainClass"="hageldave.jplotter.IsolinesViz"```

[[images/isolines_viz.png]]
[**SVG export (1.3MB)**](/home/david/git/JPlotter.wiki/svg/contour_export.svg)

### [Statlog (Shuttle) Dataset](https://archive.ics.uci.edu/ml/datasets/Statlog+(Shuttle))
~14.000 instances, 7 classes <br>
```mvn test exec:java -D"exec.classpathScope"="test" -D"exec.mainClass"="hageldave.jplotter.StatLogViz"```

[[images/statlog_viz.gif]]
