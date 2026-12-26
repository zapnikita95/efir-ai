# Efir AI — evidence-grounded multilingual speech

**An AI radio companion and a speech-engineering case study by Nikita Zaporozhets.**

Efir turns the track currently playing into a short spoken interlude: identify the recording, retrieve evidence about it, choose a narrator, produce and validate a script, prepare multilingual pronunciation, and synthesize speech. I designed and iterated the retrieval, prompting, quality gates and speech preparation workflow.

**[Open the interactive case study and play the audio](https://zapnikita95.github.io/efir-ai/)** · [English audio gallery](https://zapnikita95.github.io/efir-ai/#listen)

![English voice gallery with real audio players](images/english-voice-gallery.png)

## Listen to six English voices

The six clips below are real archived ElevenLabs outputs from the project’s English website demo. Each clip was independently checked against its saved transcript with offline ASR. They use the same track, *Thriller*, so the listener can compare narrative roles and delivery directly. The original audio bytes are retained.

| Persona | Voice preset | Duration | Play |
| --- | --- | ---: | --- |
| Radio host | charlie | 23.3 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-radio_host-archive) · [MP3](audio/archive-en-radio_host.mp3) |
| Genre expert | josh | 12.4 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-archive) · [MP3](audio/archive-en-expert.mp3) |
| Backstage insider | emily | 19.0 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-backstage-archive) · [MP3](audio/archive-en-backstage.mp3) |
| Voice of the era | bella | 14.2 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-contemporary-archive) · [MP3](audio/archive-en-contemporary.mp3) |
| Superfan | matilda | 12.1 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-fan-archive) · [MP3](audio/archive-en-fan.mp3) |
| Night DJ | antoni | 10.8 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#en-night_dj-archive) · [MP3](audio/archive-en-night_dj.mp3) |

<details><summary>Read the exact English audio transcripts</summary>

**Radio host — charlie**

> Listen… Thriller is the only music video in the US National Film Registry — preserved as cultural heritage alongside feature films. Michael Jackson made it when videos were still rewriting the rules — not just a track, a fourteen-minute movie. MTV mostly played rock… but Thriller? They aired it in full. Volume up — this is the one that hijacked the airwaves!

**Genre expert — josh**

> Unique fact: Thriller is the only music video in the US National Film Registry — preserved as cultural heritage alongside feature films. A pop-horror benchmark of the eighties.

**Backstage insider — emily**

> Just between us. Michael Jackson poured half a million dollars of his own money into the Thriller shoot — producers rolled their eyes, then album sales jumped sevenfold after the premiere. Vincent Price laid down the narration in a single day — without that voice the video would be a different beast. People rarely say this out loud.

**Voice of the era — bella**

> I remember those years. Michael Jackson put half a million into the Thriller video — after the premiere album sales jumped sevenfold. We watched the fourteen-minute clip on MTV in full, then bought VHS tapes to replay it at home.

**Superfan — matilda**

> I love this moment! Thriller is the only music video in the US National Film Registry — preserved as cultural heritage alongside feature films. I know every second of this video by heart!

**Night DJ — antoni**

> Good night… Quick fact: Thriller is the only music video in the US National Film Registry — preserved as cultural heritage alongside feature films. Stay on our frequency till morning.

</details>

### Russian comparison

