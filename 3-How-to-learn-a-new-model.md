## Learn a new Model for Named Entity Recognition (NER)

At first you have to set up the `fox.properties` file.

The value of `org.aksw.fox.tools.ner.FoxNERTools.foxNERLifeTime` describes how long each NER tool will life in minutes. For the learning mode you have to set a high value, otherwise it could be that the tools will stop in the middle of the learning process.

To not override a learned model by mistake there is a lock. Set `org.aksw.fox.nerlearner.FoxClassifier.training` to `true`.

With `org.aksw.fox.nerlearner.FoxClassifier.learner` you are able to specify which classifier should be used and with `org.aksw.fox.nerlearner.FoxClassifier.modelPath` where the learned models will be stored.

The values of `org.aksw.fox.tools.ner.FoxNERTools.nerTools` defines which NER tools will be used (the order is not important).

To read the training data, choose the right reader in `org.aksw.fox.nerlearner.reader.NERReaderFactory.readerclass`. 
For the training data `input/{1,2,3,4,5}` choose `org.aksw.fox.nerlearner.reader.TrainingInputReader` and for the training data in `input/Wikiner/*` choose `org.aksw.fox.nerlearner.reader.WikinerReader`.

In case you take `input/Wikiner` as training data, you could specify how many sentences will be use with `org.aksw.fox.nerlearner.reader.INERReader.maxSentences` because the datasets are big. 

###Now you are ready to learn a new model. 
Edit the `./learn.sh` file to set the input data you like to use and run the script. 

After that, you should have a new model. To use it, simple change `org.aksw.fox.nerlearner.FoxClassifier.training` back to `false` and `org.aksw.fox.tools.ner.FoxNERTools.foxNERLifeTime` back to `2` min.



