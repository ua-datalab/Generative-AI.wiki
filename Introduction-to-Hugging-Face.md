# What is Hugging Face about?

<img src="https://huggingface.co/datasets/huggingface/brand-assets/resolve/main/hf-logo-with-title.png" width=640>

***

[Hugging Face](https://huggingface.co/models/) is an open-source platform for [machine learning (ML)](https://en.wikipedia.org/wiki/Machine_learning), [natural language processing (NLP)](https://en.wikipedia.org/wiki/Natural_language_processing), [computer vision](https://en.wikipedia.org/wiki/Computer_vision), and audio, that allows users to create, train, and deploy [AI models](https://en.wikipedia.org/wiki/Artificial_intelligence). It's also a collaborative community where developers can share and test their work. [Hugging Face](https://huggingface.co) is sometimes called the "GitHub of machine learning".

***

## Transformers

[Transformers](https://en.wikipedia.org/wiki/Transformer_(deep_learning_architecture)) are a form of [neural network](https://en.wikipedia.org/wiki/Neural_network_(machine_learning)) architecture used in [machine learning](https://en.wikipedia.org/wiki/Machine_learning). They transform input data into a format that a model can process by learning the context and relationships within sequential data. Transformers employ strategies known as [attention](https://en.wikipedia.org/wiki/Attention_(machine_learning)) or self-attention to discern how data components influence and rely on each other. For instance, a transformer model can comprehend a word's meaning by evaluating the preceding and following words. This capability allows the model to accurately translate words, even when they have multiple meanings.

Transformers represent an evolution of the encoder-decoder architecture. Originally, they were developed for neural machine translation. Their applications range widely, encompassing tasks such as text and speech translation, DNA and protein understanding, drug discovery, and medical research.

### Running your first Jupyter Notebook using Hugging Face Transformers Libraries.

1. Open a Jupyter Notebook, and install the required libraries

```
!pip install -q torch
!pip install -q transformers

```
2. Next, import the `AutoTokenizer` and `AutoModelForCausalLM` classes from transformers

```
from transformers import AutoTokenizer, AutoModelForCausalLM

```
Think of Classes as code recipes for creating Objects. With these Classes we will create two Object: a `model` and a `tokenizer` Object.

3. Now, we define the model we want to use defining the variable. For example, we can use Microsoft's Phi-2 model, 

```
model_id = "microsoft/phi-2"
```

4. With this in mind, we create a model object and load the model:

```
model = AutoModelForCausalLM.from_pretrained(model_id)
```

where the method `.from_pretrained` from the Class `AutoModelForCausalLM` creates the object `model`.   

5. Created a tokenizer object and load the tokenizer by writing the instruction:

```
tokenizer = AutoTokenizer.from_pretrained(model_id, add_eos_token=True, padding_side='left')

```
A tokenizer is a tool that splits sentences into smaller pieces of text (tokens) and assigns each token a numeric value called an input id. Models only understand numbers, and each model has it's own tokenizer vocabulary.

6. Create the inputs for the model to process.

```
input_text = "Who are you?"
input_ids = tokenizer(input_text, return_tensors="pt")

```
7. Run generation and decode the output

```
outputs = model.generate(input_ids["input_ids"], max_new_tokens=100)
decoded_outputs = tokenizer.decode(outputs[0])
print(decoded_outputs)

```

Models only understand numbers, so when we provided our `input_ids` as vectors it returned an output in the same format. To return those outputs to text we need to reverse the initial encoding we did using the tokenizer.


***

**See Jupyter Notebook Example: [Introduction to Hugging Face](https://data.cyverse.org/dav-anon/iplant/home/clizarraga/Notebooks/Intro2HF_Transformers.ipynb)**

***

Created: 06/11/2024 (C. Lizárraga); Last update: 06/11/2024 (C. Lizárraga)

[DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona.

<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)


<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">
