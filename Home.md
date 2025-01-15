
## Welcome to Exploring the LLM Frontier: From Hugging Face to RAG and Beyond

<img src="https://images.unsplash.com/photo-1677442136019-21780ecad995?q=80&w=1632&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=1024>

(Image credit: [Steve Johnson](https://unsplash.com/@steve_j), Unsplash.com)
***

## What is Generative AI?

[Generative AI](https://en.wikipedia.org/wiki/Generative_artificial_intelligence) models use [deep learning](https://en.wikipedia.org/wiki/Deep_learning) to create new data that's similar to the original. They learn from basic things like text or artwork. [Variational autoencoders](https://en.wikipedia.org/wiki/Variational_autoencoder) were some of the first models to use this ability for images and voice.

[Generative models](https://en.wikipedia.org/wiki/Generative_model) have long been used in [statistics](https://en.wikipedia.org/wiki/Statistical_classification) for numerical data analysis. With the advent of [deep learning](https://en.wikipedia.org/wiki/Deep_learning), these models have been extended to handle complex data types such as images and speech. [Variational autoencoders (VAEs)](https://en.wikipedia.org/wiki/Variational_autoencoder), introduced in 2013, were among the first to achieve this transition. VAEs marked their significance as the first deep learning models to generate realistic images and speech.

### Autoencoders

[Autoencoders](https://en.wikipedia.org/wiki/Autoencoder) function by *encoding* unlabeled data into a simpler format, and then *decoding* it back to its initial form. Regular autoencoders have been used for diverse tasks, such as fixing blurred or damaged images. *Variational* autoencoders improved this by being able to create variations of the original data, not just recreating it.

This skill to create new data sparked a fast-paced series of new technologies, like [generative adversarial networks (GANs)](https://en.wikipedia.org/wiki/Generative_adversarial_network) and [diffusion models](https://en.wikipedia.org/wiki/Diffusion_model). These are able to make even more lifelike — but still fake — images. So, VAEs prepared the way for the generative AI we see today.

Blocks of **encoders** and **decoders** form the basis of these structures, an architecture that also supports today's large language models. Encoders compress a dataset into a dense representation, grouping similar data points closer together in an abstract space. Decoders sample from this space to generate new content while maintaining the most significant features of the dataset.

### Transformers

[Transformers](https://en.wikipedia.org/wiki/Transformer_(deep_learning_architecture)), introduced by Google in 2017 in  a landmark paper
 [“Attention Is All You Need”](https://proceedings.neurips.cc/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf), combined the [encoder-decoder architecture](https://en.wikipedia.org/wiki/Transformer_(deep_learning_architecture)#Encoder-decoder_architecture) with a text-processing mechanism called [attention](https://en.wikipedia.org/wiki/Attention_(machine_learning)) to change how language models were trained. An [encoder](https://en.wikipedia.org/wiki/Transformer_(deep_learning_architecture)#Encoder) converts raw unannotated text into representations known as embeddings; the [decoder](https://en.wikipedia.org/wiki/Transformer_(deep_learning_architecture)#Decoder) takes these embeddings together with previous outputs of the model, and successively predicts each word in a sentence.

Through fill-in-the-blank guessing games, the encoder learns how words and sentences relate to each other, building up a powerful representation of language without anyone having to label parts of speech and other grammatical features. [Transformers](https://en.wikipedia.org/wiki/Transformer_(deep_learning_architecture)), in fact, can be pre-trained at the outset without a particular task in mind. Once these powerful representations are learned, the models can later be specialized — with much less data — to perform a given task.

Transformers revolutionized language processing by handling entire sentences at once, learning word positions and contexts. This allowed faster training and better inference than previous methods like [RNNs](https://en.wikipedia.org/wiki/Recurrent_neural_network) and [LSTMs](https://en.wikipedia.org/wiki/Long_short-term_memory). They eliminated the need for task-specific training, making it possible to pre-train models on large text volumes and fine-tune them for various tasks. Known as [foundation models](https://en.wikipedia.org/wiki/Foundation_model), they can learn from vast unlabeled data, generalizing well to diverse tasks.

Transformers are utilized for [classification](https://en.wikipedia.org/wiki/Statistical_classification), [entity extraction](https://en.wikipedia.org/wiki/Text_mining), [machine translation](https://en.wikipedia.org/wiki/Machine_translation), [automatic summarization](https://en.wikipedia.org/wiki/Automatic_summarization), and [question answering](https://en.wikipedia.org/wiki/Question_answering). They've recently impressed with their ability to generate dialogue and essays. They can be categorized as encoder-only, decoder-only, or encoder-decoder models.

Encoder-only models like [BERT](https://en.wikipedia.org/wiki/BERT_(language_model)) are used in search engines and customer-service bots, including IBM’s Watson Assistant. They're ideal for tasks such as classifying feedback and extracting information from extensive documents. 

Decoder-only models like [GPT](https://en.wikipedia.org/wiki/Generative_pre-trained_transformer) predict the next word without an encoded representation. [OpenAI](https://en.wikipedia.org/wiki/OpenAI) released [GPT-4](https://en.wikipedia.org/wiki/GPT-4), a 1.76 trillion parameter model, in March 2023. Since then, other large models, such as [Google's Gemma](https://huggingface.co/google), [Meta Llama](https://huggingface.co/meta-llama), [Microsoft Phi-3](https://huggingface.co/microsoft), [Mistral AI](https://huggingface.co/mistralai) and [BigScience BLOOM](https://huggingface.co/bigscience/bloom), have emerged.

You can check the [Open LLM Leaderborad](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) at the Hugging Face website to see models performance. 

Models like [Google's T5](https://huggingface.co/google-t5) combine [Google BERT](https://huggingface.co/google-bert) and [OpenAI GPT](https://huggingface.co/openai-community) features. They can perform generative tasks like decoder-only models but are faster and cheaper due to their compact size.

***

### Large Language Models

[Large language models (LLMs)](https://en.wikipedia.org/wiki/Large_language_model) are a category of foundation [language models](https://en.wikipedia.org/wiki/Language_model) trained on immense amounts of data making them capable of understanding and generating [natural language](https://en.wikipedia.org/wiki/Natural_language_processing) and other types of content to perform a wide range of tasks.

LLMs can be used for a variety of tasks, including: [Generating](https://en.wikipedia.org/wiki/Natural_language_generation)and [translating](https://en.wikipedia.org/wiki/Machine_translation) text, [recognizing speech](https://en.wikipedia.org/wiki/Speech_recognition), performing [natural language processing (NLP)](https://en.wikipedia.org/wiki/Natural_language_processing) tasks, creating [chatbots](https://en.wikipedia.org/wiki/Chatbot), summarizing text, and answering questions.

The efficacy of an LLM depends largely on its training process, which includes pre-training the model on massive amounts of text data, such as books, articles, or web pages. 

***
Here you will find a collection for learning resources on Generative AI, Large Language Models and Applications.

## General references

* [A self-guided introduction to Pytorch](https://github.com/ua-datalab/Generative-AI/wiki/A-self%E2%80%90guided-introduction-to-Pytorch)
* [AI Tools Landscape](https://github.com/ua-datalab/Workshops/wiki/AI-Tools-Landscape)
* [Introduction to Hugging Face](https://github.com/ua-datalab/Generative-AI/wiki/Introduction-to-Hugging-Face)
* [Introduction to LLMs](https://github.com/ua-datalab/LLM-Models/wiki/Introduction-to-Large-Language-Models)
* [Prompt Engineering Basics](https://github.com/ua-datalab/Workshops/wiki/Prompt-Engineering-Basics)

***

## Topics

***

### Fall 2024

1. [Introduction to NLP with Hugging Face Transformers](https://github.com/ua-datalab/Generative-AI/wiki/NLP-with-Hugging-Face-Transformers)
2. [Computer Vision with Hugging Face Transformers](https://github.com/ua-datalab/Generative-AI/wiki/Computer-Vision-with-Hugging-Face-Transformers)
3. [Multimodal LLM with Hugging Face Transformers](https://github.com/ua-datalab/Generative-AI/wiki/Multimodal-LLM-with-Hugging-Face-Transformers)
4. [Running LLM locally: Ollama]()
5. [Introduction to Langchain]()
6. [Getting started with Phi-3]()
7. [Getting started with Gemini/Gemma]()
8. [Introduction to Gradio]()
9. [Introduction to Retrieval Augmented Generation (RAG)]()

***

### Spring 2025

10. [Scaling up Ollama: Local, CyVerse, HPC]()
11. [Using AI Verde]()
12. [Best practices of Prompt Engineering using AI Verde]()
13. [Quick RAG application using AI Verde]()
14. [Multimodal Q&A + OCR in AI Verde]()
15. [SQL specialized query code generation]()
16. [Function calling with LLMs]()
17. [Code generation assistants]()

***

## Software Tools

**MLflow**

* [MLflow support for LLMs](https://mlflow.org/docs/latest/llms/index.html)
* [Introduction to MLflow and Transformers](https://mlflow.org/docs/latest/llms/transformers/tutorials/text-generation/text-generation.html)
* [MLflow Hugging Face Transformers integration](https://www.restack.io/docs/mlflow-knowledge-mlflow-huggingface-transformers)

**DVC (Data Version Control)**

* [DVC for VSCode](https://marketplace.visualstudio.com/items?itemName=Iterative.dvc)
* [DVC Get Started: Experiments](https://github.com/iterative/example-get-started-experiments)

**Other IDE**

* [OpenHands](https://docs.all-hands.dev/) (Formerly known as Open Devin).

***

<!--
* [Using ChatGPT in Data Science](https://github.com/clizarraga-UAD7/MLWorkshops/wiki/Using-ChatGPT-in-Data-Science)
* [Use of ChatGPT or other LLM in Data Science](https://github.com/clizarraga-UAD7/MLWorkshops/wiki/Use-of-ChatGPT-or-LLM-in-Data-Science)
-->


## General References

* [A LLM Reading List](https://github.com/evanmiller/LLM-Reading-List). Evan Miller. Github. 2023.
* [Chatbot Arena Leaderboard: LLMs ratings & performance](https://chat.lmsys.org/?leaderboard). LMSYS. 
* [Deep Learning Wizard - Language Models](https://www.deeplearningwizard.com/language_model/intro/). Ritchie Ng.
* [GPT-4 Technical Report](https://arxiv.org/abs/2303.08774v3). OpenAI. Mar 27, 2023. 
* [HuggingFace Arxiv Daily Papers](https://huggingface.co/papers). A Khalik.
* [HuggingFace Models](https://huggingface.co/models). 
* [Ollama. Running LLMs locally](https://ollama.com/). [Downloadable models](https://ollama.com/library).
* [Papers with Code State of the Art](https://paperswithcode.com/sota) 
* [Sparks of Artificial General Intelligence: Early experiments with GPT-4](https://arxiv.org/abs/2303.12712). Sebastien Bubeck. Apr 13, 2023. 
* [State of GPT](https://karpathy.ai/stateofgpt.pdf). Andrej Karpathy. OpenAI. May 23, 2023. 
* [The best practices of RAG](https://pub.towardsai.net/the-best-practices-of-rag-300e313322e6)
* [The Practical Guide for Large Language Models](https://github.com/Mooler0410/LLMsPracticalGuide). (Based on [Arxiv paper: Harnessing the Power of LLMs in Practice: A Survey on ChatGPT and Beyond](https://arxiv.org/abs/2304.13712v2))
* [Transformer Explainer](https://poloclub.github.io/transformer-explainer/). [Aeree Cho](https://aereeeee.github.io/), [Grace C. Kim](https://www.linkedin.com/in/chaeyeonggracekim/), [Alexander Karpekov](https://alexkarpekov.com/), [Alec Helbling](https://alechelbling.com/), [Jay Wang](https://zijie.wang/), [Seongmin Lee](https://seongmin.xyz/), [Benjamin Hoover](https://bhoov.com/), and [Polo Chau](https://poloclub.github.io/polochau/) at the Georgia Institute of Technology.


***

Created: 06/10/2024 (C. Lizárraga)

Updated: 09/11/2024 (C. Lizárraga)

[Data Lab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute,
University of Arizona. 


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)