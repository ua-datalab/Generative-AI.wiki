

## Hugging Face Transformers 

***

### Overview of NLP and Hugging Face Transformers session

**1. Introduction to NLP:**
Natural Language Processing (NLP) is a field at the intersection of linguistics, computer science, and artificial intelligence. It focuses on the interaction between computers and human languages, enabling machines to understand, interpret, and generate human language. NLP powers applications like language translation, sentiment analysis, chatbots, and more.

**2. Main NLP Tasks:**
- **Text Classification:** Assigning categories or labels to text (e.g., spam detection, sentiment analysis).
- **Named Entity Recognition (NER):** Identifying and classifying entities (e.g., names, locations, dates) in text.
- **Machine Translation:** Translating text from one language to another.
- **Question Answering:** Finding answers to questions within a text.
- **Text Summarization:** Generating a concise summary of a longer text.
- **Part-of-Speech (POS) Tagging:** Labeling words in a sentence with their parts of speech (e.g., noun, verb, adjective).
- **Speech Recognition:** Converting spoken language into text.
- **Language Modeling:** Predicting the next word in a sentence or generating text.

**3. Advantages of Hugging Face Transformers:**
- **Pre-trained Models:** Access to a vast library of pre-trained models that can be fine-tuned for specific tasks, reducing the need for large amounts of labeled data.
- **Ease of Use:** User-friendly APIs that simplify model deployment and integration into applications.
- **State-of-the-Art Performance:** Many models in the Hugging Face library achieve cutting-edge performance on various NLP tasks.
- **Community and Support:** A large, active community and extensive documentation provide strong support for developers.
- **Flexibility:** Support for a wide range of tasks, including text classification, question answering, translation, and more.
- **Interoperability:** Integration with popular deep learning frameworks like PyTorch and TensorFlow.

**4. Learning Resources:**
- **Books:**
  - "Speech and Language Processing" by Daniel Jurafsky and James H. Martin.
  - "Natural Language Processing with Python" by Steven Bird, Ewan Klein, and Edward Loper.
  - "Transformers for Natural Language Processing" by Denis Rothman.
- **Online Courses:**
  - [Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning) by Andrew Ng on Coursera (includes NLP-focused modules).
  - [Hugging Face Course](https://huggingface.co/course/chapter1) – A comprehensive guide to NLP with Transformers.
- **Documentation:**
  - [Hugging Face Transformers Documentation](https://huggingface.co/transformers/).
  - [spaCy Documentation](https://spacy.io/).
  - [NLTK Documentation](https://www.nltk.org/).
- **Tutorials and Blogs:**
  - [Hugging Face Blog](https://huggingface.co/blog) – Insights, tutorials, and updates on NLP and Transformers.
  - [Towards Data Science](https://towardsdatascience.com/) – Articles on NLP and AI.

**5. Factual References:**
- Vaswani, A., et al. (2017). Attention is All You Need. *arXiv preprint arXiv:1706.03762*.
- Devlin, J., et al. (2019). BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding. *arXiv preprint arXiv:1810.04805*.
- Radford, A., et al. (2019). Language Models are Unsupervised Multitask Learners. *OpenAI*.

This workshop will introduce participants to the foundational concepts of NLP, the various tasks it encompasses, and how Hugging Face Transformers can be leveraged to tackle these tasks efficiently.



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


## References

### NLP
* [NLP Course](https://huggingface.co/learn/nlp-course/chapter1/1). Hugging Face.
* [Mastering NLP with Hugging Face Transformers: Unveiling the Power of Pipelines](https://medium.com/@roshikanayanadhara/mastering-nlp-with-hugging-face-transformers-unveiling-the-power-of-pipelines-fb332aa8fb36). Roshika Nayanadhara. Medium, 2023.
* [Fine-Tune ViT for Image Classification with 🤗 Transformers](https://huggingface.co/blog/fine-tune-vit). Nate Raw. Hugging Face.
* [Attention Is All You Need](https://arxiv.org/abs/1706.03762). [arXiv:1706.03762v7](https://arxiv.org/abs/1706.03762v7) [cs.CL], 2017.
* [BERT - [Pre-training of Deep Bidirectional Transformers for Language Understanding](https://arxiv.org/abs/1810.04805)](https://vishalramesh.substack.com/p/bert-read-a-paper-811b836141e9?s=w). Vishal R. [Machine Learning - The Science, The Engineering, and The Ops](https://vishalramesh.substack.com/), 2020.


***


Created: 08/16/2024 (C. Lizárraga); 
Last update: 08/16/2024 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)

