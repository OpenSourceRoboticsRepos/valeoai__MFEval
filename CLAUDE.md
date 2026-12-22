# CLAUDE.md

MFEval is the evaluation protocol of "Towards Motion Forecasting with Real-World Perception Inputs" (ICRA 2024):
one script, `eval.py`, that scores motion forecasts made from real detections and tracks on nuScenes. No networks, CPU only.

## Run (upstream)

    pip install numpy==1.23.5 scipy==1.10.0 nuscenes-devkit==1.1.10
    python eval.py --result_path=./examples/<file>.json --modes=10

It must run from a folder that has `data/nuscenes/{v1.0-trainval,maps}`, with the map masks and
`maps/prediction/prediction_scenes.json` (map expansion). These paths and the `val` split are hard-coded.
Metrics go to `eval_results/K=<modes>_<file>.json` next to the result file. The README's `lapred_voxelnext.json` is no
longer in the linked Drive folder.

## Architecture (`eval.py`)

- `cfg`: matching threshold 2 m, miss threshold 4 m, 12 future steps (2 Hz, 6 s); `--modes` sets `pred_traj_num`.
- `PredAgent.deserialize`: one detection; keeps the k most probable modes.
- `get_gt_agents`: vehicles of a sample through `PredictHelper`; `only_valid` keeps the prediction-challenge pairs.
  It skips vehicles without any later annotation, also with `only_valid=False`.
- `PredictionEval.evaluate`: (1) drops detections matched to vehicles outside the challenge, (2) APf per class,
  (3) minADE / minFDE / MR on matched agents at the best-F1 score. `main` writes the JSON summary.

## Docker

    docker/fetch_data.sh <data>
    docker build -t osrr/valeoai__mfeval:demo .
    docker run --rm -v <data>:/data:ro osrr/valeoai__mfeval:demo

- `docker/fetch_data.sh`: authors' four result files and the public nuScenes v1.0-mini tables (no account).
- `docker/run_demo.py`: runs the unmodified `eval.py` on the four mini scenes in val; the pass criteria are in its docstring.
  It ends with `RESULT: FAIL` on purpose: see the last-frame note in the docstring.
- `docker/reference_metrics.py`: second implementation of the metrics, without the devkit.
- Numbers from the mini scenes are not comparable with the paper.
