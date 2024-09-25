## An Overview of Running LLMs locally using Ollama

<img src="https://images.unsplash.com/photo-1664448288134-669f14c3ebbb?q=80&w=1780&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=840>

(Image credit: [Google DeepMind](https://unsplash.com/@googledeepmind), Unsplash.com.)

***

> [Tip!]
> Please see [**this slide presentation**]()

***

<img src="https://ollama.com/public/ollama.png" height=100>


### 1. What is Ollama?

[**Ollama**](https://ollama.com/) is a powerful open-source software that allows you to run [large language models (LLMs)](https://en.wikipedia.org/wiki/Large_language_model) locally on your hardware. This means you can enjoy the capabilities of advanced AI models without relying on cloud-based services.

### 2. Key features of Ollama

Ollama allows you to fully control and [customize your language model setup](https://github.com/ollama/ollama#customize-a-model), [supports various models](https://ollama.com/library), [runs efficiently on different hardware](https://github.com/ollama/ollama#ollama), and is easy to use for everyone.

### 3. Benefits of Using Ollama for Local LLMs

Running LLMs with Ollama keeps your data private, saves money, gives you full control to customize, and allows you to work offline without needing the internet.

### 4. Ollama Models Library

Ollama's library provides a [large group of versions of different LLM families](https://ollama.com/library) for different purposes. We will mention a few of them. Please feel free to explore more in detail.

|  LLM Model | Model Version | Developer | 
| :--: | :--: | :--: | 
|  [llama](https://huggingface.co/meta-llama) | [llama3.1](https://ollama.com/library/llama3.1) | [Meta AI](https://en.wikipedia.org/wiki/Meta_AI) |  
| [Gemini/gemma](https://huggingface.co/google) | [gemma2](https://ollama.com/library/gemma2) | [Google DeepMind](https://en.wikipedia.org/wiki/Google_DeepMind) | 
| [qwen](https://huggingface.co/Qwen) | [qwen2.5](https://ollama.com/library/qwen2.5) | [Alibaba Group](https://en.wikipedia.org/wiki/Alibaba_Group) |  
| [phi](https://huggingface.co/microsoft) | [phi3.5](https://ollama.com/library/phi3.5) | [Microsoft Research](https://www.microsoft.com/en-us/research/) |  
| [nemotron](https://huggingface.co/nvidia) | [nemotron-mini](https://ollama.com/library/nemotron-mini) | [NVIDIA](https://www.nvidia.com/en-us/) | 
| [mistral](https://huggingface.co/mistralai) | [mistral](https://ollama.com/library/mistral) | [Mistral AI](https://mistral.ai/) |  
| [mixtral](https://huggingface.co/mistralai) | [mixtral](https://ollama.com/library/mixtral) | [Mistral AI](https://mistral.ai/) |  
| [deepseek](https://huggingface.co/deepseek-ai) | [deepseek-coder-v2](https://ollama.com/library/deepseek-coder-v2) | [DeepSeek](https://www.deepseek.com/) |  
| [llava](https://huggingface.co/llava-hf) | [llava](https://ollama.com/library/llava) | [llava](https://llava-vl.github.io/) |  
| [openchat](https://huggingface.co/openchat) | [openchat](https://ollama.com/library/openchat) | [OpenChat](https://github.com/imoneoi/openchat#openchat-advancing-open-source-language-models-with-mixed-quality-data) |  

### 4. Installing Ollama 

There are at least 2 ways to install Ollama. 
* One is to [download it from the Ollama site](https://ollama.com/download). The site will recognize your operating system MacOS, Windows, or Linux, plus showing the minimal requirements for OS versions. 
* The second method is to do a manual installation for Linux systems (HPC, CyVerse, other).

We will do a manual installation to show the process, that works for Linux and MacOS. 

1. To download the installation script, the [curl](https://curl.se/docs/manpage.html) command needs to be installed.
1.a Linux systems:
```
mkdir ~/Ollama
cd ~/Ollama
curl -L https://ollama.com/download/ollama-linux-amd64.tgz -o ollama-linux-amd64.tgz
```
then extract the `tar` file 
```
sudo tar -C ~/Ollama -xzf ollama-linux-amd64.tgz
```


***

### 6.- Jupyter Notebook Example

> [!note]
> 📔 Read and execute the next [Jupyter Notebook](https://github.com/ua-datalab/Generative-AI/blob/main/Notebooks/Running%20LLM%20locally%20-%20Ollama.ipynb) locally.

***

Created: 09/20/2024 (C. Lizárraga); 
Last update: 09/25/2024 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
