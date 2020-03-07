# Infrastructure
The Footprints online presence is built using Django, the popular, open-source Python web framework, with a Postgres backend data store. We've incorporated a Solr engine to facilitate fast and robust search capabilities, with particular emphasis on full-text search and advanced facet filters. Data is composed using the Haystack library and indexed asynchronously through a queued infrastructure.

# Workflow
As editors create, modify and remove data, changes are stored in the primary Postgres database. A Haystack save trigger monitors changes and queues up an update request through RabbitMQ, a high-performance, lightweight message broker. (Queuing the update request removes the index operation from the user-interface thread, protecting the editor from slow operations or possible errors.) RabbitMQ delivers the request to a Celery task worker, which completes the update to the Solr platform.

# Data
Footprints uses the Haystack library to abstract the Footprints Django application away from the details of a particular search engine. Haystack supports pluggable backends, including Solr, ElasticSearch, Whoosh and Xapian, to attain code portability between search engine flavors.

The Footprint models, including Footprint, BookCopy, Imprint,  WrittenWork, Place and Actor, are each backed by a Haystack SearchIndex model. Every SearchIndex model specifies a `text` field that represents the primary field for searching within. Haystack nicely leverages Django templates to help build the document the search engine will index.

For example, the [Footprint model](https://github.com/ccnmtl/footprints/blob/master/footprints/main/models.py#L1126) is backed by this [SearchIndex class](https://github.com/ccnmtl/footprints/blob/master/footprints/main/search_indexes.py#L271), and uses this template to compose the aggregate `text` field. [Footprint Search Index Template](https://github.com/ccnmtl/footprints/blob/master/footprints/templates/search/indexes/main/footprint_text.txt).

## Footprint Instance


| Id        | Footprint           | Footprint Date  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

| Id | Footprint | Footprint Date|Footprint Location|Owners|Literary Work / Imprint|
|--- | --- | --- | --- | --- | --- | --- |
|31|Cuzary|1752 - 1784|The Hague, Netherlands|Saruco, Salomon|Kuzari as Cuzary 1663, Amsterdam, Netherlands 01/14/15|

## Footprint Search Document

# UI
Our [primary search interface](https://github.com/ccnmtl/footprints/blob/master/footprints/templates/search/indexes/main/footprint_text.txt) allows users to search for Footprints starting with a full-text search, footprint date or publication date. Recalling the [Footprint Search Index Template](https://github.com/ccnmtl/footprints/blob/master/footprints/templates/search/indexes/main/footprint_text.txt), you'll see that a keyword search will return Footprint documents whose aggregate data matches within: the title, notes, written work title, associated actor names, etc.


As the application search interface focuses on searching for Footprints Our search interface As an example, looking at the [Footprint model](https://github.com/ccnmtl/footprints/blob/master/footprints/templates/search/indexes/main/footprint_text.txt), you'll see that fields 


# Diagram
The diagram below (with cats!) demonstrates the workflow.

![Diagram of the Footprints search flow](https://www1.columbia.edu/sec/ccnmtl/remote/static/footprints/Footprints%20Search%20Architecture.png)