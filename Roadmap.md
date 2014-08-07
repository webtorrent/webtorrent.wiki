## Week of Aug 4
- [ ] Fix bittorrent-client stuttering
- [ ] First webtorrent.js use-case: secure file transfer ([instant.io](https://github.com/feross/instant.io))
  - [X] [simple-peer](https://github.com/feross/simple-peer) improvements
    - [X] webrtc send binary data
    - [X] webrtc data channel as a stream
    - [X] tests
  - [X] create .torrent when dragging file -> generate magnet uri
  - [ ] central tracker server to intro peers ([webtorrent-tracker](https://github.com/feross/webtorrent-tracker))
  - [ ] simple webtorrent.js prototype
  - [ ] display pdf, image, audio files
  - [ ] stream webm/mp4 video into video tag

## Week of Aug 11
- [ ] Implement simple webrtc dht
- [ ] Refactor and cleanup bittorrent-client storage code
- [ ] Integrate webtorrent.js into webtorrent node module

## Week of Aug 18
- [ ] Improve webrtc dht
- [ ] This is the week where all the pieces are finally in place
- [ ] Rename modules
  - [ ] webtorrent (will bundle torrent and webtorrent.js)
  - [ ] bittorrent-client -> torrent
- [ ] Polish webtorrent.js API, working solidly with the node client