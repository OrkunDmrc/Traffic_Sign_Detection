# Traffic Sign Detection using CNN

This project implements a Convolutional Neural Network (CNN) to classify German traffic signs using the GTSRB dataset. The model is built with TensorFlow/Keras and demonstrates the process of loading, preprocessing, training, and evaluating a deep learning model for image classification.

## Dataset

- **GTSRB (German Traffic Sign Recognition Benchmark)**
- 1213 images
- 43 classes (types of traffic signs)

## Project Structure

- `Traffic_Sign_Detection.ipynb` — Main Jupyter notebook containing all code and explanations.

## Requirements

- Python 3.7+
- TensorFlow
- Keras
- NumPy
- Pandas
- scikit-learn
- matplotlib
- Pillow

Install dependencies with:

```sh
pip install tensorflow keras numpy pandas scikit-learn matplotlib pillow
```

## Usage

1. Clone this repository.
2. Download and extract the GTSRB dataset into the `Traffic Sign Dataset/FullIJCNN2013/` directory.
3. Open `Traffic_Sign_Detection.ipynb` in Jupyter Notebook or VS Code.
4. Run all cells to train and evaluate the model.

## Main Steps

- **Data Loading:** Uses `glob` and `PIL` to load and resize images.
- **Preprocessing:** Converts images and labels to NumPy arrays, splits into train/test sets, and one-hot encodes labels.
- **Model Building:** Defines a CNN with Conv2D, MaxPool2D, Dropout, Flatten, and Dense layers.
- **Training:** Trains the model for 15 epochs.
- **Evaluation:** Evaluates accuracy on the test set.

## Results

The model achieves high accuracy on the test set, demonstrating effective traffic sign classification.

## References

- [GTSRB Dataset](http://benchmark.ini.rub.de/?section=gtsrb&subsection=dataset)
- [Keras Documentation](https://keras.io/)
- [glob.iglob Python Docs](https://docs.python.org/3/library/glob.html)

## License

This project is for educational purposes.