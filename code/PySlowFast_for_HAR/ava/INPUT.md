# Input format
for training the MicroG-4M on our modified PySlowFast codes by convert our dataset to an ava-like format

## Structure

```
ava
|_ frames
|  |_ [video name 0]
|  |  |_ [video name 0]_000001.jpg
|  |  |_ [video name 0]_000002.jpg
|  |  |_ ...
|  |_ [video name 1]
|     |_ [video name 1]_000001.jpg
|     |_ [video name 1]_000002.jpg
|     |_ ...
|_ frame_lists
|_ annotations
```

The ava folder (without the video frames) and the config yaml files can be downloaded from our [MicroG-HAR-train-ready](https://huggingface.co/datasets/lei-qi-233/MicroG-HAR-train-ready) Hugging Face repository. To generate the frames, see [frames.md](https://huggingface.co/datasets/lei-qi-233/MicroG-HAR-train-ready/blob/main/ava/frames/frames.md).

Please check the details from [DATASET.md](../SlowFast/slowfast/datasets/DATASET.md) of PySlowFast.
