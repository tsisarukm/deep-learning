# Execution notes

- `neural-networks/`: run the notebooks next to their `modules/` directory.
- `image-classification/`: the CIFAR-10 notebook downloads its dataset; the residual-network project requires the original `bhw1.zip` and includes Colab-specific cells.
- `language-modeling/`: requires `jokes.txt`, SentencePiece and downloaded pretrained weights for the optional external perplexity evaluation.
- `machine-translation/`: requires the original German/English train and validation files (`train.de-en.*`, `val.de-en.*`) and German test input. Checkpoints are not included.
- `clip/`: requires the image/caption dataset and pretrained encoder weights. Local cache paths have been replaced with `data/flickr`; adjust them to your download location. The original results-discussion section is incomplete. `TextEncoder.py` was recovered from local coursework files.

## About the notebooks

These are Mariia Tsisaruk's HSE coursework submissions. They combine course-provided prompts and starter code with student implementations and analysis. Original credits and citations remain in the notebooks; no blanket license is added to third-party teaching materials.

Use a separate Python environment for each assignment and install the packages imported by its notebook. Run Jupyter from the topic directory. Outputs and execution metadata are cleared; model training and external-data experiments have not been rerun during organization.

Course source: [HSE Introduction to Deep Learning](https://github.com/xiyori/intro-to-dl-hse/tree/2025-2026).
