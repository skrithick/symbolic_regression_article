## Symbolic Regression

**Symbolic regression** is the task of finding a mathematical expression that fits a set of data. For example, drop a ball, record how far it has fallen at a few moments, and the goal is to recover the formula linking time to distance from those numbers alone.

![A table of fall times and distances turned into the formula d = 4.905 × t^2](images/fig1-data-to-formula.png)
*Illustrative values, computed from the textbook free-fall formula.*

In ordinary regression, you fix the form of the model, say a straight line `y = ax + b`, and fit its parameters. In symbolic regression, both the structure and the parameters have to be worked out from the data.

The appeal is that the result is an equation. A neural network might fit this data just as closely, but its weights don't tell you much. An expression like `d = 4.905 · t²` is compact and can be explained: it matches the textbook `½ · g · t²` with `g = 9.81 m/s²`. When a formula captures how the data was really produced, it often holds up outside the range you measured, too.

### Skeleton and constants

A formula has two parts:

- The **skeleton** is its shape: which operations and variables appear and how they connect. Here it's `c · t²`.
- The **constants** are the numbers that fill it in. Here `c = 4.905`.

![The formula drawn as a tree, with the constant highlighted](images/fig2-skeleton-constants.png)
*A formula can be drawn as a tree. The tree is the skeleton, and the constant is fitted separately.*

Fitting constants is a job for a numerical optimizer. Finding the skeleton is harder, since it's a search over discrete choices. The number of possible expressions grows exponentially with their length, and unknown constants make matters worse.

Accuracy isn't the only goal. Simpler expressions are usually preferred because they're easier to interpret, so methods are often compared on both error and complexity. Simplicity is only a stand-in for interpretability, though: a short formula can still be hard to make sense of, or just wrong.
