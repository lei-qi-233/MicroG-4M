# Related Code of MicroG-4M

The [code](./) folder contains all relevant code for the MicroG-4M dataset. Below is a detailed introduction to each subfolder.

## [create_dataset](create_dataset)

This folder contains the code we used to create the dataset for the HAR task. Run the scripts from the `codes` folder:

- `splitVideo.py` cuts the videos in `create_dataset/original_videos` into 3-second clips and writes them to `create_dataset/processed_videos`. **If you only want to rebuild the frames of MicroG-4M, use `make_frames.py` in our Hugging Face repository instead.** It does everything in one step, see [frames.md](https://huggingface.co/datasets/lei-qi-233/MicroG-HAR-train-ready/blob/main/ava/frames/frames.md). If you need the video clips, `splitVideo.py` is the only script you need from this folder.
- `pipeline.py` runs all steps for creating a new dataset: `splitVideo.py`, then `filter.py` (deletes clips with too few persons or with scene changes), then `trackPerson.py` (generates the bounding boxes). The filter may delete clips that belong to MicroG-4M, so do not use it to rebuild the dataset.
- `runPipeline.py` is a menu for running `pipeline.py` in the background.

## [convert2ava](convert2ava)

In order to use the PySlowFast library for training and evaluation, we converted our dataset into a format almost compatible with the AVA dataset, so that we can use [PySlowFast_for_HAR](PySlowFast_for_HAR) to train and evaluate. This folder contains the code required for the conversion.

- [csv2ava](convert2ava/csv2ava/) converts a CSV file into an AVA-style CSV. The only difference is that we replace the original AVA column `middle_frame_timestamp` with `frame_stamp`, which stores the index of the key frame.

- [video2ava](convert2ava/video2ava/) converts the videos to pictures to suit the input format of [PySlowFast_for_HAR](PySlowFast_for_HAR).


## [PySlowFast_for_HAR](PySlowFast_for_HAR)

- This folder contains the modified PySlowFast code.

- We converted our dataset into an AVA-like format to match the program’s input requirements.

- We also modified the PySlowFast code so that, while using AVA-style inputs, it accepts our frame-stamp format.

- The core change replaces timestamp-in-seconds inputs with frame stamps.

- For installation, see [INSTALL.md](./PySlowFast_for_HAR/SlowFast/INSTALL.md). For the input data, see [DATASET.md](./PySlowFast_for_HAR/SlowFast/slowfast/datasets/DATASET.md).

## [statistic_code](statistic_code)

This folder contains the code for generating statistics of MicroG-4M.

## [vqa_caption_eval](./vqa_caption_eval/) 
This folder contains all code for evaluating VQA and Captioning tasks.
