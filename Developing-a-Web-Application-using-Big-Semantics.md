BigSemantics helps web developers to conveniently present and operate on semantic information in web applications. To use it in your application, you will interact with three components:

1. A [REST style web service](https://github.com/ecologylab/BigSemantics/wiki/Use-BigSemantics-Service) that provides a convenient way to get metadata for a web page.
2. A [JavaScript library](https://github.com/ecologylab/BigSemanticsJavaScript/blob/master/interactiveSemantics/debi.js) that allows you to use the service through regular function calls and prepare metadata for presentation.
3. A [JavaScript library](https://github.com/ecologylab/BigSemanticsJavaScript/blob/master/interactiveSemantics/mice.js) that provides a default set of UI elements for rendering and exploring metadata in a web page. The same UI elements have been used to implement the [Metadata In-Context Expander (MICE)](https://github.com/ecologylab/BigSemantics/wiki/Metadata-In-Context-Expander-(MICE)), with which users can expand metadata to see further linked information.


## Using the MetadataLoader and MICE

Core to using metadata in your web application are two functions: MetadataLoader.render() and MICE.addMetadataDisplay(). MetadataLoader.render takes a URL and sends a MetadataViewModel to whatever rendering function you pass in. MICE.addMetadataDisplay takes a URL and builds a MICE table to display its metadata.

### MetadataViewModel

MetadataViewModels are held in an object called metadataFields. In order to display metadata in a custom interface, your application must be able to parse these objects for metadata. See MICE.buildMetadatatable for an example.

### MetadataLoader.render()

The simplest way to get displayable metadata is to call MetadataLoader.render().
MetadataLoader.render() accepts four or five parameters:

1. renderer - a function built by the user to display metadata gathered by the MetadataLoader. After creating a MetadataViewModel, MetadataLoader will call the renderer, supplying it with a **task** and **metadataFields**. See MICE.render in mice.js for an example.

2. container - an HTML node to render metadata in. This container can be accessed in your rendered function by calling task.visual.

3. url - the target webpage's url

4. isRoot - a boolean flag that communicates whether the metadata being requested is the parent of other metadata in **container**. When in doubt, set to true.

5. clipping - an optional metadata clipping. If you already have parsed metadata to render, pass it in here.


### MICE.addMetadataDisplay()

addMetadataDisplay() builds a MICE table in whatever container you pass to it. It accepts the following parameters:

1. container - an HTML node for MICE to render itself in.

2. url - the target webpage's url

3. isRoot - a boolean flag that communicates whether the metadata being requested is the parent of other metadata in **container**. When in doubt, set to true.

4. clipping - an optional metadataclipping. Use this if you already have metadata to pass into MICE.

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