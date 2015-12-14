## Support of Annotation properties in mappings

Annotation properties can be used in mappings. They are considered as data property and no reasoning is supported.
The value of an annotation property with iri can be written as 
* <{value}> if the column of the database contains a valid uri
* prefix:/iri/{value} to define the iri

The value of an annotation property with literal can be written as 
* "{value}" to have the value considered as an rdfs:Literal 
* {value}^^xsd:type where type is one of the supported datatypes
* {value} to have the datatype of the database assigned

See [here](https://github.com/ontop/ontop/wiki/URILiteralTemplate) for more information on the grammar and supported datatypes