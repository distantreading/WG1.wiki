# ELTeC: corpus composition and extension collections

This working paper was prepared by the Task Force on Corpus Composition Criteria and was approved by the Working Group in August 2020.  Its object is to clarify the criteria used to evaluate the composition of  ELTeC language collections criteria, and to propose simple ways of instrumentalizing these criteria. 

The base reference for these criteria is the 
[WG1 Sampling Proposals document](https://distantreading.github.io/sampling_proposal.html) (https://distantreading.github.io/sampling_proposal.html) which was agreed by WG1 in 2018. The criteria defined there are not substantially modified by the proposals of this document, but some of them are made more explicit.

## A brief reminder of the eligibility criteria

Apart from the corpus composition criteria proper, there are some eligibility criteria:
- Only novels can be included, that is fictional narrative prose of at least 10.000 words.
- Novels need to have been published between 1840 and 1920 inclusive.
- Novels need to have been written in the respective language in the original;   translations are excluded.   
- Novels need to have been published in a European country at the latest within a decade of their first publication.
- We prefer novels that have been published in book form, rather than as serial parts, wherever possible.  
 
Novels not meeting these criteria should not be included in the main ELTeC language repository. They may however be stored in an ELTeC extension repository, if so desired.

## A note on text encoding

All texts must be formally validated against either the ELTeC-0 or the ELTeC-1 schema. In addition, texts should respect a few other validation criteria which are not currently checked by the XML schema:
*  the text must have at least 10,000 words
* a VIAF code should be supplied for the author
* the source description should indicate a digital source if the text is derived from one as well as a print source, preferably that of the first edition
* a URI should be provided for an online version of a source if this is known: this should be given as a &lt;ref> element
* a URI may also be provided for any standard catalogue entry for the work: this should be given as an &lt;idno> element
*  in the body of the text, div/@type values should be correctly used. In particular:
  -  the body of a text must have at least one &lt;div type="chapter">
  - any further subdivisions of a &lt;div type="chapter"> should not be indicated by &lt;div> elements but by &lt;milestone> elements
  - any higher-level grouping of &lt;div type="chapter">s (smaller than the &lt;body>) should be indicated by &lt;div type="group">
  - prefatory or valedictory sections  supplied by the author should be marked using &lt;div type="liminal"> and placed inside &lt;front> or &lt;back> as appropriate
  - if the title page is transcribed, it should appear as a &lt;div type="titlepage"> inside the &lt;front>. For multi-volume works, however, the titlepage of the second and subsequent volumes may appear inside a &lt;div type="group">
*  original (authorial) footnotes should be indicated in the body of the text by &lt;ref> elements only; the text of the footnote should be given as a &lt;note> inside a &lt;div type="notes"> inside the &lt;back>. The values for @xml:id used to link the two must be unique across all ELTeC collections, and should therefore use the text identifier as a prefix.

Again, novels not meeting these criteria should not be included in the main ELTeC language repository. They may however be stored in an ELTeC extension repository, if so desired.

## A brief reminder of the corpus composition criteria 

The overall aims of the corpus composition criteria are:-
- to achieve some level of comparability between the collections;
- to help maximize the variety of novels we make available, particularly novels outside the traditional canon; and
- to support a certain number of key methods of text analysis.

Note that the following corpus composition criteria distinguish between a minimum value every collection should seriously aim to attain, and an ideal or optimal value that some may try to attain beyond that.      
1. *Level* Texts may be provided in either encoding level 0 or encoding level1, or in both. However, a given novel can be included only once. Since level 0 is a subset of level 1, when both levels are available only the level 1 version of a text will be included.
1. *Collection size* The total number of novels  should be 100. Because this collection size allows for some sampling to happen, it is a rather important criterion.
1. Author gender. The proportion of novels written by female authors should be at least 10%. Ideally, this would be a somewhat higher percentage, around 30% or even up to 50%. However, more is not necessarily better in this category because it will impact comparability between collections.
1. *Reprint count* The proportion of novels with low reprint count, which is our measure for canonicity, should be at least 30%. Ideally, it would be 40-60%. It should not be more than 70%, because otherwise there will not be enough space for novels with high reprint count.
1. *Time slot* The number of novels in each of the time slots should be as similar as possible, with at least 20% of the novels in each time slot. Ideally, the value would be close to 25% of novels in each of the four time slots.
1. *Size category* The proportion of short novels should be at least 20%, and the proportion of long novels should be at least 20% as well. Short novels are 10-50k words in length. Long novels are more than 100k words in length. Ideally, each length category would be represented with around 30-40% of the novels.
1. *Novels per author* The number of authors represented with exactly 3 novels should be between 9 and 11. No authors should be represented with more than 3 novels. The remaining (67 to 73) novels should each have been written by a different author to maximize variety. If it helps with attaining other corpus composition criteria, a small number of authors can also be represented with 2 novels.  

## Compliance with the corpus composition criteria

The overall level of compliance with the corpus composition criteria can be determined manually using the E5C (ELTeC Corpus Composition Criteria Compliance Calculator), an online tool which is available [here](https://docs.google.com/spreadsheets/d/1v6nnwkLfbMjBTnjCyVu7peSwlRwKDrJe31PDbX4nZIQ). A score below 50 indicates  serious issues which should be addressed before the collection can be published on Zenodo ; a score close to 100 indicates that all corpus composition criteria are fully or almost fully met. 

The  [ELTeC summary page](https://distantreading.github.io/ELTeC/index.html) now gives an indication of the E5C score for each language collection, as well as highlighting areas for improvement. An E5C score higher than 75% is highlighted in green. Individual factors of that score which are below recommended values are highlighted in red. Hovering over a value will trigger a popup indicating the score derived from that value.

It is recognised that for some languages, it is difficult or impossible to meet all of the corpus composition criteria. In particular, while meeting the requirement for the number of texts in a collection is usually straightforward, doing so while maintaining an appropriate distribution across the various "balance" criteria may not be so easy. 

An extension collection can be used to address two common situations: (a) many eligible novels have been identified and encoded in the corpus building process, but cannot all be included because they would skew the balance achieved in terms of corpus composition; (b) additional novels exceeding the temporal scope of ELTeC, for example novels published in the period 1800-1839, are required. 

 We identify here four main scenarios and suggest an appropriate strategy for each.  
 1. Although the collection contains  between 95 and 100 novels, it does not respect one or more of the  composition criteria,  resulting in an E5C score of less than 100. In this case, the E5C score should be maximized by strategically moving between 15 and 20 novels to the extension collection. The resulting reduced collection can be published as a regular ELTeC collection, with clear indication of collection size and E5C score, and a reference to the extension collection.
1. There are more than 50 but less than 100 novels. However, if the corpus composition criteria are applied proportionally, they can be met fully or almost fully. The resulting E5C score will still be  less than 100 (typically around 80-90), because of the smaller number of novels, but such a collection can be published as a regular ELTeC collection, with clear indication of collection size and E5C score.
1. There are more than 50 but less than 100 novels. In addition, there is a significant departure from one or several corpus composition criteria. As a result, the E5C score is  below 80 (typically between 60 and 80). This collection needs further work before it can be published as a regular ELTeC collection. If further work indicates that it is simply impossible to meet the composition criteria, for example because no texts can be found for some category, this should be clearly documented in the collection README. However, it can of course remain on Github.
1. There are less than 50 novels. Irrespective of the composition criteria,  this collection has not yet reached the size required for publication as a regular ELTeC collection, and will not be included in official Zenodo release. However, it can of course remain available as part of the Github collection.



