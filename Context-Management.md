# Step 1: Creating the canvas element
To create a context with WebGL Manager, the first step is to create a canvas element in the DOM. This is declared with a width and height.

    <canvas id="webgl-canvas" width="640" height="480"></canvas>

The ID is optional, however, if one is not declared, the first canvas on the page will be used to create the context. As such, the ID **should** be used. If you would like to change the ID WebGL Manager searches for any reason (such as creating multiple contexts), you can change the ID in the WebGL Manager settings, like this:

    webgl.settings.canvasID = "example-id";

After this is set, WebGL Manager will search for a canvas with the specified ID:

    <canvas id="example-id" width="640" height="480"></canvas>

Optionally, you can tell WebGL manager which version of WebGL to use. This is set by the canvas element in the DOM, not the Javascript. To set the version, add the `webgl-version` attribute to the canvas element:

    <canvas id="webgl-canvas" width="640" height="480" webgl-version="2"></canvas>

If no version is specified, it will fall back onto WebGL 1. As of March 2017, the only valid version you can specify is "2".

# Step 2: Creating the context
To create the context, you must call the `webgl.createContext()` function from your initialisation code. It will attempt to use the core WebGL context, however, if this is not possible, it will fallback on the experimental context. This function will return the WebGL context, attached to the canvas specified above. If you do not wish to store the context as a variable, you can access all contexts through the

    webgl.activeContexts

array. The current primary context can be accessed through

    webgl.primaryContext

If there is no primary context, it will be assigned to the webgl.primaryContext variable. To set the primary context, call the following function to make it the primary context.

    context.makePrimary()

Here is an example of a context created with WebGL manager:

    <!-- declare the canvas -->
    <canvas id="my-canvas" width="500" height="300" webgl-version="2"></canvas>
    <script>
    var gl;
    function init() {
        webgl.settings.canvasID = "my-canvas"; // make WebGL Manager look for this canvas
        gl = webgl.createContext(); // create the context and store it in gl

        // we can now use the context like normal!
        gl.clearColor(0.4, 0.6, 0.9, 1.0);
        gl.clear(gl.COLOR_BUFFER_BIT);
    }
    init();
    </script>

### Error Handling
If an error is encountered during this process and a context cannot be found or created, WebGL Manager will show an alert to the user, and prompt them to visit [get.webgl.org](https://get.webgl.org/) to test if their browser supports WebGL. If you do not want WebGL manager to show alerts, you can disable this in the WebGL Manager settings:

    webgl.settings.showCanvasErrorAlerts = false;

If the user decides to visit the site, it will open in a new tab. If you would instead like it to replace the current page, you can change this in the WebGL Manager settings:

    webgl.settings.openLinksInNewTab = false;

After setting this, any other links opened by WebGL Manager will replace the current page.