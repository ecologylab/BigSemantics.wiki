
After authoring your own wrappers, you need to compile them into a target programming language, such as Java or C#, so that the meta-metadata and/or your application can use them. Remember that you need to setup the environment using Java and Eclipse to use the compiler.

MetaMetadata compiler compiles meta-metadata repository into metadata class declarations in a target programming language, with the same type hierarchy. The compilers themselves are written in Java, in the Java project ''simplTranslators'', in the package ''ecologylab.semantics.compiler''.

Currently, the entry class for the meta-metadata-to-Java compiler is
''MetaMetadataJavaTranslator''. For C#, the entry class is ''MetaMetadataDotNetTranslator''.

For your convenience, two launch files have been added to the project:
* Run ''CompileMmdToJava.launch'' to compile to Java.
* Run ''CompileMmdToCSharp.launch'' to compile to C#.
You can launch these shortcuts from Eclipse by right clicking it and select Run, as shown below:
<img src=http://ecologylab.net/research/simplGuide/metaMetadata/images/runCompiler.png />=

The compiler generates metadata class declarations in default locations:
* For Java, it is the '''ecologylabGeneratedSemantics''' project.
* For C#/.NET, it assumes that your workspace is in the same level with your Eclipse workspace, and with the name '''ecologylabSemantics.NET''' for the solution folder. (See environment setup for the recommended layout)
