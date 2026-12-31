# tic-tac-toe-js
<sub>[Back to JsCraft](../README.md#content)</sub>

Node.js project. UI. Tic-tac-toe game.

## Dependencies

Mocha 12 and c8's `test-exclude` still request glob 13 and minimatch 10.
The `overrides` in `package.json` select patched releases of
[glob](https://github.com/advisories/GHSA-w4g8-mp59-hhc3) and
[minimatch](https://github.com/advisories/GHSA-p9q2-3w37-w9wr).
Remove the overrides once both tools accept patched versions directly.
Run `npm audit` and `npm test` to check the resulting tree and coverage report.

mocha 12 needs Node.js 22.12 or later.
