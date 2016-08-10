#Architecture

Polar deep insights contains 2 major components
* Insight Generator
* Insight Visualizer

***
![](http://drive.google.com/uc?export=view&id=0Bwmm12LE0jXrejVPV3BFYTJVYWc)
***

##Insight Generator

```bash
cd ./insight-generator
```

The insight generator is a python library which provides an interface to extract entities, locations, file metadata and measurements from documents. 

The given a file path as argument the `main.py` script recurses down the directory tree and extracts the above mentioned metadata from each file and saves the extracted metadata onto an elastic search index.

This extraction library works with files on [S3](https://github.com/skoobe/riofs)/[HDFS](https://wiki.apache.org/hadoop/MountableHDFS). It requires the files to be mounted onto the local file system.

```bash
# Syntax
python main.py [ ROOT-PATH ] [ ELASTIC-SEARCH-INDEX ]

# Example
python main.py "/tmp/dump" "http://104.236.190.155:9200"
```

####Extending the extraction interface

Users can build custom implementations to handle the extracted metadata.

```python
from extractors.base import InformationExtractor
from util.dir_tree import DirTreeTraverser

def customProcessor(metadata):
  # Do something with the extracted metadata

def process(PATH):
  md = InformationExtractor(PATH).extract()
  customProcessor(md)

DirTreeTraverser(BASE_PATH).iterateAndPerform(process)
```

####Standalone Extractor

```python
# Syntax
python extract.py [ FILE-PATH ]

# Example
python extract.py /tmp/dump/test.html | python -mjson.tool
```

###Metadata Extraction Interface
We use the following extraction tools.

Tool | Data type
--- | --- 
[Apache tika](https://tika.apache.org) | content and file-metadata
[Stanford's core NLP / NER](http://nlp.stanford.edu/software/CRF-NER.shtml) | dates and locations
Python regex | entities
[Grobid Quantities](https://github.com/kermitt2/grobid-quantities) | measurements


 