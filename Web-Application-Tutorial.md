This tutorial will show you how to use the two JavaScript libraries, and contains an API specification.

## The First Example

Before getting started, make sure that you have the [BigSemanticsJavaScript](https://github.com/ecologylab/BigSemanticsJavaScript) project cloned to your local machine. Start a web server to serve scripts and style files from the project. For testing and development, the simplest way of doing so is to use the [SimpleHTTPServer](https://docs.python.org/2/library/simplehttpserver.html) from Python:

```shell
$ cd path-to-BigSemanticsJavaScript\..
$ python -m SimpleHTTPServer
Serving HTTP on 0.0.0.0 port 8000 ...
```

Create a HTML file named as **index.html** in a folder so that it can be served through the web server. In the above example, the HTML file can be placed in the folder containing the BigSemanticsJavaScript project. Create a basic structure in the file:

```html
<html>
  <head>
    <title>My First Example with BigSemanticsJavaScript</title>
  </head>
  <body>
    My First Example with BigSemanticsJavaScript!
  </body>
</html>
```

Now, if you navigate to http://localhost:8000, you should see the text.


### Required Modules

Include the following code in the head of the HTML page (you may need to amend the path if you serve BigSemanticsJavaScript differently):

```html
    <link href="/BigSemanticsJavaScript/interactiveSemantics/metadataRenderer.css" rel="stylesheet" type="text/css" />
    <link href="/BigSemanticsJavaScript/MICE/css/bootstrap.min.css" rel="stylesheet" type="text/css" />

    <script type="text/javascript" src="/BigSemanticsJavaScript/simpl/simplDeserializer.js"></script>
    <script type="text/javascript" src="/BigSemanticsJavaScript/simpl/simplFieldTypes.js"></script>
    <script type="text/javascript" src="/BigSemanticsJavaScript/simpl/simplGraphCollapse.js"></script>
    <script type="text/javascript" src="/BigSemanticsJavaScript/simpl/simplGraphExpand.js"></script>
    <script type="text/javascript" src="/BigSemanticsJavaScript/simpl/simplTypeScope.js"></script>
    <script type="text/javascript" src="/BigSemanticsJavaScript/simpl/simplTypeScopeDeserialize.js"></script>
    <script type="text/javascript" src="/BigSemanticsJavaScript/simpl/simplTypeScopeSerialize.js"></script>
    <script type="text/javascript" src="/BigSemanticsJavaScript/interactiveSemantics/debi.js"></script>
    <script type="text/javascript" src="/BigSemanticsJavaScript/interactiveSemantics/mice.js"></script>
```

The CSS files define basic styles for the rendering. The S.IM.PL related scripts help convert JSON strings received from the BigSemantics web service into object graphs.

If you will use your own interface to present metadata (instead of using the MICE interface), you don't have to include **metadataRenderer.css** and **mice.js**.

### Metadata Rendering

The next step is to actually add metadata renderings to the page.

In the body of the HTML page, add the following code:

```html
    <div class="metadataRendering">
      <a href="http://www.imdb.com/title/tt1707386/"></a>
    </div>
```

Also, after this newly added div, add some JavaScript code to initialize the rendering:

```html
    <script>
      MICE.initialize();
    </script>
```

Now, if you navigate to http://localhost:8000, you should be able to see some metadata renderings! You can also expand fields to see further linked information.

This example shows presenting metadata in web pages using the default Metadata In-Context Expander (MICE) interface. The MICE interface looks for containers with the **metadataRendering** class, and replaces anchors inside containers to expandable presentations using metadata extracted from the anchored page.
