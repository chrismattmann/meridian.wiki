#Tutorial

The following tutorial explains how polar deep insights can be used to gain insights about climate change and climate change indicators over the trec polar dataset.

##1) Define an ontology
We start off with defining an ontology based on climate change indicators based on the [EPA](https://www.epa.gov/climate-indicators). We also look subtrees in the [JPL sweet](https://sweet.jpl.nasa.gov/graph) ontology which describes system state change and chemical process.

![](http://drive.google.com/uc?export=view&id=0Bwmm12LE0jXrbEVpbUFaMXM4Z0E)

Once we've defined this ontology we [persist](https://github.com/nithinkrishna/polar-deep-insights/wiki/Concept-editor-interface#persisting-ontologies) it. We then [export](https://github.com/nithinkrishna/polar-deep-insights/wiki/Concept-editor-interface#exporting-ontologies) this ontology onto a file (entities.txt).

##2) Extract meta information
* We need to [prepare](https://github.com/nithinkrishna/polar-deep-insights/wiki/Elastic-search-index-setup) our elastic search index for extraction.
* We replace the generated `entities.txt` file with the one in `./insight-generator/data`. 
* We then begin the [extraction script](https://github.com/nithinkrishna/polar-deep-insights/wiki/Architecture#python-api) over our data set. 

##3) Start analysis
Once the elastic search indices have been populated we can perform the following kinds of analysis with the insight visualizer.

***
###Time variance
In all the documents talking about 'wild fire', what is the variation of occurrence of time?
<img src="http://drive.google.com/uc?export=view&id=0Bwmm12LE0jXrMmNwNjNFem8zX2s" width="450">
<img src="http://drive.google.com/uc?export=view&id=0Bwmm12LE0jXrYlRwcFF3NldFTVE" width="450">
***
###Geographic Distribution
In all the documents talking about 'wild fire', what is the geographic distribution by document count?
<img src="http://drive.google.com/uc?export=view&id=0Bwmm12LE0jXrLU9lMHk0enA2Zk0" width="450"> 
<img src="http://drive.google.com/uc?export=view&id=0Bwmm12LE0jXrdy1ERnpMa3BwaWM" width="450">
***
###Concept Correlation(Co-occurrence)
In all the documents talking about 'glacier retreat', what are some of the other frequent occurring concepts?
<img src="http://drive.google.com/uc?export=view&id=0Bwmm12LE0jXreDROUFk3dzk2dms" width="450">
***
###Measurement Distribution
In all the documents talking about 'glacier retreat', what are the measurements extracted and their ranges?
<img src="http://drive.google.com/uc?export=view&id=0Bwmm12LE0jXrODJVZ0ppTUVMSU0" width="450">
***
###Geo Diversity
In all the documents talking about 'glacier retreat', what are some of the prominent places?
<img src="http://drive.google.com/uc?export=view&id=0Bwmm12LE0jXrNW1UMV9zSU92LVk" width="450">
***