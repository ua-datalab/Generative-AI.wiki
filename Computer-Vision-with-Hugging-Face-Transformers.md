
```
import torch
from PIL import Image
from transformers import AutoTokenizer, ViTFeatureExtractor, AutoModelForImageClassification

# Basic notions: computer vision, image preprocessing, image classification
# Advantages of Hugging Face Transformers for CV: pre-trained models, transfer learning
# Trends: vision transformers, object detection, image generation

# Load a pre-trained model and feature extractor
feature_extractor = ViTFeatureExtractor.from_pretrained("google/vit-base-patch16-224-in21k")
model = AutoModelForImageClassification.from_pretrained("google/vit-base-patch16-224-in21k")

# Load a dataset (e.g., CIFAR10)
from torchvision import datasets, transforms

transform = transforms.Compose([
    transforms.Resize(224),
    transforms.ToTensor(),
    transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5)),
])

trainset = datasets.CIFAR10(root='./data', train=True, download=True, transform=transform)
trainloader = torch.utils.data.DataLoader(trainset, batch_size=4, shuffle=True, num_workers=2)

# Preprocess the data
def preprocess_image(image):
    inputs = feature_extractor(images=image, return_tensors="pt")
    return inputs

# Fine-tune the model
# ... (similar to NLP fine-tuning)

# Activity: Try different image classification datasets and experiment with data augmentation.

```


## References for Computer Vision

* [A complete Hugging Face tutorial: how to build and train a vision transformer](https://theaisummer.com/hugging-face-vit/). [Sergios Karagiannakos](https://theaisummer.com/author/Sergios-Karagiannakos/), 2021.
* [Training a Classifier](https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html). [Deep Learning with PyTorch: A 60 Minute Blitz](https://pytorch.org/tutorials/beginner/deep_learning_60min_blitz.html). Pytorch.org. 
* [Training an object detector from scratch in PyTorch](https://pyimagesearch.com/2021/11/01/training-an-object-detector-from-scratch-in-pytorch/). [Devjyoti Chakraborty](https://pyimagesearch.com/author/devjyoti/), 2021.
* [HARK-OPENCV](https://hark.jp/packages/opencv/].


***


Created: 08/16/2024 (C. Lizárraga); 
Last update: 08/16/2024 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
