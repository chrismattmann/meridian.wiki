#Apache tika
1. [Download and build tika locally](https://tika.apache.org/0.7/gettingstarted.html).
2. Run tika's HTTP server on port 9998
```bash
java -jar tika-server/target/tika-server-1.13-SNAPSHOT.jar 9998
```

#Stanford Core NLP NER
1. Needs to be downloaded from [here](http://nlp.stanford.edu/software/CRF-NER.shtml).
2. Environment variable STANFORD_MODELS needs to be set, should point to the model files downloaded.

#Grobid Quantities
1. Needs to be downloaded setup and trained as described [here](https://github.com/kermitt2/grobid-quantities).
2. Start the service at 8080. `mvn -Dmaven.test.skip=true jetty:run-war`

#Python dependencies
1. Install python dependencies listed in the `dependencies.txt` file.
2. [Install nltk data](http://www.nltk.org/data.html).
