## Learn a new Model for Named Entity Recognition (NER)

At first you have to set up the `fox.properties` file.

The value of `org.aksw.fox.tools.ner.FoxNERTools.foxNERLifeTime` describes how long each NER tool will life in minutes. For the learning mode you have to set a high value, otherwise it could be that the tools will stop in the middle of the learning process.

To not override a learned model by mistake there is a lock. Set `org.aksw.fox.nerlearner.FoxClassifier.training` to `true`.

With `org.aksw.fox.nerlearner.FoxClassifier.learner` you are able to specify which classifier should be used and with `org.aksw.fox.nerlearner.FoxClassifier.modelPath` where the learned models will be stored.

The values of `org.aksw.fox.tools.ner.FoxNERTools.nerTools` defines which NER tools will be used (the order is not important).






