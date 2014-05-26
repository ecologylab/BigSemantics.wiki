### MetadataViewModel

MetadataViewModels are held in an object called metadataFields. In order to display metadata in a custom interface, your application must be able to parse these objects for metadata. See MICE.buildMetadatatable for an example.

### MetadataLoader.render()

The simplest way to get displayable metadata is to call MetadataLoader.render().
MetadataLoader.render() accepts four or five parameters:

1. renderer - a function built by the user to display metadata gathered by the MetadataLoader. After creating a MetadataViewModel, MetadataLoader will call the renderer, supplying it with the **task** and **metadataFields** parameters. See MICE.render in mice.js for an example.

2. container - an HTML node to render metadata in. This container can be accessed in your rendered function by calling **task.visual**.

3. url - the target webpage's url

4. isRoot - a boolean flag that communicates whether the metadata being requested is the parent of other metadata in **container**. When in doubt, set to true.

5. clipping - an optional metadata clipping. If you already have parsed metadata to render, pass it in here.
