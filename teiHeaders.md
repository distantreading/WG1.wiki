Every ELTeC text includes a TEI Header supplying metadata to describe it. There is also a TEI Header
for the whole collection, which has additional information common to all the texts. This page
lists the header components which should be supplied for every text, indicating briefly specific
usage rules. 

## This is a discussion draft! It may change!

Here is the basic template for an individual ELTeC header:

```
<teiHeader type="novelHeader">
  <fileDesc>
    <titleStmt>
        <title><!-- title of work --></title>
        <author><!-- information about the author --></author>
        <respStmt><!-- information about the encoder --></respStmt>        
    </titleStmt>
    <extent>
             <!-- size of the text, in pages and words -->
     </extent>
     <publicationStmt>
         <!-- standard text about status as part of ELTeC -->
    </publicationStmt>
    <sourceDesc>
     <bibl>
        <!-- bibliographic description of the printed source -->
     </bibl>
    </sourceDesc>
</fileDesc>
<profileDesc>
      <!-- additional descriptive information -->
</profileDesc>
<revisionDesc>
     <!-- revision information -->
</revisionDesc>
</teiHeader>
```

Each of the TEI elements shown above should be provided and used as described below.  The ELTeC schemas will reject as invalid a
document in which these conventions are not followed. 

The natural language used for text in the Header should be that of the language collection to which
the text belongs, e.g. French if the text is in French. The attribute @xml:lang may be supplied on
any element to indicate its content is in some other language where necessary.

### The file description (&lt;fileDesc>)

#### The title statement (&lt;titleStmt>)

This must supply :

- at least one &lt;title> element containing the standard title of the work, followed
by the phrase "ELTeC edition" (or its equivalent in the appropriate language). Multiple title
elements should be supplied only if the title has been translated into some other language.

- at least one &lt;author> element containing the standard name of the author, in the form SURNAME,
FORENAMES (BIRTHYEAR - DEATHYEAR). If either date is unknown, it may be replaced by a question-mark.
The author name should be that under which the author is conventionally catalogued, not necessarily
that found on the title page. 

- at least one &lt;respStmt> element containing one or more &lt;name> elements and one or more
&lt;resp> elements indicating the person/s responsible for producing the ELTeC edition, and the
nature of their responsibility respectively.

Here is a simple example, for a German text :

```
<titleStmt>
       <title>Auf zwei Planeten : edizion ELTeC</title>
       <title xml:lang="en">Two planets</title>
       <author>Laßwitz, Kurd(1848-1910)</author>
       <respStmt>
          <resp>editor</resp>
          <name>Alexander Geyken</name>
       </respStmt>
</titleStmt>
```



#### The extent statement (&lt;extent>)

This must supply :

- one or more &lt;measure> elements, indicating the size of the text. The size must be given as
numeric content, and the type of measurement must be either words or pages, as indicated by the
@unit attribute.

Here is a simple example, for a French text :

```
<extent>
<measure unit="words">12 000</measure>
<measure unit="pages">256</measure>
</extent>
```



#### The publication statement (&lt;publicationStmt>)

This must contain a single &lt;p> element containing a fixed phrase such as "Incorporated into the
ELTeC on " (or its equivalent in the appropriate language), followed by a date, tagged with the
&lt;date> element.

Here is a simple example, for an English text :

```
<publicationStmt>
   <p>Incorporated into the ELTeC <date>2018-02-12</date></p>
</publicationStmt>
```

#### The source description (&lt;sourceDesc>)

This must contain at least one &lt;bibl> element containing a bibliographic description of the
source text from which the ELTeC version has been derived. This description might include any or all
of the following standard TEI bibliographic elements:

- &lt;author>, &lt;title>, &lt;pubPlace>, &lt;publisher>, &lt;date>
- &lt;idno> may be used if the source text has a standard identifier such as an ISBN or library shelf mark
- &lt;relatedItem> may be used to provide a bibliographic description of an intermediate source
- &lt;ref> may be used to supply a URI if the source used is online

Here is a French example:

```
<sourceDesc>
<bibl>
<ref target="http://gallica.bnf.fr/ark:/12148/bpt6k931128v"> Tatiana Leïlof roman parisien (édition numerisée) </ref>
<publisher> gallica.bnf.fr / Bibliothèque nationale de France </publisher>
<idno type="ARK">12148/bpt6k931128v</idno>
<relatedItem type="printSource">
  <bibl><title>Tatiana Leïlof , roman parisien, par Édouard Rod</title>
  <publisher>E. Plon, Nourrit et Cie</publisher>
  <pubPlace>Paris</pubPlace>
  <date>1886</date>
</bibl>
</relatedItem>
</bibl>
</sourceDesc>
```
This encoding shows that the source of the ELTeC text is the digital facsimile provided under the title and ARK identifier indicated, and that that digital text is itself related to a print edition, published in Paris in 1886.

#### The profile description (&lt;profileDesc>)

This must contain at least one &lt;textClass> element providing information about the classification of this text. If the text uses more than one language, it may also contain a &lt;langUsage> element.

The &lt;textClass> element should contain one &lt;catRef element, and may also contain one or more &lt;keywords> element. The &lt;catRef> element must have a @target attribute specifying a series of classificatory codes. These codes are derived from the ELTeC selection criteria, and are listed here.
Each &lt;keywords> element may contain one or more &lt;term> element describing some aspect of the text. At present the descriptive keywords may be freely chosen. All the terms in a given &lt;keywords> list should use the same language, which should be that of the text itself, unless otherwise specified by means of an @xml:lang attribute.

If used, the &lt;langUsage> element should contain one or more &lt;language> element, one for each of the human languages used in the text. The @ident attribute of this element identifies the language using the ISO 639-2 code in the same way as the @xml:lang attribute. The @usage attribute may be used to indicate apprpoximately what percentage of the text uses this language. A brief description of the language may be given within the element.

Here is an imaginary Italian example:
```
<profileDesc>
  <langUsage>
     <language ident="en" usage="10">citazioni inglesi</language>
     <language ident="de" usage="10">citazioni tedeschi</language>
  </langUsage>
  <textClass>
     <catRef target="#authorM #canon1 #period5 #size2"/>
     <keywords xml:lang="en">
     	 <term>historical romance</term>
	 <term>multilingual</term>
     </keywords>
     <keywords>
       <term>romanzo storico</term>
       <term>plurilingue</term>
     </keywords>
   </textClass>
</profileDesc>
```

#### The revision description (&lt;revisionDesc>)

This contains at least one &lt;change> element, documenting significant revisions or versions of the asspociated text. Each change element has a @when attribute which gives the date of the change in  W3C format (YYYY-MM-DD) and the change elements are given in chronological order, most recent first. The content of the element should be a brief sentence indicating what was done and who was responsible for doing it, using the language of the text.

 
Here is an example from a Spanish text:
```
<revisionDesc> 
  <change when="20180427">Revisión en formato ELTeC: Lou Burnard</change> 
  <change when="20011004">Supervisión del texto : Marisa Payá (Supervisora)</change> 
  <change when="20011004">Revisión del formato : Josefina Carrión (Supervisora)</change> 
  <change when="20011127">Etiquetado del texto en XML-TEI : Ana López Díaz (Correctora)</change><change when="20040630">Revisión del etiquetado : Mari Carmen Jerez Gaona (Correctora)</change> 
</revisionDesc> 

```
