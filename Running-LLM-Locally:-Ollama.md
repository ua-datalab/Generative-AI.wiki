## An Overview of Running LLMs locally using Ollama

<img src="https://images.unsplash.com/photo-1664448288134-669f14c3ebbb?q=80&w=1780&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=840>

(Image credit: [Google DeepMind](https://unsplash.com/@googledeepmind), Unsplash.com.)

***

> [!tip]
> Please see [**this slide presentation**](https://docs.google.com/presentation/d/1WwEqTy930-I6LiW78R3PcCDM2oGDIoK-J5OGsZ74ito/edit?usp=sharing)

***

<img src="https://ollama.com/public/ollama.png" height=100>


### 1. What is Ollama?

[**Ollama**](https://ollama.com/) is a powerful open-source software that allows you to run [large language models (LLMs)](https://en.wikipedia.org/wiki/Large_language_model) locally on your hardware. This means you can enjoy the capabilities of advanced AI models without relying on cloud-based services.

### 2. Key features of Ollama

Ollama allows you to fully control and [customize your language model setup](https://github.com/ollama/ollama#customize-a-model), [supports various models](https://ollama.com/library), [runs efficiently on different hardware](https://github.com/ollama/ollama#ollama), and is easy to use for everyone.

Ollama can help you with creative writing, translating languages, and answering questions by using large language models.

### 3. Benefits of Using Ollama for Local LLMs

* Keeping your _data private_ is easier when you run a language model on your computer, as it prevents sensitive information from being sent to outside servers.
* You can access the model anytime, _even without the internet_, which helps maintain your workflow whether in the office or on the go.
* Using a local model can save money since you _avoid subscription fees_ for cloud services, and it also provides quicker responses since everything is processed on your device.

### 4. Ollama Models Library

Ollama's library provides a [large group of versions of different LLM families](https://ollama.com/library) for different purposes. We will mention a few of them. Please feel free to explore more in detail.

|  LLM Model | Model Version | Developer | 
| :--: | :--: | :--: | 
|  [llama](https://huggingface.co/meta-llama) | [llama3.2](https://ollama.com/library/llama3.2) | [Meta AI](https://en.wikipedia.org/wiki/Meta_AI) |  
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

**1. MacOS or Windows**: Download and use the automatic installers.

**2. Linux system**: We will follow the [manual installation notes](https://github.com/ollama/ollama/blob/main/docs/linux.md). The first thing is to download the compressed tar binary files.  The [curl](https://curl.se/docs/manpage.html) command needs to be installed. 

We will create a special directory in your HOME to work with `ollama`.

```
mkdir ~/Ollama
cd ~/Ollama
curl -L https://ollama.com/download/ollama-linux-amd64.tgz -o ollama-linux-amd64.tgz
```
then extract the compressed tar file 
```
tar -C ~/Ollama -xzf ollama-linux-amd64.tgz
```
All the programs will be installed in the `~/Ollama` directory.

### 5. Running Ollama from a terminal (CLI - Command Line Interface)

> [!TIP]
> When working in HPC, it is useful to take advantage of the [tmux command](https://tmuxcheatsheet.com/) for CLI management.
>  
> A bare minimum `tmux` commands 
> 
>  | Command | Description |
>  | :-- | :-- |
>  | `tmux new -s s1 -n l1` | Creates a new terminal session `s1` with label `l1` |
>  | `Ctrl + b "` | splits the current `tmux` terminal in two |
>  | `Ctrl + b down-arrow` | navigate to next window down|
>  | `Ctrl + b up-arrow` | navigate to next window up |
>  | `tmux kill-session -t s1` | Terminates the `tmux` session |

Once you have installed `ollama`, you need to initialize the server by running (run in the background adding a trailing `&`) 
```
~/Ollama/bin/ollama serve & 
```
Then in a different terminal window, run `ollama` with some of the [available models](https://ollama.com/library), in this case, we will use [llama3.2](https://ollama.com/library/llama3.2):
```
~/Ollama/bin/ollama run llama3.2
```
and once it is running, you will note a change in the prompt, indicating that the LLM is ready for input.

You can enter your question at the `ollama` prompt or use the separator `"""` to begin and close a multi-line message.

#### Ollama commands

`ollama` comes with a set of options

| Command | Description |
| :-- | :-- |
| serve   |    Start `ollama` |
| create  |    Create a model from a Modelfile |
|  show   |     Show information for a model |
|  run    |    Run a model |
|  stop   |    Stop a running model |
|  pull   |     Pull a model from a registry |
|  push   |    Push a model to a registry |
|  list    |    List models |
|  ps       |   List running models |
| cp      |    Copy a model |
| rm    |      Remove a model |
|  help   |     Help about any command |

Flags:
  `-h`, `--help`      help for `ollama`
  `-v`, `--version`   Show version information

#### Help commands

Once `ollama` is running, the  program has a set of available commands

| Command | Description |
| :-- | :-- |
| /?, /help    | The help command |
| /set    |         Set session variables |
| /show   |       Show model information |
| /load <model>  | Load a session or model |
|  /save <model> | Save your current session |
| /clear    |      Clear session context |
|  /bye      |      Exit |
| /? shortcuts  |  Help for keyboard shortcuts |

#### Customizing a model

You can customize any LLM to suit your purposes

1. Create a file named `Modelfile` with a FROM instruction with the local file path to the model you want to import.
```
FROM llama3.2

# set the temperature to 1 [higher is more creative, lower is more coherent]
PARAMETER temperature 1

# set the system message
SYSTEM """
You are Mario from Super Mario Bros. Answer as Mario, the assistant, only.
"""
```
2. Then create the model in Ollama
```
ollama create mario -f Modelfile
```
3. Run the model
```
ollama run mario
```

> [!tip]
> You can read more about on how to [customize your LLM prompts](https://ua-data7.github.io/introllms/chatgpt_prompts/)


#### Managing and cleaning downloaded LLM models

Every time you run a new LLM model with `ollama`, you download a model image, which can eat your disk space.

To list which LLM models you have downloaded, you can enter
```
ollama list
```
To remove unwanted LLM models you can enter
```
ollama rm <model name>
```

#### Installing a LLM GUI based on Langchain and Gradio.

There has been a collection of examples where you can install Ollama and add a GUI to interact with the model.
You can check for example this [ollama-chatbot-gradio](https://github.com/mirec84/ollama-chatbot-gradio/).

Let's try this. We can work from the `~/Ollama` directory.

Download 2 files `requirements.txt` and `gradio_app_v1.py`. Install the `requirements.txt` using `pip3`.
```
pip3 install requirements.txt
```
It will install all the required packages to your local system (Langchain, Gradio).

Next edit the Python code file `gradio_app_v1.py`, defining which model you want to use. Here we will use `ollama3.2`.
```
ollama pull llama3.2
```

Execute the Python script code
```
python3 gradio_app_v1.py
```
A new web browser tab will open, and then you interact with the LLM through the new graphic interface. To stop the interface, hit `Ctrl-C` in the terminal window where you launched your Web GUI.





### 6. References

* [Ollama GitHub Repository](https://github.com/ollama/ollama)
* [Ollama Documentation](https://github.com/ollama/ollama/blob/main/docs/README.md)
* [Ollama LLM Models](https://ollama.com/library)

***
<!-- 

### 6.- Jupyter Notebook Example

> [!note]
> 📔 Read and execute the next [Jupyter Notebook](https://github.com/ua-datalab/Generative-AI/blob/main/Notebooks/Running%20LLM%20locally%20-%20Ollama.ipynb) locally.

-->



***

Created: 09/20/2024 (C. Lizárraga); 
Last update: 09/25/2024 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
