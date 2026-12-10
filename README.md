![Misvayze — Machine Learning & Computer Vision](assets/header.png)

I study Data Science and build Python projects around images. What interests me most is the step between pixels and a decision. Can a program explain which cells belong to a puzzle cage? How much can a classifier learn from features extracted by hand?

## Featured project · Killer Sudoku Vision

[![A Killer Sudoku screenshot beside the solution returned by the solver](assets/sudoku.jpg)](https://github.com/Misvayze/killer-sudoku-solver)

One missed dash can merge two cages and change the entire puzzle. The pipeline checks all 144 borders between adjacent cells, groups the connected cells, then reads each cage sum with Tesseract. A constraint solver fills the grid and checks whether the recognized puzzle has a unique solution.

The project includes two reference boards, one with a transparent background. The image tests compare cage membership, sums and all 81 digits against the expected output. You can try the same examples from a terminal, a notebook or a Telegram bot.

[Explore the code and run the demo →](https://github.com/Misvayze/killer-sudoku-solver)

## More projects

| Project | What to look for |
| --- | --- |
| [Retina classification](https://github.com/Misvayze/retina-classification) | A classical ML experiment on fundus images. It compares logistic regression and a random forest using handcrafted image features. |
| [Snake game](https://github.com/Misvayze/snake-game) | A small game in my collection of programming projects. |

## Currently learning

I'm working through classical ML, probability and linear algebra. My next experiment is to revisit the retinal image classifier, inspect the classes it confuses most often and document what changes when I adjust the input features.
