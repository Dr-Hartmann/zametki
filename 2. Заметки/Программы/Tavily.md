# Tavily

## [Windows](../Операционные%20системы/Windows/Windows.md)

```sh
curl.exe -X POST https://api.tavily.com/search `
	-H "Content-Type: application/json" `
	-H "X-Tavily-Access-Mode: keyless" `
	-d '{\"query\": \"latest AI news\", \"max_results\": 3}'
```

## [Linux](../Операционные%20системы/Linux/Linux.md)

```sh
# без ключа API
curl -X POST https://api.tavily.com/search \
	-H "Content-Type: application/json" \
	-H "X-Tavily-Access-Mode: keyless" \
	-d '{
		"query": "latest AI news",
		"max_results": 3
	}'


# требует API
export TAVILY_API_KEY=tvly-...

curl -X POST https://api.tavily.com/search \
	-H "Content-Type: application/json" \
	-H "Authorization: Bearer $TAVILY_API_KEY" \
	-d '{"query": "Последние новости из России"}'
```

## Источники

[^1]: https://app.tavily.com/home
[^2]: https://docs.tavily.com/documentation/api-reference/introduction
