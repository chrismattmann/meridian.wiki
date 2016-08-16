Polar deep insights contains 2 major components
* Insight Generator
* Insight Visualizer

***
![](http://drive.google.com/uc?export=view&id=0Bwmm12LE0jXrejVPV3BFYTJVYWc)
***

##Insight Generator

The insight generator is a python library which provides an interface to extract entities, locations, file metadata and measurements from documents. 

Our python library interfaces with the following context extraction libraries to extract required types of meta information.

Tool | Type
--- | --- 
[Apache tika](https://tika.apache.org) | content and file-metadata
[Stanford's core NLP / NER](http://nlp.stanford.edu/software/CRF-NER.shtml) | dates and locations
Python regex | entities
[Grobid Quantities](https://github.com/kermitt2/grobid-quantities) | measurements

Setup extraction libraries as described [here](https://github.com/nithinkrishna/polar-deep-insights/wiki/Setting-up-Extraction-libraries). Ensure that they are running on the mentioned ports.

###Python API

```bash
cd ./insight-generator
```
The given a file path as argument the `main.py` script recurses down the directory tree and extracts the above mentioned meta information from each file and saves the extracted contents onto an elastic search index.

This extraction library works with files on [S3](https://github.com/skoobe/riofs)/[HDFS](https://wiki.apache.org/hadoop/MountableHDFS). It requires the files to be mounted onto the local file system.

```bash
# Syntax
python main.py [ ROOT-PATH ] [ ELASTIC-SEARCH-INDEX ] [ INDEX-NAME ] [ DOC-TYPE ]

# Example
python main.py "/tmp/dump" "http://104.236.190.155:9200" polar-deep-insights docs
```

Users can build custom implementations to handle the extracted meta information.

```python
from extractors.base import InformationExtractor
from util.dir_tree import DirTreeTraverser

def customProcessor(metaInfo):
  # Do something with the extracted meta information
  pass

def process(PATH):
  mI = InformationExtractor(PATH).extract()
  customProcessor(mI)

DirTreeTraverser(BASE_PATH).iterateAndPerform(process)
```

Users can use the `extract.py` script as a stand alone meta information extractor.

```python
# Syntax
python extract.py [ FILE-PATH ]

# Example
python extract.py /tmp/dump/test.html | python -mjson.tool
```

***

##Insight Visualizer

This is a angular-js SPA which facilitates building an 'ontology-of-interest' using the [concept editor interface](Guide).

Users can then gain insights from the extracted information from the insight generator module through the [query interface] (Guide).

The query interface is extensible. Each visualization tab is an angular component. If users which to add their custom visualization elements, they can define custom angular components as follows.

```html
<!-- Custom visualization component -->
<div polar-analytics-my-custom-visualization data-filters="filters"></div>
```

```javascript
// Custom component controller
$scope.data = Document.query($FilterParser($scope.filters), {
  // Custom elastic search aggregate query
});
// Build your visualization with the aggregated data from Elastic Search set on the controller scope.
```

***

Open an issue with regard to setup or contributions.