BigSemantics helps web developers to conveniently present and operate on semantic information in web applications. To use it in your application, you will interact with three components:

1. A [REST style web service](https://github.com/ecologylab/BigSemantics/wiki/Use-BigSemantics-Service) that provides a convenient way to get metadata for a web page.
2. A [JavaScript library](https://github.com/ecologylab/BigSemanticsJavaScript/blob/master/interactiveSemantics/debi.js) that allows you to use the service through regular function calls and prepare metadata for presentation.
3. A [JavaScript library](https://github.com/ecologylab/BigSemanticsJavaScript/blob/master/interactiveSemantics/mice.js) that provides a default set of UI elements for rendering and exploring metadata in a web page. The same UI elements have been used to implement the [Metadata In-Context Expander (MICE)](https://github.com/ecologylab/BigSemantics/wiki/Metadata-In-Context-Expander-(MICE)), with which users can expand metadata to see further linked information.

###Displaying Metadata in a Pre-made Interface (MICE)

To easily display metadata, consult the [MICE](https://github.com/ecologylab/BigSemantics/wiki/Metadata-In-Context-Expander-%28MICE%29) documentation. Be sure to have already set up BigSemantics Service.

###Displaying Metadata in a Custom Interface

To obtain a metadataView object, which contains metadata and its associated presentation semantics, consult the [Metadata Loader](https://github.com/ecologylab/BigSemantics/wiki/MetadataLoader).

###Manually Manipulating Meta-Metadata (BS Service)

The BigSemantics Service accepts URL's and returns raw metametadata. Only advanced users should interact with the service directly. Consult [Setting up BigSemantics Service](https://github.com/ecologylab/BigSemantics/wiki/Setting-up-BigSemantics-Service) for setting up the service, and [BigSemantics Service API](https://github.com/ecologylab/BigSemantics/wiki/Use-BigSemantics-Service) for a detailed API.

Core to using metadata in your web application are two functions: MetadataLoader.render() and MICE.addMetadataDisplay(). MetadataLoader.render takes a URL and sends a MetadataViewModel to whatever rendering function you pass in. MICE.addMetadataDisplay takes a URL and builds a MICE table to display its metadata.


## API Documentation

### Loading Metadata and Meta-Metadata

&raquo; **SEMANTIC_SERVICE_URL**

The base URL to the BigSemantics web service. By default, this points to the service hosted at the Interface Ecology Lab. Alternatively, you can check out the BigSemanticsService project, host your own instance of the service, and points this variable to it so that the library can use it.

&raquo; MetadataLoader.**getMetadata**(*url*, *callback*)

Extracts metadata for the given URL from the service, and call the callback function when it is ready. The passed in callback function should accept one parameter which is the extracted metadata, as an object.

The extracted metadata objects are also called "documents". All extracted metadata objects will be placed in a document collection.

&raquo; MetadataLoader.**getMmdByUrl**(*url*, *callback*)

Loads the meta-metadata wrapper for the given URL from the service, and call the callback function when it is ready. The passed in callback function should accept one parameter which is the corresponding meta-metadata object, as an object.

&raquo; MetadataLoader.**getMmdByName**(*name*, *callback*)

Loads the meta-metadata wrapper with the given name from the service, and call the callback function when it is ready. The passed in callback function should accept one parameter which is the corresponding meta-metadata object, as an object.

&raquo; MetadataLoader.**clearDocumentCollection**()

Clears the collection of documents (metadata objects) that have been loaded or rendered.

### Preparing Metadata for Presentation

&raquo; MetadataLoader.**isRenderedDocument**(*url*)

Checks if a given URL has been rendered already. This can be useful if you want to avoid presenting encountered documents repeatedly to the user.

Returns true if the document has been encountered, otherwise false.

&raquo; MetadataLoader.**isFieldVisible**(*mmdField*, *metadata*, *url*, *parentField*)

Checks if a metadata field should be rendered or not. It uses not only the field value, but also the associated presentation rules, types of the field, and the encompassing field to determine.

Returns true if the field should be rendered, otherwise false.

&raquo; MetadataLoader.**getMetadataViewModel**(*parentField*, *mmdKids*, *metadata*, *depth*, *child_value_as_label*, *taskUrl*)

Constructs and returns a MetadataViewModel object, which recursively integrates extracted metadata and the corresponding meta-metadata wrapper.

&raquo; MetadataLoader.**hasVisibleMetadata**(*viewModelFields*)

Checks if a set of MetadataViewModel objects contain contents that need to be rendered. This can be useful when the application needs to skip rendering empty containers.

Returns true if there are contents that should be rendered, otherwise false.

#### Utility functions

&raquo; MetadataLoader.**getImageSource**(*viewModel*)

Extracts the source URL of an image from its MetadataViewModel object.

&raquo; MetadataLoader.**toDisplayCase**(*s*)

Converts a type or field name from underscore_separated_format to Display Ready Forms.

&raquo; MetadataLoader.**cleanText**(*s*)

Cleans newlines and other control characters from the input string.

### Using the Metadata In-Context Expander (MICE) Interface

&raquo; MICE.**initialize**()

Initializes MICE interface. This will looks for containers with class **metadataRendering** in the current page, and replaces anchors in them with expandable presentations of metadata extracted from anchored web pages.