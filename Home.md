# Welcome to the layerslayer wiki!

## "Layer Peeking" - _verb_; 
To infer the filesystem of an SOCI container image by scanning only the targz headers, not decompressing the entire image (only enough to get the peek) and then severing the connection immediately.

### Why? 
- By learning the file contents before hand it is easier to predict whether the container is even worth the time/space/effort to download.

[GitHub link to commit:](https://github.com/thesavant42/layerslayer/commit/9098b5be09e1215ff4deb107ace89205bbb90fb6)

[diff](https://github.com/thesavant42/layerslayer/commit/9098b5be09e1215ff4deb107ace89205bbb90fb6.diff)

**This commit modified `fetcher.py` and `layerslayer.py` for file stream "peeking".**

[fetcher-py mermaid chart](https://raw.githubusercontent.com/thesavant42/layerslayer/91d7635d2858ab778f277d6ff84220844b2ff3e1/docs/fetcher-py.md)

[Raw Link of mermaid chart for carver](https://raw.githubusercontent.com/thesavant42/layerslayer/91d7635d2858ab778f277d6ff84220844b2ff3e1/docs/carver-py.md)

[Raw link to layerslayer documentation and mermaid chart diagram](https://raw.githubusercontent.com/thesavant42/layerslayer/91d7635d2858ab778f277d6ff84220844b2ff3e1/docs/layerslayer-py.md)

[Raw link to TarParser doc](https://raw.githubusercontent.com/thesavant42/layerslayer/91d7635d2858ab778f277d6ff84220844b2ff3e1/docs/parser-tarparser.md)