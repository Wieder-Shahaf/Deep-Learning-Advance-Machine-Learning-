# Deep Learning

What can a network learn when its labels are random? One PyTorch experiment assigns random binary labels to 128 MNIST training images and tracks training and test accuracy over time. The learning curves make the difference between memorization and generalization visible. [Open the experiment and plots](FC%20%26%20RNNs.ipynb)

![Training loss falls as test loss rises; training accuracy reaches 100% and test accuracy settles near 43%.](docs/mnist-learning-curves.png)

*Saved notebook run, epoch 100. The network fit all 128 random training labels. On 128 different digits scored against their true odd/even labels, accuracy was 42.97%.*

| Question | Work to inspect |
|---|---|
| What does a convolutional network learn from images? | Train a CNN on dog-emotion images, then inspect a pretrained VGG16’s predictions and first-layer activations. [Vision notebook](CNN.ipynb) |
| How does a recurrent model handle text? | Compare a vanilla RNN with a gated recurrent model on emotion classification. The notebook includes the tokenization pipeline and confusion matrix. [Sequence models](FC%20%26%20RNNs.ipynb) |
| How stable are learned image representations? | Explore robustness on Street View House Numbers and contrastive learning with augmented inputs. [Robustness and contrastive learning](Adversarial%20Attacks%20and%20Training%20on%20SVHN%20%26%20Contrastive%20Learning.ipynb) |
| How do generated images change during training? | Read the DCGAN experiment on Tiny ImageNet. [Written report (PDF)](Generative%20Adversarial%20Networks.pdf) |

**Reading the notebooks.** Start with the saved outputs on GitHub. To rerun the vision exercises, use PyTorch and torchvision and supply the course image folders referenced under `hw1_data/`.
