## A how-to Guide: Introduction to LangChain

<img src="https://images.unsplash.com/photo-1717501218198-816a64915f81?q=80&w=1632&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=840>

(Credit: [Google DeepMind](https://unsplash.com/@googledeepmind), Unsplash.com)
***
> [!tip]
> Please see [this slide presentation](https://docs.google.com/presentation/d/1FYaF4F3er4mvUO76J6l54bPgVILEkCBeuIBv6yMDNUI/edit?usp=sharing) 

***

<img src="https://miro.medium.com/v2/resize:fit:2000/1*odEY2uy37q-GTb8-u7_j8Q.png" width=300>

### 1. Introduction to LangChain

[LangChain](https://github.com/langchain-ai/langchain/blob/master/README.md) is a powerful tool for working with [large language models (LLMs)](https://en.wikipedia.org/wiki/Large_language_model). 

Let's break down what it is and how it works:

#### What is LangChain?
[LangChain](https://en.wikipedia.org/wiki/LangChain) is a [Python](https://en.wikipedia.org/wiki/Python_(programming_language)) and [JavaScript](https://en.wikipedia.org/wiki/JavaScript) library — a collection of pre-written code that simplifies complex tasks. It's designed to help developers work with LLMs, which are capable of understanding and generating human-like text.

#### Purpose of LangChain
LangChain's primary goal is to streamline the process of creating LLM-powered applications. It acts as a bridge, connecting developers to the advanced capabilities of LLMs without requiring in-depth knowledge of their intricate workings.

#### Modular and Flexible Framework
LangChain's modular and flexible design allows developers to use specific components as needed. For instance, you could utilize just the text generation module without implementing the entire library. This adaptability enables the creation of tailored applications that meet specific requirements.

#### Common Tasks Simplified

LangChain simplifies several key tasks:

*  [Text Generation](https://en.wikipedia.org/wiki/Natural_language_generation): Creates new text based on learned patterns. For example, it can write an original story upon request.
*  [Summarization](https://en.wikipedia.org/wiki/Automatic_summarization): Condenses lengthy text while preserving core ideas—perfect for quickly grasping the essence of long articles.
*  [Translation](https://en.wikipedia.org/wiki/Machine_translation): Converts text from one language to another, such as English to Spanish.
*  [Question Answering](https://en.wikipedia.org/wiki/Question_answering): Responds to queries based on its knowledge base, functioning like an intelligent assistant.
* [Data augmentation with LLMs](https://en.wikipedia.org/wiki/Data_augmentation): These models can generate synthetic data for machine learning, creating additional samples that mimic existing training data points.
* [Virtual agents](https://en.wikipedia.org/wiki/Software_agent): When integrated with appropriate workflows, LangChain's Agent modules can employ an LLM to autonomously determine next steps and execute actions using robotic process automation (RPA)

### 2. How does LangChain work?

LangChain enables developers to flexibly adapt language models to specific business contexts by defining steps to produce desired outcomes.

#### Chains

*Chains* form the cornerstone of LangChain, connecting various AI components to provide context-aware responses. A chain is a series of automated actions that process a user's query to generate the model's output. Developers can use chains for:

- Connecting to diverse data sources
- Generating original content
- Translating across multiple languages
- Answering user queries

#### Links

Chains comprise *links*—individual actions that developers string together to form a sequence. Links allow developers to break down complex tasks into smaller, manageable steps. Examples include:

- Formatting user input
- Sending queries to an LLM
- Retrieving data from cloud storage
- Translating between languages

In the LangChain framework, a link receives user input and passes it to LangChain libraries for processing. The framework also allows for link reordering, enabling the creation of diverse AI workflows.

### 3. Core Components of LangChain

- **LLM Interface**: LangChain simplifies the connection and use of various language models like GPT and Bard. Developers can access these models through straightforward API calls, eliminating the need for complex coding.
- **Prompt Templates**: These pre-formatted structures for querying AI models can be reused across different applications. They ensure consistency in how questions are posed to the models.
- **Agents**: Developers can design custom action sequences based on user input. These agents help determine the most appropriate response to a given query.
- **Memory and Callbacks**: LangChain incorporates memory features to retain information from past interactions. It also enables developers to monitor events in their applications through callback functions, enhancing overall performance tracking.


### 4. Advantages and Disadvantages of LangChain

LangChain is a tool that helps developers work with language models—computer programs that understand and generate human language. Let's explore its advantages and disadvantages:

#### Advantages of LangChain

1. **Efficiency:** LangChain simplifies working with [large language models (LLMs)](https://en.wikipedia.org/wiki/Large_language_model). Developers can create applications faster, spending less time figuring out how to use the models. It's like following a well-written recipe instead of cooking without instructions.
2. **Versatility:** LangChain supports various [natural language processing (NLP)](https://en.wikipedia.org/wiki/Natural_language_processing) tasks. NLP is a field of computer science focused on how computers understand and work with human language. With LangChain, you can create chatbots, summarize texts, or even translate languages. This flexibility makes it valuable for diverse projects.
3. **Community Support:** A growing community of developers uses LangChain and shares knowledge. This community offers help, resources, and tools, making it easier for new users to learn and use LangChain. It's like having a group of friends learning together and helping each other out.
4. **Modularity:** LangChain's design allows users to customize it to their needs. Developers can modify parts of the tool to experiment and find what works best for their specific projects. It's similar to building with LEGO blocks—you can create different structures using the same pieces in various ways.

#### Disadvantages of LangChain

1. **Learning Curve:** While helpful, LangChain may take time for new users to master. This learning curve is like riding a bike; it's challenging at first but becomes easier with practice. Users need to invest time to learn the concepts and how to use LangChain's [application programming interfaces (APIs)](https://en.wikipedia.org/wiki/API).
2. **Dependency:** LangChain relies on large language models to function. If these LLMs have limitations—such as being slow or expensive to use—it can affect LangChain's performance. It's like depending on a car to get to work; if the car breaks down, you can't reach your destination. Similarly, if LLMs have issues, it can hinder the performance of applications built with LangChain.

In summary, LangChain offers significant benefits for working with language models, but users should be aware of its challenges.

<!---

### X. Different Libraries for Text Processing

In the realm of computer science and artificial intelligence, numerous tools assist with text processing. Here are some libraries particularly useful for various text-related tasks:

[Hugging Face Transformers](https://huggingface.co/docs/transformers/index):
*  A renowned library facilitating the use of transformer-based models
*  [Transformers](https://en.wikipedia.org/wiki/Transformer_(deep_learning_architecture)): models capable of understanding and generating human language
*  Analogous to an intelligent robot proficient in reading and writing
*  Simplifies developers' use of these models without building from scratch
* Example application: Creating a chatbot that comprehends user input

[Sentence Transformers](https://www.sbert.net/):
* A specialized library for assessing sentence similarity
* Focuses on [semantic similarity](https://en.wikipedia.org/wiki/Semantic_similarity): determining if sentences share meaning despite different wording
* Example: Comparing "The cat is on the mat" with "The feline is resting on the rug"
* Identifies similar meanings between sentences
* Practical applications include search engines, which helps find relevant information based on user queries
-->

### 5. Alternatives to LangChain

Alternatives to LangChain for working with large language models, you can consider options like: [LlamaIndex](https://www.llamaindex.ai/), [Haystack](https://haystack.deepset.ai/), [Flowise](https://flowiseai.com/), [Auto-GPT](https://agpt.co/), [Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/), [Cohere](https://cohere.com/) and various LLM APIs directly from providers like [OpenAI](https://platform.openai.com/docs/overview) (GPT-3), [Google AI](https://ai.google/), and [Meta AI](https://www.meta.ai/) (LLaMA), each offering different strengths for data integration, agent development, and specific use cases depending on your needs. 

Key points about these alternatives: 

#### Data integration focused: 
* [LlamaIndex](https://www.llamaindex.ai/): Excellent for structuring and retrieving information from diverse data sources, making it easy to query with LLMs. 
* [Haystack](https://haystack.deepset.ai/): Provides robust data indexing and retrieval capabilities, often used for question-answering applications. 

#### Agent development platforms: 
* [Auto-GPT](https://agpt.co/): Enables building autonomous AI agents that can execute complex tasks with self-directed prompts. 

#### Specialized LLM tools: 
* [Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/): Focuses on knowledge graph integration and reasoning within LLM applications. 
* [Cohere](https://cohere.com/): Provides access to powerful text generation models with a user-friendly API


### 6. References

* [LangChain Github Repository](https://github.com/langchain-ai/langchain)
* [LangChain Documentation](https://python.langchain.com/docs/integrations/document_loaders/readthedocs_documentation/) 
* [What is LangChain?](https://www.ibm.com/topics/langchain).
* [Hugging Face Transformers](https://huggingface.co/docs/transformers/en/index) 
* [Sentence Transformers](https://github.com/UKPLab/sentence-transformers) 
* [LangChain for LLM Application Development](https://www.deeplearning.ai/short-courses/langchain-for-llm-application-development/). DeepLearning.AI short-course.
* [A Complete LangChain Guide](https://nanonets.com/blog/langchain/)
* [LangChain Tutorial in Python - Crash Course](https://www.python-engineer.com/posts/langchain-crash-course/)


### 7. Jupyter Notebook Example

> [!Note]
> 📔 Read and execute the next [Jupyter Notebook](https://github.com/ua-datalab/Generative-AI/blob/main/Notebooks/Langchain_Intro.ipynb) in Google Colab.

***


```
from langchain.llms import HuggingFaceInference
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate

# Load the Llama 3.2 LLM from Hugging Face
model_id = "meta-llama/Llama-3.2-1B"
hf_inference = HuggingFaceInference(model_id=model_id)

# Create a prompt template
prompt_template = """Summarize the following text:
{text}"""
prompt = PromptTemplate(template=prompt_template, input_variables=["text"])

# Create an LLMChain to combine the prompt and LLM
llm_chain = LLMChain(llm=hf_inference, prompt=prompt)

# Provide the text to be summarized
text = "The quick brown fox jumps over the lazy dog. This is a very short sentence."

# Run the LLMChain to generate a summary
summary = llm_chain.run(text)

print(summary)

```
***

```
from langchain.llms import OpenAI
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate

# Create an LLM
llm = OpenAI(temperature=0.7)

# Create a prompt template
prompt_template = """Use Wolfram Alpha to answer this question:
{question}"""
prompt = PromptTemplate(template=prompt_template, input_variables=["question"])

# Create an LLM chain
llm_chain = LLMChain(llm=llm, prompt=prompt, tools=[wolfram_alpha_tool])

# Query the LLM chain
query = "What is the capital of Australia?"
response = llm_chain.run(query)

print(response)

```

***


Created: 09/30/2024 (C. Lizárraga); 
Last update: 10/03/2024 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)

