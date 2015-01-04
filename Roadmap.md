# WebTorrent v1.0.0 (Prove the vision)

## WebTorrent.tv. YouTube for public domain content

- [ ] Public domain content only
- [ ] We’ll host it to ensure it’s always available 
- [ ] Need [web seed support](https://github.com/feross/webtorrent/issues/67)
  - [ ] Torrents lacking seeders can be downloaded from http server
  - [ ] Contacted by music promoter/manager who wanted to fund development of this feature ($500-$1000 reward). Any takers?
- [ ] Better MediaSource support
  - [ ] On-the-fly MP4 repackaging to support seeking (@jhiesey)
  - [ ] Stretch goal: On-the-fly MKV repackaging (@jhiesey)
- [ ] Get mainstream tech news coverage of WebTorrent.tv!

## WebTorrent.io. Learn about WebTorrent

- [ ] Explanation of WebTorrent extensions (need to write a BEP)
- [ ] Frequently Answered Questions
- [ ] Better docs
  - [ ] Getting started tutorial
  - [ ] Short, quick video tutorials
  - [ ] “Modules We Use” page, inspired by the [dat project](https://github.com/maxogden/dat/blob/master/docs/modules.md)
- [ ] Links to sample apps
  - [ ] Instant.io
  - [ ] Whiteboard
  - [ ] We need to write more!
- [ ] Make WebTorrent stickers!

## Instant.io. Secure, anonymous, streaming file transfer

- [ ] [Redesign site to have sexy UX](https://github.com/feross/instant.io/issues/17)
- [ ] [Encryption](https://github.com/feross/instant.io/issues/15)
- [ ] [Option: host files for 24 hours](https://github.com/feross/instant.io/issues/18)
- [ ] Performance improvements
  - [ ] [Faster SHA1](https://github.com/feross/webtorrent/issues/234)
  - [ ] [Better large file handling](https://github.com/feross/instant.io/issues/3)
  - [ ] [Move SHA1 hashing to another process/worker](https://github.com/feross/webtorrent/issues/235)
- [ ] Get mainstream tech news coverage of Instant.io!

# v2.0.0 (Let’s take this mainstream)

## WebTorrent.app

- [ ] Desktop client for Mac, Windows, Linux, Firefox OS, Android, Chrome OS
- [ ] Fast, lightweight
- [ ] Instant streaming video
- [ ] WebRTC support (hybrid client)
- [ ] RSS feed support for recurring/updating content
- [ ] Need to squash all memory leaks & performance issues to make this into a robust client that can handle seeding 50+ torrents at a time.
- [ ] Need to fix [FSStorage bug](https://github.com/feross/webtorrent/issues/154) where streaming sometimes freezes.

## Pull requests to other projects

- [ ] Send PR to libtorrent to add WebTorrent support
- [ ] Stretch goal: Send PR to libtransmission/vuze to add support 

## WebRTC DHT
- [ ] Explore the feasibility of building a WebRTC DHT that will scale (and reduce the load on the WebTorrent tracker)

