# Textual features and their encoding

This table tries to map identifiable features of a novel to the different ways it might be encoded
at each of the three levels of ELTeC encoding. Or, to look at it another way, it identifies which
annotations you can expect to be provided by an encoded text at each such level. It is a discussion
document so feel free to add your comments/corrections/preferences.

**CAUTION : this table is not up to date and will be replaced shortly! [LB 2018-04-19]**

In this table, *omitted* means the textual feature is entirely missing from the encoded version;
&lt;gap> means that the presence of the feature is marked  by an empty &lt;gap> element but 
any associated text content is suppressed; *unmarked* means that the text concerned is retained but no markup distinguishes it from
its surroundings.

We assume that every novel will have a TEI Header and a &lt;text> element. The structure of the TEI Header, and probably also its content, is the same for each level, and we don't therefore include it in this table.

| Textual Feature |Level 0 Encoding  | Level 1 Encoding | Level 2 Encoding
|--|--|--|--|
| Title page |Omitted  | <div type="titlePage"&gt; within &lt;front>| omitted|
| Table of contents |Omitted  | &lt;gap>| omitted|
| Page break | <pb/&gt; [1] | <pb/&gt; |omitted|
| Authorial preface/introduction | <div type="liminal"&gt; within &lt;front> | <div type="liminal"&gt; within &lt;front> |? |
| Authorial afterword/appendix | <div type="liminal"&gt; within &lt;back> | <div type="liminal"&gt; within &lt;back> |? |
| Authorial footnotes |omitted|&lt;note> &lt;ref> [2]|?|
| Errata list|omitted|&lt;gap>|omitted|
| Section/part/chapter|&lt;div> nested as necessary within &lt;body>[3]|&lt;div> nested as necessary within &lt;body>|&lt;div> nested as necessary within &lt;body>|
| Heading|&lt;head>|&lt;head>|&lt;head>|
| Running title/page footer |omitted|omitted|omitted|
|Paragraph|&lt;p>|&lt;p>|&lt;p>|
|graphics|omitted|&lt;gap>|omitted|
|list-item|&lt;p>|&lt;p>|&lt;p>|
|verse line|&lt;p>?|&lt;l>|?|
|quotation or display block|&lt;p>|&lt;quote>|?|
|font change|unmarked|&lt;hi>[4]|&lt;hi>|
|editorial correction|unmarked|&lt;corr>|?|
|codeswitching or other distinct phrase|unmarked|&lt;foreign>, &lt;title>, &lt;emph>|?|
|tokenization|none|none|&lt;w>[5]|
|structural break|ignored|&lt;milestone/>|ignored|



### Notes

1. attributes : n for sequence; facs for image link
1. point of attachment encoded with &lt;ref> body of notes in a separate &lt;div? or embedded
&lt;note>s ?
1. attributes: xml:id; type (closed list?); level? 
1. attributes: rend (closed list?)
1. attributes to include pos, lemma
