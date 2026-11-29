# 海纳购物助手验收记录

Date: 2026-11-29. All calls through `bin/client.py` with the registered
`custom.zhidemai-haina` credential. Raw request and response files were kept
in a local `calls/` folder during verification only; they are not included
in this release package and are excluded by `.gitignore`. Each tool call counts as 1 against the daily quota. 11 tool calls
were used for this verification. No order was placed and no payment was made.

Three levels are kept separate in this record: (1) a tool call succeeding,
(2) valid product data being returned, (3) the real product page being
verified. Prices below are API-returned listing prices, not verified actual
transaction results, until the product page is checked. An empty response
(`error_code` 0 with an empty `data` array) is a coverage gap, not a
verified price.

## Tool discovery

- `list-tools` returned 8 tools with no pagination cursor, in about 3 seconds.
- The first `list-tools` attempt timed out after 45 seconds. The immediate
  retry succeeded. Treat a single timeout as transient.
- Server name: 值得买MCP-SERVER服务. Negotiated protocol: 2025-06-18.
- Tools: `image_search`, `universal_content_search`, `product_search_pro`,
  `discount_search`, `product_basic_search`, `product_parameter_search`,
  `product_comment_search`, `product_sku_search`.

## Tool verification

- `product_search_pro`: verified. Jacket query returned 10 rows. Picks query
  returned 10 rows. Monitor query returned 10 rows. Rows carry title, price,
  page price, mall, shop, brand, pictures, product link and price tags
  including historical lowest and 30 day lowest prices.
- `discount_search`: verified. Jacket query returned 3 good price rows with
  API-returned checkout prices and saving notes, including JD 123 and Pinduoduo 88. These are prices as returned by the API, not product-page-verified transaction results.
- `image_search`: verified. A jacket product photo returned visually similar
  jackets with similarity scores around 0.89 and JD and Tmall links. Matches
  are visually similar, not guaranteed to be the exact same item.
- `universal_content_search`: verified. Monitor buying guide query returned
  articles with full context, source, publish time and article links.
- `product_basic_search`: works but empty for niche products. Query
  "Master8 1.0mm 吉他拨片" with category 乐器 returned `error_code` 0 and
  an empty data array. Fall back to `product_search_pro` for such products.
- `product_sku_search`: verified for a mainstream model, empty for a niche
  product. Query "华硕 VG27AQML5A" returned 2 entities with normalized SKUs
  and cross mall final prices. The picks query returned an empty data array.
- `product_parameter_search`: verified. Query "华硕 VG27AQML5A" returned
  full parameters with high confidence, including 27 inch Fast IPS,
  2560x1440, 300Hz, 0.3ms min response, 95 percent DCI-P3, HDR400 and
  2x HDMI 2.1 plus DP 1.4.
- `product_comment_search`: verified. Query "华硕 VG27AQML5A" returned 3
  entities with pros and cons, quoted excerpts and source links to Bilibili,
  ZOL and WeChat articles.

## Acceptance test 1: 日系宽松男士外套, 200 yuan or less

- `product_search_pro` with max price 200 returned 10 rows, all within
  budget. Examples: 嘿马七作灯芯绒夹克 174 yuan, Taobao, historical lowest
  168 yuan. XOFO 日系衬衫外套 158 yuan, Tmall, at its historical lowest.
  SPEURNE 开衫毛衣 49.9 yuan, Pinduoduo, at its historical lowest.
  GLM 夹克 69 yuan, JD, historical lowest 67 yuan.
- `discount_search` returned 3 good price rows as returned by the API: NASALIKE 开衫毛衣
  123 yuan on JD, 网易严选衬衫外套 88 yuan on Pinduoduo through 百亿补贴
  down from 99 yuan, 猫人衬衫外套 109 yuan on JD.
- All 10 search rows carry real product links and pictures.

## Acceptance test 2: Master8 1.0mm 吉他拨片

- `product_basic_search` and `product_sku_search` returned empty data.
  The entity database does not cover this niche product.
- `product_search_pro` returned 10 real rows: Master 8 D801S-JZ black
  1.0mm jazz 14 yuan on JD, D-801 10.5 yuan on Tmall and Taobao, IFU-TD
  green 1.0mm standard round head 18 yuan on JD.
- Recommendation from the data: the D-801 10.5 yuan listings are the
  cheapest listings returned by the API. Confirm the exact model and thickness on the
  product page before buying.

## Acceptance test 3: 2K 显示器 cross platform comparison

- Chosen model: 华硕 VG27AQML5A, 27 inch 2K 300Hz Fast IPS.
- `product_sku_search` cross mall prices for the black lift rotate stand
  variant: JD 华硕电竞显示器旗舰店 1399 yuan, same shop with stand bundle
  1499 yuan, Tmall ASUS华硕旗舰店 1449 yuan. White variant: 1799 to
  1899 yuan on Tmall. A second entity lists a Taobao offer at 999 yuan
  with a 15 percent trade in subsidy.
- `product_search_pro` for the same model showed 857 yuan on Taobao.
  That price differs from every SKU search offer, so it is likely a
  different variant or a coupon price. Do not present 857 yuan as the
  price of the standard black variant without checking the listing.
- `product_parameter_search` and `product_comment_search` both verified
  for this model. Pros quoted in reviews focus on the 300Hz refresh rate
  and the 2K resolution. `universal_content_search` returned buying guides
  recommending 蚂蚁电竞 ANT253PQ as the balanced alternative.

## Limits observed

- Development key: 1000 tool calls per day. Session setup and tool
  listing do not count. No price list exists for calls above the quota.
- Prices vary by variant, shop and channel. Always verify on the product
  page before the user buys.
- Entity tools (`product_basic_search`, `product_parameter_search`,
  `product_comment_search`, `product_sku_search`) need an exact product
  entity name. Category words and question sentences do not work.
- `image_search` matches visually similar items, not exact items.
- `universal_content_search` with `search_type` image or video is not
  live yet. Only `web` works.
- The connector cannot log in, order or pay.
