## Evaluate a new Model for Named Entity Recognition (NER)

At first you have to set up the `fox.properties` file.

The value of `org.aksw.fox.tools.ner.FoxNERTools.foxNERLifeTime` describes how long each NER tool will life in minutes. You have to set a high value for the evaluation mode, otherwise it could be that the tools will stop in the middle of the evaluation process.

With `org.aksw.fox.nerlearner.FoxClassifier.learner` you are able to specify which classifier should be used. It seems that the `weka.classifiers.functions.MultilayerPerceptron`, `weka.classifiers.meta.AdaBoostM1` with the option `org.aksw.fox.nerlearner.FoxClassifier.learnerOptions:-W weka.classifiers.trees.J48` and `weka.classifiers.trees.RandomForest` are a good choice. 

The values of `org.aksw.fox.tools.ner.FoxNERTools.nerTools` defines which NER tools will be used in the evaluation (the order is not important). To evaluate one tool alone, just put that tool there and choose as classifier `result_vote`. 

To read the training data, choose the right reader in `org.aksw.fox.nerlearner.reader.NERReaderFactory.readerclass`. 
For the training data `input/{1,2,3,4,5}` choose `org.aksw.fox.nerlearner.reader.TrainingInputReader` and for the training data in `input/Wikiner/*` choose `org.aksw.fox.nerlearner.reader.WikinerReader`.

In case you take `input/Wikiner` as training data, you could specify how many sentences will be use with `org.aksw.fox.nerlearner.reader.INERReader.maxSentences` because the datasets are big. 

With the value of `org.aksw.fox.CrossValidation.runs` you are able to set up how many repeats of the 10-fold cross-validation will be performed.

###Now you are ready to evaluate a new model. 

Edit the `./validate.sh` file to set the input data you like to use and run the script.

After that, you should have a folder `eval` containing at least two files for your current chosen classifier. The bigger file contains the classification for each repeat and for each fold. The smaller file contains the values in total for each repeat. In many cases the smaller file is of interest.

To calculate measures (recall, precision, f-score) there is a script `measures.sh`. Change the script to your needs (i.e.: input and output file). It will write a file with the measures. To run the script, the 'fox.properties' files has to be the same as in the experiment. 