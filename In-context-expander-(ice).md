<span style="font-size: x-large"><u>'''''[http://ecologylab.net/research/bigsemantics/MDC/ Try MICE]'''''</u></span>

==Overview==

Built upon [https://github.com/ecologylab/BigSemantics/wiki BigSemantics],
MICE is a novel interface that allows you to visualize [[Home#wiki-Principles|metadata]] from supported websites dynamically. By clicking on the plus sign (+), it also allows you to expand connected metadata in place without navigating to the page.

==Getting Started with MICE==

[http://ecologylab.net/research/bigsemantics/MICE/ MICE] is easy to use.

For example, [http://ecologylab.net/research/bigsemantics/MICE/?url=http://www.imdb.com/title/tt0454876/ this link] allows you to see the metadata for the movie ''Life of Pi'' from IMDb. It shows information about the movie such as title, abstract, ratings, and cast. Clicking on the plus sign will cause MICE to bring in connected metadata, such as information about one of the movie's cast. Such expansion of metadata can be applied again, for example, to find movies that one actor or actress was starred in.

[http://ecologylab.net/research/bigsemantics/MICE/?url=http://en.wikipedia.org/wiki/Life_of_Pi_(film) This link] visualizes the metadata for the same movie from Wikipedia. Again, connected topics and categories can be further expanded, to bring in more metadata.

The above examples highlight some features of MICE:

* MICE works with different types of information. In the IMDb example, it works with information about not only movies but also people. In fact, the MICE interface is driven by types, specified in the form of [[Home#wiki-Principles|wrappers]] in BigSemantics.
* MICE is dynamic. There is no need to prepare IMDb or Wikipedia data into a certain format in advance for MICE to work. MICE is designed to work with live Internet information.
* MICE expands metadata in context. In contrast, with typical web browsers, when you click on a hyperlink to find relevant information, the tab reloads, or a new tab pops up. In either case, you lose the context. Maintaining context can be useful, for example, when you want to compare the cast list for different movies.

'''Examples:'''

* [http://ecologylab.net/research/bigsemantics/MICE/index.html?url=http://en.wikipedia.org/wiki/Red_panda Wikipedia Page]
* [http://ecologylab.net/research/bigsemantics/MICE/index.html?url=http://www.amazon.com/Aurora-Plush-Babies-Baby-Panda/dp/B000N1NDHI/ Amazon Product]
* [http://ecologylab.net/research/bigsemantics/MICE/index.html?url=http://www.imdb.com/title/tt0441773/ IMDb]
* [http://ecologylab.net/research/bigsemantics/MICE/index.html?url=http://dl.acm.org/citation.cfm?id=1871437.1871580 ACM Portal Article]

==For Developers==

MICE is also available as a JavaScript library. MICE allows developers to dynamically render extracted semantics into rich interactive UI components using HTML and CSS. MICE relies on AJAX requests to a [[Use-BigSemantics-Service|back-end service]] to provide the semantics and corresponding wrapper (which contains the needed presentation rules) for a given source document URL.

[https://github.com/ecologylab/BigSemanticsJavaScript View the Github project]