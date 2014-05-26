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
