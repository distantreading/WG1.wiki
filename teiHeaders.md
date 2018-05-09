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

#### The extent statement (&lt;extent>)

This must supply :

- one or more &lt;measure> elements, indicating the size of the text. The size must be given as
numeric content, and the type of measurement must be either words or pages, as indicated by the
@unit attribute.

#### The publication statement (&lt;publicationStmt>)

This must contain a single &lt;p> element containing a fixed phrase such as "Incorporated into the
ELTeC on " (or its equivalent in the appropriate language), followed by a date, tagged with the
&lt;date> element.

#### The source description (&lt;sourceDesc>)

This must contain at least one &lt;bibl> element containing a bibliographic description of the
source text from which the ELTeC version has been derived. This description might include any or all
of the following standard TEI bibliographic elements:

- &lt;author>, &lt;title>, &lt;pubPlace>, &lt;publisher>, &lt;date>
- &lt;idno> may be used if the source text has a standard identifier such as an ISBN or library shelf mark
- &lt;relatedItem> may be used to provide a bibliographic description of an intermediate source
- &lt;ref> may be used to supply a URI if the source used is online

#### The profile description (&lt;profileDesc>)

#### The source description (&lt;revisionDesc>)