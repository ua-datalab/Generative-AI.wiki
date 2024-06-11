## What are Large Language Models


<img src="https://images.unsplash.com/photo-1655721528985-c491cc1a3d57?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1974&q=80" width="800">

(Image credit: [Google DeepMind](https://unsplash.com/@googledeepmind). Unsplash)

***

:bookmark: ▶️ [**See a slide presentation**](https://tinyurl.com/IntroLLMs)

***

## Summary of Large Language Models

[Large Language Models (LLMs)](https://en.wikipedia.org/wiki/Large_language_model) are [deep learning models](https://en.wikipedia.org/wiki/Deep_learning) that are trained to work on human languages. They are capable of understanding and generating text in a human-like fashion. LLMs are based on large [transformer models](https://en.wikipedia.org/wiki/Transformer_(machine_learning_model)) that use a combination of [artificial neural networks](https://en.wikipedia.org/wiki/Artificial_neuron) and [natural language processing](https://en.wikipedia.org/wiki/Natural_language_processing) techniques to process and generate text.

Overall, LLMs represent a significant advance in the field of natural language processing and have the potential to revolutionize the way we interact with computers and other digital devices.

[Large language models (LLMs)](https://en.wikipedia.org/wiki/Large_language_model) are trained on massive datasets of text and code. This is known as [Generative AI](https://en.wikipedia.org/wiki/Generative_artificial_intelligence), and allows the models to learn the patterns and relationships between words, which in turn allows them to perform a variety of tasks, including:

* **[Generating text:](https://en.wikipedia.org/wiki/Natural_language_generation)** LLMs can be used to generate text that is similar to human-written text. This can be used for a variety of purposes, such as creating chatbots, writing articles, or generating creative content.
* **[Translating languages:](https://en.wikipedia.org/wiki/Machine_translation)** LLMs can be used to translate text from one language to another. This can be useful for businesses that need to communicate with customers in multiple languages, or for individuals who want to read content in a language they don't speak.
* **[Answering questions - Chatbots:](https://en.wikipedia.org/wiki/Chatbot)** LLMs can be used to answer questions about the world. This can be useful for students who are doing research, or for people who want to learn more about a particular topic.
* **[Summarizing text:](https://en.wikipedia.org/wiki/Automatic_summarization)** LLMs can be used to summarize text, extracting the key points and presenting them in a concise way. This can be useful for people who don't have time to read long articles, or for students who need to summarize their research findings.

LLMs are still under development, but they have the potential to revolutionize the way we interact with computers. In the future, LLMs could be used to create more natural and engaging user interfaces, or to provide us with personalized recommendations and advice.

Here are some of the current applications of LLMs:

* **Chatbots:** LLMs are being used to power chatbots that can have conversations with humans in a natural way. This is being used in a variety of industries, such as customer service, healthcare, and education.
* **Virtual assistants:** LLMs are also being used to power virtual assistants like Amazon Alexa and Google Assistant. These assistants can answer questions, set reminders, and control smart devices.
* **Content generation:** LLMs are being used to generate content, such as articles, blog posts, and even creative writing. This is being used by businesses to create marketing content, and by individuals to share their thoughts and ideas.
* **Machine translation:** LLMs are being used to improve machine translation. This is making it possible to translate text from one language to another more accurately and fluently.

## Large Language Models development

<img src="https://github.com/Mooler0410/LLMsPracticalGuide/raw/main/imgs/tree.jpg" width=840>

(Image credit: [Mooler0410](https://github.com/Mooler0410/LLMsPracticalGuide) )

LLMs are still a new technology, but they have the potential to have a major impact on the way we interact with computers. As they continue to develop, we can expect to see even more innovative and exciting applications for this technology.

Multiple large language models have been developed, including 

- [GPT-3](https://en.wikipedia.org/wiki/GPT-3) (Jun 2020), [GPT-3.5](https://en.wikipedia.org/wiki/GPT-3#GPT-3.5) (Mar 2022)  and [GPT-4](https://en.wikipedia.org/wiki/GPT-4) (Mar 2023) in ChatGPT from OpenAI, 
- [LLaMA](https://en.wikipedia.org/wiki/LLaMA) (Feb 2023),  LLaMA-2 (Jul 2023), LLaMA-3 (Apr 2024) from Meta, 
- [Gemini/Bard](https://en.wikipedia.org/wiki/Gemini_(chatbot)) (Mar 2023) from Google, 
- [Claude](https://en.wikipedia.org/wiki/Anthropic#Claude) (Jul 2023) from Anthropic A.I., 
- [Mistral](https://en.wikipedia.org/wiki/Mistral_AI) (Apr 2023) from Mistral AI.

There is a [LLMs ratings & performance Leaderboard](https://chat.lmsys.org/?leaderboard), where you can follow the recent LLMs performance tests (Apr 2024 LLMs ratings below): 

<img src="https://github.com/clizarraga-UAD7/DeepLearning/blob/main/images/LLM_Leaderboard.png" width="840">
 

LLMs can understand language, generate text, and are based on [transformer architecture](https://en.wikipedia.org/wiki/Transformer_(machine_learning_model)) with [attention mechanisms](https://en.wikipedia.org/wiki/Attention_(machine_learning)) to capture context and generate text based on previously generated tokens.

<img src="https://machinelearningmastery.com/wp-content/uploads/2021/08/attention_research_1-768x1082.png" width="480">

_Transformer Architecture_ (CC Image credit: Wikimedia Commons)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e9/Multiple_attention_heads.png/407px-Multiple_attention_heads.png" width="480">

_Attention Mechanism_ (CC Image credit: Wikimedia Commons)
***

## ChatGPT

[OpenAI](https://openai.com/) [ChatGPT](https://en.wikipedia.org/wiki/ChatGPT), (and its variants [Google Gemini](https://en.wikipedia.org/wiki/Gemini_(chatbot)), and [Anthropic](https://www.anthropic.com/) [Claude AI](https://en.wikipedia.org/wiki/Anthropic#Claude))a large language model, gained popularity and attention when it was introduced, but many people still don't understand how it works.

Unlike conventional software, ChatGPT is built on a neural network trained on billions of words of ordinary language, making it difficult for anyone to fully comprehend its inner workings.

Although researchers are working to gain a better understanding, it will take years or even decades to fully comprehend LLMs.
This article aims to explain the inner workings of language models by discussing word vectors, transformers, and the training process.


(See: [**LLM Models Architecture Visualization**](https://bbycroft.net/llm))

***

### Word vectors

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b0/English_letter_frequency_%28frequency%29.svg/600px-English_letter_frequency_%28frequency%29.svg.png" width="480">

_Relative frequency of letters in English language root words_ (CC Image credit: Wikimedia Commons)

In languages like English, words are represented as a sequence of letters, like C-A-T for _cat_. Language models use vectors (a list of 300 numbers, for example). Words live in this 300-dimensional "word space". Words with similar meanings are placed closed together. Example of words close to _cat_ are: _kitten_, _dog_, _pet_.   

Similarly, words that are close together are: _big_ and _small_ (size), _german_ and _Germany_ (nationality, language), _Berlin_ and _Germany_ (capital), _mouse_ and _mice_ (plural), _man_ to _woman_ (gender), _king_ and _queen_ (role).

<img src="https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1610e32f-6e98-4d6b-85e4-14f9abda902c_1600x656.png" width=800>

(Image credit: [Understanding AI, Timothy B. Lee and Sean Trott](https://www.understandingai.org/p/large-language-models-explained-with))

### Word meaning depends on context

In Linguistics, there are several ways to classify words. 

* [_Polysemy_](https://en.wikipedia.org/wiki/Polysemy), words with closely related meanings: _magazine_, _bank_, _man_, ...
* [_Homonyms_](https://en.wikipedia.org/wiki/Homonym), words having the same name but unrelated meanings: _bank_, _row_, _bark_, ...
* [_Homophones_ / _Homgraphs_](https://en.wikipedia.org/wiki/Homophone), words that are pronounced the same but have different meaning: _rose_, _read_, by (buy), merry (marry, Mary), depend (deep end), example (egg sample), ...
* Ambiguous: "the professor urged the student to do _her_ homework", "fruit _flies_ like a banana" 

We usually resolve ambiguities based on context, with no deterministic rules for doing this. Language models with the help of word vectors, provide a way of having a precise meaning in a specific context.
 
### Transforming word vectors into word predictions

The [Generative Pre-Trained Transformer](https://en.wikipedia.org/wiki/Generative_pre-trained_transformer 3)  [(GPT-3)](https://en.wikipedia.org/wiki/GPT-3) is behind the original of chatGPT [large language model](https://en.wikipedia.org/wiki/Large_language_model) released by OpenAI in 2020. GPT-3 [Transformer](https://en.wikipedia.org/wiki/Transformer_(machine_learning_model)) is organized in dozens of [neural network layers](https://en.wikipedia.org/wiki/Artificial_neural_network).

Suppose we have the partial sentence: "John wants his bank to cash the". These words, represented as [word2vec](https://en.wikipedia.org/wiki/Word2vec)-style vectors are fed into the first transformer, as shown in the figure below. 

<img src="https://substackcdn.com/image/fetch/w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F04891f5c-6869-4413-a32f-b1176d5a232f_1600x1001.png" width="600">

(Image credit: [Understanding AI, Timothy B. Lee and Sean Trott](https://www.understandingai.org/p/large-language-models-explained-with))

The transformer figures out that _wants_ and _cash_ are verbs (which are also nouns). The next layer figures out that _bank_ is a financial institution and not a river _bank_, and that the pronoun _his_ refers to _John_.

This is a simple example of a two layer model. GPT-3 has 96 layers, and word vectors of 12,288 dimensions. 

In a 1,000 word story, the 60th layer might include a vector vector with comment like "John (main character, male, married to Cherryl, cousin of Donald, from Minnesota, currently in Boise, trying to find his missing wallet)".

*** 

## The GPT Assistant Training Pipeline

<img src="https://github.com/clizarraga-UAD7/DeepLearning/blob/main/images/Karpathy_GPT_Training.png?raw=true" width="840">

(Image credit: [State of GPT](https://karpathy.ai/stateofgpt.pdf). Andrej Karpathy.)

From the above image, the GPT Assistant training pipeline consists of four stages: 
* Pretraining
* Supervised Finetuning
* Reward Modeling
* Reinforcement Learning 

Before pretraining takes place, there two preparation steps: Data collection and [Tokenization](https://en.wikipedia.org/wiki/Lexical_analysis#Tokenization). 

### Data collection

<img src="https://github.com/clizarraga-UAD7/DeepLearning/blob/main/images/Karpathy_DataCollection.png?raw=true" width="840">

(Image credit: [State of GPT](https://karpathy.ai/stateofgpt.pdf). Andrej Karpathy.)

The major LLMs, GPT-4, Claude, PaLM, or LLaMA 2, don't disclose the datasets they have used to train their models. From the above table, we can observe the datasets and sizes used to train the LLaMA model from Meta (Facebook). They use publicly available datasets on the Internet. There is only one proportion of the datasets that include near 200,000 available pirated books on the internet. There are already suits against OpenAi and Meta for copyright infringement (See [note](https://www.cnn.com/2023/07/10/tech/sarah-silverman-openai-meta-lawsuit/index.html)).

### Tokenization

<img src="https://pbs.twimg.com/media/Fw3mDQ9aAAAH4aC.jpg" width=840>

(Image credit: [State of GPT](https://karpathy.ai/stateofgpt.pdf). Andrej Karpathy.)

Tokenization is a loseless translation between pieces of words to integers. LLaMA has trained between 1-1.4 Trillion tokens versus 300 Billion in GPT-3.

<img src="https://pbs.twimg.com/media/Fw3mEoEaAAI035f.jpg" width=840>

(Image credit: [State of GPT](https://karpathy.ai/stateofgpt.pdf). Andrej Karpathy.)

### Pretraining

<img src="https://github.com/clizarraga-UAD7/DeepLearning/blob/main/images/Karpathy_GPT_Pretraining.png?raw=true" width=840>

Example

<img src="https://github.com/clizarraga-UAD7/DeepLearning/blob/main/images/Karpathy_Training1.png?raw=true" width=840>

<img src="https://github.com/clizarraga-UAD7/DeepLearning/blob/main/images/Karpathy_training2.png?raw=true" width=840>

<img src="https://github.com/clizarraga-UAD7/DeepLearning/blob/main/images/Karpathy_Training3.png?raw=true" width=840>

(Images credits: [State of GPT](https://karpathy.ai/stateofgpt.pdf). Andrej Karpathy.)

### Supervised Finetuning
 
<img src="https://pbs.twimg.com/media/Fw3mKQ3acAAiPDC.jpg" width=840>

(Image credit: [State of GPT](https://karpathy.ai/stateofgpt.pdf). Andrej Karpathy.)

This process is still not a good quality product.Users review the generated outputs of questions with the Supervised Tuning Model and compare 3 versions and rank which was the best. Then the model is retrained with the selections by the users. 

### Reward Modeling

<img src="https://github.com/clizarraga-UAD7/DeepLearning/blob/main/images/Karpathy_RM_Modeling.png?raw=true" width=840>

<img src="https://github.com/clizarraga-UAD7/DeepLearning/blob/main/images/Karpathy_RM_Training.png?raw=true" width=840>

(Images credits: [State of GPT](https://karpathy.ai/stateofgpt.pdf). Andrej Karpathy.)

This is done by weighting the better voted responses. 

### Reinforcement Learning

<img src="https://github.com/clizarraga-UAD7/DeepLearning/blob/main/images/Karpathy_RL_Modeling.png?raw=true" width=840>

<img src="https://github.com/clizarraga-UAD7/DeepLearning/blob/main/images/Karpathy_RL_Training.png?raw=true" width=840>

(Image credit: [State of GPT](https://karpathy.ai/stateofgpt.pdf). Andrej Karpathy.)

## Final remarks

Things we need to keep in mind about LLMs:
* Base models do not answer questions
* They only want to complete internet documents
* They can be tricked into performing tasks with prompt engineering
* Models may be biased
* Models may fabricate (“hallucinate”) information
* Models may have reasoning errors
* Models may have knowledge cutoffs (e.g. September 2021)
* Models are susceptible to prompt injection, “jailbreak” attacks, data poisoning attacks,...


## References

* [A LLM Reading List](https://github.com/evanmiller/LLM-Reading-List). Evan Miller. Github. 2023.
* [Catching up on the weird world of LLMs](https://simonwillison.net/2023/Aug/3/weird-world-of-llms/). Simon Willison. Aug 3, 2023. 
* [Chatbot Arena Leaderboard: LLMs ratings & performance](https://huggingface.co/spaces/lmsys/chatbot-arena-leaderboard). LMSYS. 
* [GPT-4 Technical Report](https://arxiv.org/abs/2303.08774v3). OpenAI. Mar 27, 2023. 
* [HuggingFace Arxiv Daily Papers](https://huggingface.co/papers). A Khalik.
* [HuggingFace Models](https://huggingface.co/models). 
* [Large language models, explained with a minimum of math and jargon](https://www.understandingai.org/p/large-language-models-explained-with). Timothy B. Lee, Sean Trott. Understanding AI. July 17th, 2023.
* [Llama 2: Open Foundation and Fine-Tuned Chat Models](https://arxiv.org/abs/2307.09288). Hugo Touvron _et al_. Jul 19, 2023. 
* [Ollama. Running LLMs locally](https://ollama.com/)
* [Patterns for Building LLM-based Systems & Products](https://eugeneyan.com/writing/llm-patterns/). Eugene Yan. Jul, 2023. 
* [Papers with Code State of the Art](https://paperswithcode.com/sota) 
* [Sparks of Artificial General Intelligence: Early experiments with GPT-4](https://arxiv.org/abs/2303.12712). Sebastien Bubeck. Apr 13, 2023. 
* [State of GPT](https://karpathy.ai/stateofgpt.pdf). Andrej Karpathy. OpenAI. May 23, 2023. 
* [The Practical Guide for Large Language Models](https://github.com/Mooler0410/LLMsPracticalGuide).
* [What we know about LLMs (Primer)](https://willthompson.name/what-we-know-about-llms-primer). Will Thompson. July 23rd, 2023. 


*** 

Created: 08/06/2023

Updated: 06/10/2024

Carlos Lizárrag. [DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona. 

<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)