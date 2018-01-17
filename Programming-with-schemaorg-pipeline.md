## Prerequisite:
* Java SDK version 8 or later
* [Maven](https://maven.apache.org/)
* [Git](https://git-scm.com/)

## Git clone
You need to compile the library on your local machine since we haven't distributed the package through Maven Central. In any folder in your computer, execute these commands:
```
# git clone https://github.com/metadatacenter/schemaorg-pipeline.git
# cd schemaorg-pipeline
# mvn clean install
```

## Add dependency
Once the package is installed in your local Maven repository, open the `pom.xml` file in your project directory and add:
```
<dependency>
  <groupId>org.metadatacenter</groupId>
  <artifactId>schemaorg-pipeline</artifactId>
  <version>0.1.1-SNAPSHOT</version>
</dependency>
```
(Please note the version number may change in the future and we are still using the -SNAPSHOT tag)

## The pipeline model
The code to construct a pipeline generally uses the pattern below:
```
String output = Pipeline.create()
      .pipe(...Function1...)
      .pipe(...Function2...)
      .pipe(...Function3...)
      ...
      .run(input);
```
where the `Function` is any static function with an input and output of String, the execution order is from top to bottom (i.e., from `Function1` to `FunctionN`), the length of the pipeline is the number of the 'pipe' call and the source data is the input.

You might need to translate the data map in a separate method and attach the result in one of the `Function`. The example below shows our implementation for the _xml-pipeline_:

```
String stylesheet = MapNodeTranslator.translate(new XsltTranslatorHandler(), dataMap);
XsltTransformer transformer = XsltTransformer.newTransformer(stylesheet);
String output = Pipeline.create()
      .pipe(transformer::transform)
      .pipe(XmlToSchema::transform)
      .pipe(SchemaToHtml::transform)
      .run(xml);
```
(`XmlToSchema` and `SchemaToHtml` are our static functions to transform XML to _schema.org_ JSON-LD, and load the JSON-LD to the generated HTML source, respectively)


