# Efir AI

When a track changes in the music player, Efir tells a short story about that recording. I worked on finding reliable facts, writing prompts for the presenters, checking the scripts and preparing names for speech synthesis.

**[Listen to the recordings and see the entire process](https://zapnikita95.github.io/efir-ai/)**

## English voices

The six recordings use ElevenLabs (a speech synthesis service) and tell different stories about Michael Jackson’s *Thriller*.

| Presenter | Voice | Duration | Audio |
| --- | --- | ---: | --- |
| Radio host | Charlie | 23.3 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-radio_host-archive) · [MP3](audio/archive-en-radio_host.mp3) |
| Music expert | Josh | 12.4 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-archive) · [MP3](audio/archive-en-expert.mp3) |
| Backstage insider | Emily | 19.0 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-backstage-archive) · [MP3](audio/archive-en-backstage.mp3) |
| Voice of the era | Bella | 14.2 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-contemporary-archive) · [MP3](audio/archive-en-contemporary.mp3) |
| Superfan | Matilda | 12.1 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-fan-archive) · [MP3](audio/archive-en-fan.mp3) |
| Late-night host | Antoni | 10.8 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-night_dj-archive) · [MP3](audio/archive-en-night_dj.mp3) |

![English presenter audio players](images/english-voice-gallery.png)

## How the app produces a story

1. **Identify the song.** The music player supplies the artist, title and narration language.
2. **Find a fact.** Resolve the recording with MusicBrainz (an open catalogue of music recordings) and search music publications, interviews and catalogues. If the artist is unfamiliar and there are few results, expand the search.
3. **Write the script.** Give the language model the selected fact, presenter role, language and time limit.
4. **Check the script.** The program checks its relationship to the source, language, length and opening. An example that fails the checks is revised before delivery.
5. **Prepare and synthesize speech.** Prepare the pronunciation of artist names and song titles, then send the script to ElevenLabs.

## Two songs, two scripts

### Queen — Bohemian Rhapsody

Queen is in the internal catalogue of known artists. For these artists, the program requires a story about the song itself. I used an [interview with producer Roy Thomas Baker](https://www.soundonsound.com/people/roy-thomas-baker-gary-langan-making-queens-bohemian-rhapsody) and the [QueenOnline studio account](https://www.queenonline.com/features/queen-in-the-welsh-marches-fan-feature-by-nathan-hodges). Both describe how the team left only thirty seconds of tape for the opera section and then extended it as new vocal phrases were added.

The presenter opens with the thirty-second tape allowance. In a control draft I added a title-and-artist header; the actual validator rejected it. The revised version begins directly with the recording story.

> Imagine leaving just thirty seconds of tape for the opera section. Producer Roy Thomas Baker recalled that when Queen recorded Bohemian Rhapsody, Freddie Mercury kept adding vocal parts. Baker had to splice more tape into the reel. To save track space, the group recorded the backing vocals before the lead and bounced harmonies together. That small gap became a much more ambitious section.

[See the English script, prompt and pronunciation](https://zapnikita95.github.io/efir-ai/#queen-en)

### Girlpool — What Chaos Is Imaginary

Girlpool is absent from the known-artist catalogue, so the program expands its search when no facts are available. For this example I used the [label announcement](https://www.anti.com/press/girlpool-share-title-track-from-upcoming-album-what-chaos-is-imaginary/), [KEXP (music radio station)](https://www.kexp.org/podcasts/song-of-the-day/2019/3/5/girlpool-what-chaos-imaginary/) and the [official album credits](https://girlpoool.bandcamp.com/album/what-chaos-is-imaginary?t=10). The sources describe the synth opening, the later arrival of strings and the people who arranged and played them.

The expert points out the moment the strings enter.

> The opening is almost bare, but listen for how much the arrangement grows. Girlpool's What Chaos Is Imaginary begins with a simple synth progression, and the strings arrive later. The album credits name Sammy Weissberg as the string arranger and list two violinists, a viola player and a cellist. Harmony Tividad sings the lead vocal throughout that change in scale.

The displayed name remains Girlpool. For the Matilda voice, the pronunciation layer prepares Girl Pool.

[See the complete Girlpool example](https://zapnikita95.github.io/efir-ai/#girlpool-en)

## Try the interactive case

[Open the case study](https://zapnikita95.github.io/efir-ai/) to view the facts, sample prompts, before/after scripts and speech preparation. The six English recordings were made during development; the two scripts below the recordings have passed the checks and are awaiting synthesis.
