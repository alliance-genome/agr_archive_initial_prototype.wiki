The prototype was written in Python 2.7 (we didn't use Python 3 because the Intermine lib does not support it).

The architecture consists of a web server written using the Flask framework (http://flask.pocoo.org/), ElasticSearch (https://www.elastic.co/) for full text search, and a set of scripts that loads the data into the ElasticSearch (https://github.com/alliance-genome/agr_prototype/tree/master/scripts/elastic_search).

![Diagram](https://github.com/alliance-genome/agr_prototype/raw/master/backend.png)

Let's take a look at each component and its correspondent files in the repository.

### Webserver

The first component is the web server (represented by the box: search.alliancegenome.org). Its full logic is contained in just two files:

* [/src/server.py](https://github.com/alliance-genome/agr_prototype/blob/master/src/server.py) (main)
* [/src/search.py](https://github.com/alliance-genome/agr_prototype/blob/master/src/search.py)

The server.py file contains the declaration of each endpoint served by the web server. You can define your own endpoint declaring any method and adding a decorator: @app.route('YOUR_ENDPOINT_HERE'). For the prototype we have 8 endpoints:

frontend endpoints:

1. GET /
2. GET /about
3. GET /help
4. GET /search
5. GET /assets/<path:path>

backend endpoints:

6. GET /api/search
7. GET /api/search_autocomplete
8. GET /api/graph_search

Each backend endpoint returns json data. In Flask, you can do that by making your method return any dictionary converted by the jsonify method ([example](https://github.com/alliance-genome/agr_prototype/blob/master/src/server.py#L131)). Query string parameters can be read using a dictionary request set by Flask ([example](https://github.com/alliance-genome/agr_prototype/blob/master/src/server.py#L69)).

The search endpoints basically read query string parameters, build an ElasticSearch query, which is just a JSON represented in a Python dictionary in a format specified by the [documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-request-body.html), send it to the ElasticSearch server, format its response and return it to the user.

For the autocomplete, just one query is [prepared](https://github.com/alliance-genome/agr_prototype/blob/master/src/server.py#L147), [submitted to the server](https://github.com/alliance-genome/agr_prototype/blob/master/src/server.py#L145) and then the response is [formatted](https://github.com/alliance-genome/agr_prototype/blob/master/src/server.py#L151) and returned. These methods are defined in [/src/search.py](https://github.com/alliance-genome/agr_prototype/blob/master/src/search.py) and follow the ElasticSearch [documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html).

For the standard query, we have 2 steps: one for the actual [full text search query](https://github.com/alliance-genome/agr_prototype/blob/master/src/server.py#L95) and [an aggregation query](https://github.com/alliance-genome/agr_prototype/blob/master/src/server.py#L116) responsible to compute the facets. In the same method, we defined the [list of searchable fields](https://github.com/alliance-genome/agr_prototype/blob/master/src/server.py#L81) and the [list of available facets](https://github.com/alliance-genome/agr_prototype/blob/master/src/server.py#L75). The two queries share the same [core](https://github.com/alliance-genome/agr_prototype/blob/master/src/server.py#L85) and just differ in their nature of full text search and aggregation.

The graph search was an experiment with a graph data visualization of the search results and can be ignored for now.

### ElasticSearch

ElasticSearch requires a schema for any data you provide. The data is allocated inside indexes and each index have its separate configuration which is basically how the data is going to be analyzed and searched. Although ElasticSearch has a built-in type inference algorithm, it's strongly recommended that you define your schema before indexing any data. The schema and index configuration used for the prototype are in [/scripts/elastic_search/mapping.py](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/mapping.py). The schema is submitted by the [indexing script](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/index.py#L43).

### Indexing script

The main indexing script is located in the file [/scripts/elastic_search/index.py](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/index.py). It creates an index in a server defined by the environment variable ES_URI (see [Makefile](https://github.com/alliance-genome/agr_prototype/blob/master/Makefile#L24)), loads the data (genes, diseases and go information) and indexes it into an index (the last index name I used was 'searchable_items_blue'. At the time I was running some tests with different indexes and the last one that worked the best was the 'blue' one. I didn't have time to recreate it with a better name).

Each mod has its own particular methods to prepare the data (genes, diseases and go). They were implemented into separate classes: 

* [/scripts/elastic_search/mouse.py](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/mouse.py)
* [/scripts/elastic_search/rat.py](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/rat.py)
* [/scripts/elastic_search/sgd.py](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/sgd.py)
* [/scripts/elastic_search/worm.py](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/worm.py)
* [/scripts/elastic_search/zfin.py](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/zfin.py) 
* [/scripts/elastic_search/human.py](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/human.py)

Except for the Human class which just implements methods necessary for the homology data processing, every class implements 3 methods: load_genes, load_go and load_diseases. They also define how to build its own URI for genes. The load_genes method fetches the data from a datasource (mine or flat files) and creates an entry for a gene defined by a common schema (quickly defined just for the prototype). The load_go and load_diseases methods also fetch data from a datasource and just provide pairs (gene id, go id) and (gene id, disease id) respectively.

All classes inherit from a [MOD class](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/mod.py) which contains all the common operations that each mod must perform. The MOD class loads the GO and OMIM dataset when instantiated. It unifies all the data into three dictionaries [genes](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/mod.py#L22), [go](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/mod.py#L23) and [diseases](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/mod.py#L24). Except for the gene data loading, the MOD class is responsible to build the data for diseases and go association receiving the pairs (gene id, go id) and (gene id, disease id) and building a dictionary with data from the OMIM and GO dataset and the gene ids from the mods.

The loading sequence is in the [main indexing script](https://github.com/alliance-genome/agr_prototype/blob/master/scripts/elastic_search/index.py). I implemented a few methods to save the data locally once it was fully loaded to save time while I was developing these scripts (imagine loosing over 10 minutes of processing because of silly bugs :P), we don't need them anymore.

