# Team 2 CV Competition Notebook

This workspace contains a single Jupyter notebook, `team-2-cv-competition Notebook.ipynb`, that builds a store analytics pipeline on top of YOLO tracking.

## What the notebook does

The notebook processes one or more store videos and produces three kinds of outputs:

1. Annotated videos with bounding boxes, trajectory trails, a virtual entry/exit line, zone overlays, and a HUD summary panel.
2. Extracted raw frames saved to disk for each video.
3. Per-video and combined JSON analytics reports with counts and frame-by-frame track logs.

## Main pipeline

The notebook is organized as a small end-to-end computer vision pipeline:

1. Install and import dependencies.
2. Define output folders and styling constants.
3. Add helper functions for drawing labels, polygons, rectangles, and augmentation.
4. Store per-video state in a `VideoState` dataclass.
5. Build video-specific geometry for:
   - entry/exit line
   - Zone A and Zone B
   - ROI exclusion area for staff/cashier region
6. Process each frame with YOLO tracking and update counts.
7. Save annotated videos, frame exports, and JSON summaries.
8. Run the full pipeline across the videos found in the input folder.

## Notebook behavior

The notebook currently focuses on person tracking only. It counts:

- entry events
- exit events
- visits to Zone A
- visits to Zone B
- active tracked people per frame

It also ignores tracks that enter the configured ROI exclusion area, which is used to filter cashier or staff movement.

## Inputs

The notebook expects video files in the folder configured by `INPUT_DIR` inside the notebook. The current path is set for a Kaggle environment:

- `//kaggle/input/datasets/ahmedsaadkaram/clash-of-codes-dataset/CV/Data`

If you run this locally, update that path to a folder on your machine that contains the target videos.

## Outputs

The notebook creates these output folders:

- `OUTPUT_VIDEO_DIR` for annotated videos
- `FRAMES_OUTPUT_DIR` for extracted frames
- `ANALYTICS_DIR` for JSON summaries

For each video, it saves:

- `analytics_<video_name>` as the processed video
- `<video_stem>_analytics.json` as the per-video report

It also saves `combined_summary.json` when more than one video is processed.

## Dependencies

The notebook uses:

- `opencv-python` via `cv2`
- `numpy`
- `ultralytics` for YOLO tracking
- standard Python modules such as `os`, `json`, `time`, `random`, and `dataclasses`

There are two `pip install ultralytics` cells in the notebook. Either one is enough; the second is redundant.

## Model used

The notebook loads `yolo11n.pt` and runs tracking on CPU with the `botsort.yaml` tracker. Only the person class is kept during inference.

## Notes for running

- Make sure the input folder contains `.mp4`, `.avi`, `.mov`, or `.mkv` files.
- The notebook processes only the first two videos it finds.
- The geometry is chosen dynamically from the video name, with a special configuration for files whose name contains `video2`.
- Because the notebook is written for a Kaggle-style path layout, local runs will usually need path edits before execution.

## High-level structure of the notebook

- Cell 1 installs `ultralytics`.
- Cell 2 imports libraries.
- Cell 3 defines input and output paths.
- Cell 4 defines styling values.
- Cells 5 to 11 define helper functions and state.
- Cells 12 to 15 define geometry, frame processing, and video processing.
- Cell 16 repeats the `ultralytics` installation.
- Cell 17 defines and runs `main()`.

## Summary

In short, this notebook is a video analytics pipeline for retail or store footage. It tracks people, counts crossings, separates two zones, excludes staff activity inside an ROI, and exports both visuals and structured analytics for review.