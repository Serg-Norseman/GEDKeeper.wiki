In [1] 1998, Michael H. Kay proposed [2] GedML. A XML Schema, a DTD, for this proposal was [3] released. In GedML's DTD, most of the GEDCOM 5.5 tags have been translated into XML elements with the same name; e.g., INDI tags are simply <INDI> elements. Other tags, though, have been translated; e.g., SOUR tags are <Source> elements. GedML is also missing the <TRLR> element which replicates the GEDCOM 5.5 TRLR tag. This tag indicates the end of a GEDCOM 5.5 file. It is absent from GedML because the closed document root element, </GED>, performs the same function, rendering a <TRLR/> element superfluous. Considering these differences, as far as the DTD is concerned, GedML is not an one-to-one translation of GEDCOM 5.5 into XML.

Kay, however, also released a Java language program that translates GEDCOM 5.5 files into XML documents. The markup language of these documents does not have a XML schema (DTD, W3C XML Schema). However, a review of the output of his program reveals that all GEDCOM 5.5 tags have been translated to XML elements with the same name, just like [[GEDCOM 5.5 XML]]. There is, though, one missing element: the one corresponding to the TRLR tag. Given this flaw, this version of GedML also fails to be an one-to-one translation of GEDCOM 5.5 into XML.


***
1. http://mailman.ic.ac.uk/pipermail/xml-dev/1998-April/003200.html
2. http://xml.coverpages.org/GedML-Kay-Snapshot200212.html
3. http://xml.coverpages.org/gedml980821.html
4. https://www.tamurajones.net/GEDCOMAlternatives.xhtml

