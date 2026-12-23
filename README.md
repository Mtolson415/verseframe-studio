# VerseFrame Studio

**Architecture study · Implementation paused**

[Requirements](#agreed-requirements) · [Planning documents](#planning-documents) · [Learning guides](#learning-guides-and-reusable-components)

Host validation is the next milestone. The application, model execution, Docker image and media export remain unverified.

VerseFrame Studio is designed to turn authorized source videos into reviewed karaoke videos. It preserves the original picture, separates singing from accompaniment, gathers and transcribes English lyrics, aligns them to the recording, and renders configurable timing cues. It is designed for general use.

## Agreed requirements

- Quality takes priority over processing speed; preparation happens ahead of playback.
- Local model inference; AMD gfx1151 is an unverified compatibility target. Memory requirements must be measured for selected models.
- Ubuntu Linux reference host. Exact distribution, kernel, driver and runtime combinations require validation before support is claimed.
- Docker Compose application with a local web UI, bound to loopback on the local host.
- English lyrics; solo, choir, children, and mixed arrangements are evaluation targets, not claims of equal accuracy.
- Selectable vocal removal and guide-vocal mixing; lead/backing separation where models support it.
- Online lyric discovery, singing transcription, manual entry, comparison, and correction. Free sources first; optional paid integrations later.
- Bottom lyric placement by default; move, resize, style, or disable the overlay.
- Line, word, syllable, entry, beat, pause, and sustained-note cues, with manual correction.
- Preserve existing lyrics, cover them, or attempt seamless replacement. Prefer seamless removal in the first working example; covering is an accepted early fallback.
- Export selectable codec/container profiles. No single codec guarantees compatibility with every player.
- Public application repository plus a private companion; models and media live outside Git.

## Planning documents

- [Architecture](docs/ARCHITECTURE.md)
- [Model and lyric evaluation](docs/MODELS_AND_LYRICS.md)
- [Roadmap and acceptance](docs/ROADMAP.md)
- [Migration handoff](HANDOFF.md)
- [Repository policy](docs/REPOSITORIES.md)
- [Research sources](docs/SOURCES.md)

The application is not runnable yet. Docker manifests and dependency pins will be added after host validation; speculative install commands are intentionally not presented as working setup instructions.

## Learning guides and reusable components

- [Documentation and options index](docs/README.md)
- [Established code, snippets, and API records](docs/REUSABLE-COMPONENTS.md)

Keep these guides current as setup, dependencies, APIs, permissions, and verified results change. Official samples remain candidates until relevant project checks pass.

## Publication maintenance — 2026-11-15

Public documentation was generalized to separate reusable project information from owner-specific operational context. Private handoffs retain necessary continuity. Review future public changes for personal identifiers, device inventory and private repository names. Earlier Git revisions are unchanged.

---

[Michael Tolson](https://github.com/Mtolson415) · [Portfolio](https://miketolson.com/)
