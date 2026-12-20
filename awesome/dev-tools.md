# Awesome Dev Tools

## Design

- [Phosphor](https://www.joshuastevens.net/phosphor/) — Free tool by Joshua Stevens for making accessible color palettes (sequential, diverging, qualitative, bivariate) built around lightness, with exports for CSS, Python, R and GIS tools.
- [glasbey — continuous colormaps](https://glasbey.readthedocs.io/en/latest/continuous_colormaps.html) — Python library for perceptually uniform color palettes. This page shows how to fit a smooth or diverging colormap through a few seed colors, limit its lightness, chroma and hue, and export it to matplotlib or as hex colors.

## Illustration & art

- [Overflow isometric](https://www.overflow.design/isometric/) — Isometric line icons and illustrations in several styles, to copy or drag into your designs. Also offered as a Figma plugin and an MCP server. Some drawings are free; Pro is paid.
- [ascii.rest](https://ascii.rest/) · [GitHub](https://github.com/bas3line/ascii) — Animated ASCII art for web pages (scenes, loaders, charts, type, shapes) with no dependencies. Use it with a script tag, a React or Astro component, a TypeScript `mount()` call, or `npx ascii.rest` in a terminal. Free (MIT).
- [Pixel Play](https://feralui.dev/pixel-play) — Playground on Sarthak Navalekar's FeralUI for pixel-art trees with real skeletons: shake a tree, drag a branch, or send a breeze or a storm through and watch the leaves fall. The trees come from [Pixel Play: Animated Trees](https://solutionb2u.itch.io/pixel-play-animated-trees), a paid sprite pack on itch.io ($7.99 or more) tagged for Unity, Godot and GameMaker.

## Avatars

- [open-bot-avatar](https://dominikscholz.github.io/open-bot-avatar/) · [GitHub](https://github.com/DominikScholz/open-bot-avatar) — Animated avatars for agents. You describe an avatar in JSON (one SVG shape plus eye positions), and the renderer draws it with states such as thinking, working and done. Renders to canvas, static SVG or CSS 3D, and has no dependencies. Comes with a web editor and a skill for making avatars with a chat model. Install with `pnpm add open-bot-avatar`. Free (MIT).
- [bloub](https://bloub.vercel.app) · [GitHub](https://github.com/jeremy-prt/bloub) — SVG copy of the x.ai bot avatar: one shape that morphs through 14 states, with eyes that move on their own and no animation library. A Vue 3 app to customise it and animate it on a timeline, then export SVG, PNG, GIF or MP4. Run it from source; there is no npm package. Code is MIT, but the licence does not cover the copied x.ai design.
- [meowsora/bloub](https://bloub.meowsora.com/) · [GitHub](https://github.com/meowsora/bloub) — React library of animated SVG avatars for chat assistants, in a flat style (`BloubBot`) and a soft plush style (`PlushBot`). A `state` prop makes an avatar wink, turn into pulsing dots while it thinks, or show a badge for a new message; `follow` tracks the pointer. 14 shapes, 12 colours, 16 expressions and six plush characters, with TypeScript types and React Server Component support. Needs React 19. Install with `npm install @meowsora/bloub`. Code is MIT; it adapts the animation data and plush artwork of Bloub v0.7.0 by Jérémy Perret, a later version of bloub above, so the look traces back to the x.ai bot avatar.
- [bot-avatar](https://bot-avatar.com/) · [GitHub](https://github.com/Jaciezyt/bot-avatar) — Re-creation of the head-turning bot avatar in the Grok / X chat list. A `<bot-avatar>` web component (WebGL) turns one flat, front-facing character drawing into a fake-3D head whose eyes and head follow the cursor, with actions such as `play('nod')` and held expressions. The [maker](https://bot-avatar.com/#/maker) turns two pictures an image model draws of your character into a `.json` avatar pack, all in the browser. Install with `pnpm add @bot-avatar/core`, or `@bot-avatar/vue` or `@bot-avatar/react` for the wrappers. Code is MIT; the demo characters are for non-commercial use only.
- [BoopFace](https://boopface.com/) · [GitHub](https://github.com/CX-ArtLab/BoopFace) — Robot avatar web component for AI bots and agents, in SVG and plain JavaScript with no dependencies (about 66 KB for the lite build). It has 40+ expressions such as thinking, typing, success and sleep, eyes that follow the pointer, and a flat or 3D head with 22 head shapes and 268 skins. Events from AG-UI, OpenAI, Anthropic or Vercel AI SDK streams drive the expressions, voice conversations included. The [demo](https://boopface.com/demo/?lang=en) exports the avatar as PNG or JPG. An experimental build runs on ESP32, STM32 and Raspberry Pi Pico screens. Install with `npm install boopface`. Code is MIT; the BoopFace character is CX ArtLab's own design.

## UI components

- [Componentry — Annotated Text](https://componentry.dev/docs/components/annotated-text) — A shadcn-style React component that draws hand-drawn marks (circle, underline, highlighter, box) around inline text and animates them in when they scroll into view. Install with `pnpm dlx shadcn@latest add @componentry/annotated-text`.
- [Rough Notation](https://roughnotation.com/) · [GitHub](https://github.com/rough-stuff/rough-notation) — Small JavaScript library that animates hand-drawn marks on a page: underline, box, circle, highlight, strike-through, crossed-off and bracket. Free (MIT).
- [mdxcn](https://www.mdxcn.dev/) · [GitHub](https://github.com/shadcn-labs/mdxcn) — Graphs and diagrams drawn in text, for people and agents to put in writing. In MDX they render as React components; in READMEs and PRs you paste them as ASCII blocks. Install with `pnpm dlx shadcn@latest add https://mdxcn.dev/r/all.json`.
- [Driver.js](https://driverjs.com/) · [GitHub](https://github.com/kamranahmedse/driver.js) — Small, dependency-free JavaScript library for product tours, step-by-step guides and highlighting elements on a page. Free (MIT).
- [Bencho](https://bencho.dev/) — Library of React components and micro-interactions (confetti, dock, toast stack and more) that you copy into your project. Some blocks are free; the rest need a paid Pro plan.

## Agent UI

- [A2UI](https://a2ui.org/) · [GitHub](https://github.com/a2ui-project/a2ui) — Open protocol that lets an agent answer with a native interface instead of text. The agent streams declarative JSON (never code) built only from the components you register in a catalog. A renderer in your app draws it, binds its data and sends taps back to the agent as actions. Renderers for React (`@a2ui/react`), Angular, Lit, Flutter, SwiftUI and Jetpack Compose, plus community ones for Vue and Svelte; the agent SDK is in Python. Install the agent skills with `npx skills add a2ui-project/a2ui`. Free (Apache 2.0).
- [OpenUI](https://www.openui.com/) · [GitHub](https://github.com/thesysdev/openui) — Thesys's open standard for generative UI. The model writes OpenUI Lang, a compact streaming language (one component per line, not JSON), using only components from your own library, and a `<Renderer />` draws the interface as it streams. Works with React, Vue, Svelte and Angular, with OpenAI, Anthropic, Gemini, Ollama and other providers, and with agent frameworks such as the Vercel AI SDK and LangGraph. Start a new app with `npx @openuidev/cli@latest create`, or add it to a project with `npx @openuidev/cli@latest setup-agent`. Free (MIT); Thesys also runs OpenUI Cloud, a hosted gateway to many model providers. Not the same project as wandb/openui.
- [UI SDK](https://ui-sdk.dev/) · [GitHub](https://github.com/vercel-labs/ui) — From Vercel Labs: 50+ UI behaviors (popups, selection, typeahead, roving focus, drag to reorder, virtual lists) that your coding agent puts together into accessible components, such as a select, combobox or date picker, in place of a finished component. Also comes with ready-made components. Works in React, Vue, Svelte, Solid, Web Components and Angular; for React, install `@ui-sdk/react` and `@ui-sdk/core` (needs React 19). Install the agent skill with `npx skills@latest add vercel-labs/ui --skill ui-sdk`. In beta. Free (Apache 2.0).

## Typesetting

- [Typst](https://typst.app/) · [GitHub](https://github.com/typst/typst) — Markup-based typesetting system, a faster and simpler alternative to LaTeX, with a built-in scripting language and a package registry. Compiles documents to PDF, PNG, SVG or HTML. The compiler and CLI are free and open source (Apache 2.0); on Windows, install with `winget install --id Typst.Typst`. The collaborative web editor has a free plan and a paid Pro plan.

## Dev environment

- [mise](https://mise.jdx.dev/) · [GitHub](https://github.com/jdx/mise) — One tool for a project's dev setup: installs and switches tool versions (Node, Python, Bun, Go and more, like asdf, nvm or pyenv), sets environment variables per directory, and runs tasks. All of it is set in a `mise.toml`, as in the snippet in [agent skills](agent-skills.md#misetoml). On Windows, install with `winget install jdx.mise`. Free (MIT).

## Frameworks

- [Effect](https://effect.website/) · [GitHub](https://github.com/Effect-TS/effect) — TypeScript library for writing apps with typed errors, dependency injection, concurrency, retries and resource handling, plus a standard library (schema, streams, HTTP) built on the same model.

## Sound

- [UI SFX](https://uisfx.com/) · [GitHub](https://github.com/romainsimon/uisfx) — Hundreds of interface sound effects (success, error, click and other UI cues) in several styles. On the web, `npm install uisfx` plays them live with `ui.play('success')`; anywhere else, copy the MP3 or Ogg files. Free: code is MIT, sounds are CC0.
- [Foley](https://usefoley.dev/#playground) · [GitHub](https://github.com/eakbulut/foley) — JavaScript library of UI sound effects made live with Web Audio, so there are no audio files to ship. Install with `npm install @foleyjs/core`; React and Vue versions too. Free (MIT).
