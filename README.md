# Poker McPokerFace

When a language model gives an incomplete reply during a hand of five-card draw, the simulator has to make a move for it. I logged those moves separately so I could tell which decisions came from the model when reviewing a hand.

[Open the five-card draw notebook](notebooks/PMCP_Final.ipynb)

You can [test the reply parser](check_example.py) without loading a model. To play a game, download the weights for each model you want at the table.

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
