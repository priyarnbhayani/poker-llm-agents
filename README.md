# Poker McPokerFace

In five-card draw, what counts as a model’s decision if its reply is incomplete? I kept track of when the simulator had to choose a default move. That lets me go back through a hand and see which decisions the model actually made.

[Open the five-card draw notebook](notebooks/PMCP_Final.ipynb)

You can [check how replies are read](check_example.py) without loading a model. Running a game with the language model players requires the weights for the players you choose.

## Running the notebook

Start with the deck, hand evaluator and rule-based player. Inspect the configuration table before loading model weights or mounting Drive. Record how often the response parser falls back to a default move. Compare players over the same deals and seat assignments so that card luck and turn order do not obscure the effect of the policy.

The example tests `extract_json_object` on a reply with two JSON objects and another that ends halfway through one. It runs without a GPU.

```sh
# In a separate Python environment
python -m pip install jupyterlab -r requirements.txt
python check_example.py
jupyter lab
```

Review the installation cells and model paths before starting a game. The notebook omits saved outputs and execution counts.
