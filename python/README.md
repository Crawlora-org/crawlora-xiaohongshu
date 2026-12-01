# crawlora-xiaohongshu — Xiaohongshu API client for Python

Python client for Crawlora's hosted Xiaohongshu API. It exposes 4 API endpoints covering public explore feeds, note details, comments, and search suggestions. Requests go to [Crawlora](https://crawlora.net/?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=xiaohongshu-python-homepage); the package does not run a browser or scrape
Xiaohongshu locally. A Crawlora account and `CRAWLORA_API_KEY` are required,
and API use is billed under your Crawlora account. Crawlora is independent from and not endorsed by
Xiaohongshu or its owners.

[Try in Playground](https://crawlora.net/playground?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=xiaohongshu-python-playground) · [Sign up](https://crawlora.net/signup?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=xiaohongshu-python-signup) · [Get an API key](https://crawlora.net/app/api-keys?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=xiaohongshu-python-api-keys) · [Pricing](https://crawlora.net/pricing?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=xiaohongshu-python-pricing)

## Install

```sh
python -m pip install crawlora-xiaohongshu
```

## Get an API key

Create an account at [crawlora.net](https://crawlora.net/signup?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=xiaohongshu-python-signup), then open the [Crawlora console](https://crawlora.net/app?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=xiaohongshu-python-console) for API-key setup. Set your key in the shell before running the client:

```sh
export CRAWLORA_API_KEY="your-crawlora-api-key"
```

## Use

Save this example as `example.py`, then run `python example.py` after installing the package and setting your API key.

```python
import os

from crawlora_xiaohongshu import XiaohongshuClient

api_key = os.environ.get("CRAWLORA_API_KEY")
if not api_key:
    raise RuntimeError("Set CRAWLORA_API_KEY before running this example.")

with XiaohongshuClient(api_key=api_key) as client:
    result_1 = client.explore()
    print(result_1)
    result_2 = client.search_suggest(keyword='coffee')
    print(result_2)
```

The package also exports `Client` as an alias for `XiaohongshuClient`. Operation
methods are available directly in snake_case and through the `xiaohongshu`
group. The async package client is `AsyncXiaohongshuClient`; see the [online
endpoint and parameter reference](https://github.com/Crawlora-org/crawlora-xiaohongshu/blob/main/docs/usage.md) and [runnable example](https://github.com/Crawlora-org/crawlora-xiaohongshu/blob/main/examples/python.py).

### Async usage

The package also exports `AsyncClient` for asynchronous requests:

```python
import asyncio
import os

from crawlora_xiaohongshu import AsyncClient

async def main():
    api_key = os.environ.get("CRAWLORA_API_KEY")
    if not api_key:
        raise RuntimeError("Set CRAWLORA_API_KEY before running this example.")
    async with AsyncClient(api_key=api_key) as client:
        result_1 = await client.explore()
        print(result_1)

asyncio.run(main())
```

See the [runnable example](https://github.com/Crawlora-org/crawlora-xiaohongshu/blob/main/examples/python.py) for a complete usage example.

## Supported Xiaohongshu API endpoints

This package exposes every route below through direct snake_case methods and the `xiaohongshu` group. See the [endpoint and parameter reference](https://github.com/Crawlora-org/crawlora-xiaohongshu/blob/main/docs/usage.md) for complete input details.

| Method | Endpoint | API operation | Description |
| --- | --- | --- | --- |
| `GET` | `/xiaohongshu/explore` | `xiaohongshu-explore` | Anonymous Xiaohongshu explore/channel feed |
| `GET` | `/xiaohongshu/note` | `xiaohongshu-note` | Anonymous Xiaohongshu note detail |
| `GET` | `/xiaohongshu/note-comments` | `xiaohongshu-note-comments` | Anonymous Xiaohongshu note comments |
| `GET` | `/xiaohongshu/search-suggest` | `xiaohongshu-search-suggest` | Anonymous Xiaohongshu search suggestions |

## Configuration

Pass your key through `api_key` or read `CRAWLORA_API_KEY` from the environment.
Keep credentials out of source control and logs. Requests go to Crawlora's
hosted API.
