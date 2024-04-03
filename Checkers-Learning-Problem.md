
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
ChooseMove $\[ B \rightarrow M \]$

The target function "ChooseMove" accepts a Board State "B", and among the legal moves from B, it returns the best move "M" to execute.
