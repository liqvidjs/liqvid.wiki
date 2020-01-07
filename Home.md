Welcome to the ractive-player wiki!

## Getting Started

TODO: link minimal working example

## Phases of development

In my experience, the process of creating a ractive can be divided into three phases. This does not include the creative phase of deciding *what* you want to say, which is usually the hardest part.

1. [Authoring](/ysulyma/ractive-player/wiki/Authoring) This is when you write HTML/CSS/Javascript for your ractive.

2. [Recording](/ysulyma/ractive-player/wiki/Recording) This is when you record audio and other interactions.

3. [Mastering](/ractive-player/wiki/Mastering) This is for the finishing touches on a video, ensuring cross-platform compatibility, etc.

The above links provide practical advice on the issues that arise in each phase.

## Classes and Concepts

### Playback

This is the most important class. Effectively, this mimics an audio/video element that can be played and rewinded, has volume controls, a playback rate, etc. It thus imitates the [HTMLMediaElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/) interface to a certain extent, although it does not fully implement that interface.

Times are generally represented as numbers representing milliseconds since the beginning of playback. They can also be specified as strings like "7:35" or "7:35.66". Currently, there is no distinction between time points and time durations.

**Warning: the HTMLMediaElement interface usually represents times in *seconds*.**

### Script

A `Script` augments a `Playback` by distinguishing specific timepoints, which we call **markers** (*cue* would also be appropriate, but that conflicts with WebVTT Cues).

#### Markers

A **marker** is a triple `[name: string, start: number, end: number]`, where `start` and `end` are times in the sense of the previous section. However, when creating a `Script` a marker may be specified as a pair `[name: string, duration: number]`.

### Player

A `Player` provides a GUI interface for playing ractives, resembling a traditional web video player.

#### Showing/Hiding

If an element has the `data-from-first="first"` attribute, it will be visible only when the current marker is equal to or comes after the marker whose name is `"first"`. If an element further has the `data-from-last="last"` attribute, it will be visible only when the current marker comes strictly before the marker whose name is `"last"`. If an element has the `data-during="prefix"` attribute, it will be visible only when the current marker's name begins with `"prefix"`. There are helper functions for this in `Utils.authoring`.

Internally, elements are hidden by setting `opacity:0; pointer-events: none;`, and shown by removing these attributes. The reason for using these styles instead of `visibility: hidden;` is that an invisible element can have visible children with the latter approach, whereas our approach allows us to hide an element without recursing into its children. This operates outside of React rendering.

It may seem strange to render everything at the beginning and then selectively show/hide it, rather than rendering selectively based on the current time. My own use case for this library uses a lot of MathJax, which takes a few seconds to render, so selective rendering would disrupt the viewing experience. If you don't have any content with long repaints, selective rendering will probably work fine.

#### Styling
This can be styled to a certain extent with the following CSS variables:
```CSS
/* default values */
.ractive-player {
  --rp-controls-height: 44px;
  --rp-elapsed-color: #AF1866;
  --rp-scrubber-color: #AF1866;
  --rp-scrub-height: 6px;
}

/* these ones control the aspect ratio --- default is 8/5 */
@media (min-aspect-ratio: 8/5) {
  :root {
    font-size: 2vh;
  }

  .ractive-player {
    --rp-height: 100vh;
    --rp-width: 160vh;
  }

  .rp-canvas {
    margin: 0 auto;
  }
}

@media (max-aspect-ratio: 8/5) {
  :root {
    font-size: 1.25vw;
  }

  .ractive-player {
    --rp-height: 62.5vw;
    --rp-width: 100vw;
  }
  .rp-canvas {
    top: calc((100% - 62.5vw) / 2);
  }
}
```

It is important that `Playback` and `Script` do not depend on React, and could be used without `Player` (for example, you could use this library to make an interactive audio player). Eventually we will be more agnostic about templating systems, so that e.g. Vue or Custom Elements could be used instead of (or in conjunction with) React.

### ReplayData

This is a common pattern in RP elements replaying something recorded by the author (cursor movements, typing, etc.). It is not part of the JavaScript code, but is exported from the TypeScript.
```typescript
type ReplayData<K> = [number, K][];
```
The numbers represent durations in milliseconds. Thus, a piece of `ReplayData` is usually paired with a `start` attribute for replaying, but `ReplayData` itself does not involve absolute times, so it can be moved around easily.

<!--
## History

Knowing the history of this project may help to understand some of the design decisions. The idea of a medium synthesizing---and dissolving the difference between--video and interactive text, as well as the word *ractive*, came from reading Neal Stephenson's [The Diamond Age](https://en.wikipedia.org/wiki/The_Diamond_Age) in 2012/2013. (Though the ractives in The Diamond Age are much more powerful than this module is.)

At the time, I tried to build something like this using a lot of XML and XSLT, and later Custom Elements (React didn't exist yet, plus I used to really Believe in XML). The basic model was to record an ordinary video, then add Javascript events to fire at specific timepoints and control the video.
-->