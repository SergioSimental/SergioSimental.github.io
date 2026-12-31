---
title: Music Scout
order: 2
badge: "● Windows app · v1.1"
summary: >-
  A desktop app that finds music you haven't heard yet. It reads your Spotify taste,
  branches out through related artists, drops everything you already know, and checks
  that each artist is a real human act rather than an AI content farm before adding
  their best tracks to a new private playlist. It learns from what you follow, like,
  save or remove, shows which genres and artists lead to your hits, and writes a report
  explaining every pick.
highlights:
  - Scores each artist on independent evidence from MusicBrainz, Wikidata, Wikipedia, Discogs and Deezer to filter out AI-generated content farms
  - Windows installer with a guided Spotify setup, scheduled playlists, update checks, and insights and genre maps of what works for you
  - Built around Spotify's strict API limits, with caching and retries
  - 735 offline tests with pytest, including headless tests of the app window
tech: [Python, PySide6 (Qt), Spotify Web API, MusicBrainz, pytest]
links:
  - label: Download for Windows
    href: https://github.com/SergioSimental/music-discovery-agent/releases/latest
    primary: true
  - label: Source code
    href: https://github.com/SergioSimental/music-discovery-agent
media:
  kind: image
  src: /assets/media/music-scout.jpg
  alt: "Diagram of how Music Scout makes a playlist in five steps: your Spotify taste, branch out to related artists, skip what you already know, check each artist is real and not an AI farm using MusicBrainz, Wikidata, Discogs and more, then create a playlist with a report. It learns from follows, likes, saves, removals and plays."
  background: "#0E0F12"
---
