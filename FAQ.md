## Why does browser downloading not work?

It does work! But you can't just paste in any random magnet uri or .torrent file. Is the torrent being seeded by a webrtc-capable client, i.e. [webtorrent-hybrid](https://github.com/feross/webtorrent-hybrid) or [instant.io](https://instant.io/)?

In the browser, WebTorrent can only download torrents that are explicitly seeded to web peers via a WebTorrent capable client. Desktop torrent clients need to support WebRTC to peer with web browsers.