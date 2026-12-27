# CLAUDE.md

Guidance for working in this repository (written for the OSRR replication; not an upstream file).

## What it is
Map-based localization of a Mars helicopter (ICRA 2026): an onboard image is matched with windows of an ortho map
(LoFTR, fine-tuned LoFTR, Geo-LoFTR with map depth, or SIFT) and the pose comes from RANSAC-PnP. Python, no ROS.

## Run
`evaluate_mbl.py --method loftr|sift --loftr_model_type pretrained|finetuned|geo|geo_ctx --map_data_path ... --test_data_path ...`
(all options in the README). Weights: https://huggingface.co/dpisanti/mbl-mars, unpacked to `weights/loftr`.
Maps and queries are rendered with https://github.com/nasa-jpl/martian (Blender 4.0) from public HiRISE products.

## Architecture
- `evaluate_mbl.py`: loads maps and queries, 1 km2 search area, windows of 1024x768 px, matching, PnP, statistics.
- `utils/data_load_utils.py`: `load_map_data` pastes the 8x16 image tiles at `floor(size / tiles)`; the depth map is
  exact. If the map size is not a multiple of the tiles, the grey image is displaced against the depth.
- `models/LoFTR`, `models/LoFTR_geo`: networks and configurations. `plot_mbl_results.py`: figures of the paper.

## Docker (replication)
- `Dockerfile`: PyTorch 2.1.2 cu118, Blender 4.0.2, MARTIAN f03c16d. `docker/run_demo.sh` lists the input files and stages.
- `docker/crop_hirise.py` cuts a 2.35 x 2.40 km window; `docker/render_martian.py` runs MARTIAN in Blender;
  `docker/run_eval.py` runs `evaluate_mbl.py` unchanged and saves poses; `docker/score.py` recomputes the accuracy;
  `docker/exact_stitch.py` and `docker/displacement.py` are the control for the tile displacement.
- `docker/check_tiles.py` tests the displacement without a matcher; `docker/suggested_fix.patch` is the correction, not applied in the image.
- Do not publish the image: it contains MARTIAN, whose `main.py` still asks for a negotiated commercial licence.
