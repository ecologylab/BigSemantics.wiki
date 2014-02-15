==Introduction==

'''BigSemantics''' is a free and open-source software architecture for developing powerful applications that present interactive metadata semantics from diverse information sources. An example is the [http://ecologylab.net/mice Metadata In-Context Expander (MICE)] which helps the user maintain context while exploring linked semantics.

BigSemantics provides a meta-metadata language for defining metadata types, a repository of meta-metadata types supporting a wide range of sources, runtime libraries for conveniently accessing and using semantics in different programming languages, and a web service that is available to the public.

===Metadata===

'''Metadata''' means data about data. Suppose you had a library of music as a data set. The songs themselves would be considered data. For each and every song, information such as title, artist, album, genre and duration would be considered metadata, because they are data about data (i.e. the songs in this case). Each individual piece of information, such as the title, is often referred to as a '''property''' or a '''field'''.

Metadata is also referred to as 'semantic data' or 'semantics' in different contexts.

===Meta-Metadata===

With BigSemantics, developers and other curators author application-independent, reusable code blocks called '''wrappers''', in the [http://ecologylab.net/research/publications/metaMetadataCIKM.pdf meta-metadata] language, to specify data models, extraction rules, presentation semantics, and semantic actions of metadata. The meta-metadata language supports representing nested, cross-linked, and recursive data models. For example, metadata for books can contain metadata for their authors, while metadata for authors can again contain metadata for their books.

At runtime, BigSemantics (in the form of a library or a web service) extracts metadata from web pages using wrappers. To make semantics conveniently accessible from Java or C# programs, BigSemantics automatically generates native classes using data models defined in wrappers, which are called '''metadata classes'''. Extracted metadata is mapped to native Java or C# instances of metadata classes for use in program.

===How It Works===

BigSemantics addresses different stages of the life-cycle of metadata: data structure definition, information extraction, presentation, and actions. In contrast, RDF only addresses schema definition and metadata representation. Publishing semantics in RDF and consuming RDF data can be difficult, and is less known to developers.

<img src=http://ecologylab.net/research/bigsemantics/images/meta-metadataPipeline5-1.png />

;Data Structure Definition
: Wrappers define the data models for different kinds of metadata, such as books or electronic products. Data models are strongly typed, consist of field declarations, and may be nested, cross-linked, or recursive. Defined data structures (i.e. types) can be reused by inheritance, like in object-oriented programming languages.

;Information Extraction
: For each metadata field, extraction rules can be specified on the corresponding field in the wrapper, to define where to find the relevant information from the source web page, and how to transform it. BigSemantics supports XPath and regular expressions for finding and transforming information.

;Semantic Actions
: Wrapper authors can specify semantic actions which will be performed on extracted metadata. BigSemantics supports semantic actions such as normalizing the input URL, branching on condition, looping, and "bridge functions" that connect to the applications and execute user defined tasks.

;Presentation Semantics
: Presentation semantics are high level directives or CSS styles for guiding the presentation of extracted metadata. For example, MICE uses presentation semantics to change font, re-order or hide fields, and create navigation links when displaying metadata.

===Wrapper Repository===

The web is a heterogeneous and interconnected space of hypermedia.
User tasks often require multiple metadata types and information sources.
BigSemantics addresses this heterogeneity by providing a repository of meta-metadata wrappers supporting a wide range of types and sources, and a polymorphic type system that maximizes reuse.

The repository includes wrappers ranging from everyday services such as Amazon Product, Trip Advisor, and Google Books, to professional digital libraries such as the ACM Digital Library and IEEE Xplore, as well as movies, games, blog posts, and so on. The repository is distributed with BigSemantics and is also [https://github.com/ecologylab/BigSemanticsWrapperRepository hosted on GitHub].

In the repository, wrappers written in meta-metadata are organized by inheritance, in a hierarchical type system, making it easy to reuse and extend.
Click the following image to explore supported types and sources using our [http://ecology-service.cse.tamu.edu/metametadata_ontology.html interactive wrapper ontology visualization].
Polymorphism of the metadata type system enables seamlessly integrating new wrappers into existing systems. The repository and the type system help us and interested developers curate wrappers, forming an infrastructural basis to support applications working with heterogeneous and interconnected metadata on the web.

[http://ecology-service.cse.tamu.edu/metametadata_ontology.html [[http://ecologylab.net/research/bigsemantics/images/types.svg|width=900px]]]

===Research===

For publications related to BigSemantics (previously known as meta-metadata), see [http://ecologylab.net/bigsemantics our research page].



==Getting Started==

===Prerequisites===

* '''XML''': A basic understanding of XML is needed because meta-metadata is an XML based language. If needed please see an [http://www.w3schools.com/xml/default.asp XML tutorial].

* '''XPath''': The ability to form XPath expressions is necessary. These expressions are heavily used to retrieve data from HTML pages. [http://www.w3schools.com/xpath/default.asp XPath tutorial].

* '''Regular Expression''': Regular expression are used often in meta-metadata for specifying either URLs or parts of text. [http://gnosis.cx/publish/programming/regular_expressions.html Regex tutorial].

* '''S.IM.PL''': For a deeper understanding of how Meta-Metadata works, it might be helpful to understand some of the core concepts behind [[S.IM.PL serialization]].

===Recommended Tools===

These tools are not necessary but we have found them helpful in authoring meta-metadata. They help when locating information in a page's HTML and forming XPath expressions:

* If you use [https://www.google.com/intl/en/chrome/browser/ Google Chrome], we recommend using its built-in Developer Tools (accessible from menu).
** For XPath authoring, we recommend using <code>$x("XPATH-EXPRESSION-HERE")</code> in its JavaScript console, or the [https://chrome.google.com/webstore/detail/xpath-helper/hgimnogjllphhhkhlmebbmlgjoejdpjl XPath Helper] extension.
* If you use [http://www.mozilla.org/en-US/firefox/new/ Firefox], we recommend the [https://addons.mozilla.org/en-US/firefox/addon/firebug/ Firebug] add-on to help identify the parts of the HTML code which contain the information you need.
** For XPath authoring, use [https://addons.mozilla.org/en-US/firefox/addon/xpather/ XPather] or [https://addons.mozilla.org/en-US/firefox/addon/firefinder-for-firebug/ Firefinder for Firebug]. 

===Supported Sites and Examples===

TBD

===Develop Web Applications with BigSemantics===

TBD

[[Metadata-In-Context-Expander-(MICE)|Metadata In-Context Expander (MICE)]] is a JavaScript application built upon BigSemantics. With MICE, you can dynamically extract metadata from supported websites and see it in your browser with a clean interface. You can also click on the plus sign (+) to expand connected metadata just in place, without having to go to that page.

This [http://ecologylab.net/research/bigsemantics/MICE/index.html demo] allows you to also see the wrapper and structure of extracted semantic data. '''It's a great way of getting a feel of what BigSemantics can do for you.'''

For the code of and development with MICE, see [https://github.com/ecologylab/BigSemanticsJavaScript <code>BigSemanticsJavaScript</code>].

* [[Use BigSemantics service]]

===Develop Java / C# Applications with BigSemantics===

TBD

* [[Use extracted metadata in program]]
* [[Exchange semantic data across system boundaries]]



==I Want More Wrappers!==

It is possible that you want to work with semantics from a web site but BigSemantics has not yet provided support for that site. Don't worry, one of the advantages of using BigSemantics is that you can author your own wrapper and then be able to work with that site!

This section will show you how to author your own wrapper for an unsupported web site. First, you need to set up a development environment. Then, you will learn about the in-and-outs of wrappers: defining data structures, attaching extraction rules, and so on. The Wrapper Dev Assist tool can help you handle some details.

Don't forget to use [https://github.com/ecologylab/BigSemanticsWrapperRepository/pull/new/master Pull Requests] to share your wrappers to the world!

===Tutorials===

* [[Check out code and set up development environment]]
* [[Tutorial on data structure definition | data structure definition]]
* [[Tutorial on information extraction| information extraction]]
* [[Tutorial on semantic actions| semantic actions]]
* [[Tutorial on compiling wrappers | compiling wrappers]]
* [[Tutorial on running MmTest | running MmTest]]
* [[Tutorial on common problems with wrapper authoring | common problems with wrapper authoring]]
* [[Tutorial on advanced wrapper features | advanced wrapper features]]

===Code Samples===

Code samples can be found <a href="https://github.com/ecologylab/BigSemanticsJava/tree/master/BigSemanticsSDK/src/ecologylab/bigsemantics/example">in the <code>BigSemanticsSDK</code> project</a>.

* [[Code-samples#wiki-Weather_Data_Collector|Weather data collector]]
* [[Code-samples#wiki-Search_Multiple_Engines|Search multiple engines]]
* [[Code-samples#wiki-Linking_Semantics|Link semantic data from different web sites]]

===Specifications===

* [[Meta-Metadata language specification]]

==Support==

For general support, please contact us at '''&#109;&#101;&#116;&#97;&#109;&#101;&#116;&#97;&#100;&#97;&#116;&#97;&#64;&#103;&#111;&#111;&#103;&#108;&#101;&#103;&#114;&#111;&#117;&#112;&#115;&#46;&#99;&#111;&#109;'''.