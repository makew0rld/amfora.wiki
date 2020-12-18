*(2020-12-18: This page is a work-in-progress, but will be completed soon!)*

Amfora's subscriptions feature allows you to "subscribe" to different feeds and pages, and see when they update on the `about:subscriptions` page. For example, many gemlogs have an [Atom](https://en.wikipedia.org/wiki/Atom_(Web_standard)) feed. With this feature, you can subscribe to that feed, and be aware of the latest posts.

If you've ever used [CAPCOM](gemini://gemini.circumlunar.space/capcom/) or [Spacewalk](gemini://rawtext.club/~sloum/spacewalk.gmi), this is very similar, but instead it runs on your client!

## Types of Subscription

There are two types of things to subscribe to: feeds, and pages.

### Feeds

[Feeds](https://en.wikipedia.org/wiki/Web_feed) are documents for computers to consume, that provide a list of "entries": posts, updates, whatever. When you subscribe to a feed, Amfora will download, save, and parse it, and then display the entries on the Subscriptions page. It will periodically check for updates and add them, while Amfora is open.

Amfora can work with [Atom](https://en.wikipedia.org/wiki/Atom_(Web_standard)), [RSS](https://en.wikipedia.org/wiki/RSS), and [JSON Feed](https://jsonfeed.org/) files. If you're an author and you want to set up a feed, I'd recommend an Atom feed as it's simple, modern, and widely accepted. You can use [gemfeed](https://tildegit.org/solderpunk/gemfeed) create one.

### Pages

Page subscription allows you to watch a gemtext or plain text page for updates. When you subscribe to the page, Amfora creates and saves an ID (a SHA-256 hash) for its content, and it will periodically check (when Amfora is open) for updates, checking if the ID has changed. When the page changes, it will show up as an entry on the Subscriptions page.

It might not always be obvious what's changed. It could be anything from a single character that was added, to the entire page changing.

### Which is better?

todo

## How to subscribe

todo

## Managing Subscriptions

todo

## A note on "Gemini Feeds"

todo

## Technical Details

The subscriptions data is all stored in `subscriptions.json`. On *nix systems this is usually in `~/.local/share/amfora/`, and on Windows it's in `%APPDATA%\amfora\`.

GitHub Issues: [#61](https://github.com/makeworld-the-better-one/amfora/issues/61), [#144](https://github.com/makeworld-the-better-one/amfora/issues/144)