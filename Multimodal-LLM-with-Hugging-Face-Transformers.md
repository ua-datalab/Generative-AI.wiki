
## Overview of Multimodal LLM and Hugging Face Transformers 

<img src="https://images.unsplash.com/photo-1692606526493-1001fff5afcc?q=80&w=1931&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=840>

***

> [!tip]
> Please see [**this slide presentation**](https://docs.google.com/presentation/d/1OzlasiY5ZhwfruZn58Kgnslgfy6C1BkGBMNqXjr3O44/edit?usp=sharing)

***

### 1. Introduction to Multimodal LLM
Multimodal [Large Language Models (LLMs)](https://en.wikipedia.org/wiki/Large_language_model) are advanced AI systems capable of processing and generating content across multiple data modalities, such as text, images, audio, and video. These models are designed to understand and generate complex interactions between different types of data, enabling tasks that require a combination of these modalities, such as generating descriptive text from an image or answering questions based on both text and images.

### 2. Main Multimodal LLM Tasks
- [**Image Captioning:**](https://en.wikipedia.org/wiki/Natural_language_generation#Image_captioning) Automatically generating descriptive text for an image.
- [**Visual Question Answering (VQA):**](https://en.wikipedia.org/wiki/Question_answering) Answering questions about an image based on its content.
- [**Text-to-Image Generation:**](https://en.wikipedia.org/wiki/Text-to-image_model) Creating images from text descriptions (e.g., using models like DALL-E).
- **Image-to-Text Generation:** Generating textual descriptions or stories from images.
- [**Speech-to-Text and Text-to-Speech:**](https://en.wikipedia.org/wiki/Speech_recognition) Converting spoken language into text or vice versa.
- [**Audio-Visual Analysis:**](https://en.wikipedia.org/wiki/Audiovisual) Understanding and generating responses based on both audio and visual inputs, such as in video content.
- [**Cross-Modal Retrieval:**](https://en.wikipedia.org/wiki/Crossmodal) Retrieving relevant data (e.g., images) based on a query in a different modality (e.g., text).
- [**Multimodal Sentiment Analysis:**](https://en.wikipedia.org/wiki/Multimodal_sentiment_analysis) Determining sentiment by analyzing both text and visual elements together.

### 3. Advantages of Hugging Face Transformers for Multimodal LLM Tasks
- **Versatility:** Hugging Face provides models that can handle multiple modalities, enabling the development of complex applications like VQA or image captioning with minimal setup.
- **Pre-trained Multimodal Models:** Access to state-of-the-art pre-trained models like CLIP, DALL-E, and others that can be fine-tuned for specific multimodal tasks, saving time and computational resources.
- **Unified API:** A consistent and user-friendly API that allows for easy integration of multimodal tasks, making it simpler to build and deploy multimodal applications.
- **Extensive Documentation and Tutorials:** Comprehensive resources for learning and troubleshooting multimodal tasks, backed by a large community of developers and researchers.
- **Cross-Modal Interoperability:** Models that seamlessly integrate text, images, and other data types, enabling innovative applications that require understanding multiple data types together.
- **Rapid Prototyping:** The ability to quickly prototype multimodal applications by leveraging pre-built models and pipelines.

### 4. Learning Resources
- **Books:**
  - ["Deep Learning for Computer Vision"](https://www.google.com/books/edition/Deep_Learning_for_Computer_Vision/6tRJDwAAQBAJ?hl=en&gbpv=0) by Rajalingappaa Shanmugamani (covers some multimodal aspects).
  - ["Speech and Language Processing"](https://web.stanford.edu/~jurafsky/slp3/) by Daniel Jurafsky and James H. Martin (includes multimodal LLM aspects) ([PDF](https://web.stanford.edu/~jurafsky/slp3/ed3book.pdf)).
  - ["Transformers for NLP and Computer Vision"](https://github.com/Denis2054/Transformers-for-NLP-and-Computer-Vision-3rd-Edition), 3rd Ed.  by Denis Rothman (includes chapters on multimodal tasks).
- **Online Courses:**
  - [Hugging Face Course](https://huggingface.co/course/chapter7) – Specific chapters on multimodal models and tasks.
  - [Stanford CS231n](http://cs231n.stanford.edu/) – Convolutional Neural Networks for Visual Recognition (touches on multimodal learning).
  - [Coursera Multimodal Machine Learning Specialization](https://www.coursera.org/specializations/multimodal-machine-learning) – Focused on multimodal learning.
- **Documentation:**
  - [Hugging Face Multimodal Documentation](https://huggingface.co/docs/transformers/main/en/multimodal) – Guidelines on using Hugging Face for multimodal tasks.
  - [OpenAI CLIP Documentation](https://openai.com/research/clip) – Details on the CLIP model for image-text multimodal tasks.
- **Tutorials and Blogs:**
  - [Hugging Face Blog](https://huggingface.co/blog) – Updates and tutorials on multimodal models and applications.
  - [Papers with Code](https://paperswithcode.com/) – Latest research and code implementations in multimodal learning.

### 5. References
- Radford, A., et al. (2021). [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020v1). *arXiv preprint arXiv:2103.00020*.
- Ramesh, A., et al. (2021). [Zero-Shot Text-to-Image Generation](https://arxiv.org/abs/2102.12092v2). *arXiv preprint arXiv:2102.12092*.
- Tsai, Y.-H. H., et al. (2019). [Multimodal Transformer for Unaligned Multimodal Language Sequences](https://arxiv.org/abs/1906.00295v1). *arXiv preprint arXiv:1906.00295v1*.
- [Awesome Multimodal Large Language Models](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models). [BradyFU](https://github.com/BradyFU).
- [deepmind/multimodal-perceiver](https://huggingface.co/deepmind/multimodal-perceiver). Hugging Face.
- [Multimodal Challenge](https://aman.ai/multimodal/multimodal-challenges/). Aman.AI.
- [Multimodal Deep Learning](https://paperswithcode.com/task/multimodal-deep-learning). Papers with Code. 
- [Multimodal Emotion Recognition](https://paperswithcode.com/task/multimodal-emotion-recognition). Papers with Code.
- [Multimodal Sentiment Analysis](https://paperswithcode.com/task/multimodal-sentiment-analysis). Papers with Code.
- [Vision Language Models](https://aman.ai/primers/ai/vision-language-models/). Aman.AI.
- [Visual Question Answering (VQA)](https://paperswithcode.com/task/visual-question-answering). Papers with Code. 

***


### 6.- Jupyter Notebook Examples

> [!note]
> 📔 Read and execute the next [Jupyter Notebook](https://github.com/ua-datalab/Generative-AI/blob/main/Notebooks/HuggingFace_Multi_Modal.ipynb) in Google Colab.

You will need to upload the following test files for running the examples notebook in your Colab session:
1. [`test.jpeg`](https://github.com/ua-datalab/Generative-AI/blob/main/Notebooks/test.jpeg)
2. [`harvard.wav`](https://github.com/ua-datalab/Generative-AI/raw/refs/heads/main/Notebooks/harvard.wav)
3. [`twister.wav`](https://github.com/ua-datalab/Generative-AI/raw/refs/heads/main/Notebooks/twister.wav)
4. [`sample.m4a`](https://github.com/ua-datalab/Generative-AI/raw/refs/heads/main/Notebooks/sample.m4a)


This workshop will introduce participants to the foundational concepts of multimodal LLMs, the tasks they enable, and how Hugging Face Transformers can be harnessed to build powerful multimodal applications.

***

```
import torch
from PIL import Image
from transformers import AutoTokenizer, ViTFeatureExtractor, AutoModelForImageAndTextRetrieval

# Basic notions: multimodal learning, image-text matching, fusion
# Advantages of Hugging Face Transformers for multimodal: pre-trained models, flexibility
# Trends: multimodal AI, vision-language models, generative models

# Load a pre-trained model and feature extractor
tokenizer = AutoTokenizer.from_pretrained("clip-vit-base-patch32")
feature_extractor = ViTFeatureExtractor.from_pretrained("clip-vit-base-patch32")
model = AutoModelForImageAndTextRetrieval.from_pretrained("clip-vit-base-patch32")

# Load a dataset (e.g., Flickr30K)
from datasets import load_dataset

dataset = load_dataset("flickr30k-images")

# Preprocess the data
def preprocess_function(examples):
    images = [Image.open(i) for i in examples["file"]]
    inputs = feature_extractor(images=images, return_tensors="pt")
    text_inputs = tokenizer(examples["text"], padding="max_length", truncation=True)
    return {"image": inputs, "text": text_inputs}

tokenized_datasets = dataset.map(preprocess_function, batched=True)

# Fine-tune the model
# ... (similar to NLP and CV fine-tuning)

# Activity: Experiment with different multimodal tasks, such as image captioning or visual question answering.
```

***


Created: 08/16/2024 (C. Lizárraga); 
Last update: 09/18/2024 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
