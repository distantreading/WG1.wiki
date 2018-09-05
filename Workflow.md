First Draft / open for discussion!

## 0. Contribution
1. Contact persons for contributions are Christof, Lou, Borja and Carolin.
1. Invitation to the language collection repository: **Please contact us briefly to which language(s) you would like to contribute texts. We will give your Github account write access to this repository or these repositories!**

## 1. Text selection
For a description of the selection criteria of _ELTeC core_ see [here](https://distantreading.github.io/sampling_proposal.html).

1. Check whether the text candidate fulfills the sampling criteria “Eligibility” (basic requirements). 
1. Decide which language collection should receive the text candidate (based on the text’s language).   
1. Check whether the text candidate affects the “Composition“ (balancing). A metadata collection list could be useful for monitoring the composition of the language collection, e.g. something like https://github.com/distantreading/WG1/wiki/ELTeC-List-of-Candidates. 
1. Check whether the license of the text candidate is compatible with the license ELTeC requires (https://github.com/distantreading/WG1/wiki/Versioning-Guidelines-for-ELTeC#licence).
1. Upload your original data into the **Orig** folder of the **language collection repository** (https://github.com/COST-ELTeC).

Note: You may need to get access to the repository. Please contact: Lou,  Borja, or Carolin.

Note: If your text doesn't fulfill the criteria, it could be integrated in _ELTeC extension_. Contact support team.


Support/help: Coordinate with the Sampling Support Team: Pieter, Diana, Lou, Borja and Carolin.


## 2.Text encoding

For an overview of all encoding schemas see [here](https://github.com/distantreading/WG1/wiki/textFeatures) and for documentation of all encoding schemas of ELTeC see

* Schema level0: basic TEI Encoding [here](https://distantreading.github.io/Schema/eltec-0.html)
* Schema level1: richer TEI Encoding [here](https://distantreading.github.io/Schema/eltec-1.html)
* Schema level2: richer TEI Encoding with tokenization and linguistic annotation (insert link)


#### Option A: Your text is TEI encoded

1. Choose whether to convert your text into ELTeC_0 or ELTeC_1. (See [here](https://github.com/distantreading/WG1/wiki/textFeatures) for the differences) You will probably need to remove less of the
existing markup for ELTeC_1. If the text you are starting from has very little or no markup, it may be easier to aim for ELTeC_0.   Either is acceptable, provided that the result is valid according to one
of the ELTeC schemas. 

1. Check that all the metadata required is correctly specified in the TEI Header. Again, you may need to remove or comment out some existing tagging. For a summary of what is required see [here](https://github.com/distantreading/WG1/wiki/teiHeaders).

1. Make sure your text is valid! Use a validating XML editor such as oXygen, or a command line validator such as xmllint or jing.

1. Upload your text to the Incoming folder inside the appropriate language collection. The filename should be (tba)

#### Option B: Your text is in HTML, PDF, word, markdown, plain text

If your text is already in a machine-readable format, you will need to convert it. 

1. Convert your file to TEI XML, for example by using [oxgarage](http://www.tei-c.org/oxgarage/), or some other conversion program

1. Check out the sample conversions used by the [ELTEC Sampler](http://https://github.com/distantreading/WG1/tree/master/Sampler) for example

1. Continue with **Option A**. 

#### Option C: Your text is not digitized. 


Support/help: For a workshop introduction to TEI and ELTeC encoding [here](https://distantreading.github.io/Training). 

Coordinate with the Encoding Support Team: Lou (tba), Carolin (carolin.odebrecht@hu-berlin.de).

## 3. Uploading Data

Upload your text to the appropriate folder in the language repository on GitHub: [https://github.com/COST-ELTeC](https://github.com/COST-ELTeC).  

**Writing access to the repository is required for this!** If you do not have writing access to the language repository to which you would like to contribute, please contact Lou, Borja or Carolin. 

If you haven't worked with Github yet, [here](https://guides.github.com/activities/hello-world/) is a short tutorial: If you have further questions about our workflow, please contact Lou, Borja and Carolin.

[See for further instructions for data, schemata and folders](https://github.com/distantreading/WG1/wiki/Versioning-Guidelines-for-ELTeC#sub-corpora-for-language-collection). 




## 4.	Publication

For an overview of versioning guidelines and publication strategy of ELTeC see [here](https://github.com/distantreading/WG1/wiki/Versioning-Guidelines-for-ELTeC)

1. Your text contribution will be included in the ELTeC data life circle. 
1. We use GitHub for versioning control of each editing/preparation step. 
1. We iteratively publish an ELTeC language collection on Zenodo (insert link). 

## Workflow model

![](https://github.com/distantreading/WG1/blob/master/distantreading.github.io/media/ELTeC.png)