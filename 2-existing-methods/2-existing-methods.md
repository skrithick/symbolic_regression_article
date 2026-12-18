## Existing Methods

### Genetic Programming

Genetic programming (GP) is the traditional way to do symbolic regression. It takes a population of random formulas and, in the words of the gplearn documentation, makes them "breed, mutate and evolve their way towards the truth."

Each formula has its constants fitted and is then scored on how well it matches the data. The fitter ones are more likely to be selected. They are mutated (say, a `+` becomes a `×`) and combined (a branch from one formula is grafted onto another) to form the next generation. This repeats until a formula is good enough or the time budget runs out.

![Flowchart of the genetic programming loop](images/fig3-genetic-programming.png)

GP is still a strong performer on standard benchmarks, with tools such as PySR, Operon and GP-GOMEA in wide use. The catch is that it doesn't improve with experience. Every equation is searched for from scratch, however many you've solved before, and that search takes time.

Formulas can also keep growing without fitting the data much better. This is known as bloat, and GP tools usually penalize long expressions to hold it back.

### One-Shot Amortized Inference

Neural methods try to learn from experience. Training examples are cheap, since a computer can generate as many equations and data points as you like.

A neural network, usually a Transformer, is pre-trained on millions of these examples. Its input is a set of points, and its output is the formula that produced them, written one symbol at a time.

Once trained, it takes your data and proposes a formula in a single forward pass, with no evolution. In earlier versions, the model predicts only the skeleton, and an optimizer fits the constants afterwards. Kamienny et al. (2022) instead train the model to write the whole formula, constants included, and use those numbers as the optimizer's starting point. They report accuracy approaching that of the best GP methods, with inference that's orders of magnitude faster.

![Training happens once; each new dataset then needs only one pass through the model](images/fig4-one-shot.png)
*The skeleton-first version of the pipeline.*

This is called **amortized** inference. Instead of running a separate optimization for every dataset, you train one shared model and reuse it, so the cost of training is spread over all the problems it solves. **One-shot** means the model maps the data to an answer directly. It can sample several candidates, but it doesn't use the errors of one to improve the next.

The price is accuracy. A single pass usually gives a reasonable estimate, but not the best one. The difference between a shared model's answer and what you'd get by optimizing for that one dataset is called the **amortization gap**. The term comes from work on variational autoencoders, and it has since been applied to symbolic regression.
