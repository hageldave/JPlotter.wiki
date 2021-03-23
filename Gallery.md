# Sample Visualizations
Impressions on what can be done with JPlotter and how it looks like.
Most of the visualizations shown here are from the [test directory](https://github.com/hageldave/JPlotter/tree/master/jplotter/src/test/java/hageldave/jplotter) 
of JPlotter which contains examples and proof of concept code. Feel free to run these little programs yourself, if possible a maven exec command is supplied.

**Notice for Mesa 3D Driver users**:
When your system's OpenGL implementation is **Mesa 3D** (as most likely with an AMD card in Ubuntu) you may need to start any of the visualizations with a [GL version override](https://www.mesa3d.org/envvars.html) in order to setup the GL API type to be compatible with the GL version that is required by JPlotter. This can be done by prepending the environment variable definition ```MESA_GL_VERSION_OVERRIDE=3.3``` to the maven command. This depends on your driver's configuration and whether it reports the highest possible version by default or a version lower than 3.3.

### [Iris Dataset](https://archive.ics.uci.edu/ml/datasets/iris) - Scatter Plot Matrix
```mvn test exec:java -D"exec.classpathScope"="test" -D"exec.mainClass"="hageldave.jplotter.IrisViz"```

optionally add: ```-Dexec.args="jplotter_fallback=true"``` for fallback rendering mode (e.g. MacOS)

[[images/iris_viz.png]]\
[_SVG export_](https://raw.githubusercontent.com/wiki/hageldave/JPlotter/svg/iris_export.svg?sanitize=true)

### 2D Vector Field
```mvn test exec:java -D"exec.classpathScope"="test" -D"exec.mainClass"="hageldave.jplotter.VectorFieldViz"```

optionally add: ```-Dexec.args="jplotter_fallback=true"``` for fallback rendering mode (e.g. MacOS)

[[images/vectorfield_viz.png]]\
[_SVG export_](https://raw.githubusercontent.com/wiki/hageldave/JPlotter/svg/vectorfield_export.svg?sanitize=true)

### Contour (Iso) Lines
```mvn test exec:java -D"exec.classpathScope"="test" -D"exec.mainClass"="hageldave.jplotter.IsolinesViz"```

optionally add: ```-Dexec.args="jplotter_fallback=true"``` for fallback rendering mode (e.g. MacOS). **!Decreases performance notably!**

[[images/isolines_viz.png]]\
[_SVG export (1.3MB)_](https://raw.githubusercontent.com/wiki/hageldave/JPlotter/svg/contour_export.svg?sanitize=true)

### [Statlog (Shuttle) Dataset](https://archive.ics.uci.edu/ml/datasets/Statlog+(Shuttle))
~14.000 instances, 7 classes <br>
```mvn test exec:java -D"exec.classpathScope"="test" -D"exec.mainClass"="hageldave.jplotter.StatLogViz"```

[[images/statlog_viz.gif]]
