Amfora caches documents (aka "pages") it loads, to reduce latency: if you're navigating through history, or simply just returning to the same page again. This wiki page outlines which pages are cached and when. Note that Amfora's cache algorithm has changed for over time, this page just explains what is done for the latest release.

## What kinds of pages are cached?

- All text pages loaded over the network are cached, unless a client cert was sent with the request
- Gemini pages loaded from a proxy are cached
- `about:` pages are not cached, although sometimes they're static and in-memory anyway, like `about:version`
- `file://` pages are not cached

## Cache invalidation

- The cache is optionally limited by size and/or number of pages, as set in the [configuration file](https://github.com/makeworld-the-better-one/amfora/wiki/Configuration)
	- The pages cached first will be removed first
- It is also configurably limited by a timeout, so if the page was cached more than X seconds ago, it will be kept in memory but never used again
	- This out-of-date page being kept in memory will be replaced if an up-to-date version of the page is cached
	- It could also be removed due to size or number of pages limits