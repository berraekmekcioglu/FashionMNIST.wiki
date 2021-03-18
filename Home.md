# FIRST PART – THE DATASET
	Fashion-MNIST is a dataset of Zalando's article images—consisting of a training set of 60,000 examples and a test set of 10,000 examples. Each example is a 28x28 grayscale image, associated with a label from 10 classes. Zalando intends Fashion-MNIST to serve as a direct drop-in replacement for the original MNIST dataset for benchmarking machine learning algorithms. It shares the same image size and structure of training and testing splits.
Each training and test example is assigned to one of the following labels:
•	0 T-shirt/top
•	1 Trouser
•	2 Pullover
•	3 Dress
•	4 Coat
•	5 Sandal
•	6 Shirt
•	7 Sneaker
•	8 Bag
•	9 Ankle boot

# SECOND PART – THE SOURCE CODE
The source code is written in Python programming language and Spyder (integrated development environment) is used to programme.

Convolutional neural network is used for the classification of the dataset. Data must be preprocessed before training the network. If you examine the first image in the training set, you will see that the pixel values are 0 to 255. In the source code these values are scaled in the range 0 to 1 before feeding them into the neural network model. To do this, values get divided by 255. It is important that the trainer and test set are pre-treated in the same way.

Much of deep learning consists of chaining simple layers together. Most layers, such as tf.keras.layers.Dense, have parameters learned during training. The first layer in this network, tf.keras.layers.Flatten, converts the format of images from a two-dimensional array (28 x 28 pixels) to a one-dimensional array (28 * 28 = 784 pixels). There are no parameters to learn in this layer; it only reformats the data. After the pixels are flattened, the network consists of two tf.keras.layers.Dense layer tf.keras.layers.Dense. These are nerve layers that are densely connected or fully connected. The first Dense layer has 128 nodes (or neurons). The second (and last) layer returns a 10 long array of logits. Each node contains a score indicating that the current image belongs to one of the 10 classes.


THIRD PART – PERFORMANCE MEASURES
CLASS	PRECISION	RECALL	F-SCORE
T-shirt/top	0.54	0.93	0.68
Trouser	0.99	0.96	0.98
Pullover	0.81	0.76	0.78
Dress	0.87	0.89	0.88
Coat	0.79	0.71	0.75
Sandal	0.98	0.97	0.97
Shirt	0.84	0.40	0.54
Sneaker	0.92	0.97	0.94
Bag	0.98	0.95	0.96
Ankle boot	0.98	0.93	0.95

Average Recall (Macro)	0.85
Average Recall (Micro)	0.85
Average F-Score (Macro)	0.84
Average F-Score (Micro)	0.83


## SOURCE
•The Dataset
 https://keras.io/api/datasets/fashion_mnist/	

•CNN
https://missinglink.ai/guides/convolutional-neural-networks/python-convolutional-neural-network-creating-cnn-keras-tensorflow-plain-python/

https://medium.com/bili%C5%9Fim-hareketi/uygulamal%C4%B1-evri%C5%9Fimsel-sinir-a%C4%9Flar%C4%B1-convolutional-neural-network-7d643eaeb6a7
