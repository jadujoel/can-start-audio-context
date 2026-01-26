# can-start-audio-context

A tiny library to start an `AudioContext` without console warnings.

It's not always possible to start an `AudioContext` without a user gesture. This library will wait for a user gesture if necessary.

## Installation

```bash
npm install can-start-audio-context
```

```bash
yarn add can-start-audio-context
```

```bash
bun add can-start-audio-context
```

## Usage

```js
import { start } from "can-start-audio-context"

const ctx = await start(undefined, { latencyHint: "playback", sampleRate: 48_000 })
console.log(ctx.state) // "running"
```

## API

### `start(context?: AudioContext, contextOptions?: AudioContextOptions): Promise<AudioContext>`

Starts an `AudioContext`.

- `context`: An optional `AudioContext` to start. If not provided, a new one will be created.
- `contextOptions`: The options to pass to the `AudioContext` constructor.

Returns a promise that resolves with the started `AudioContext`.

## How it works

1.  It checks if the `AudioContext` is already running.
2.  If not, it checks if the browser supports `navigator.getAutoplayPolicy` and if it's set to "allowed".
3.  If not, it checks if the user has already interacted with the page using `navigator.userActivation`.
4.  If not, it creates a new `AudioContext` and checks if it's running. This can happen if the user has allowed autoplay for the site.
5.  If none of the above work, it will add event listeners for `click` and `touchend` to resume the `AudioContext` on user interaction.
6.  It also uses a `setInterval` to check if the `AudioContext` has started, for example, if the user interacts with the browser's UI to allow audio.
