# Contributing

المطور مرتضى / Developer Mortada welcomes issues and pull requests.

- Keep everything bilingual (Arabic RTL / English LTR) and in the single
  `index.html` with no external libraries/CDN.
- Every simplified model must stay labelled educational in both languages;
  never present results as network design, EPANET/SWMM output, code
  compliance or construction documents.
- Synthetic data must stay labelled SYNTHETIC wherever shown or exported.
- Validate inputs, never leak NaN/Infinity, clear stale results on error.
- Test formula changes headlessly and record them in `TEST_LOG.md`.
