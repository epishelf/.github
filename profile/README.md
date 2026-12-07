# epishelf

**Fast, portable tooling for robot-learning data**, from how media is stored to how a trainer reads it.

## [epishelf](https://github.com/epishelf/epishelf)

**Robot datasets. One episode interface.** Demonstrations from LIBERO, RoboTwin 2.0, CALVIN, RoboDojo, DROID and more, as
episodes of typed streams for your trainer: a catalog that names every release's publisher and pinned source, readers
for the formats they are published in, views that select training samples, and published training recipes as data.

```bash
pip install epishelf
```

[Catalog](https://github.com/epishelf/epishelf/blob/main/docs/catalog.md) ·
[Usage](https://github.com/epishelf/epishelf/blob/main/docs/usage.md) ·
[PyPI](https://pypi.org/project/epishelf/) ·
[Datasets on the Hub](https://huggingface.co/epishelf)

## Building blocks

| Project | |
|---|---|
| [**blobpack**](https://github.com/epishelf/blobpack) | Pack dataset media into plain zip shards and read them fast, anywhere. Home of the [BRCD layout](https://github.com/epishelf/blobpack/blob/main/SPEC.md#blob-referenced-columnar-dataset-brcd-layout) for blob-referenced columnar datasets. |
| [**MediaRef**](https://github.com/epishelf/MediaRef) | Point at any media frame with nothing but `(uri, pts_ns)`. |
| [**tensorcodec**](https://github.com/epishelf/tensorcodec) | TorchCodec-compatible video decoding into NumPy. No PyTorch, no PyAV. |
