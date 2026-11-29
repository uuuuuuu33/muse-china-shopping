# China Shopping Assistant

## When to use this skill

- Use this skill when the user asks to find, compare or evaluate a product sold on mainland China platforms such as Taobao, JD or Pinduoduo.

- Use it for cross platform price comparison, verified good prices, parameter checks, reputation research and recommendations that fit the user.

- Use it for price drop monitoring after a product is chosen and a target price is set.

- Do not use it to place an order or pay. Buying needs the user's explicit approval for the exact item and price.

## Know the user before recommending

- Ask the user for their style, fit, measurements and budget before recommending clothing, or read their saved shopping profile when one exists. Do not guess a size or a budget.

- Ask for the use and the exact model when the user has not given them and the answer would change with them.

- Respect the user's other priorities. Do not frame a purchase as cutting them.

## Search with Haina first

- Search through the Haina MCP connector for every product question before falling back to web search. Follow `~/workspace/custom-connectors/custom.zhidemai-haina/CONNECTOR.md` for the exact commands and the input schema of each tool. That is the installed path; in this repo the same file is `connectors/custom.zhidemai-haina/CONNECTOR.md`.

- Start with `product_search_pro` for keyword search with price bounds. Add `discount_search` for the same query to find community verified good prices.

- Compare one exact model across platforms with `product_sku_search`. Read the final price per mall for the same variant and name the cheapest verified offer.

- Analyse a chosen model with `product_parameter_search` for parameters with confidence and `product_comment_search` for pros and cons with quoted excerpts and source links.

- Use `image_search` when the user shares a product photo or wants visually similar items. Pass a public image URL. Treat a match as visually similar until the title and price confirm it is the same item.

- Use `universal_content_search` for buying guides and recent reviews. Read the linked articles behind the summary.

- When `product_basic_search` or `product_sku_search` returns an empty result for a niche product, say the coverage is missing and fall back to `product_search_pro` for the same query.

## Present only verified results

- Present real titles, prices, malls, shops, links and pictures exactly as the tools return them. Never invent a price, a link or a review. Distinguish three levels: a tool call succeeding, valid product data being returned, and the real product page being verified. An API price is a listing price from the API, not a verified actual transaction result until the product page is checked. An empty response is a coverage gap, not a verified price.

- Say which mall and shop each price belongs to, and say when two tools show different prices for the same model. Prices vary by variant, shop and channel, so verify the price on the product page before the user buys.

- Show the historical lowest price and the 30 day lowest price when `product_search_pro` returns them. Say when they are missing instead of guessing them.

- Keep the shortlist small. Present at most 5 options with one recommendation and the reason for it, or say there is no good match.

## Analyse clothing

- Analyse the pictures first, then the fabric, the fit, the size and the style. Use the pictures the tools return and ask the user for a product photo when the pictures are unclear.

- Check the size against the user's measurements when they are known. Flag a fit that runs small or large when the data shows it.

- Say when a recommendation breaks from the user's stated style and why.

## Analyse digital and instrument products

- Compare parameters with confidence, then the price, then the reputation, then the value. Use `product_parameter_search` and `product_comment_search` together for the same model.

- Treat a low confidence parameter as unverified and say so. Do not present it as a fact.

- Use `universal_content_search` for independent reviews and teardown notes when the parameter data is thin.

- For instruments, prefer practical and reliable gear for live performance when the choice is for a gig.

## Supplement with price history

- Use 慢慢买 for historical prices and price trends when Haina has no history data for a product. Use the site through the browser and verify the price and the date on the page itself.

- Use 什么值得买 for current deals and community posts when the good price search returns nothing. Verify the deal text and the date before presenting it.

- Search results never confirm a price or a deal. Only a live read of the page or a tool result does.

## Monitor a price drop

- Record the chosen product, the exact variant, the baseline price, the target price and the check interval in a file before setting up a check.

- Check the price with `product_search_pro` or `product_sku_search` on the schedule the user approves. Compare against the recorded baseline, not against memory.

- Tell the user only when the price reaches the target or drops below the baseline. Stay silent on routine unchanged checks unless the user asked for them.

- Never buy on a price drop without the user's explicit approval for that exact item and price.

## Available connectors

- [Zhidemai Haina](~/workspace/custom-connectors/custom.zhidemai-haina/CONNECTOR.md) for product search, good prices, image search, content search, basic info, parameters, reviews and SKU comparison across mainland China malls. That is the installed path; in this repo the same file is `connectors/custom.zhidemai-haina/CONNECTOR.md`.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the custom connector workflow, or build a custom connector.

## Websites

- [慢慢买](https://www.manmanbuy.com/) for historical prices and price trends. Carry the exact product name and model into the browser task and verify the price and the date on the page.

- [什么值得买](https://www.smzdm.com/) for current deals and community reviews. Carry the exact product name into the browser task and verify the deal text and the date on the page.

## Alternatives for better results

- Ask the user for a product photo when the text search returns lookalikes. An image search often separates the exact item from similar ones.

- Narrow the query with the brand and the exact model when a broad keyword returns too many unrelated rows.

- Check the shop type and the review rate in the SKU results when two offers have the same price. A flagship store with a high review rate beats an unknown shop at the same price.

- Use the user's own signed in browser or a screenshot the user sends when a product page needs a login. Never log in to a shopping account in a shared cloud browser.
