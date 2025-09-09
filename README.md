# Elasticsearch Cheat Sheet

Comprehensive reference for Elasticsearch search and analytics engine - covering indexing, queries, mappings, aggregations, and administration for production environments.

---

## Table of Contents
- [Installation & Setup](#installation--setup)
- [Basic Operations](#basic-operations)
- [Index Management](#index-management)
- [Document Operations](#document-operations)
- [Search Queries](#search-queries)
- [Query DSL](#query-dsl)
- [Aggregations](#aggregations)
- [Mappings & Analyzers](#mappings--analyzers)
- [Cluster Management](#cluster-management)
- [Performance Optimization](#performance-optimization)
- [Monitoring](#monitoring)
- [Security](#security)
- [Plugins](#plugins)
- [Integration Patterns](#integration-patterns)

---

## Installation & Setup

### Installation
```bash
# Download and install Elasticsearch
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.10.0-linux-x86_64.tar.gz
tar -xzf elasticsearch-8.10.0-linux-x86_64.tar.gz
cd elasticsearch-8.10.0/

# Start Elasticsearch
./bin/elasticsearch

# Docker
docker run -d --name elasticsearch -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" elasticsearch:8.10.0

# Docker Compose for development
version: '3'
services:
  elasticsearch:
    image: elasticsearch:8.10.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
      - "9300:9300"
    volumes:
      - esdata:/usr/share/elasticsearch/data

volumes:
  esdata:
```

### Configuration
```yaml
# elasticsearch.yml
cluster.name: my-cluster
node.name: node-1
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch
network.host: 0.0.0.0
http.port: 9200
discovery.seed_hosts: ["127.0.0.1", "[::1]"]
cluster.initial_master_nodes: ["node-1"]

# JVM options (jvm.options)
-Xms2g
-Xmx2g  # Set to 50% of available RAM, max 30GB
```

### Connection
```bash
# Check cluster health
curl -X GET "localhost:9200/_cluster/health?pretty"

# Get cluster info
curl -X GET "localhost:9200/?pretty"

# With authentication
curl -u elastic:password -X GET "localhost:9200/_cluster/health?pretty"
```

---

## Basic Operations

### Cluster Information
```bash
# Cluster health
GET /_cluster/health

# Cluster state
GET /_cluster/state

# Node information
GET /_nodes
GET /_nodes/stats

# Cluster settings
GET /_cluster/settings
```

### Index Basics
```bash
# List all indices
GET /_cat/indices?v

# Create index
PUT /my_index

# Delete index
DELETE /my_index

# Check if index exists
HEAD /my_index

# Get index information
GET /my_index
```

---

## Index Management

### Index Creation
```json
// Create index with settings
PUT /products
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "custom_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "stop"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "name": {
        "type": "text",
        "analyzer": "custom_analyzer"
      },
      "price": {
        "type": "double"
      },
      "category": {
        "type": "keyword"
      },
      "created_at": {
        "type": "date",
        "format": "yyyy-MM-dd HH:mm:ss"
      }
    }
  }
}
```

### Index Settings
```json
// Update index settings
PUT /products/_settings
{
  "index": {
    "number_of_replicas": 2,
    "refresh_interval": "30s"
  }
}

// Close/open index
POST /products/_close
POST /products/_open

// Force merge
POST /products/_forcemerge?max_num_segments=1
```

### Index Aliases
```json
// Create alias
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "products_v1",
        "alias": "products"
      }
    }
  ]
}

// Atomic switch
POST /_aliases
{
  "actions": [
    { "remove": { "index": "products_v1", "alias": "products" } },
    { "add": { "index": "products_v2", "alias": "products" } }
  ]
}

// Filtered alias
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "products",
        "alias": "active_products",
        "filter": { "term": { "status": "active" } }
      }
    }
  ]
}
```

### Index Templates
```json
// Create index template
PUT /_index_template/products_template
{
  "index_patterns": ["products-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1
    },
    "mappings": {
      "properties": {
        "name": { "type": "text" },
        "price": { "type": "double" },
        "@timestamp": { "type": "date" }
      }
    }
  }
}

// Component templates
PUT /_component_template/common_settings
{
  "template": {
    "settings": {
      "index.lifecycle.name": "my_policy",
      "index.lifecycle.rollover_alias": "my_alias"
    }
  }
}
```

---

## Document Operations

### CRUD Operations
```json
// Index document with ID
PUT /products/_doc/1
{
  "name": "Laptop",
  "price": 999.99,
  "category": "electronics",
  "created_at": "2023-01-01 10:00:00"
}

// Index document without ID (auto-generated)
POST /products/_doc
{
  "name": "Mouse",
  "price": 29.99,
  "category": "electronics"
}

// Get document
GET /products/_doc/1

// Check if document exists
HEAD /products/_doc/1

// Update document (partial)
POST /products/_update/1
{
  "doc": {
    "price": 899.99
  }
}

// Update with script
POST /products/_update/1
{
  "script": {
    "source": "ctx._source.price = ctx._source.price * params.factor",
    "params": {
      "factor": 0.9
    }
  }
}

// Upsert
POST /products/_update/1
{
  "doc": {
    "price": 799.99
  },
  "doc_as_upsert": true
}

// Delete document
DELETE /products/_doc/1
```

### Bulk Operations
```json
// Bulk API
POST /_bulk
{ "index": { "_index": "products", "_id": "1" } }
{ "name": "Laptop", "price": 999.99 }
{ "create": { "_index": "products", "_id": "2" } }
{ "name": "Mouse", "price": 29.99 }
{ "update": { "_index": "products", "_id": "1" } }
{ "doc": { "price": 899.99 } }
{ "delete": { "_index": "products", "_id": "2" } }

// Bulk with index
POST /products/_bulk
{ "index": { "_id": "1" } }
{ "name": "Keyboard", "price": 79.99 }
{ "index": { "_id": "2" } }
{ "name": "Monitor", "price": 299.99 }
```

### Multi-get
```json
// Get multiple documents
GET /_mget
{
  "docs": [
    {
      "_index": "products",
      "_id": "1"
    },
    {
      "_index": "products",
      "_id": "2"
    }
  ]
}

// From same index
GET /products/_mget
{
  "ids": ["1", "2", "3"]
}
```

---

## Search Queries

### Basic Search
```json
// Search all documents
GET /products/_search

// URI search
GET /products/_search?q=laptop

// Simple query string
GET /products/_search
{
  "query": {
    "query_string": {
      "query": "laptop OR mouse"
    }
  }
}

// Match query
GET /products/_search
{
  "query": {
    "match": {
      "name": "gaming laptop"
    }
  }
}

// Match phrase
GET /products/_search
{
  "query": {
    "match_phrase": {
      "name": "gaming laptop"
    }
  }
}
```

### Search with Filters
```json
// Bool query with must, filter, should, must_not
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "name": "laptop" } }
      ],
      "filter": [
        { "range": { "price": { "gte": 500, "lte": 1500 } } },
        { "term": { "category": "electronics" } }
      ],
      "should": [
        { "term": { "brand": "dell" } }
      ],
      "must_not": [
        { "term": { "status": "discontinued" } }
      ]
    }
  }
}

// Term query (exact match)
GET /products/_search
{
  "query": {
    "term": {
      "category": "electronics"
    }
  }
}

// Terms query (multiple exact matches)
GET /products/_search
{
  "query": {
    "terms": {
      "category": ["electronics", "computers", "laptops"]
    }
  }
}
```

### Range Queries
```json
// Range query
GET /products/_search
{
  "query": {
    "range": {
      "price": {
        "gte": 100,
        "lte": 1000
      }
    }
  }
}

// Date range
GET /logs/_search
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "2023-01-01",
        "lte": "2023-12-31",
        "format": "yyyy-MM-dd"
      }
    }
  }
}

// Relative date range
GET /logs/_search
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "now-7d",
        "lte": "now"
      }
    }
  }
}
```

### Full-text Search
```json
// Multi-match query
GET /products/_search
{
  "query": {
    "multi_match": {
      "query": "gaming laptop",
      "fields": ["name^2", "description"]
    }
  }
}

// Fuzzy query
GET /products/_search
{
  "query": {
    "fuzzy": {
      "name": {
        "value": "laptop",
        "fuzziness": 2
      }
    }
  }
}

// Wildcard query
GET /products/_search
{
  "query": {
    "wildcard": {
      "name": "lap*"
    }
  }
}

// Regexp query
GET /products/_search
{
  "query": {
    "regexp": {
      "product_code": "[A-Z]{2}[0-9]{4}"
    }
  }
}
```

---

## Query DSL

### Complex Queries
```json
// Nested query
GET /products/_search
{
  "query": {
    "nested": {
      "path": "reviews",
      "query": {
        "bool": {
          "must": [
            { "range": { "reviews.rating": { "gte": 4 } } },
            { "match": { "reviews.comment": "excellent" } }
          ]
        }
      }
    }
  }
}

// Function score query
GET /products/_search
{
  "query": {
    "function_score": {
      "query": { "match_all": {} },
      "functions": [
        {
          "filter": { "term": { "featured": true } },
          "weight": 2
        },
        {
          "field_value_factor": {
            "field": "popularity",
            "factor": 1.5,
            "modifier": "log1p"
          }
        }
      ],
      "boost_mode": "multiply",
      "score_mode": "sum"
    }
  }
}

// Dis max query
GET /products/_search
{
  "query": {
    "dis_max": {
      "queries": [
        { "match": { "name": "gaming laptop" } },
        { "match": { "description": "gaming laptop" } }
      ],
      "tie_breaker": 0.3
    }
  }
}
```

### Search Options
```json
// Pagination
GET /products/_search
{
  "from": 0,
  "size": 10,
  "query": { "match_all": {} }
}

// Sorting
GET /products/_search
{
  "query": { "match_all": {} },
  "sort": [
    { "price": { "order": "desc" } },
    { "_score": { "order": "desc" } }
  ]
}

// Source filtering
GET /products/_search
{
  "query": { "match_all": {} },
  "_source": ["name", "price"],
  "size": 10
}

// Highlighting
GET /products/_search
{
  "query": {
    "match": { "description": "gaming" }
  },
  "highlight": {
    "fields": {
      "description": {}
    }
  }
}
```

### Search After (Efficient Pagination)
```json
// First page
GET /products/_search
{
  "size": 10,
  "query": { "match_all": {} },
  "sort": [
    { "price": "desc" },
    { "_id": "asc" }
  ]
}

// Next page using search_after
GET /products/_search
{
  "size": 10,
  "query": { "match_all": {} },
  "sort": [
    { "price": "desc" },
    { "_id": "asc" }
  ],
  "search_after": [999.99, "product_123"]
}
```

---

## Aggregations

### Metric Aggregations
```json
// Basic metrics
GET /products/_search
{
  "size": 0,
  "aggs": {
    "avg_price": { "avg": { "field": "price" } },
    "max_price": { "max": { "field": "price" } },
    "min_price": { "min": { "field": "price" } },
    "sum_price": { "sum": { "field": "price" } },
    "count": { "value_count": { "field": "price" } },
    "stats": { "stats": { "field": "price" } },
    "extended_stats": { "extended_stats": { "field": "price" } }
  }
}

// Percentiles
GET /products/_search
{
  "size": 0,
  "aggs": {
    "price_percentiles": {
      "percentiles": {
        "field": "price",
        "percents": [25, 50, 75, 95, 99]
      }
    }
  }
}

// Cardinality (unique count)
GET /products/_search
{
  "size": 0,
  "aggs": {
    "unique_categories": {
      "cardinality": {
        "field": "category"
      }
    }
  }
}
```

### Bucket Aggregations
```json
// Terms aggregation
GET /products/_search
{
  "size": 0,
  "aggs": {
    "categories": {
      "terms": {
        "field": "category",
        "size": 10
      }
    }
  }
}

// Range aggregation
GET /products/_search
{
  "size": 0,
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          { "to": 100 },
          { "from": 100, "to": 500 },
          { "from": 500, "to": 1000 },
          { "from": 1000 }
        ]
      }
    }
  }
}

// Date histogram
GET /sales/_search
{
  "size": 0,
  "aggs": {
    "sales_over_time": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "month",
        "format": "yyyy-MM"
      }
    }
  }
}

// Histogram
GET /products/_search
{
  "size": 0,
  "aggs": {
    "price_histogram": {
      "histogram": {
        "field": "price",
        "interval": 100
      }
    }
  }
}
```

### Nested Aggregations
```json
// Nested aggregations
GET /products/_search
{
  "size": 0,
  "aggs": {
    "categories": {
      "terms": {
        "field": "category"
      },
      "aggs": {
        "avg_price": {
          "avg": {
            "field": "price"
          }
        },
        "price_stats": {
          "stats": {
            "field": "price"
          }
        }
      }
    }
  }
}

// Multi-level nesting
GET /sales/_search
{
  "size": 0,
  "aggs": {
    "monthly_sales": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "month"
      },
      "aggs": {
        "categories": {
          "terms": {
            "field": "category"
          },
          "aggs": {
            "total_sales": {
              "sum": {
                "field": "amount"
              }
            }
          }
        }
      }
    }
  }
}
```

### Pipeline Aggregations
```json
// Bucket selector
GET /sales/_search
{
  "size": 0,
  "aggs": {
    "monthly_sales": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "month"
      },
      "aggs": {
        "total_sales": {
          "sum": { "field": "amount" }
        },
        "high_sales_filter": {
          "bucket_selector": {
            "buckets_path": {
              "totalSales": "total_sales"
            },
            "script": "params.totalSales > 10000"
          }
        }
      }
    }
  }
}

// Moving average
GET /sales/_search
{
  "size": 0,
  "aggs": {
    "daily_sales": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "day"
      },
      "aggs": {
        "sales": {
          "sum": { "field": "amount" }
        },
        "moving_avg": {
          "moving_avg": {
            "buckets_path": "sales",
            "window": 7,
            "model": "linear"
          }
        }
      }
    }
  }
}
```

---

## Mappings & Analyzers

### Field Mappings
```json
// Mapping types
PUT /products
{
  "mappings": {
    "properties": {
      "name": {
        "type": "text",
        "fields": {
          "keyword": {
            "type": "keyword",
            "ignore_above": 256
          }
        }
      },
      "price": {
        "type": "double"
      },
      "category": {
        "type": "keyword"
      },
      "description": {
        "type": "text",
        "analyzer": "english"
      },
      "tags": {
        "type": "keyword"
      },
      "created_at": {
        "type": "date",
        "format": "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis"
      },
      "location": {
        "type": "geo_point"
      },
      "specifications": {
        "type": "nested",
        "properties": {
          "key": { "type": "keyword" },
          "value": { "type": "text" }
        }
      }
    }
  }
}
```

### Custom Analyzers
```json
// Custom analyzer definition
PUT /products
{
  "settings": {
    "analysis": {
      "char_filter": {
        "my_char_filter": {
          "type": "mapping",
          "mappings": ["& => and", "@ => at"]
        }
      },
      "tokenizer": {
        "my_tokenizer": {
          "type": "pattern",
          "pattern": "[\\W]+"
        }
      },
      "filter": {
        "my_stop_filter": {
          "type": "stop",
          "stopwords": ["the", "is", "at", "which", "on"]
        },
        "my_stemmer": {
          "type": "stemmer",
          "language": "english"
        }
      },
      "analyzer": {
        "my_analyzer": {
          "type": "custom",
          "char_filter": ["my_char_filter"],
          "tokenizer": "my_tokenizer",
          "filter": ["lowercase", "my_stop_filter", "my_stemmer"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "description": {
        "type": "text",
        "analyzer": "my_analyzer"
      }
    }
  }
}

// Test analyzer
POST /_analyze
{
  "analyzer": "my_analyzer",
  "text": "The Quick Brown Foxes jumped over the lazy dog"
}
```

### Dynamic Mappings
```json
// Dynamic mapping templates
PUT /logs
{
  "mappings": {
    "dynamic_templates": [
      {
        "strings_as_keywords": {
          "match_mapping_type": "string",
          "match_pattern": "regex",
          "match": ".*_id$",
          "mapping": {
            "type": "keyword"
          }
        }
      },
      {
        "strings_as_text": {
          "match_mapping_type": "string",
          "mapping": {
            "type": "text",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          }
        }
      }
    ]
  }
}
```

---

## Cluster Management

### Cluster Settings
```json
// Get cluster settings
GET /_cluster/settings

// Update cluster settings
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.disk.watermark.low": "85%",
    "cluster.routing.allocation.disk.watermark.high": "90%",
    "cluster.routing.allocation.disk.watermark.flood_stage": "95%"
  },
  "transient": {
    "logger.org.elasticsearch.discovery": "DEBUG"
  }
}
```

### Node Management
```json
// Node information
GET /_nodes
GET /_nodes/stats
GET /_nodes/hot_threads

// Exclude node from allocation
PUT /_cluster/settings
{
  "transient": {
    "cluster.routing.allocation.exclude._ip": "10.0.0.1"
  }
}

// Restart nodes rolling
POST /_cluster/nodes/_local/_reload_secure_settings
```

### Shard Management
```json
// Shard allocation
GET /_cat/shards?v

// Move shard
POST /_cluster/reroute
{
  "commands": [
    {
      "move": {
        "index": "products",
        "shard": 0,
        "from_node": "node1",
        "to_node": "node2"
      }
    }
  ]
}

// Cancel shard allocation
POST /_cluster/reroute
{
  "commands": [
    {
      "cancel": {
        "index": "products",
        "shard": 0,
        "node": "node1"
      }
    }
  ]
}
```

### Index Lifecycle Management (ILM)
```json
// Create ILM policy
PUT /_ilm/policy/logs_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_size": "50gb",
            "max_docs": 100000000,
            "max_age": "30d"
          }
        }
      },
      "warm": {
        "min_age": "7d",
        "actions": {
          "allocate": {
            "number_of_replicas": 0
          },
          "forcemerge": {
            "max_num_segments": 1
          }
        }
      },
      "cold": {
        "min_age": "30d",
        "actions": {
          "allocate": {
            "number_of_replicas": 0
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}

// Apply policy to index template
PUT /_index_template/logs_template
{
  "index_patterns": ["logs-*"],
  "template": {
    "settings": {
      "index.lifecycle.name": "logs_policy",
      "index.lifecycle.rollover_alias": "logs"
    }
  }
}
```

---

## Performance Optimization

### Index Optimization
```json
// Refresh settings
PUT /products/_settings
{
  "refresh_interval": "30s"
}

// Disable refresh during bulk indexing
PUT /products/_settings
{
  "refresh_interval": -1
}

// Re-enable refresh
PUT /products/_settings
{
  "refresh_interval": "1s"
}

// Force merge
POST /products/_forcemerge?max_num_segments=1

// Index buffer size
PUT /_cluster/settings
{
  "transient": {
    "indices.memory.index_buffer_size": "20%"
  }
}
```

### Search Optimization
```json
// Use filters instead of queries when possible
GET /products/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "category": "electronics" } },
        { "range": { "price": { "gte": 100 } } }
      ]
    }
  }
}

// Use request cache
GET /products/_search?request_cache=true
{
  "size": 0,
  "aggs": {
    "categories": {
      "terms": { "field": "category" }
    }
  }
}

// Profile query performance
GET /products/_search
{
  "profile": true,
  "query": {
    "match": { "name": "laptop" }
  }
}
```

### Bulk Indexing Optimization
```bash
# Increase bulk size (5-15MB per request)
# Increase number of replicas after bulk loading
# Use multiple threads/workers
# Disable refresh during bulk loading
# Use SSD storage
# Increase heap size (up to 50% of RAM, max 30GB)
```

---

## Monitoring

### Health Monitoring
```json
// Cluster health
GET /_cluster/health?level=shards

// Node stats
GET /_nodes/stats/indices,os,process,jvm,transport,http,fs,thread_pool

// Index stats
GET /products/_stats

// Cat APIs (human readable)
GET /_cat/health?v
GET /_cat/nodes?v
GET /_cat/indices?v&s=store.size:desc
GET /_cat/shards?v
GET /_cat/thread_pool?v
```

### Performance Monitoring
```json
// Hot threads
GET /_nodes/hot_threads

// Task management
GET /_tasks
GET /_tasks?actions=*search*&detailed

// Slow logs (in elasticsearch.yml)
index.search.slowlog.threshold.query.warn: 10s
index.search.slowlog.threshold.query.info: 5s
index.search.slowlog.threshold.query.debug: 2s
index.search.slowlog.threshold.query.trace: 500ms
index.search.slowlog.threshold.fetch.warn: 1s
index.search.slowlog.threshold.fetch.info: 800ms
```

### Alerting with Watcher
```json
// Create watch
PUT /_watcher/watch/cluster_health_watch
{
  "trigger": {
    "schedule": { "interval": "10s" }
  },
  "input": {
    "http": {
      "request": {
        "scheme": "http",
        "host": "localhost",
        "port": 9200,
        "path": "/_cluster/health"
      }
    }
  },
  "condition": {
    "compare": { "payload.status": { "eq": "red" } }
  },
  "actions": {
    "send_email": {
      "email": {
        "to": ["admin@company.com"],
        "subject": "Cluster Health Alert",
        "body": "Cluster status is RED!"
      }
    }
  }
}
```

---

## Security

### Authentication & Authorization
```yaml
# elasticsearch.yml
xpack.security.enabled: true
xpack.security.enrollment.enabled: true

# Generate passwords
bin/elasticsearch-setup-passwords auto

# Create users and roles
POST /_security/role/products_read
{
  "cluster": ["monitor"],
  "indices": [
    {
      "names": ["products*"],
      "privileges": ["read"]
    }
  ]
}

POST /_security/user/products_user
{
  "password": "password123",
  "roles": ["products_read"],
  "full_name": "Products User"
}
```

### SSL/TLS Configuration
```yaml
# elasticsearch.yml
xpack.security.http.ssl:
  enabled: true
  certificate: certs/elastic-certificates.p12
  key: certs/elastic-certificates.p12

xpack.security.transport.ssl:
  enabled: true
  verification_mode: certificate
  certificate: certs/elastic-certificates.p12
  key: certs/elastic-certificates.p12
```

### API Key Authentication
```json
// Create API key
POST /_security/api_key
{
  "name": "my-api-key",
  "expiration": "1d",
  "role_descriptors": {
    "role-a": {
      "cluster": ["all"],
      "index": [
        {
          "names": ["index-a*"],
          "privileges": ["read"]
        }
      ]
    }
  }
}

// Use API key
curl -H "Authorization: ApiKey base64(id:api_key)" localhost:9200
```

---

## Plugins

### Common Plugins
```bash
# Install plugins
bin/elasticsearch-plugin install analysis-phonetic
bin/elasticsearch-plugin install analysis-icu
bin/elasticsearch-plugin install mapper-murmur3
bin/elasticsearch-plugin install ingest-attachment

# List installed plugins
bin/elasticsearch-plugin list

# Remove plugin
bin/elasticsearch-plugin remove analysis-phonetic
```

### Ingest Pipelines
```json
// Create ingest pipeline
PUT /_ingest/pipeline/my_pipeline
{
  "description": "Extract text from attachments",
  "processors": [
    {
      "attachment": {
        "field": "data",
        "target_field": "attachment"
      }
    },
    {
      "remove": {
        "field": "data"
      }
    }
  ]
}

// Use pipeline during indexing
PUT /documents/_doc/1?pipeline=my_pipeline
{
  "data": "base64_encoded_file_content"
}
```

---

## Integration Patterns

### Application Integration
```javascript
// Node.js with @elastic/elasticsearch
const { Client } = require('@elastic/elasticsearch');

const client = new Client({
  node: 'https://localhost:9200',
  auth: {
    username: 'elastic',
    password: 'password'
  },
  tls: {
    ca: fs.readFileSync('./http_ca.crt'),
    rejectUnauthorized: false
  }
});

// Index document
async function indexDocument(index, id, document) {
  try {
    const response = await client.index({
      index: index,
      id: id,
      body: document
    });
    console.log('Document indexed:', response.body);
  } catch (error) {
    console.error('Indexing error:', error);
  }
}

// Search documents
async function searchDocuments(index, query) {
  try {
    const response = await client.search({
      index: index,
      body: {
        query: {
          match: { title: query }
        }
      }
    });
    return response.body.hits.hits;
  } catch (error) {
    console.error('Search error:', error);
    return [];
  }
}

// Bulk indexing
async function bulkIndex(index, documents) {
  const body = documents.flatMap(doc => [
    { index: { _index: index, _id: doc.id } },
    doc
  ]);

  try {
    const response = await client.bulk({
      refresh: true,
      body: body
    });
    
    if (response.body.errors) {
      console.error('Bulk indexing errors:', response.body.items);
    }
  } catch (error) {
    console.error('Bulk indexing error:', error);
  }
}
```

### Python Integration
```python
from elasticsearch import Elasticsearch, helpers
import json

# Initialize client
es = Elasticsearch(
    ['https://localhost:9200'],
    basic_auth=('elastic', 'password'),
    ca_certs='./http_ca.crt',
    verify_certs=True
)

# Index document
def index_document(index, id, document):
    try:
        response = es.index(
            index=index,
            id=id,
            body=document
        )
        print(f"Document indexed: {response['result']}")
    except Exception as e:
        print(f"Indexing error: {e}")

# Search documents
def search_documents(index, query):
    try:
        response = es.search(
            index=index,
            body={
                "query": {
                    "match": {"title": query}
                }
            }
        )
        return response['hits']['hits']
    except Exception as e:
        print(f"Search error: {e}")
        return []

# Bulk indexing
def bulk_index(index, documents):
    def generate_docs():
        for doc in documents:
            yield {
                "_index": index,
                "_id": doc['id'],
                "_source": doc
            }
    
    try:
        helpers.bulk(es, generate_docs())
        print("Bulk indexing completed")
    except Exception as e:
        print(f"Bulk indexing error: {e}")

# Scroll API for large result sets
def scroll_search(index, query):
    response = es.search(
        index=index,
        scroll='2m',
        size=1000,
        body={"query": {"match_all": {}}}
    )
    
    scroll_id = response['_scroll_id']
    hits = response['hits']['hits']
    
    while hits:
        for hit in hits:
            yield hit
        
        response = es.scroll(
            scroll_id=scroll_id,
            scroll='2m'
        )
        
        scroll_id = response['_scroll_id']
        hits = response['hits']['hits']
    
    # Clear scroll
    es.clear_scroll(scroll_id=scroll_id)
```

### Logging Integration
```yaml
# Logstash configuration
input {
  beats {
    port => 5044
  }
}

filter {
  if [fields][log_type] == "apache" {
    grok {
      match => { "message" => "%{COMMONAPACHELOG}" }
    }
    date {
      match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
    }
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "logs-%{+YYYY.MM.dd}"
  }
}

# Filebeat configuration
filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /var/log/apache2/*.log
  fields:
    log_type: apache

output.logstash:
  hosts: ["localhost:5044"]

# Fluentd configuration
<source>
  @type tail
  path /var/log/nginx/access.log
  pos_file /var/log/fluentd/nginx.log.pos
  tag nginx.access
  format nginx
</source>

<match nginx.access>
  @type elasticsearch
  host localhost
  port 9200
  index_name nginx-logs
  type_name access_log
</match>
```

---

## Performance Tuning Tips

1. **Hardware**: Use SSD storage, sufficient RAM (50% for Elasticsearch heap, 50% for OS cache)
2. **JVM Heap**: Set to 50% of RAM, maximum 30GB
3. **Index Settings**: Optimize number of shards and replicas
4. **Bulk Operations**: Use bulk API for indexing multiple documents
5. **Refresh Interval**: Increase for write-heavy workloads
6. **Use Filters**: Prefer filters over queries when possible
7. **Request Cache**: Enable for frequently used aggregations
8. **Field Data**: Avoid using fielddata on text fields
9. **Doc Values**: Use for sorting and aggregations
10. **Index Templates**: Use for consistent settings across time-based indices

---

## Resources
- [Elasticsearch Official Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Elasticsearch Query DSL](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html)
- [Elastic Stack](https://www.elastic.co/elastic-stack/) - Complete observability solution
- [Kibana](https://www.elastic.co/kibana/) - Data visualization and exploration
- [Logstash](https://www.elastic.co/logstash/) - Data processing pipeline
- [Beats](https://www.elastic.co/beats/) - Lightweight data shippers

---
*Comprehensive Elasticsearch reference for search and analytics operations. Contributions welcome!*