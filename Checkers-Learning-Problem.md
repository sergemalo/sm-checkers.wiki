
# Learning Problem:
Task T: Playing Checkers
Performance Measure: P: percente of games won against opponents
Training experience E: playing pratice games against itself

# Design of the learning system
### We must choose:
1. The Exact **type of knowledge** to be learned
2. A **Representation **of this target knowledge
3. A **learning mechanism**

## Target Function
### Ideal:
ChooseMove $\[ B \rightarrow M \]$

The target function "ChooseMove" accepts a Board State "B", and among the legal moves from B, it returns the best move "M" to execute.

### Alternative:
V: $\[ B \rightarrow \mathbb{R} \]$

The target function "V" accepts a Board State "B", and returns a score associated to it. The score is any real number.
Once we have learned "V", we can select a move this way:
For each possible move from B, evaluate V with b, which is the Board State resulting from the move. Select the move that will give the highest score V(b).

