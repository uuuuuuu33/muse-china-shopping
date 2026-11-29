# Zhidemai Haina

- `custom.zhidemai-haina` connects Muse to the Zhidemai Haina hosted MCP server for mainland China shopping data.

- It authenticates with the registered `api_key` credential sent as the `x-api-key` request header and calls only `gw-openapi.zhidemai.com`.

- Helpers live in `~/workspace/custom-connectors/custom.zhidemai-haina/bin/` after installation. In this repo the same files are under `connectors/custom.zhidemai-haina/bin/`. `client.py` speaks Streamable HTTP and offers `list-tools` and `call-tool` commands.

## Connect

- The connection was registered with `credentials.request_api_access` and these details. Reuse them to reconnect:

```json
{
  "provider": "zhidemai-haina",
  "auth_scheme": "api_key",
  "placement": "custom_header:x-api-key",
  "api_hosts": ["gw-openapi.zhidemai.com"]
}
```

- The MCP endpoint is `https://gw-openapi.zhidemai.com/ai-mcp/streamable/mcp`. The server negotiates protocol version `2025-06-18` and lists 8 tools with no pagination cursor.

- Before the first change in a conversation, prove access with a harmless read:

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py list-tools
```

- The first `list-tools` run on 2026-11-29 timed out after 45 seconds and the immediate retry finished in about 3 seconds. Treat a single timeout as transient and retry once before investigating further.

## Credentials

- The registered connection holds the credential. Helpers import `/opt/muse/skills/custom-connector-setup/bin/dynamic_credentials.py`, which returns an `hsurr:` surrogate and places it where the provider reads the key. Muse swaps in the real credential only on an approved request to a registered host.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- Keep redirects disabled on authenticated requests.

- On a 401 or 403, check the request first. Confirm that the helper attached the credential, that the host is registered and that the placement and scopes match.

- Only when a request that carried the credential is still rejected, call `credentials.request_api_access` with the details above and `"reconnect": true`.

## List tools

- List every tool the server offers and read each input schema before calling a tool.

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py list-tools
```

- Pass the returned `nextCursor` back with `--cursor` until no cursor remains. The 2026-11-29 listing returned all 8 tools at once with no cursor.

- Add a new tool name to `ALLOWED_TOOLS` in `bin/client.py` only after reading its schema. A tool the server adds later stays blocked until reviewed and added.

## Call a tool

- Write the arguments as one JSON object in a workspace file and pass its path. Keep credentials out of that file.

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py call-tool --name <tool> --arguments-file <path-to-json>
```

- Every tool call is read only. No tool here orders, pays or changes an account.

- A transport success is not a tool success. The client exits with status 1 when the result carries `isError`, and it reports a JSON-RPC error without replaying the call.

## Search products

- Search across Taobao, JD, Pinduoduo and other malls by keyword with optional price bounds and brand or category filters.

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py call-tool --name product_search_pro --arguments-file <path-to-json>
```

- Send `product_query` with the keywords, `min_price` and `max_price` in yuan, and `size` for how many rows to return. The default size is 20.

- Read `title`, `price`, `page_price`, `mall_name`, `shop_name`, `brand_name`, `main_picture`, `pictures`, `url` and `price_tags` from each row. `price_tags` carries the usual price, the lowest historical price, the lowest price in 30 days and the big promotion prices when the server knows them.

## Search good prices

- Search the community verified good prices for a product query and read the real checkout price and the saving against the earlier price.

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py call-tool --name discount_search --arguments-file <path-to-json>
```

- Send `request_from` as `mcp`, a `question_id` of your own, `product_query` with the keywords and `size` for how many rows to return.

- Read `title`, `price`, `mall_name`, `brand_name`, `content`, `url`, `direct_link` and `publish_date` from each row. `content` states the current price and the drop in plain words.

## Search by image

- Search products by a public image URL and read visually similar products with similarity scores.

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py call-tool --name image_search --arguments-file <path-to-json>
```

- Send `img_url` with a public image URL and `is_auto_first_cate_name` as 1 to enable category recognition or 0 to skip it. Both fields are required.

- Read `score`, `pro_name`, `brand_name`, `pro_url`, `img_url` and `last_cate_name` from each row. A match is visually similar and is not always the exact same product, so check the title and the price before presenting it as the same item.

