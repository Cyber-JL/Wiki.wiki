## [Syntax](https://www.elastic.co/guide/en/elasticsearch/reference/8.0/eql-syntax.html#eql-syntax)
### Basic Syntax
### Sequence Syntax

***


## [Search](https://www.elastic.co/guide/en/elasticsearch/reference/8.0/eql.html#run-an-eql-search)
### Required Fields
* To be able to run an EQL search, the searched data stream or index must contain a timestamp and event category field. EQL by default uses the `@timestamp` and `event.category` fields from the [Elastic Common Schema (ECS)](https://www.elastic.co/guide/en/ecs/8.0/index.html).
* For EQL using ECS as the schema is recommended
### Run an EQL search
* As a default, basic EQL queries will return the 10 most recent matching events in the `hits.events` property.
* the `size` parameter is used to get smaller or larger sets of hits
 



***

## [Search API](https://www.elastic.co/guide/en/elasticsearch/reference/8.0/eql-search-api.html)