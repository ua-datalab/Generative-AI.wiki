

## Hugging Face Transformers Documentation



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

