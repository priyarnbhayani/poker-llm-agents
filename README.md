# Poker McPokerFace

Evaluate language model agents in a five-card draw simulator. The notebook combines game state, agent decisions and outcome logging.

## Notebook guide

Open these files in Jupyter. Saved cell outputs and execution metadata have been cleared. Review data paths, model downloads and API calls before running.

- [PMCP_Final](notebooks/PMCP_Final.ipynb)

This source selection excludes the original data, credentials and model weights. Some experiments require additional local inputs.

## Running the notebooks

Start with the deck, hand evaluator and rule-based player. Inspect the configuration table before loading model weights or mounting Drive. Record how often the response parser falls back to a default move. Compare players over the same deals and seat assignments so that card luck and turn order do not obscure the effect of the policy.

Use a separate environment for this project. Install the main packages with `python -m pip install jupyterlab -r requirements.txt`. Run `python check_example.py` to check `extract_json_object` on small inputs without loading a model or reading the study data. Open the notebooks with `jupyter lab`. Check any installation cells against your hardware before running them.
