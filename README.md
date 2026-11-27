# Task 3 – Handwritten Character Recognition

Identify handwritten digits and letters from images.

- **Datasets:** MNIST (digits 0–9), EMNIST Letters (A–Z, optional section)
- **Model:** CNN with data augmentation (rotation, zoom, shift), batch normalisation and dropout
- **Evaluation:** test accuracy, classification report, confusion matrix, misclassified examples
- **Result:** 99.14% test accuracy on MNIST (86 mistakes out of 10,000)
- **Extension:** **CRNN (CNN + Bidirectional LSTM) with CTC loss** that reads a whole 4-digit handwritten number at once – the same approach used for word/sentence recognition (93.9% of numbers read fully correct)

**Run:** open `handwritten_recognition.ipynb` and run all cells. To train on EMNIST letters, set `RUN_EMNIST = True` (GPU on Colab recommended).
