# Optional R3: queries

Index: `bytown-events`. Elasticsearch listens on `localhost:9200`.

## Count the events with status 500 or more

```bash
curl -sS -X GET 'http://localhost:9200/bytown-events/_count' \
-H 'Content-Type: application/json' \
-d '{"query":{"range":{"status":{"gte":500}}}}'
```

Golden signal: Errors, because it counts requests that returned a server error.

## Count the events for each status code

```bash
curl -sS -X GET 'http://localhost:9200/bytown-events/_search' \
-H 'Content-Type: application/json' \
-d '{"size":0,"aggs":{"by_status":{"terms":{"field":"status","size":100}}}}'
```
