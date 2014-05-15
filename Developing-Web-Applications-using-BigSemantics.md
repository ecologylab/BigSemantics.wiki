# Required Modules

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


