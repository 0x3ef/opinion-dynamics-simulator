# Opinion Dynamics Simulator

A Python notebook that simulates how opinions change in a directed network of synthetic agents. At each round, a random edge mask determines which agents can influence one another. The notebook tracks individual opinions and a polarization score calculated from their distribution.

[Open the executed notebook](opinion_dynamics.ipynb) to see the model, the simulation code, and the figures.

![Line chart of the polarization score across the default simulation's 50 update rounds](figures/polarization.png)

## Model

- A seeded, preferential-attachment-inspired construction creates a directed graph. Each new agent receives links from earlier agents.
- Active incoming neighbors influence each agent's opinion through a weighted update. Updates happen in place and in node order.
- The polarization score combines the number of agents in each opinion bin with the distances between bin midpoints. Its scale depends on population size and bin settings.

The default run uses 1,000 agents, up to five incoming links per new agent, 50 update rounds, and five opinion bins. The notebook includes before-and-after plots, the score history, and an optional opinion animation.

## Run locally

Use Python 3.11 or newer and an editor with Jupyter notebook support.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Open `opinion_dynamics.ipynb`, select the `.venv` kernel, and run the cells in order. Set `SHOW_ANIMATION = True` in the setup cell to include the animation.

## Scope

The network and opinions are generated. This is a computational experiment with a specific attachment rule and a binned score. It does not use data from a real social platform.
