# bevy-tracing-demo

Demo project exploring async tracing in a [Bevy 0.19](https://bevy.org/news/bevy-0-19/) app.

Buttons in the UI trigger different types of work — async tasks, Rayon parallel jobs, and threads — each instrumented with [`tracing`](https://docs.rs/tracing) spans. Observe the results live in **tokio-console** or as a timeline in the **Chrome / Perfetto** trace viewer.

## What's demonstrated

- Bevy 0.19 UI with Observer-based button interactions
- `tokio::spawn` async tasks visible in [tokio-console](https://github.com/tokio-rs/console)
- CPU-parallel work via [Rayon](https://docs.rs/rayon) bridged through `spawn_blocking`
- `std::thread` named workers
- Trace export to Chrome JSON format via [`tracing-chrome`](https://docs.rs/tracing-chrome)

## Run

```bash
# tokio-console requires unstable tokio APIs
RUSTFLAGS="--cfg tokio_unstable" cargo run

# in a separate terminal
tokio-console
```

For Chrome traces, open `trace.json` in [ui.perfetto.dev](https://ui.perfetto.dev) after the app exits.

## Brainstorm vault

See [`bevy-tracing-demo-workspace/`](./bevy-tracing-demo-workspace/) for the Obsidian vault with architecture diagrams, async concept notes, and demo walkthroughs.
