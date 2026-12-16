---
title: Music Scout
order: 2
badge: "● In progress"
summary: >-
  A Python agent that finds music you haven't heard yet. It reads your Spotify taste,
  branches out through related artists, drops everything you already know, and checks
  that each artist is a real human act rather than an AI content farm before adding
  their best tracks to a new private playlist. It learns from what you keep, like or
  remove, and writes a report explaining every pick.
highlights:
  - Scores each artist on independent evidence from MusicBrainz, Wikidata, Wikipedia, Discogs and Deezer to filter out AI-generated content farms
  - Built around Spotify's strict API limits, with caching, retries and about 30–60 requests per run
  - 264 offline tests with pytest
tech: [Python, Spotify Web API, MusicBrainz, pytest]
links:
  - label: Source code
    href: https://github.com/SergioSimental/music-discovery-agent
media:
  kind: image
  src: /assets/media/music-scout.jpg
  alt: "Diagram of how Music Scout makes a playlist in five steps: your Spotify taste, branch out to related artists, skip what you already know, check each artist is real and not an AI farm using MusicBrainz, Wikidata, Discogs and more, then create a playlist with a report. It learns from follows, likes, saves, removals and plays."
  background: "#0E0F12"
---
