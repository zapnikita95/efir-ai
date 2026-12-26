# Efir AI

A radio host that uses artificial intelligence (AI) to tell you a story about the song currently playing.

When the track changes, the app identifies the artist and title, finds an interesting fact about the recording, writes a short story in the selected presenter’s voice and reads it aloud. I worked on source selection, narrator prompts, text validation and multilingual pronunciation.

**[Listen to the recordings and see the entire process](https://zapnikita95.github.io/efir-ai/)**

## English voices

The six recordings use ElevenLabs (a speech synthesis service) and tell different stories about Michael Jackson’s *Thriller*. Choose a presenter to hear how the delivery changes.

| Presenter | Voice | Duration | Audio |
| --- | --- | ---: | --- |
| Radio host | Charlie | 23.3 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-radio_host-archive) · [MP3](audio/archive-en-radio_host.mp3) |
| Music expert | Josh | 12.4 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-archive) · [MP3](audio/archive-en-expert.mp3) |
| Backstage insider | Emily | 19.0 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-backstage-archive) · [MP3](audio/archive-en-backstage.mp3) |
| Voice of the era | Bella | 14.2 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-contemporary-archive) · [MP3](audio/archive-en-contemporary.mp3) |
| Superfan | Matilda | 12.1 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-fan-archive) · [MP3](audio/archive-en-fan.mp3) |
| Late-night host | Antoni | 10.8 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-night_dj-archive) · [MP3](audio/archive-en-night_dj.mp3) |

### Russian voices

| Recording | Presenter | Duration | Audio |
| --- | --- | ---: | --- |
| The Police / Sting — Every Breath You Take | Music expert | 19.9 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#ru-archive) |
| Michael Jackson — Thriller | Late-night host | 39.4 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#ru-nightdj-archive) |

![English presenter audio players](images/english-voice-gallery.png)

## How the app produces a story

1. **Identify the song.** The music player supplies the artist, title and narration language.
2. **Find a fact.** Resolve the recording with MusicBrainz (an open catalogue of music recordings) and search music publications, interviews and catalogues. If the artist is unfamiliar and there are few results, expand the search.
3. **Write the script.** Give the language model the selected fact, presenter role, language and time limit.
4. **Check the script.** The program checks its relationship to the source, language, length and opening. An example that fails the checks is revised before delivery.
5. **Prepare and synthesize speech.** Normalize names, add Russian stress marks and handle language changes. ElevenLabs turns the prepared text into audio.

## Two songs, three script examples

### Queen — Bohemian Rhapsody

Queen is in the internal catalogue of known artists. For these artists, the program requires a story about the song itself. I used an [interview with producer Roy Thomas Baker](https://www.soundonsound.com/people/roy-thomas-baker-gary-langan-making-queens-bohemian-rhapsody) and the [QueenOnline studio account](https://www.queenonline.com/features/queen-in-the-welsh-marches-fan-feature-by-nathan-hodges). Both describe how the team left only thirty seconds of tape for the opera section and then extended it as new vocal phrases were added.

The radio-host persona leads with that unexpected detail. In a control draft I added a title-and-artist header; the actual validator rejected it. The revised version begins directly with the recording story.

> Imagine leaving just thirty seconds of tape for the opera section. Producer Roy Thomas Baker recalled that when Queen recorded Bohemian Rhapsody, Freddie Mercury kept adding vocal parts. Baker had to splice more tape into the reel. To save track space, the group recorded the backing vocals before the lead and bounced harmonies together. That small gap became a much more ambitious section.

[See the English script, prompt and pronunciation](https://zapnikita95.github.io/efir-ai/#queen-en)

For the Russian version, the speech layer separates Queen and Bohemian Rhapsody into English pronunciation fragments and adds stress marks to the Russian portions.

[See the Russian script and its five speech segments](https://zapnikita95.github.io/efir-ai/#queen-ru)

### Girlpool — What Chaos Is Imaginary

Girlpool is absent from the known-artist catalogue, so the program expands its search when no facts are available. For this example I used the [label announcement](https://www.anti.com/press/girlpool-share-title-track-from-upcoming-album-what-chaos-is-imaginary/), [KEXP’s song feature](https://www.kexp.org/podcasts/song-of-the-day/2019/3/5/girlpool-what-chaos-imaginary/) (KEXP is a music radio station) and the [official album credits](https://girlpoool.bandcamp.com/album/what-chaos-is-imaginary?t=10). The sources describe the synth opening, the later arrival of strings and the people who arranged and played them.

The music-expert persona uses that information to explain a musical choice the listener can hear.

> The opening is almost bare, but listen for how much the arrangement grows. Girlpool's What Chaos Is Imaginary begins with a simple synth progression, and the strings arrive later. The album credits name Sammy Weissberg as the string arranger and list two violinists, a viola player and a cellist. Harmony Tividad sings the lead vocal throughout that change in scale.

The displayed name remains Girlpool. For the Matilda voice, the pronunciation layer prepares Girl Pool.

[See the complete Girlpool example](https://zapnikita95.github.io/efir-ai/#girlpool-en)

## Try the interactive case

[Open the case study](https://zapnikita95.github.io/efir-ai/) to view the facts, sample prompts, before/after scripts and speech fragments in English or Russian. The eight recordings above were generated during project development. The three new scripts have passed the text and pronunciation checks and are awaiting synthesis.
