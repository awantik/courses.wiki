* ### 1. Exploring and Transforming Data
* TensorFlow's main data structure - tensors
* Tensor properties - ranks, shapes, and types
* Tensor rank
* Tensor shape
* Tensor data types
* Creating new tensors
* From numpy to tensors and vice versa
* Useful method
* Getting things done - interacting with TensorFlow
* Handling the computing workflow - TensorFlow's data flow graph
* Computation graph building
* Useful operation object methods
* Feeding
* Variables
* Variable initialization
* Saving data flow graphs
* Graph serialization language - protocol buffers
* Useful methods
* Example graph building
* Running our programs - Sessions
* Basic tensor methods
* Simple matrix operations
* Reduction
* Tensor segmentation
* Sequences
* Tensor shape transformations
* Tensor slicing and joining
* Dataflow structure and results visualization - TensorBoard
* Command line use
* How TensorBoard works
* Adding Summary nodes
* Common Summary operations
* Special Summary functions
* Interacting with TensorBoard's GUI
* Reading information from disk
* Tabulated formats - CSV
* The Iris dataset
* Reading image data
* Loading and processing the images
* Reading from the standard TensorFlow format

* ### 2. Clustering
* Learning from data - unsupervised learning
* Clustering
* k-means
* Mechanics of k-means
* Algorithm iteration criterion
* k-means algorithm breakdown
* Pros and cons of k-means
* k-nearest neighbors
* Mechanics of k-nearest neighbors
* Pros and cons of k-nn
* Practical examples for Useful libraries
* matplotlib plotting library
* Sample synthetic data plotting
* scikit-learn dataset module
* About the scikit-learn library
* Synthetic dataset types
* Blobs dataset
* Employed method
* Circle dataset
* Employed method
* Moon dataset
* Project 1 - k-means clustering on synthetic datasets
* Dataset description and loading
* Generating the dataset
* Model architecture
* Loss function description and optimizer loop
* Stop condition
* Results description
* k-means on circle synthetic data
* Project 2 - nearest neighbor on synthetic datasets
* Dataset generation
* Model architecture
* Loss function description
* Stop condition
* Results description

* ### 3. Linear Regression
* Univariate linear modelling function
* Sample data generation
* Determination of the cost function
* Least squares
* Minimizing the cost function
* General minima for least squares
* Iterative methods - gradient descent
* Example section
* Optimizer methods in TensorFlow - the train module
* The tf.train.Optimizer class
* Other Optimizer instance types
* Example 1 - univariate linear regression
* Dataset description
* Model architecture
* Cost function description and Optimizer loop
* Stop condition
* Results description
* Reviewing results with TensorBoard
* Example - multivariate linear regression
* Useful libraries and methods
* Pandas library
* Dataset description
* Model architecture
* Loss function description and Optimizer loop
* Stop condition

* ### 4. Logistic Regression
* Problem description
* Logistic function predecessor - the logit functions
* Bernoulli distribution
* Link function
* Logit function
* The importance of the logit inverse
* The logistic function
* Logistic function as a linear modeling generalization
* Final estimated regression equation
* Properties of the logistic function
* Loss function
* Multiclass application - softmax regression
* Cost function
* Data normalization for iterative methods
* One hot representation of outputs
* Example 1 - univariate logistic regression
* Useful libraries and methods
* TensorFlow's softmax implementation
* Dataset description and loading
* The CHDAGE dataset
* CHDAGE dataset format
* Dataset loading and preprocessing implementation
* Model architecture
* Loss function description and optimizer loop
* Stop condition
* Results description
* Fitting function representations across epochs
* Graphical representation
* Example 2 - Univariate logistic regression with skflow
* Useful libraries and methods
* Dataset description
* Model architecture

* ### 5. Simple FeedForward Neural Networks
* Preliminary concepts
* Artificial neurons
* Original example - the Perceptron
* Perceptron algorithm
* Neural network layers
* Neural Network activation functions
* Gradients and the back propagation algorithm
* Minimizing loss function: Gradient descent
* Neural networks problem choice - Classification vs Regression
* Useful libraries and methods
* TensorFlow activation functions
* TensorFlow loss optimization methods
* Sklearn preprocessing utilities
* First project - Non linear synthetic function regression
* Dataset description and loading
* Dataset preprocessing
* Modeling architecture - Loss Function description
* Loss function optimizer
* Accuracy and Convergence test
* Example code
* Results description
* Second project - Modeling cars fuel efficiency with non linear regression
* Dataset description and loading
* Dataset preprocessing
* Modeling architecture
* Convergency test
* Results description
* Third project - Learning to classify wines: Multiclass classification
* Dataset description and loading
* Dataset preprocessing
* Modeling architecture
* Loss function description
* Loss function optimizer
* Convergence test

* ### 6. Convolutional Neural Networks
* Origin of convolutional neural networks
* Getting started with convolution
* Continuous convolution
* Discrete convolution
* Kernels and convolutions
* Interpretation of the convolution operations
* Applying convolution in TensorFlow
* Other convolutional operations
* Sample code - applying convolution to a grayscale image
* Sample kernels results
* Subsampling operation - pooling
* Properties of subsampling layers
* Invariance property
* Subsampling layers implementation performance.
* Applying pool operations in TensorFlow
* Other pool operations
* Sample code
* Improving efficiency - dropout operation
* Applying the dropout operation in TensorFlow
* Sample code
* Convolutional type layer building methods
* Convolutional layer
* Subsampling layer
* Example 1 - MNIST digit classification
* Dataset description and loading
* Dataset preprocessing
* Modelling architecture
* Loss function description
* Loss function optimizer
* Accuracy test
* Result description
* Example 2 - image classification with the CIFAR10 dataset
* Dataset description and loading
* Dataset preprocessing
* Modelling architecture
* Loss function description and optimizer
* Training and accuracy tests
* Results description

* ### 7. Recurrent Neural Networks and LSTM
* Recurrent neural networks
* Exploding and vanishing gradients
* LSTM neural networks
* The gate operation - a fundamental component
* Operation steps
* Part 1 - set values to forget (input gate)
* Part 2 - set values to keep, change state
* Part 3 - output filtered cell state
* Other RNN architectures
* TensorFlow LSTM useful classes and methods
* class tf.nn.rnn_cell.BasicLSTMCell
* class MultiRNNCell(RNNCell)
* learn.ops.split_squeeze(dim, num_split, tensor_in)
* Example 1 - univariate time series prediction with energy consumption data
* Dataset description and loading
* Dataset preprocessing
* Modelling architecture
* Loss function description
* Convergency test
* Results description
* Example 2 - writing music "a la" Bach
* Character level models
* Character sequences and probability representation
* Encoding music as characters - the ABC music format
* ABC format data organization
* Useful libraries and methods
* Saving and restoring variables and models
* Loading and saving pseudocode
* Variable saving
* Variable restoring
* Dataset description and loading
* Network Training
* Dataset preprocessing
* Vocabulary definition
* Modelling architecture
* Loss function description
* Stop condition

* ### 8. Deep Neural Networks
* Deep neural network definition
* Deep network architectures through time
* LeNet 5
* Alexnet
* Main features
* The original inception model
* GoogLenet (Inception V1)
* Batch normalized inception (V2)
* Inception v3
* Residual Networks (ResNet)
* Other deep neural network architectures
* Example - painting with style - VGG style transfer
* Useful libraries and methods
* Dataset description and loading
* Dataset preprocessing
* Modeling architecture
* Loss functions
* Content loss function
* Style loss function
* Loss optimization loop
* Convergency test
* Program execution