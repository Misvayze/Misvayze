![Misvayze · Machine Learning × Computer Vision](assets/Misvayze-Banner.webp)

I study Data Science and build image-processing tools in Python. My next focus is natural language processing, starting with search for game guides. Two of my projects start with the same question: which details in an image are worth keeping? In a Sudoku grid, one missing dash changes the puzzle. In a retinal image, colour distributions and local gradients become inputs to a classifier.

## Selected work

### Killer Sudoku Vision

[![A Killer Sudoku board before recognition and after solving](assets/sudoku.jpg)](https://github.com/Misvayze/killer-sudoku-solver)

The program checks all 144 borders between neighbouring cells and reconstructs the cages from their dashed outlines. Tesseract reads the small sum in each cage. A constraint solver fills the grid and looks for a second solution before it accepts the first.

A unique solution can still belong to a misread puzzle. To catch that case, the image tests compare cage membership, sums and all 81 digits against two reference boards, including one with a transparent background.

[Run the example](https://github.com/Misvayze/killer-sudoku-solver#try-the-included-board) · [Read the solver](https://github.com/Misvayze/killer-sudoku-solver/blob/main/src/killer_sudoku/solver.py) · [Inspect the image tests](https://github.com/Misvayze/killer-sudoku-solver/blob/main/tests/test_images.py)

### Retinal image classification

An educational experiment with handcrafted features. The notebook extracts intensity histograms, local block statistics, HSV channel means and Sobel gradients from fundus images. It fits a random forest and plots the most important features alongside their correlations. The notebook is a good place to see exactly how a pixel array becomes a row of training data.

[Explore the notebook](https://github.com/Misvayze/retina-classification/blob/main/notebooks/Retinopathy.ipynb) · [Project overview](https://github.com/Misvayze/retina-classification)

## Technical stack

| Area | Tools used | Where to see them |
| --- | --- | --- |
| Image processing | Python, NumPy, SciPy, Pillow | [Grid detection and cage boundaries](https://github.com/Misvayze/killer-sudoku-solver/blob/main/src/killer_sudoku/vision.py) |
| Text recognition | Tesseract OCR | [Clue crops and confidence-based retries](https://github.com/Misvayze/killer-sudoku-solver/blob/main/src/killer_sudoku/ocr.py) |
| Classical ML | OpenCV, pandas, scikit-learn | [Image features and random forest](https://github.com/Misvayze/retina-classification/blob/main/notebooks/Retinopathy.ipynb) |
| Exploration | Jupyter, Matplotlib, seaborn | [Feature rankings and correlation heatmap](https://github.com/Misvayze/retina-classification/blob/main/notebooks/Retinopathy.ipynb) |
| Interfaces | Python CLI, Requests, Telegram Bot API | [Bot transport and image handling](https://github.com/Misvayze/killer-sudoku-solver/blob/main/src/killer_sudoku/telegram_bot.py) |
| Testing and packaging | unittest, Docker Compose, GitHub Actions | [Tests](https://github.com/Misvayze/killer-sudoku-solver/tree/main/tests) · [Compose](https://github.com/Misvayze/killer-sudoku-solver/blob/main/compose.yaml) · [CI workflow](https://github.com/Misvayze/killer-sudoku-solver/blob/main/.github/workflows/ci.yml) |

## Learning roadmap

<img src="assets/samurai-panorama.gif" width="100%" alt="A white samurai breathing slowly in a windswept field">

I've built a MySQL database and defined relationships between tables. I'm now studying classical machine learning, probability and linear algebra.

| Next three months | Skills to practise | Project milestone |
| --- | --- | --- |
| Month 1 · Data | SQL joins and aggregates, pandas filtering and grouping, Git commits and diffs | Build a searchable database of Siege maps, operators and guides. |
| Month 2 · Model evaluation | Train/validation splits, baselines, precision and recall | Compare two retinal image classifiers on the same validation split and investigate their errors. |
| Month 3 · NLP | Tokenisation, TF-IDF and cosine similarity | Check how often a relevant Siege guide appears in the first three search results. |

## Planned projects

**Siege Coach** · Search guides by map, site and patch. Then suggest three operators based on the player's role and teammates' picks, with an explanation of what each choice adds to the team.

**Learning game agents** · Start with [Snake](https://github.com/Misvayze/snake-game). Compare a random player, a rule-based player and a learning agent on the same starting seeds. Track their scores and record a match to see where the agent still struggles.

![Python code generates a scatter plot whose points form the name Misvayze.](assets/Misvayze-Signature.gif)
