# Infrastructure
The Footprints online presence is built using Django, the popular, open-source Python web framework, with a Postgres backend data store. We've incorporated a [Solr](https://lucene.apache.org/solr/) engine to facilitate fast and robust search capabilities, with particular emphasis on full-text search and advanced facet filters. Data is composed using the [Haystack](https://haystacksearch.org/) library and indexed asynchronously through a queued infrastructure.

# Workflow
As editors create, modify and remove data, changes are stored in the primary Postgres database. A Haystack save trigger queues update requests through [RabbitMQ](https://www.rabbitmq.com/), a high-performance, lightweight message broker. Queuing the update request removes the index operation from the user-interface thread, protecting the editor from slow operations or possible errors. RabbitMQ delivers the request to a [Celery](https://docs.celeryproject.org/) task worker, which completes the update to the Solr platform.

# Data
Footprints uses the Haystack library to abstract the Footprints Django application away from the details of a particular search engine. Haystack supports pluggable backends, including Solr, ElasticSearch, Whoosh and Xapian, to attain code portability between search engine flavors.

The Footprint models, including Footprint, BookCopy, Imprint,  WrittenWork, Place and Actor, are each backed by a Haystack SearchIndex model. Every SearchIndex model specifies a `text` field that represents the primary field for searching within. Haystack nicely leverages Django templates to help build the document the search engine will index.

For example, the [Footprint model](https://github.com/ccnmtl/footprints/blob/master/footprints/main/models.py#L1126) is backed by this [SearchIndex class](https://github.com/ccnmtl/footprints/blob/master/footprints/main/search_indexes.py#L271), and uses this template to compose the aggregate `text` field. [Footprint Search Index Template](https://github.com/ccnmtl/footprints/blob/master/footprints/templates/search/indexes/main/footprint_text.txt).

To get more granular, here's an example of a [footprint](https://footprints.ctl.columbia.edu/footprint/31/) for the written work [Kuzari](https://footprints.ctl.columbia.edu/writtenwork/12/).

```
According to a booklist/estate inventory from Ets Haim Library, Amsterdam MS 48 0331, Salomon Saruco owned a copy of the Kuzari (Amsterdam 1663) in The Hague, Netherlands in 1752-1784.
```

## The Footprint Instance
Here's some of the data from the Postgres database. 

Id | Footprint | Footprint Date | Footprint Location | Owners | Imprint | Imprint Date | Imprint Location
--- | --- | --- | --- | --- | --- | --- | ---
31|Cuzary|1752 - 1784|The Hague, Netherlands|Saruco, Salomon|Kuzari as Cuzary | 1663 | Amsterdam, Netherlands


## Footprint Search Document
And, here's what it looks like in Solr, ready to be searched.
```
{
        "id":"main.footprint.31",
...
        "object_type":"Footprint",
        "text":"Cuzary\n\nKuzari\nThe Hague Netherlands\nAmsterdam Netherlands\nHistorical Copy\nNone\n\n    Saruco, Salomon (Owner)\n\n\n    Judah, ha-Levi (Author)\n\n    Judah ha-Levi as Judah Halevi (Author)\n\n    Judah ha-Levi as Yehudah ha-levi (Author)\n\nAdam Shear\n",
        "title":"Cuzary",
        "sort_by":"cuzary",
        "work_id":"12",
        "imprint_id":"26",
        "book_copy_id":"24",
        "book_copy_identifier":"12-26-24",
        "imprint_location":["9"],
        "imprint_location_exact":["9"],
        "imprint_location_title":["Amsterdam, Netherlands"],
        "imprint_location_title_exact":["Amsterdam, Netherlands"],
        "pub_start_date":"1663-01-01T00:00:00Z",
        "pub_end_date":"1663-12-31T00:00:00Z",
        "footprint_location":["14"],
        "footprint_location_exact":["14"],
        "footprint_location_title":["The Hague, Netherlands"],
        "footprint_location_title_exact":["The Hague, Netherlands"],
        "footprint_start_date":"1752-01-01T00:00:00Z",
        "footprint_end_date":"1784-12-31T00:00:00Z",
        "actor":["40",
          "100",
          "9407",
          "10270"],
        "actor_exact":["40",
          "100",
          "9407",
          "10270"],
        "actor_title":["Saruco, Salomon (Owner)",
          "Judah, ha-Levi (Author)",
          "Judah ha-Levi as Judah Halevi (Author)",
          "Judah ha-Levi as Yehudah ha-levi (Author)"],
        "actor_title_exact":["Saruco, Salomon (Owner)",
          "Judah, ha-Levi (Author)",
          "Judah ha-Levi as Judah Halevi (Author)",
          "Judah ha-Levi as Yehudah ha-levi (Author)"],
...
}

# UI
Our [primary search interface](https://github.com/ccnmtl/footprints/blob/master/footprints/templates/search/indexes/main/footprint_text.txt) allows users to search for Footprints starting with a full-text search, footprint date or publication date. Recalling the [Footprint Search Index Template](https://github.com/ccnmtl/footprints/blob/master/footprints/templates/search/indexes/main/footprint_text.txt), you'll see that a keyword search will return Footprint documents whose aggregate data matches within: the title, notes, written work title, associated actor names, etc.


As the application search interface focuses on searching for Footprints Our search interface As an example, looking at the [Footprint model](https://github.com/ccnmtl/footprints/blob/master/footprints/templates/search/indexes/main/footprint_text.txt), you'll see that fields 


# Diagram
The diagram below (with cats!) demonstrates the workflow.

![Diagram of the Footprints search flow](https://www1.columbia.edu/sec/ccnmtl/remote/static/footprints/Footprints%20Search%20Architecture.png)