## Search content

- Search recent web content, guides and news for a shopping question and read the articles behind each result.

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py call-tool --name universal_content_search --arguments-file <path-to-json>
```

- Send `query` with the question in 1 to 100 characters. Set `time_range` to `OneDay`, `OneWeek`, `OneMonth`, `OneYear`, `TwoYear` or `NoLimit`, and `recall_num` to how many articles to return from 1 to 50.

- Read `title`, `context`, `article_link`, `source`, `publish_time` and `images` from each result. Use it for buying guides and reputation research, not for prices.

## Search basic product info

- Look up a product by its exact entity name, down to the model, and read its name, brand, description, selling points and pictures.

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py call-tool --name product_basic_search --arguments-file <path-to-json>
```

- Send `query` with the exact product entity name. Only entity names work here. Category words and question sentences are not supported.

- Set `categories` to the product field when the name is ambiguous, using the comma separated list from the schema. The server returns at most 5 rows sorted by relevance.

- Niche or small brand products can return an empty `data` array with `error_code` 0. That is a coverage gap, not a failure. Fall back to `product_search_pro` for the same query.

## Search product parameters

- Look up the core parameters of a product by its exact entity name and read each parameter with its confidence.

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py call-tool --name product_parameter_search --arguments-file <path-to-json>
```

- Send `query` with the exact product entity name and `categories` when the name is ambiguous. The server returns at most 5 rows sorted by relevance.

- Read `key`, `value`, `parameter_description` and `confidence` from each parameter. Treat a `low` confidence value as unverified and say so when presenting it.

## Search product reviews

- Look up user reviews for a product by its exact entity name and read the summarized pros and cons with quoted excerpts and source links.

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py call-tool --name product_comment_search --arguments-file <path-to-json>
```

- Send `query` with the exact product entity name, `categories` when the name is ambiguous and `comment_limit` from 0 to 50 for how many review points to return per product. The default is 10.

- Read `attribute_name`, `attribute_value`, `attribute_description` and `list_link` from each point. Quote the excerpts as the server returns them and link the sources.

## Search product SKUs

- Look up the normalized SKUs of a product by its exact entity name and read the in stock offers across malls with final prices.

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py call-tool --name product_sku_search --arguments-file <path-to-json>
```

- Send `query` with the exact product entity name and `categories` when the name is ambiguous. The server returns at most 5 products sorted by relevance.

- Read `sku_axes` for the variant, and `mall_name`, `shop_name`, `shop_type`, `final_price`, `url`, `image_url`, `good_review_rate` and `month_sale` from each offer. Compare `final_price` across malls for the same variant.

- When SKU normalization finds nothing, the server falls back to a product search. A niche product can still return an empty `data` array with `error_code` 0.

## Recover from errors

- A 401 means the `x-api-key` header is missing or the key is invalid. Check that the helper attached the credential before anything else.

- A 403 means the key has no MCP capability enabled or the key is suspended. Enable the capability for the key in the Haina developer console and check the key status there.

- A 429 means the QPS limit or the daily call quota is exhausted. Wait at least 1 second and retry, and stop retrying when the daily quota is the cause.

- A tool result with `isError` true or a JSON-RPC error means the arguments did not fit the schema. Read the schema again and fix the arguments without replaying the call unchanged.

- After a failed or timed-out change, check the current state with a read before trying again, because the first request may have completed.

## Limits

- The development key allows 1000 tool calls per day. Each tool call counts as 1. Session setup and tool listing do not count.

- The platform publishes no price list for calls above the free quota. Never assume a price for extra calls.

- Prices vary by variant, shop and channel, and the same model can show different prices across tools. Verify the price on the product page before the user buys.

- The connector cannot log in to a shopping account, place an order or pay. It only reads public product data.

- `product_basic_search` and `product_sku_search` return empty results for some niche products. Verified on 2026-11-29 with Master8 guitar picks.

- `image_search` returns visually similar products. Verified on 2026-11-29 with a jacket photo.

- `universal_content_search` with `search_type` image or video is not live yet. Only `web` works.

## Related skills

- [China Shopping Assistant](~/workspace/custom-skills/china-shopping-assistant/SKILL.md) — installed path. In this repo the same file is `SKILL.md` at the repo root.

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
