Versioning Guidelines for ELTeC – First Draft / open for discussion! 

### ELTeC
* ELTeC is defined as a collection of sub-corpora. Each sub-corpus contains novels in a different language.
* ELTeC is stored in its own organization (cf. [https://github.com/COST-ELTeC](https://github.com/COST-ELTeC)).
* Each ELTeC sub-corpus (language collection) is stored in its own repository.
* Metadata for the whole ELTeC collection is provided by a teiHeader. Metadata for individual texts is 
provided by a teiHeader in each text.
* ELTeC metadata is stored and updated in a repository along with the texts.
* All ELTeC texts are stored in a TEI format. For details see [[textFeatures]]

### Sub-corpora for Language Collection
* A language collection is defined as a set of 100 novels in a certain language. 
* Each text of a language collection gets a unique ID with a two-letter ISO language reference, e.g., “eng001”, “deu001”. (https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes)
* Each language collection will be stored, changed and updated in a repository, e.g., “ELTeC-deu”, “ELTeC-eng” etc. Additional to the languages proposed in the MoU of the Action, ELTeC can contain also language collections for texts of different cultural contexts and language variants in Europe, e.g. Swiss German, Catalan. The name of the repositories will be for example ELTeC-deu, ELTeC-gsw, ELTeC-spa, ELTeC-cat using the ISO 639-2 codes (which contain more language than the ISO 639-1 codes.)

* *For selection guidelines see [here](https://distantreading.github.io/sampling_proposal.html)**

* Each language collection repository contains different folders for the encoding levels:

i. Orig: for the original data (all available input formats)

ii. level0: basic TEI Encoding

iii.level1: richer TEI Encoding

iv. level2: richer TEI Encoding with tokenization and linguistic annotation

_I don't agree that different level encodings should be held in different folders (LB)_
_Could you explain why? (CO)_
_Just seems unnecessary complication. and it also makes it harder to detect when we have kept an out of date version.  (LB)_

Each schema will be stored in a Schema repository. 

Advantages: 
* This could be a useful approach, if we take into account that we will have texts in some collections which might not be represented in the richer encoding levels.
* This might depend on the data we can get and produce. There might be language collections for which we don't get texts which are initially fully encoded according to level 1 or can be encoded during the Action. 

_It is almost certain to be the case that most texts will be archived initially either at level 1 or at level 0. Since level 0 can always be automatically generated from level 1 (but not the reverse), there is no point in storing level 0 if level 1 exists, and we probably won't have time to generate level 1 if only level 0 is available (LB)_

_I agree with LB, keeping the consistency can become a headache, why not keep it simple? (Michal Kren)_

_We don't know for sure which texts we will get for each language. Only looking at level 1 encoding, we might exclude less represented languages. We also need to think of the level 2 encoding (which should be realized with the w-element and attributes for pos and lemma). (CO)_ 

_It's true that we don't know whether there's any correlation between likely encoding level and language; I doubt it though. (LB)_

_I agree that some thought about the level 2 encoding scheme would be useful! (LB)_ 

_Maybe I am missing something, but we will surely look not only at level 1 encoding. The point is -- as far as I understand it correctly -- that each text should be maintained only in the highest level available, provided that the lower-level encodings can be obtained automatically. Then, if anyone would need e.g. level 0 encoding of a level 1-encoded text, they could use a level1->level0 conversion provided by the project. This mechanism would be especially straightforward if it was possible to generate level 1 from level 2 automatically, and I think this is something we should aim for anyway, because we should try not to lose any information going up from level n to level n+1. But perhaps there are other considerations or constraints I don't know about... (Michal Kren)_

_I totally agree that we should aim for the highest encoding possible for each text. WG2 points out that for the level 2 encoding (w-element with pos + lemma) they would like to remove markup such as highlighting in order to avoid conflicting hierarchies between the word-level elements and the mark up elements. In this way, the schemas would represent different information (not adding up information)._

Disadvantage: 
* Of course, a drawback of this approach would be that we need to take care of the consistency of each representational level (in case we need to do some corrections in one level all other level should also be corrected).
_*IF* a level 1 text is made from a level 0 one, then it should replace it, so consistency should not be an issue (LB)_

### Versioning
* GitHub provides versioning control for each editing step (adding data, changing data etc.) 

### Release
* Separately from the versioning control via GitHub, we will publish identified releases of ELTeC (including all sub-corpora) on Zenodo.
* Each release will be published on Zenodo using a GitHub-Zenodo-Bridge.
_Actually, all we need to do is register on Zenodo, and then do a release on Github: ZENODO will do the archiving automatically (LB)_ _Correct (CO)_
* Each release will get a DOI in Zenodo for referencing purposes.
* Zenodo provides a DOI for each version.
* Zenodo provides a DOI for all versions together: “This DOI represents all versions, and will always resolve to the latest one”
* ELTeC will be citable, including a list of corpus editors. 

Advantages:
* On GitHub we can create, change and update the corpus. 
* For long-term archiving and referencing purposes, we can use Zenodo. This addresses all important issues concerning data management.
* Additionally, ELTeC will be more visible and findable by others researchers.
* Via a GitHub-Zenodo-Bridge, we can easily publish the current version of ELTeC without much effort (see e.g. https://guides.github.com/activities/citable-code/). 
* Archiving requires a stable institution which guarantees services. Zenodo’s perspective: “Built and developed by researchers, to ensure that everyone can join in Open Science.” (http://about.zenodo.org/) GitHub is strictly speaking an enterprise without such guarantees for researcher (and has recently been acquired by Microsoft)
* Zenodo provides DOI for stable referencing. GitHub does not provide DOI. 
* We are findable on Zenodo -> visibility. 

### Licence
The overall goal of the licence should be to encourage re-use, to make sure the creators of the collections receive proper academic credit, and to ensure our COST Action serves as a model for open access to textual resources. We talked about many options and scenarios and have come to the conclusion that the best licence would be a Creative Commons Attribution ("CC BY" for short) licence. Find out what this licence means here: https://creativecommons.org/licenses/by/4.0/

First of all, it should be clear that this licence does not apply to the text itself, as all texts we use are in the public domain. The licence also does not apply to the metadata, as (largely) factual data cannot and should not be copyrighted. This means the licence only applies to the TEI markup in the files or to any other annotations we may add.

The CC BY licence will ensure that other people can do almost anything with these texts, such as download them, annotate them, modify them, analyse them, integrate them into their own text collection, and republish any of these new versions. The only condition is that they mention the licence of the source (CC BY) and attribute the creators of the text collection (ideally by mentioning both the ELTeC URL and the names of the editors).

We have decided not to apply any more restrictive conditions on re-use, such as the non-commercial condition (NC), the no-derivatives condition (ND) or the "share-alike" condition (SA), as they restrict the flexibility with which our texts can be re-used. Such additional restrictions may also discourage potential users from using the texts in situations where they are unsure about the exact scope of the restriction.

There is one more issue regarding licencing, that of compatibility issues. If we come across a text that is relevant to an ELTeC collection according to the selection criteria, and it is available in a full-text digital format, maybe even with XML-TEI markup, but the licence is for example "CC BY-SA", "CC BY-ND" or "CC BY-NC", what do we do? Again, the licence can only apply to the markup, not the text. Strictly speaking, however, we would not be allowed to reuse the text with its markup and give it a less restrictive licence, using "CC BY". One way out would be to assume basic TEI markup cannot be copyrighted and any existing, more fancy markup would be either removed or replaced by our own fancy markup. However, if such a situation should occur, we recommend contacting the original editors of the texts and asking them for permission to use and re-licence the text with a "CC BY" licence.

To sum this all up: We propose to licence all ELTeC collections with a Creative Commons Attribution (CC BY) licence which applies to the markup, not the text itself.


### Release-Definition

Content
* Each text collection contains several files in different formats (level of encodings). Each release on Zenodo contains all data files according to the structure of the repository.  

### Version numbering
During the Action, we might want to iteratively publish the corpus. Next to a DOI, a version number might be useful to add. A consistent version numbering scheme enables data users to track whether a collection has changed and if a new version is available, determine specifically which version they used before and which version they are working with now set expectations about how each version would differ. (https://www.ands.org.au/working-with-data/data-management/data-versioning) When we use a consistent numbering, we can refer on each release in an easy way, e.g., in a conference abstract where we can refer on “ELTeC Version 1.0.1” and additionally use the DOI for publication references.   
Options:
* ELTeC as a super corpus gets a version number.
* Each subcollection as a sub-corpus gets a version number too.

### Kind of version number
We can use a Major.Minor numbering system where a major revision means for example that substantial data is added, changes in the data model are made. (1.0 -> 2.0). A minor revision may indicate that we renamed or, corrected data (2.0 ->2.1).

### Open Questions
1.  What kind of change in the data will cause a new version on Zenodo? Do we want to decide this each time individually?
* We may regard a new version to be created when there is a change in the structure, contents, or condition of the resource.
* This might mean for example that we publish a new version of a subcollection whenever new texts are added, or we publish a new version at a specific point in time based on the Action’s phases?
2.  If we take ELTeC as a super corpus and the language collections as sub-corpora, should we coordinate the releases of each language collection or do we want to have independently organized release?
*   It would be easier to set up independent releases for each language collection. In this way, we need to coordinate the different developments in the language collection. We might assume that they will develop differently (e.g., one language might have already enough text materials in level0 encoding whereas in other language collections we are still collecting and approve text candidates.) 
3. How do we want to deal with texts where a language classification is not straightforward?
* Publication place is a sometimes a problem: e.g. for Portuguese novels published in Brazil or Croatian novels published in Germany. 
* Citizenship of the authors: We may pay attention towards authors who changed their citizenship (e.g. Hesse). If so, we may need to include citizenship into the metadata of the author? We would need to know very much of every author represented in ELTeC. This might be more difficult for less well-known authors. E.g.: Should we include Hesse’s novels in the German Language Collection of ELTeC or in the Swiss Language Collection? 
* We may want to rely on the text's language not on publication place or author's citizenship in general. If a text is still problematic to be included in one or another language collection of ELTeC core, it will become a part of the ELTeC extension. 
* Either way, we should be clear or consistent when deciding which texts will become member of which language collection.

_I think the major concern here should be the language, i.e. whether Hesse used standard or Swiss German. This may not be easy to decide, but I think it should be up to the people who collect German and Swiss texts to judge this. I am afraid that we can hardly arrive at uniform criteria. By the way, most of the Czech 19th century writers were citizens of Austro-Hungarian Empire where a number of very different languages were used :) (Michal Kren)_

4. For referencing purposes (e.g. on Zenodo), we should provide names of the corpus editors of ELTeC and annotators of ELTeC.
* We do not need to create and update such a list: it can be automatically generated from the metadata supplied with each text