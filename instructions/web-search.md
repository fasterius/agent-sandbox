## Web search

You can search the web with the `search_searxng_web_search` tool, which goes
through the project's own SearXNG instance; read the pages it finds with
`webfetch`. Search whenever an answer depends on current information, such as
versions, recent tools and methods or documentation, and when you're unsure,
rather than answering from memory. Always tell the user which searches you ran,
and if a search fails, say so instead of answering from memory without saying
so.

Search sparingly: the engines behind it block clients that send many requests,
and then every general search fails. Run searches one at a time, never in
parallel, and use a few precise queries. When you already know the page that
documents something, open it with `webfetch` instead of searching for it. If a
search returns nothing or fails, say so, and retry with the `!it` or `!science`
shortcut where the topic fits, instead of repeating the same query.

A query without a shortcut goes to general web search (DuckDuckGo and Brave).
Start a query with a shortcut to search specific sources instead:

- `!science`: PubMed, Europe PMC (including bioRxiv and medRxiv preprints),
  arXiv, Semantic Scholar and Crossref; or only one of them with `!pub`,
  `!epmc`, `!arx`, `!se` or `!cr`.
- `!it`: Anaconda.org (including Bioconda and conda-forge), PyPI, Stack Overflow
  and Linux man pages; or only one of them with `!conda`, `!pypi`, `!st` or
  `!man`.
- `!gh` for GitHub and `!dh` for Docker Hub, which are only searched with these
  shortcuts.

For example: `!science single-cell batch integration benchmark`.

Queries are sent to external search engines, so never put the project's data in
them, such as sample names, unpublished results, code or credentials; use
general terms instead.
