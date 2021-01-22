## Useful links:

* https://arxiv.org/pdf/1712.01815.pdf
* https://www.tensorflow.org/agents/api_docs/python/tf_agents/agents/CategoricalDqnAgent
* https://github.com/hill-a/stable-baselines
* https://www.arcanewonders.com/resources/Onitama_Rulebook.PDF

#### Inputs

(5 x 5 x 6) cards - 2 current and 1 next for each player <br/>
(5 x 5 x 4) board - kings and pawns for each player

#### Outputs

(5 x 5 x 25) board spaces x number of moves - each filter is the probability of picking a piece from this board location, filter dimesnions are 25 (5 x 5) possible moves to move to. Softmax over this and zero out invalid moves.