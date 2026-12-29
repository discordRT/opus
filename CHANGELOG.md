# Changelog

All notable changes to opus are recorded here. Versions follow [Semantic Versioning](https://semver.org).

## [0.1.0] - 2026-12-29

### Added

- `OggOpusReader`, which reads an Ogg Opus file or stream and gives each Opus packet with its length in samples.
- Ogg pages and packets: checksums, packets that cross pages, resynchronization after damaged data, several streams in one file and chained streams.
- The `OpusHead` and `OpusTags` headers, with channel mapping and comments.
- Mode, bandwidth, channels, frame count and samples of an Opus packet.
- `OpusPacer`, which says when the next packet is due.
- The `inspect` example, which prints every packet of a file, and the `play` example, a discord.rt bot that plays a file in a voice channel.
- A check in every build that compares the packets with FFmpeg's on files made by libopus.

[0.1.0]: https://github.com/discordRT/opus/releases/tag/v0.1.0