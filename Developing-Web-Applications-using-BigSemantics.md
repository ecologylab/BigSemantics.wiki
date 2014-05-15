BigSemantics helps web developers to conveniently present and operate on semantic information in web applications. To use it in your application, you will interact with three components:

1. A REST style web service that provides a convenient way to get metadata for a web page.
2. A JavaScript library that allows you to use the service through regular function calls and prepare metadata for presentation.
3. A JavaScript library that provides a default UI for rendering and exploring metadata in a web page. Users can expand metadata to see further linked information.

This tutorial will show you how to use the two JavaScript libraries, and contains an API specification.

# The First Example

Before getting started, make sure that you have the BigSemanticsJavaScript project cloned to your local machine. Start a web server to serve scripts and style files from the project. For testing and development, the simplest way of doing so is to use the SimpleHTTPServer from Python:

```shell
$ cd path-to-BigSemanticsJavaScript
$ python -m SimpleHTTPServer
Serving HTTP on 0.0.0.0 port 8000 ...
```

You can find required JavaScript and CSS files in the BigSemanticsJavaScript project. Include them in the head of the HTML page as following (paths relative to the root folder of the BigSemanticsJavaScript project):

```html
<script type="text/javascript" src="simpl/simplDeserializer.js"></script>
<script type="text/javascript" src="simpl/simplFieldTypes.js"></script>
<script type="text/javascript" src="simpl/simplGraphCollapse.js"></script>
<script type="text/javascript" src="simpl/simplGraphExpand.js"></script>
<script type="text/javascript" src="simpl/simplTypeScope.js"></script>
<script type="text/javascript" src="simpl/simplTypeScopeDeserialize.js"></script>
<script type="text/javascript" src="simpl/simplTypeScopeSerialize.js"></script>
<script type="text/javascript" src="interactiveSemantics/debi.js"></script>
<script type="text/javascript" src="interactiveSemantics/mice.js"></script>
```

# Loading Metadata and Meta-Metadata

MetadataLoader.getMetadata(url, callback)

MetadataLoader.getMMD(url, callback)

MetadataLoader.getMMD(name, callback)

MetadataLoader.clearDocumentCollection()



# Preparing Metadata for Presentation

MetadataLoader.isRenderedDocument(url)

MetadataLoader.isFieldVisible(mmdField, metadata, url, parentField)

MetadataLoader.hasVisibleMetadata(fields)

MetadataLoader.getMetadataViewModel(parentField, mmdKids, metadata, depth, child_value_as_label, taskUrl)

## Utility functions

MetadataLoader.getImageSource(viewModel)

MetadataLoader.toDisplayCase(s)

MetadataLoader.cleanText(s)



# The Metadata In-Context Expander (MICE) UI Elements

