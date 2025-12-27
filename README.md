# Rust Claude Skills

This is a collection of markdown files that enhance Claude Code's ability to work with various Rust libraries and idioms.

Claude Code Opus 4.5 is *incredible* at writing Rust, however it tends to be behind on its knowledge of various libraries. This repository contains a few guides that make it much better at practical Rust development.

- [objc2 guide](./OBJC2_GUIDE.md)
- [dioxus guide](./DIOXUS_GUIDE.md)
- ... more to come!

## How these were built

These guides were built by letting claude code recursively improve itself by letting subagents implement a complex feature and queuing them for my review. I gave it feedback on its code, claude judged the outputs, and then distilled improvements to its own guide.

Ultimately, I plan to automate this, add a formal eval system, and ship several guides for top Rust crates (tokio, futures, axum, dioxus, etc)

## What Claude is good at

Claude seems to be good at writing practical Rust (borrow checking, threading, async, etc) provided it has an accurate view of the world. Practically, it does seem to generate bad code frequently if it's working in domains (libraries, frameworks) that change frequently or work unusually.

Claude is really good when you give it an AGENTS.md (or equivalent) file that coaches it on how to use a specific library. If you're operating within a single framework (like Dioxus), it gets *really good*. You should structure your apps in a way that's easy for claude to navigate; generally, in a easy-to-traverse tree structure.

## What's Next?

Claude Code 2.0.76 has LSP support, but due to a bug in its implementation, it seems inoperable.

https://github.com/anthropics/claude-code/issues/14803#issuecomment-3690488192

However, even with LSP support, Claude isn't great at entering large Rust projects without some priming knowledge. This needs to be manually maintained or you need to add tedious amounts of hook integration
