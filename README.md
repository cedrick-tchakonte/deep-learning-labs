# Deep learning labs: CNNs in PyTorch

Lab notebooks from the **Deep Learning** course (CSC_5AI06) at Institut Polytechnique de Paris, 2026.
The labs were originally created by Alasdair Newson; the notebooks start from the teachers' templates,
and the code, the runs and the answers are mine. The input images used by the style transfer and
Deep Dream labs are not included.

| Notebook | What it does | Main result |
|---|---|---|
| [01_cnn_classification_mnist_cifar10](01_cnn_classification_mnist_cifar10.ipynb) | A CNN classifier written and trained in PyTorch, first on MNIST, then on CIFAR-10. | Test accuracy 94.3% on MNIST and 48.1% on CIFAR-10 with the same small network. |
| [02_deep_dream_and_adversarial_examples](02_deep_dream_and_adversarial_examples.ipynb) | Deep Dream with a pretrained VGG: gradient ascent on the activations of chosen layers. Then adversarial examples that push an image towards a target class. | |
| [03_neural_style_transfer](03_neural_style_transfer.ipynb) | Gatys et al.'s style transfer with a pretrained VGG19: content loss on deep features, style loss on Gram matrices. | |
| [04_super_resolution](04_super_resolution.ipynb) | A CNN that doubles the resolution of MNIST digits (14×14 to 28×28), compared with linear interpolation. | Test MSE 0.0047 for the CNN against 0.091 for linear interpolation. |

The large figures of the Deep Dream and style transfer notebooks were re-encoded as JPEG so that GitHub can display them.
