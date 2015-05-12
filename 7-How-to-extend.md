## with a Named Entity Recognition (NER) tool

To extend FOX with a NER tool, the package `org.aksw.fox.tools.ner` is of interest. 

Each tool has to implement the `Runnable` and the `INER` interface. 
The FOX framework comes with an abstract class `AbstractNER` that helps developers with the implementation of the interfaces, so that a NER tool that extends the abstract class has to implement just one method: 

`public List<Entity> retrieve(String input)`. 

It is important that the NER tool supports the same NE types as all the other tools. The supported types are: `LOCATION`,`ORGANIZATION`,`PERSON`  and can be found in `org.aksw.fox.data.EntityClassMap`.

For example implementations take a look at the existing tools.

## with a Named Entity Disambiguation  (NED) tool

... todo

## with a Relation Extraction (RE) tool

... todo

## with a Training Data Reader

... todo
 