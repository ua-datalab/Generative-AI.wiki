
## Overview of Computer Vision and Hugging Face Transformers

<img src="https://images.unsplash.com/photo-1717501219291-29f30b728f86?q=80&w=1932&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=840>

(Credit: [Google DeepMind](https://unsplash.com/@googledeepmind). Unsplash.com)

***

>[!tip]
> :computer: [**Please see this slide presentation**](https://docs.google.com/presentation/d/1SG5EqJ1Yi7nd5vIWijPnRBwPe5Yi1yiUyqy77poYk1s/edit?usp=sharing)

***

### 1. Introduction to Computer Vision

[Computer Vision (CV)](https://en.wikipedia.org/wiki/Computer_vision) is a field of artificial intelligence that enables machines to interpret and make decisions based on visual data, such as images and videos. The goal is to simulate the way humans see and understand the world. CV powers applications like [facial recognition](https://en.wikipedia.org/wiki/Facial_recognition_system), [object detection](https://en.wikipedia.org/wiki/Object_detection), and image classification.

### 2. Main Computer Vision Tasks

- [**Image Classification:**](https://en.wikipedia.org/wiki/Contextual_image_classification) Assigning a label or category to an image (e.g., identifying whether an image contains a cat or a dog). (See [HF Tutorial](https://huggingface.co/docs/transformers/en/tasks/image_classification)).
- [**Object Detection:**](https://en.wikipedia.org/wiki/Object_detection) Identifying and localizing objects within an image (e.g., detecting multiple objects in a single image with bounding boxes). (See [HF Tutorial](https://huggingface.co/docs/transformers/en/tasks/object_detection)).
- [**Semantic Segmentation:**](https://en.wikipedia.org/wiki/Image_segmentation) Classifying each pixel in an image into a category (e.g., distinguishing between the background and different objects). (See [HF Tutorial](https://huggingface.co/docs/transformers/en/tasks/semantic_segmentation)).
- [**Instance Segmentation:**](https://en.wikipedia.org/wiki/Image_segmentation) Identifying individual instances of objects in an image, providing pixel-level masks for each object. (See [HF Tutorial](https://huggingface.co/docs/transformers/v4.44.2/en/tasks/semantic_segmentation#types-of-segmentation)).
- [**Image Generation:**](https://en.wikipedia.org/wiki/Text-to-image_model) Creating new images from a dataset or based on a given input (e.g., generating high-resolution images from text descriptions). (See [HF Tutorial]()).
- [**Face Recognition:**](https://en.wikipedia.org/wiki/Facial_recognition_system) Identifying or verifying a person based on facial features from an image. (See [HF Tutorial]()).
- [**Pose Estimation:**](https://en.wikipedia.org/wiki/3D_pose_estimation) Predicting the pose or position of a person or object in an image. (See [HF Tutorial]()).
- [**Optical Character Recognition (OCR):**](https://en.wikipedia.org/wiki/Optical_character_recognition) Converting text from images into machine-encoded text. (See [HF Tutorial](https://huggingface.co/docs/transformers/v4.44.2/en/model_summary#mm-encoder-decoder)).

### 3. Advantages of Hugging Face Transformers for Computer Vision

- [**Vision Transformers (ViT):**](https://aman.ai/primers/ai/vit/) Hugging Face supports Vision Transformers, which apply the Transformer architecture to image data, enabling state-of-the-art performance on tasks like image classification and segmentation.
- [**Pre-trained Models:**](https://aman.ai/primers/ai/vision-language-models/) Access to pre-trained models that can be fine-tuned for specific CV tasks, reducing the need for extensive computational resources and labeled data.
- **Interdisciplinary Application:** Integration of vision and language tasks (e.g., image captioning, visual question answering) using multi-modal transformers.
- **Ease of Use:** User-friendly APIs make it simple to apply complex models to CV tasks without needing to build them from scratch.
- **Community Support:** Extensive documentation and a large community contribute to a rich ecosystem for developers working on CV tasks.
- **Flexibility:** [Models like CLIP (Contrastive Language–Image Pretraining)](https://aman.ai/primers/ai/CLIP/) allow for innovative tasks such as [zero-shot image classification](https://aman.ai/primers/ai/CLIP/#zero-shot-clip), where models can classify images without task-specific training data.

### 4. Learning Resources
- **Books:**
  - "Deep Learning for Computer Vision" by Rajalingappaa Shanmugamani.
  - "Computer Vision: Algorithms and Applications" by Richard Szeliski.
  - "Hands-On Computer Vision with TensorFlow 2" by Benjamin Planche and Eliot Andres.
- **Papers:**
  - [Papers with Code: Computer Vision](https://paperswithcode.com/area/computer-vision)
- **Online Courses:**
  - [Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning) by Andrew Ng on Coursera (includes a module on CV).
  - [Stanford CS231n: Deep Learning for Computer Vision](http://cs231n.stanford.edu/) – A comprehensive course on computer vision.
  - [Hugging Face Course](https://huggingface.co/course/chapter5) – Specific chapters on Vision Transformers and CV tasks.
- **Documentation:**
  - [Hugging Face Vision Documentation](https://huggingface.co/docs/transformers/model_doc/vit) – Information on using Vision Transformers with Hugging Face.
  - [OpenCV Documentation](https://docs.opencv.org/) – Extensive documentation on the popular OpenCV library for computer vision.
- **Tutorials and Blogs:**
  - [Deep Learning for Computer Vision](https://www.run.ai/guides/deep-learning-for-computer-vision). Run.AI  
  - [Deep Learning For Computer Vision: Essential Models and Practical Real-World Applications](https://opencv.org/blog/deep-learning-with-computer-vision/). Farooq Alvi. OpenCV.
  - [Hugging Face Blog - Computer Vision](https://huggingface.co/blog?tag=cv) – Articles on the latest advancements in CV with Transformers.
  - [Overview of Vision Language Models](https://aman.ai/primers/ai/VLM/). Aman.AI. 

### 5. General References
- Dosovitskiy, A., et al. (2021). [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale](https://arxiv.org/abs/2010.11929v2). *arXiv preprint arXiv:2010.11929*.
- Radford, A., et al. (2021). [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020v1). *arXiv preprint arXiv:2103.00020*.
- He, K., et al. (2016). [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385v1). *arXiv preprint arXiv:1512.03385v1*.
* [A complete Hugging Face tutorial: how to build and train a vision transformer](https://theaisummer.com/hugging-face-vit/). [Sergios Karagiannakos](https://theaisummer.com/author/Sergios-Karagiannakos/), 2021.
* [Training a Classifier](https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html). [Deep Learning with PyTorch: A 60 Minute Blitz](https://pytorch.org/tutorials/beginner/deep_learning_60min_blitz.html). Pytorch.org. 
* [Training an object detector from scratch in PyTorch](https://pyimagesearch.com/2021/11/01/training-an-object-detector-from-scratch-in-pytorch/). [Devjyoti Chakraborty](https://pyimagesearch.com/author/devjyoti/), 2021.
* [HARK-OPENCV](https://hark.jp/packages/opencv/).


### 6. Jupyter Notebook Examples

> [!note]
> :notebook_with_decorative_cover: Read and execute the next [**Jupyter Notebook example**](https://github.com/ua-datalab/Generative-AI/blob/main/Notebooks/HuggingFace_CV.ipynb) in Google Colab.

This workshop will introduce participants to the core concepts of Computer Vision, the various tasks it involves, and how Hugging Face Transformers can be effectively utilized to advance these tasks.

***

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

***


Created: 08/16/2024 (C. Lizárraga); 
Last update: 09/12/2024 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
