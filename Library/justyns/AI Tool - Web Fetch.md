---
name: Library/justyns/AI Tool - Web Fetch
tags: meta/library
---

## Web Fetch Tool

> **note** This is a tool meant to be used by the [Silverbullet-ai plug](https://github.com/justyns/silverbullet-ai) and it’s tool support.  Please see the [tools docs](https://ai.silverbullet.md/Tools/) for more information.

Fetch a URL and convert its HTML content to markdown.

## Implementation

```space-lua
local TurndownService = js.import("https://esm.sh/turndown@7.2.2?default")
local Readability = js.import("https://esm.sh/@mozilla/readability@0.6.0").Readability

-- Converts the page's main article to markdown, or the whole page when Readability finds no article.
function fetchUrlAsMarkdown(url)
  local response = net.proxyFetch(url, {
    headers = {["Accept"] = "text/html"}
  })
  if response.status < 200 or response.status >= 300 then
    return nil, "Failed to fetch URL with status: " .. tostring(response.status)
  end

  local td = js.new(TurndownService)
  td.remove({"style", "script"})
  local doc = js.new(js.window.DOMParser).parseFromString(response.body, "text/html")
  local article = js.new(Readability, doc).parse()
  if article then
    return "# " .. article.title .. "\n\n" .. td.turndown(article.content)
  end
  return td.turndown(response.body)
end

ai.tools.web_fetch = {
  description = "Fetch a URL and return its content converted to markdown.",
  parameters = {
    type = "object",
    properties = {
      url = {type = "string", description = "The URL to fetch."}
    },
    required = {"url"}
  },
  handler = function(args)
    return fetchUrlAsMarkdown(args.url)
  end
}
```
