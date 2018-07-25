# Textual features and their encoding

This table tries to map identifiable features of a novel to the different ways it might be encoded
at each of the three levels of ELTeC encoding. Or, to look at it another way, it identifies which
annotations you can expect to be provided by an encoded text at each such level. It is a discussion
document so feel free to add your comments/corrections/preferences.

In this table, *omitted* means the textual feature is either silently suppressed or commented out 
in the encoded version;
&lt;gap> means that the presence of the feature is marked  by an empty &lt;gap> element but 
any associated text content is suppressed; *unmarked* means that the text concerned is retained but no markup distinguishes it from
its surroundings.

At every level, every novel is represented by a &lt;TEI> element, containing a &lt;teiHeader> 
and a &lt;text> element. 

Every text has a unique identifier comprising 3 uppercase letters
and four digits, e.g. ENG1234. This identifier must be supplied
as the value of an xml:id attribute on the root &lt;TEI> element.
The primary language of the text must also be specified, using
the xml:lang attribute on the same element.

The structure of the TEI Header is the same for each level: for details see [this page](https://github.com/distantreading/WG1/wiki/teiHeaders)


The following features are encoded in the same way in every ELTeC text, using the elements indicated:

 Textual Feature |Encoding  | Notes
|--|--|--|
|Page break|	&lt;pb/>| @n supplies printed page number; @facs supplies URI of image|
|Authorial preface, foreword, appendix, etc|&lt;div type="liminal"> within &lt;front> or &lt;back> as appropriate||	
|Non-authorial preface etc.| omitted||
|volume, chapter etc.|	&lt;div> nested as necessary within &lt;body>|	@type may be chapter, vol, or group (for anything else);@n may indicate original numbering|
|Heading or title|	&lt;head> at start of &lt;div>; &lt;trailer> at end||
|Running title/page footer 	|omitted|	Page number should be included in pb/@n|
|Prose paragraph or list item|	&lt;p>	|Discard any formatting information|
|Verse line|&lt;l>|	Use only for verse lines in display blocks|


The following textual features are treated differently by ELTeC texts of differing levels: 

| Textual Feature |Level 0 Encoding  | Level 1 Encoding | Notes
|--|--|--|--|
| Title page |omitted  | &lt;div type="titlePage"&gt; within &lt;front>|components are encoded as &lt;p>|
|Table of contents, errata list, other liminal matter|	omitted	|&lt;gap>	|use @type to specify what has been omitted|
|Mid-chapter structural marker|	ignored	|&lt;milestone/>	|use @unit and @rend to describe format|
|Authorial footnote|omitted	|&lt;note> and &lt;ref> |transcribe note text within a &lt;note> within &lt;div type="notes"> inside &lt;back>; mark point of attachment with &lt;ref> in text;	use @target of &lt;ref> to point to &lt;note> (see example)|
|Font change|&lt;hi> (no attributes)	|If possible, replace &lt;hi> with &lt;foreign>, &lt;title>, or&lt;emph> as appropriate	|may also use @rend attribute with values ul ro sc it (tbc)| 
|Graphic	|omitted	|&lt;gap type="graphic">	|use @desc to describe the content of the graphic|
|Quotation, display block, epigraph etc.|	&lt;p> (or series of &lt;l>)	|&lt;quote> containing one or more &lt;p> or &lt;l>|	?|
|Editorial correction|	unmarked|&lt;corr>|use wherever encoded text differs from printed original.|

Current versions of the ELTeC schema in RELAX NG (compact syntax) are available from the following
addresses:

- https://distantreading.github.io/Schema/eltec-0.rnc (level 0)
- https://distantreading.github.io/Schema/eltec-1.rnc (level 1)

To check whether a text is valid against an ELTeC schema in oXygen, insert a PI like the following at the
start of the document:

```
<?xml-model href="https://distantreading.github.io/Schema/eltec-1.rnc" type="application/relax-ng-compact-syntax"?>
```
For full information about the TEI ODD from which the schemas are derived, see
- https://distantreading.github.io/Schema/eltec-0.html (level 0)
- https://distantreading.github.io/Schema/eltec-1.html (level 1)

