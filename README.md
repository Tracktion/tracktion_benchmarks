# Tracktion Benchmarks

Performance history of the [tracktion_engine](https://github.com/Tracktion/tracktion_engine) benchmark suite.

**View the benchmarks at: https://tracktion.github.io/tracktion_benchmarks**

## Using the page

1. **Pick benchmarks** in the sidebar. Search by name or description, or filter by category.
   Benchmarks with several variants (e.g. "RackMixBus: building") are grouped and can be expanded;
   ticking a group selects all of its variants.
2. **Add** them as charts, or **Replace** the current unlocked charts with them.
3. **Set the scope** under *Scope & display*: platform, branch and date range. The default is the
   `develop` branch over the last 3 months. The scope applies to every unlocked chart.
4. **Lock** a chart to keep its current scope while you change the scope for the others,
   e.g. to compare a feature branch against `develop`.

Display options:

- **Total duration / Per iteration** - the value plotted.
- **Min-max band** and **Variance** - extra detail around each point.
- **Align time axes** - unlocked charts share the same time range.
- **Same Y scale** - every chart uses the same value range so they can be compared directly.
- **Start at zero** - the value axis starts at zero instead of fitting the data.
- **Stacked / Grid 2 / Grid 3** - one full-width chart per row, or a grid.

The whole setup (charts, locks, scope and display options) is stored in the URL. Use **Copy link**
to bookmark or share it.

## How it works

- The page is a single static file, [`index.html`](index.html), served by GitHub Pages from `master`.
  It uses [Chart.js](https://www.chartjs.org) from a CDN and has no build step.
- Results come from the benchmark API at `https://appstats.tracktion.com/benchmarkapi.php`.
- tracktion_engine's CI runs the [benchmarks](https://github.com/Tracktion/tracktion_engine/tree/develop/examples/Benchmarks)
  and publishes the results to the API. If publishing fails, the CI run shows a warning.
- The API and its database scripts live in a separate private repository because they contain
  server credentials. `benchmarkapi*.php` is ignored here so it can't be committed by accident.

## Developing

Serve the folder locally and open the page:

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000. The page talks to the live API, so it shows real data.
