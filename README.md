# Hushwood

Something is counting the lights in your Christmas cabin. You have three nights to keep it outside.

[Open Hushwood](https://winterlabs.srv1165436.hstgr.cloud/hushwood/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/hushwood/watch.html) · [Read the project notes](projects/hushwood/README.md)

[![Hushwood film poster](projects/hushwood/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/hushwood/watch.html)

Built for [NIGHTMARE CHRISTMAS HOLIDAYS](https://itch.io/jam/nightmare-holidays). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/hushwood/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/hushwood/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py hushwood
```

To test the hosted app and film playback, run `python test/flows.py hushwood --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/hushwood/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/3b19ab426c96cb8b46a25fde1e43382f493b4de8/projects/hushwood/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/3b19ab426c96cb8b46a25fde1e43382f493b4de8/motion/hushwood) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/hushwood.mp4). The film’s SHA-256 digest is `3e066c8bfc0d5c7279810b1088b33e26b5519276adc83e517e298df30ad71738`.
