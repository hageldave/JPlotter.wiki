# IllegalStateException - Failed to query GLX version

The [Wayland](https://wayland.freedesktop.org/) display server has become very popular in recent Linux distributions, replacing [X11](https://www.x.org/wiki/). At the time of writing, AWT/Swing are still using X11 under the hood, making use of [Xwayland](https://wayland.freedesktop.org/docs/book/Xwayland.html) when in a Wayland session. Therefore, [lwjgl3-awt](https://github.com/LWJGLX/lwjgl3-awt) which provides the `AWTGLCanvas` class that brings JPlotters GL capabilities, has to make use of X11. In general, this is no problem, since Wayland provides an X11 server through Xwayland for compatibility. However, LWJGL which provides all of the OpenGL API, does something peculiar when it detects a Wayland session:
It switches from GLX (implemented by Mesa) to EGL as the OpenGL native library.
Therefore, AWTGLCanvas cannot access the GLX capabilities that it relies on, and you likely end up with `IllegalStateException("Failed to query GLX version")`.

From LWJGL's [GL class](https://github.com/LWJGL/lwjgl3/blob/b800ccffab14396fc529ddb6c931b7c5c5226763/modules/lwjgl/opengl/src/main/java/org/lwjgl/opengl/GL.java#L91-L113):
```java
    public static void create() {
        SharedLibrary GL = null;

        String contextAPI = Configuration.OPENGL_CONTEXT_API.get();

        boolean tryEGL = "EGL".equals(contextAPI) || (contextAPI == null && isWayland());
        if (tryEGL) {
            GL = loadEGL();
        } else if ("OSMesa".equals(contextAPI)) {
            GL = loadOSMesa();
        }

        if (GL == null) {
            GL = loadNative();
            if (GL == null && !"native".equals(contextAPI)) {
                if (!tryEGL) {
                    GL = loadEGL();
                }
                if (GL == null && !"OSMesa".equals(contextAPI)) {
                    GL = loadOSMesa();
                }
            }
        }
```

## The workaround
Until any of the libraries adapt, you have to force LWJGL to pick Mesa. This can be done in code (i.e. in your main method before anything else GL related is executed) or when launching your application on the JVM.
```java
Configuration.OPENGL_CONTEXT_API.set("native"); // requires changing your code
/* OR */
System.setProperty("org.lwjgl.opengl.contextAPI", "native"); // requires changing your code too
```
OR
```bash
java -Dorg.lwjgl.opengl.contextAPI=native -jar myapplication.jar 
# does not require any changes to your code, but how it is launched
```



