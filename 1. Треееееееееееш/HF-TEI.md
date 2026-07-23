# HF-TEI

...

## Required Configuration

Chat UI connects to any OpenAI-compatible API endpoint:

```sh
# .env

- text-embedding-multilingual-e5-large / 1024


OPENAI_BASE_URL=https://router.huggingface.co/v1
OPENAI_API_KEY=hf_************************
```

```sh
curl 127.0.0.1:8080/embed \
	-X POST \
	-d '{"inputs":"What is Deep Learning?"}' \
	-H 'Content-Type: application/json'
```


## Источники

[^1]: https://huggingface.co/docs/chat-ui/
[^2]: https://github.com/huggingface/text-embeddings-inference
[^3]: 
[^4]: 
[^5]: 
