==Introduction==

'''BigSemantics''' is a free and open-source software architecture for developing powerful applications that present interactive metadata semantics from diverse information sources. An example is the [http://ecologylab.net/mice Metadata In-Context Expander (MICE)] which helps the user maintain context while exploring linked semantics. [https://github.com/ecologylab/BigSemantics/wiki/Developing-Web-Applications-using-BigSemantics This wiki page] shows how you can use the MICE interface in your own web applications.

BigSemantics provides a meta-metadata language for defining metadata types, a repository of meta-metadata types supporting a wide range of sources, runtime libraries for conveniently accessing and using semantics in different programming languages, and a web service that is available to the public.

For more details, please see our [http://ecologylab.net/research/publications/metaMetadataCIKM.pdf CIKM 2010 paper].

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

The repository includes wrappers ranging from everyday services such as Amazon Product, Trip Advisor, and Google Books, to professional digital libraries such as the ACM Digital Library and IEEE Xplore, as well as movies, games, blog posts, and so on. In the repository, wrappers written in meta-metadata are organized by '''inheritance''', in a hierarchical type system, making it easy to reuse and extend. Polymorphism of the metadata type system enables seamlessly integrating new wrappers into existing systems. The repository and the type system help us and interested developers curate wrappers, forming an infrastructural basis to support applications working with heterogeneous and interconnected metadata on the web.

Click the following image to explore supported types and sources using our [http://ecology-service.cse.tamu.edu/metametadata_ontology.html interactive ontology visualization].
Check out [http://ecology-service.cse.tamu.edu/domain_type_examples.html the table of examplary sites, wrappers, and interactive semantics]. In the table, click on the link to see BigSemantics in action, using MICE.

[http://ecology-service.cse.tamu.edu/metametadata_ontology.html [[http://ecologylab.net/research/bigsemantics/images/types.svg|width=900px]]]

The repository is distributed with BigSemantics and is also [https://github.com/ecologylab/BigSemanticsWrapperRepository hosted on GitHub].

===Research===

For publications related to BigSemantics (previously known as meta-metadata), see [http://ecologylab.net/bigsemantics our research page].



==Getting Started==

===Prerequisites===

* '''XML''': A basic understanding of XML is needed because meta-metadata is an XML based language. If needed please see an [http://www.w3schools.com/xml/default.asp XML tutorial].

* '''XPath''': The ability to form XPath expressions is necessary. These expressions are heavily used to retrieve data from HTML pages. [http://www.w3schools.com/xpath/default.asp XPath tutorial].

* '''Regular Expression''': Regular expression are used often in meta-metadata for specifying either URLs or parts of text. [http://gnosis.cx/publish/programming/regular_expressions.html Regex tutorial].

* '''S.IM.PL''': For a deeper understanding of how Meta-Metadata works, it might be helpful to understand some of the core concepts behind [https://github.com/ecologylab/simpl/wiki S.IM.PL].

===Recommended Tools===

These tools are not necessary but we have found them helpful in authoring meta-metadata. They help when locating information in a page's HTML and forming XPath expressions:

* If you use [https://www.google.com/intl/en/chrome/browser/ Google Chrome], we recommend using its built-in Developer Tools (accessible from menu).
** For XPath authoring, we recommend using <code>$x("XPATH-EXPRESSION-HERE")</code> in its JavaScript console, or the [https://chrome.google.com/webstore/detail/xpath-helper/hgimnogjllphhhkhlmebbmlgjoejdpjl XPath Helper] extension.
* If you use [http://www.mozilla.org/en-US/firefox/new/ Firefox], we recommend the [https://addons.mozilla.org/en-US/firefox/addon/firebug/ Firebug] add-on to help identify the parts of the HTML code which contain the information you need.
** For XPath authoring, use [https://addons.mozilla.org/en-US/firefox/addon/xpather/ XPather] or [https://addons.mozilla.org/en-US/firefox/addon/firefinder-for-firebug/ Firefinder for Firebug]. 

===Supported Sites and Examples===

Check out [http://ecology-service.cse.tamu.edu/domain_type_examples.html the table of examplary sites, wrappers, and interactive semantics]. In the table, click on the link to see BigSemantics in action, using MICE.

You can also use the [http://ecology-service.cse.tamu.edu/metametadata_ontology.html interactive ontology visualization] to see what types and wrappers are available.

===Develop Web Applications with BigSemantics===

Using BigSemantics for your very own web application is simple. We provide three ways to obtain and display metadata, depending on your needs.
###"I want to display metadata in a pre-built interface"

Just use MICE: [Getting Started with MICE](https://github.com/ecologylab/BigSemantics/wiki/Metadata-In-Context-Expander-(MICE))

###"I want to display metadata in my own interface"

Use MetadataLoader.render(). It grabs metadata from a url and supplies a convenient metadataViewModel to whatever callback function you pass into it. See [MetadataLoader.render() ](https://github.com/ecologylab/BigSemantics/wiki/Developing-Web-Applications-using-BigSemantics#using-the-metadataloader-and-mice)
###"I want to manually manipulate metadata in a JSON format"

The '''BigSemantics Web Service''' helps extract metadata from web documents, with corresponding wrappers that contain schema information and presentation instructions. Extracted metadata and corresponding wrappers are returned as either XML or JSON data, and can be wrapped in a callback function for use with JavaScript based web applications. The [https://github.com/ecologylab/BigSemantics/wiki/Use-BigSemantics-Service#wiki-access-bigsemantics-service BigSemantics Service API specification] contains details.

We provide a REST style BigSemantics Web Service and JavaScript libraries to help web developers build web applications that use and operate on semantic information.

We provide a set of JavaScript functions as a library to help developers work with the service through regular function calls. The library also help prepare extracted metadata for presentation, by recursively binding metadata with meta-metadata which contains presentation semantics. We also provide another JavaScript library to render extracted metadata with a default interface consisted of styled HTML5 elements. The same libraries have been used to implement the [[Metadata-In-Context-Expander-(MICE)|Metadata In-Context Expander (MICE)]]  that supports presenting and exploring metadata without leaving the page.

See [https://github.com/ecologylab/BigSemantics/wiki/Developing-Web-Applications-using-BigSemantics an example web application using BigSemantics and JavaScript library API specifications] for more details.

===Develop Java / C# Applications with BigSemantics===

You can also use BigSemantics in your Java or C# applications. The following of this section focuses on Java, but the process and paradigm applies to C# too.

First of all, you need to [[Check out code and set up development environment | set up a development environment]].

To make it easy to use semantics in these applications, BigSemantics automatically generates native '''metadata classes''' in the target programming language, which have the same data structures as the metadata defined by wrappers, through the process of ''compiling''. At runtime, BigSemantics will map extracted semantics to instances of these metadata classes, and your program can operate on these instances the same way as it operates on native objects. See the tutorial on [[Tutorial on compiling wrappers | Compiling Wrappers]].

The BigSemantics runtime uses a callback mechanism to asynchronously return extracted metadata (as instances of metadata classes). You will need to first create a ''session'', and then request semantics with a callback method. See details in [[Use extracted metadata in program | Using BigSemantics in Program]].

With support from the underlying [https://github.com/ecologylab/simpl/wiki S.IM.PL.] framework, extracted semantics can be serialized, transferred across systems, and deserialized into native objects in another program. Special handling is needed to make sure that information can be transferred correctly. See the tutorial on [[Exchange semantic data across system boundaries | Exchanging semantics]].

We also included <a href="https://github.com/ecologylab/BigSemanticsJava/tree/master/BigSemanticsSDK/src/ecologylab/bigsemantics/example">code samples</a> in the BigSemantics source, for you to get started:

* [https://github.com/ecologylab/BigSemanticsJava/blob/master/BigSemanticsSDK/src/ecologylab/bigsemantics/example/ExampleOne.java The first example: basics]
* [[Code-samples#wiki-Weather_Data_Collector | Weather data collector]]
* [[Code-samples#wiki-Search_Multiple_Engines | Search multiple engines]]
* [[Code-samples#wiki-Linking_Semantics | Link semantic data from different web sites]]



==I Want More Wrappers!==

It is possible that you want to work with semantics from a web site but BigSemantics has not yet provided support for that site. Don't worry, one of the advantages of using BigSemantics is that you can author your own wrapper and then be able to work with that site!

This section will show you how to author your own wrapper for an unsupported web site. First, you need to set up a development environment. Then, you will learn about the in-and-outs of wrappers: defining data structures, extracting semantics, and attaching presentation semantics and semantic actions. The Wrapper Dev Assist tool can help you handle some details.

===Tutorials===

* [[Check out code and set up development environment | Check out code and set up a development environment]]
* [[Tutorial on wrapper dev assist | Run the Wrapper Dev Assist]]
* [[Tutorial on data structure definition | Define data structures]]
* [[Tutorial on information extraction | Extract semantics]]
* [[Tutorial on semantic actions| Attach presentation semantics and semantic actions]]
* [https://github.com/ecologylab/BigSemantics/wiki/Tutorial-on-wrapper-dev-assist#wiki-viewing-extracted-semantics Visualize semantics in MICE]
* [[Tutorial on advanced wrapper features | Advanced wrapper features]]

Don't forget to use [https://github.com/ecologylab/BigSemanticsWrapperRepository/pull/new/master Pull Requests] to share your wrappers to the world!

===Specifications===

* [[Meta-Metadata language specification]]

==Support==

For general support, please contact us at <a href='&#109;a&#105;lto&#58;b%&#54;&#57;%67s&#101;ma%6Etic%73&#64;g%6F&#111;g&#37;&#54;Ce%&#54;7rou%70&#115;&#46;c&#111;&#37;6D'>&#98;igs&#101;mant&#105;cs&#64;go&#111;g&#108;egr&#111;&#117;p&#115;&#46;&#99;o&#109;</a>.