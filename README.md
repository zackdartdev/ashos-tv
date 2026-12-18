# AshOS TV · PulseTV web interface

This edition keeps the landing page at the root and the player in [app/](app/). Both titles use the PulseTV name. See the [technical notes](DOCUMENTACAO.md) and [license](LICENSE-PROPRIETARY.txt).

## Terminal

Run these commands from the repository root.

```sh
# Python 3 · Press Ctrl+C to stop the server
python -m http.server 8000 --bind 127.0.0.1 --directory "."
```

## Development notes

Open the [local preview](http://127.0.0.1:8000/app/index.html). The page loads `bytepass.js`, `feeds_bundle.js`, `catalog_seed.js` and `app.js` in sequence. If the catalog is empty, check script paths in the Network panel. Use authorized media for playback tests.

The local server serves static files. Authentication and external services may require additional setup. See [PulseTV releases](https://github.com/zackdartdev/pulsetv/releases) for published builds.
