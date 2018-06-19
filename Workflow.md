First Draft / open for discussion!

## 0. Contribution
1. Contact persons for contributions are tba
1. Invitation to the language collection repository 

## 1. Text selection
For a description of the selection criteria of _ELTeC core_ see [here](https://distantreading.github.io/sampling_proposal.html).

1. Check whether the text candidate fulfills the sampling criteria “Eligibility” (basic requirements). 
1. Decide which language collection should receive the text candidate (based on the text’s language).   
1. Check whether the text candidate affects the “Composition“ (balancing). A metadata collection list could be useful for monitoring the composition of the language collection, e.g. something like https://github.com/distantreading/WG1/wiki/ELTeC-List-of-Candidates. 
1. Check whether the license of the text candidate is compatible with the license ELTeC requires (insert link).
1. Upload your original data into the **Orig** folder of the **language collection repository**. (insert link to ELTeC Organization)

Note: You may need to get access to the repository. Please contact: tba.

Note: If your text doesn't fulfill the criteria, it could be integrated in _ELTeC extension_. Contact support team.


Support/help: Coordinate with the Sampling Support Team: Pieter, Diana, Lou and Carolin.


## 2.Text encoding

For an overview of all encoding schemas see [here](https://github.com/distantreading/WG1/wiki/textFeatures) and for documentation of all encoding schemas of ELTeC see

* Schema level0: basic TEI Encoding [here](https://distantreading.github.io/Schema/eltec-0.html)
* Schema level1: richer TEI Encoding [here](https://distantreading.github.io/Schema/eltec-1.html)
* Schema level2: richer TEI Encoding with tokenization and linguistic annotation (insert link)


#### Option A: Your text is TEI encoded

Check whether your text is valid according to ELTeC’s basic encoding schema (level0), ELTeC’s richer encoding schema (level1) and/or ELTeC’s richer encoding schema (level2). Ideally, each text will be represented in all encoding level. Begin with the encoding schema which fits your text best. 

1. Check which encoding schema fits your texts best.
1. You might need to remove some mark up.
1. You might need to add mark up.
1. Add metadata into the teiHeader.
1. Check whether you can address more than one encoding schema.
1. Validate your text with the respective schema(s).
1. Upload the text in the appropriate language collection, in the appropriate encoding folder (level0-level2), and name it accordingly (e.g. EN001).

#### Option B: Your text is in HTML, PDF, word, markdown, plain text
If your text is alreay in a machine-readable format, you need to convert it to TEI XML. 

1. Convert your file to TEI XML by using [oxgarage](http://www.tei-c.org/oxgarage/), tba.
1. Continue with **Option A**. 

#### Option C: Your text is not digitized. 

tba

Support/help: See Introduction to TEI and ELTeC encoding by Lou [here](https://distantreading.github.io/Training). 

Coordinate with the Encoding Support Team: Lou, Carolin (tba). 

## 3.	Publication

For an overview of versioning guidelines and publication strategy of ELTeC the see [here](https://github.com/distantreading/WG1/wiki/Versioning-Guidelines-for-ELTeC)

1. Your text contribution will be included in the ELTeC data life circle. 
1. We use GitHub for versioning control of each editing/preparation step. 
1. We iteratively publish an ELTeC language collection on Zenodo (insert link). 

## Workflow model

![](https://github.com/distantreading/WG1/blob/master/distantreading.github.io/media/ELTeC.png)