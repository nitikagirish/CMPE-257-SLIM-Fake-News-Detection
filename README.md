# CMPE 257: SLIM Fake-News Detection

This project reproduces the SLIM (Systematically-selected Limited Information) framework for fake-news detection.

The project investigates whether fake news can be detected using limited information instead of the complete article text. We use the ReCOVery and Fake_And_Real_News datasets.

## Project Components

- Data preprocessing and quality checks
- XLNet full-text baseline model
- Keyword-based SLIM model
- Sequence-based SLIM model
- Metadata-based SLIM model
- Model evaluation using accuracy, macro-F1, and AUC

## Reference Paper

[Is Less Really More? Fake News Detection with Limited Information](https://kdd.org/exploration_files/p20-Is_Less_Really_More.pdf)

## Authors' Repository

[SLIM GitHub Repository](https://github.com/kappakant/SLIM)

## Datasets

The datasets are loaded directly from the authors' public repository during notebook execution.

## Main File

- `CMPE_257_Project.ipynb`

## Implemented Approaches

- Full-text baseline: Classifies articles using the original article body.
- NER: Uses named entities.
- POS: Uses adjectives and adverbs at 10%, 15%, and 20% selection thresholds.
- Metadata: Uses article metadata.

## Setup and execution

A CUDA-enabled GPU is recommended for XLNet fine-tuning. Google Colab is a suitable environment.
1. Open the desired notebook in Google Colab.
2. Enable a GPU runtime under Runtime → Change runtime type → GPU.
3. Select Runtime → Run all to execute the notebook.
4. Grant Google Drive access if prompted.
Some notebooks show archived outputs from successfully completed experiments. Review notebook instructions before rerunning cells.

## References
- Cao, Z., Nguyen, J., and Zafarani, R. Is Less Really More? Fake News Detection with Limited Information.
- Original SLIM implementation and datasets: https://github.com/kappakant/SLIM.

## Acknowledgments
Developed as a CMPE 257 course project. Credit for the original SLIM framework and associated data resources belongs to the original authors and dataset creators.
