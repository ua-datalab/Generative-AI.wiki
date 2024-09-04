

## Hugging Face Transformers 

<img src="https://images.unsplash.com/photo-1717501220374-9f4b2a3a60c9?q=80&w=1652&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=800>

(Credit: [Google DeepMind](https://unsplash.com/@googledeepmind), Unsplash.com)
***
You may want to check: **[Introduction to Hugging Face](https://github.com/ua-datalab/Generative-AI/wiki/Introduction-to-Hugging-Face)**
***

## Overview of NLP and [Hugging Face Transformers](https://huggingface.co/docs/transformers/en/index) session

### 1. Introduction to NLP

[Natural Language Processing (NLP)](https://en.wikipedia.org/wiki/Natural_language_processing) is a field at the intersection of linguistics, computer science, and artificial intelligence. It focuses on the interaction between computers and human languages, enabling machines to understand, interpret, and generate human language. NLP powers applications like [language translation](https://en.wikipedia.org/wiki/Machine_translation), [sentiment analysis](https://en.wikipedia.org/wiki/Sentiment_analysis), [chatbots](https://en.wikipedia.org/wiki/Chatbot), and more.

### 2. Main NLP Tasks

- **[Text classification](https://en.wikipedia.org/wiki/Document_classification):** Assigning categories or labels to text (e.g., spam detection, sentiment analysis). (See [HF Tutorial](https://huggingface.co/docs/transformers/en/tasks/sequence_classification)). 
- **[Named-entity recognition (NER)](https://en.wikipedia.org/wiki/Named-entity_recognition):** Identifying and classifying entities (e.g., names, locations, dates) in text. (See [HF Tutorial](https://huggingface.co/docs/transformers/en/tasks/token_classification)). 
- **[Machine translation](https://en.wikipedia.org/wiki/Machine_translation):** Translating text from one language to another. (See [HF Tutorial](https://huggingface.co/docs/transformers/en/tasks/translation)). 
- **[Question answering](https://en.wikipedia.org/wiki/Question_answering):** Finding answers to questions within a text. (See [HF Tutorial](https://huggingface.co/docs/transformers/en/tasks/question_answering)). 
- **[Text summarization](https://en.wikipedia.org/wiki/Automatic_summarization):** Generating a concise summary of a longer text. (See [HF Tutorial](https://huggingface.co/docs/transformers/en/tasks/summarization)). 
- **[Part-of-speech (POS) tagging](https://en.wikipedia.org/wiki/Part-of-speech_tagging):** Labeling words in a sentence with their parts of speech (e.g., noun, verb, adjective). (See [HF Tutorial]()). 
- **[Speech Recognition](https://en.wikipedia.org/wiki/Speech_recognition):** Converting spoken language into text. (See [HF Tutorial](https://huggingface.co/docs/transformers/en/tasks/asr)). 
- **[Language modeling](https://en.wikipedia.org/wiki/Language_model):** Predicting the next word in a sentence or generating text. (See [HF Tutorial](https://huggingface.co/docs/transformers/en/tasks/language_modeling)). 

### 3. Advantages of [Hugging Face Transformers](https://huggingface.co/docs/transformers/en/index)

- **[Pre-trained Models](https://en.wikipedia.org/wiki/Generative_pre-trained_transformer):** Access to a vast library of pre-trained models that can be fine-tuned for specific tasks, reducing the need for large amounts of labeled data.
- **Ease of Use:** User-friendly APIs that simplify model deployment and integration into applications.
- **State-of-the-Art Performance:** Many models in the [Hugging Face library](https://huggingface.co/) achieve cutting-edge performance on various NLP tasks.
- **Community and Support:** A large, active community and extensive documentation strongly support developers.
- **Flexibility:** Support for a wide range of tasks, including text classification, question answering, translation, and more.
- **Interoperability:** Integration with popular [deep learning frameworks](https://developer.nvidia.com/deep-learning-frameworks) like [PyTorch](https://pytorch.org/get-started/locally/) and [TensorFlow](https://www.tensorflow.org/).

### 4. Learning Resources
#### Books
  - [Speech and Language Processing. An Introduction to Natural Language Processing,
Computational Linguistics, and Speech Recognition
with Language Models](https://web.stanford.edu/~jurafsky/slp3/) | [PDF draft 3ed, Aug 2024](https://web.stanford.edu/~jurafsky/slp3/ed3bookaug20_2024.pdf). Daniel Jurafsky and James H. Martin.
  - [Natural Language Processing with Python](https://www.nltk.org/book/). Steven Bird, Ewan Klein, and Edward Loper.
  - [Transformers for Natural Language Processing](https://github.com/Denis2054/Transformers-for-NLP-2nd-Edition). Denis Rothman.

#### Papers
  - [Papers with Code: Natural Language Processing](https://paperswithcode.com/area/natural-language-processing) 

#### Online Courses
  - [Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning) by Andrew Ng on Coursera (includes NLP-focused modules).
  - [Hugging Face Course](https://huggingface.co/course/chapter1) – A comprehensive guide to NLP with Transformers.
  - [NLP Course](https://huggingface.co/learn/nlp-course/chapter1/1). Hugging Face.

#### Documentation
  - [Hugging Face Transformers Documentation](https://huggingface.co/transformers/).
  - [spaCy Documentation](https://spacy.io/).
  - [NLTK Documentation](https://www.nltk.org/).

#### Tutorials and Blogs
  - [Hugging Face Blog](https://huggingface.co/blog) – Insights, tutorials, and updates on NLP and Transformers. 
  - [Natural Language Processing with Transformers](https://www.oreilly.com/library/view/natural-language-processing/9781098136789/ch01.html). | [Code](https://github.com/nlp-with-transformers/notebooks). [Natural Language Processing with Transformers Book](https://transformersbook.com/). Lewis Tunstall, Leandro von Werra, and Thomas Wolf. O'Rielly.  
  - [Mastering NLP with Hugging Face Transformers: Unveiling the Power of Pipelines](https://medium.com/@roshikanayanadhara/mastering-nlp-with-hugging-face-transformers-unveiling-the-power-of-pipelines-fb332aa8fb36). Roshika Nayanadhara. Medium, 2023.
  - [How to Use Hugging Face Pipelines?](https://towardsai.net/p/l/how-to-use-hugging-face-pipelines). Towards AI. 
  - [Primers: NLP Tasks](https://aman.ai/primers/ai/nlp-tasks/). [Aman.ai](https://aman.ai/primers/ai/).
  - [Primers: Transformers](https://aman.ai/primers/ai/transformers/). [Aman.ai](https://aman.ai/primers/ai/).
  - [Towards Data Science](https://towardsdatascience.com/) – Articles on NLP and AI.


### 5. General References
- Vaswani, A., et al. (2017). [Attention is All You Need](https://arxiv.org/abs/1706.03762v7). *arXiv preprint arXiv:1706.03762*.
- Devlin, J., et al. (2019). [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://arxiv.org/abs/1810.04805v2). *arXiv preprint arXiv:1810.04805*.
- Radford, A., et al. (2019). [Language Models are Unsupervised Multitask Learners](https://paperswithcode.com/paper/language-models-are-unsupervised-multitask). *OpenAI*.

This workshop will introduce participants to the foundational concepts of NLP, its various tasks, and how [Hugging Face Transformers](https://huggingface.co/docs/transformers/en/index) can be leveraged to tackle these tasks efficiently.

### 6. Jupyter Notebook example

Open and run the following [Jupyter Notebook in Google Colab](https://github.com/ua-datalab/Generative-AI/blob/main/Notebooks/HuggingFace_NLP.ipynb).


***


```
import torch
from transformers import AutoTokenizer, AutoModelForSequenceClassification

# Basic notions: NLP, tokenization, transformers, fine-tuning
# Advantages of Hugging Face Transformers: pre-trained models, easy-to-use API, community
# Trends: large language models, generative AI, transfer learning

# Load a pre-trained tokenizer and model
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
model = AutoModelForSequenceClassification.from_pretrained("bert-base-uncased")

# Load a dataset (e.g., IMDB sentiment analysis)
from datasets import load_dataset

dataset = load_dataset("imdb")

# Preprocess the data
def preprocess_function(examples):
    return tokenizer(examples["text"], padding="max_length", truncation=True)

tokenized_datasets = dataset.map(preprocess_function, batched=True)

# Fine-tune the model
from transformers import Trainer, TrainingArguments

training_args = TrainingArguments(
    output_dir="./results",
    evaluation_strategy="epoch",
    save_strategy="epoch",
    num_train_epochs=3,
    per_device_train_batch_size=16,
    per_device_eval_batch_size=16,
    warmup_steps=500,
    weight_decay=0.01,
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized_datasets["train"],
    eval_dataset=tokenized_datasets["validation"],
)

trainer.train()

# Activity: Experiment with different pre-trained models and hyperparameters.
```


***


Created: 08/16/2024 (C. Lizárraga); 
Last update: 08/26/2024 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)

