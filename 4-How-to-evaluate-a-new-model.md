## Evaluate a new Model for Named Entity Recognition (NER)

At first you have to set up the `fox.properties` file.

The value of `org.aksw.fox.tools.ner.FoxNERTools.foxNERLifeTime` pinpoints how long each NER tool will run in minutes. Set a high value for the evaluation mode, otherwise it could be that the tools will stop in the middle of the evaluation process.

With `org.aksw.fox.nerlearner.FoxClassifier.learner` you are able to specify which classifier should be used. It seems that the `weka.classifiers.functions.MultilayerPerceptron`, `weka.classifiers.meta.AdaBoostM1` with the option `org.aksw.fox.nerlearner.FoxClassifier.learnerOptions:-W weka.classifiers.trees.J48` and `weka.classifiers.trees.RandomForest` are a good choice (for more and detailed information read the paper).

The value of `org.aksw.fox.tools.ner.FoxNERTools.nerTools` is a list of NER tool class names that will be used in the evaluation (the order is not important). To evaluate one NER tool alone, put that tool there and choose as classifier `result_vote`. 

To read the training and test data, choose the right reader in `org.aksw.fox.nerlearner.reader.NERReaderFactory.readerclass`. 
For the data `input/{1,2,3,4,5}` choose `org.aksw.fox.nerlearner.reader.TrainingInputReader` and for `input/Wikiner/*` choose `org.aksw.fox.nerlearner.reader.WikinerReader`.

In case you choose `input/Wikiner`, you could specify how many sentences will be use with `org.aksw.fox.nerlearner.reader.INERReader.maxSentences` because the datasets are big. 
(30000 sentences need around 2h within a 10-fold cross validation on a i5-core)

With the value of `org.aksw.fox.CrossValidation.runs` you are able to set up how many repeats of the 10-fold cross-validation will be performed.

###Now you are ready to evaluate a new model. 

Edit the `./validate.sh` file to set the input data you like to use and run the script.

After that, you should have a folder `eval` that contain at least two files for your current chosen classifier. 
The bigger file with the classification for each repeat of the 10-fold cross validation and for each fold. 
The smaller file contains the values in total for each repeat. In the most cases the smaller file is of interest.

To calculate the measures (recall, precision, f-score) there is a script `measures.sh`. Change the script to your needs (i.e.: input and output file). Run the script and it will write a file with the measures. To run the script, the 'fox.properties' files has to be the same as in the experiment. 