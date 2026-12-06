<!-- Generated from the Quartermaster guide; changes here are overwritten. -->
# Indexers and downloads

## Indexers

- **Newznab and Torznab**: type the address and the API key.
- **Sites**: choose a site from the list (the site definitions of Prowlarr, updated
  each day) and fill in its settings.
- **Cloudflare**: a site behind a Cloudflare check opens in the built-in browser.
  Nothing to set up.
- **Proxies**: an HTTP or SOCKS5 proxy sends all requests of one indexer through
  another address, for example a VPN container (**Indexers → Proxies**).
- **Limits**: some private trackers allow only a number of searches or grabs a day.
  Set them on the indexer.
- **Hit-and-run**: set the seed time of the tracker on the indexer. A torrent stays
  until it seeded that long, and then goes, with its data when you chose that.
- **Tags**: an indexer or a download client with a tag works only for the movies and
  series with the same tag.

**Indexers → Statistics** shows the searches, grabs and failures of each indexer.

## Profiles

- **Quality profiles**: the qualities you want, in order, and the cutoff.
- **Custom formats**: prefer or avoid releases by name, group, language and more.
- **Release profiles**: words that a release must or must not contain.
- **Size limits** and **Delay**: the size of a quality, and how long to wait for a
  better release.

## The queue

**Activity** shows what downloads now, what waits, and what failed. A stalled torrent
goes after a while, and Quartermaster searches again.
