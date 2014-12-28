You can always pass a query array or JSON structure to the Elasticsearch client. This way you have total freedom over how to construct the query.

```PHP
$query['query']['match']['name'] = 'Raymundo';
$husband = Husband::search(null, ['query' => $query])->getResults();

$wife = Wife::search(null, ['json' => '{"query": {"match": {"name": "Lisa"}}}'])->getResults();
```

There is also a convenience function to use an Elasticsearch query directly:

```PHP
$query['query']['match']['name'] = 'Raymundo';

$husband = Husband::searchQuery($query)->getResults();
```