| Track | Persona | Duration | Play |
| --- | --- | ---: | --- |
| The Police / Sting — Every Breath You Take | Genre expert | 19.9 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#ru-archive) · [WAV](audio/archive-ru-expert.wav) |
| Michael Jackson — Thriller | Night DJ | 39.4 s | [▶ Listen](https://zapnikita95.github.io/efir-ai/#ru-nightdj-archive) · [WAV](audio/archive-ru-nightdj.wav) |

Historical narration is shown as original output, including claims and phrasing that would require a fresh editorial review before reuse. The [Library of Congress](https://www.loc.gov/item/prn-09-250/2009-selections-to-the-national-film-registry-announced/2009-12-30/) confirms the 2009 *Thriller* registry selection.

## The production pipeline

```mermaid
flowchart LR
    A[Track metadata] --> B[Fact retrieval]
    B --> C[Evidence selection]
    C --> D[Persona + language prompt]
    D --> E[Script generation]
    E --> F{Quality gate}
    F -->|Revise| E
    F -->|Accept| G[Pronunciation & language segments]
    G --> H[ElevenLabs TTS]
    H --> I[Audio playback]
```

- The backend can use a curated fact bank, MusicBrainz, Wikipedia and web discovery; sparse tracks can trigger Discogs, artist-focused discovery and deeper searches.
- A relevant, traceable fact is selected before writing. The persona controls tone, pacing and structure.
- The editorial gate checks hook, language, factual grounding, length, repeated and unsupported claims.
- Speech preparation keeps display text separate from the actual provider transcript; it normalizes names, stress and language boundaries.
- Russian and English have separate prompt flows. Voice choice and tuning use the narrator role and gender.

![Worked case showing source evidence and editorial checks](images/worked-case.png)

## Worked examples with actual validation traces

Three source-backed scripts were replayed through the existing source modules. The deliberately defective input starts with a title/artist header; the actual validator rejects it. The revised versions pass the final delivery gate.

### Queen — Bohemian Rhapsody (EN)

**Persona:** Radio host · **Voice:** charlie · **Target:** 30 seconds · **Final:** 63 words

**Evidence routing:** catalogue membership `true`; empty fact bundle `major`; grounded bundle `major`.

Sources: [Source 1](https://www.soundonsound.com/people/roy-thomas-baker-gary-langan-making-queens-bohemian-rhapsody), [Source 2](https://www.queenonline.com/features/queen-in-the-welsh-marches-fan-feature-by-nathan-hodges).

**Actual rejection:**

```text
hook is Title—Artist header — open with a curiosity hook, put the name in the body
```

**Accepted script:**

> Imagine leaving just thirty seconds of tape for the opera section. Producer Roy Thomas Baker recalled that when Queen recorded Bohemian Rhapsody, Freddie Mercury kept adding vocal parts. Baker had to splice more tape into the reel. To save track space, the group recorded the backing vocals before the lead and bounced harmonies together. That small gap became a much more ambitious section.

Speech prep resolved `eleven_multilingual_v2`, 1 segment(s), speed 1, stability 0.45. [See full evidence, prompt excerpt and speech segments](https://zapnikita95.github.io/efir-ai/#queen-en).

### Queen — Bohemian Rhapsody (RU)

**Persona:** Radio host · **Voice:** charlie · **Target:** 30 seconds · **Final:** 64 words

**Evidence routing:** catalogue membership `true`; empty fact bundle `major`; grounded bundle `major`.

Sources: [Source 1](https://www.soundonsound.com/people/roy-thomas-baker-gary-langan-making-queens-bohemian-rhapsody), [Source 2](https://www.queenonline.com/features/queen-in-the-welsh-marches-fan-feature-by-nathan-hodges).

**Actual rejection:**

```text
hook is Title—Artist header — open with a curiosity hook, put the name in the body
```

**Accepted script:**

> Представьте: для оперной части оставили всего тридцать секунд плёнки. Продюсер Рой Томас Бейкер вспоминал, что во время записи Bohemian Rhapsody этот запас постоянно приходилось увеличивать. Фредди Меркьюри добавлял вокальные партии, а инженеры склеивали новые отрезки плёнки. Чтобы освободить дорожки, они сделали бэк-вокал раньше основного голоса и объединяли гармонии. Так Queen собирали оперную часть по слоям, пока она не выросла далеко за пределы первоначального плана.

Speech prep resolved `eleven_multilingual_v2`, 5 segment(s), speed 1, stability 0.45. [See full evidence, prompt excerpt and speech segments](https://zapnikita95.github.io/efir-ai/#queen-ru).

### Girlpool — What Chaos Is Imaginary (EN)

**Persona:** Genre expert · **Voice:** matilda · **Target:** 30 seconds · **Final:** 60 words

**Evidence routing:** catalogue membership `false`; empty fact bundle `indie`; grounded bundle `major`.

Sources: [Source 1](https://www.anti.com/press/girlpool-share-title-track-from-upcoming-album-what-chaos-is-imaginary/), [Source 2](https://www.kexp.org/podcasts/song-of-the-day/2019/3/5/girlpool-what-chaos-imaginary/), [Source 3](https://girlpoool.bandcamp.com/album/what-chaos-is-imaginary?t=10).

**Actual rejection:**

```text
hook is Title—Artist header — open with a curiosity hook, put the name in the body
```

**Accepted script:**

> The opening is almost bare, but listen for how much the arrangement grows. Girlpool's What Chaos Is Imaginary begins with a simple synth progression, and the strings arrive later. The album credits name Sammy Weissberg as the string arranger and list two violinists, a viola player and a cellist. Harmony Tividad sings the lead vocal throughout that change in scale.

Speech prep resolved `eleven_multilingual_v2`, 1 segment(s), speed 1, stability 0.62. [See full evidence, prompt excerpt and speech segments](https://zapnikita95.github.io/efir-ai/#girlpool-en).

## Engineering highlights

- Low-evidence routing: Girlpool is absent from the known-artist catalogue; its empty fact bundle is classified as `indie`, then becomes `major` once an anchored track fact exists. This is an evidence-coverage signal.
- The Russian Queen replay separates artist and title into English speech segments, preserves the Russian wording and adds stress marks where needed.
- The English Girlpool replay keeps the original display spelling while the TTS pronunciation layer produces `Girl Pool`.
- Actual first outgoing provider requests were captured with network disabled, and altered text, model and settings were rejected in the replay. The Russian invalid-calendar control was blocked before provider contact.

## Delivery and reproducibility

The new Queen and Girlpool scripts and speech plans are validated. Fresh synthesis was held at subscription preflight (HTTP 302), before a billable request. The eight playable recordings are verified historical ElevenLabs files; the linked interactive page labels the evidence scope explicitly.

[Explore the full case study, including source evidence, exact prompt excerpts, before/after drafts, and audio players](https://zapnikita95.github.io/efir-ai/).

This repository contains the public case study and demo audio. The application source and operational credentials remain in the private project.
