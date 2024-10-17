## Leveraging Google Gemini for Diverse LLM and NLP Tasks

<img src="https://images.unsplash.com/photo-1717501219716-b93a67d2f7b2?q=80&w=1932&auto=format&fit=crop&ixlib=rb4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=840>

(Image credit: [Google DeepMind](https://unsplash.com/@googledeepmind), Unsplash.com)

***

### Introduction to Google Gemini

**Description:**
[Google AI's Gemini](https://cloud.google.com/blog/products/ai-machine-learning/gemini-for-google-cloud-is-here) is a versatile [large language model (LLM)](https://en.wikipedia.org/wiki/Large_language_model) capable of handling a wide range of tasks—from creative writing to informative summarization. Trained on an extensive dataset of text and code, Gemini excels at understanding and responding to complex prompts and questions.

**Development History:**
Gemini's creation has been a collaborative effort among [Google AI](https://en.wikipedia.org/wiki/Google_AI) researchers from various fields. The model has evolved through multiple iterations, each building upon its predecessor's strengths.

**Model Sizes:**
[Gemini is available in various sizes](https://huggingface.co/collections/google/gemma-2-release-667d6600fd5220e7b967f315), each with unique capabilities and computational needs. Larger models boast more parameters and can tackle more complex tasks but require greater resources.

**Uses:**
Gemini's applications are diverse, including:

- **Natural language generation:** Crafting creative text, composing emails, and producing code.
- **Question answering:** Delivering informative summaries and addressing complex queries.
- **Translation:** Rendering text across different languages.
- **Summarization:** Distilling lengthy documents into concise summaries.
- **Recognize:** Can recognize objects and text in images.
- **Understand:** Can understand and recognize images, enabling it to parse complex visuals, such as charts and figures.
- **Code generation:** Creating code from natural language descriptions.

**Limitations:**
Despite its power, Gemini has important limitations:

- **Hallucinations:** Occasional generation of inaccurate or misleading information.
- **Bias:** Potential reflection of biases present in its training data.
- **Computational demands:** Larger models can be resource-intensive to operate.

### Learning Resources for Gemini

**Official Google Resources:**

- [**Google AI Blog:**](https://ai.google/discover/blogs/) Features articles and updates on Gemini and other Google AI projects.
- [**Google AI for Developers:**](https://ai.google.dev/gemini-api/docs/models/gemini) Provides detailed information on using the [Gemini API](https://ai.google.dev/) and integrating it into applications.
- [**Gemini models:**](https://deepmind.google/technologies/gemini/#:~:text=Gemini%20models%20can%20generate%20text%20and%20images%2C%20combined.,-Could%20Gemini%20show) Learn about LLMs, Gemini models, and Vertex AI.

**Research Papers and Preprints:**

- [**Google AI Research:**](https://ai.google/discover/research/) Offers published papers and preprints on Gemini, including in-depth technical details about its architecture and training.

**Hugging Face:**

- [**Model Hub:**](https://huggingface.co/google) Hosts [pre-trained Gemini models](https://huggingface.co/models?sort=trending&search=google), including community-created and task-specific fine-tuned versions.

***

### Jupyter Notebook Example

> [!note]
> 📔 Read and execute the next [Jupyter Notebook](https://github.com/ua-datalab/Generative-AI/blob/main/Notebooks/Gemini.ipynb) in Google Colab for this session. 


***

```
import requests

def query_gemini(prompt):
  url = "https://api.gemini.google.com/v1/models/gemini-1.5/generate"
  headers = {"Authorization": "Bearer YOUR_API_KEY"}
  data = {"prompt": prompt}

  response = requests.post(url, headers=headers, json=data)
  return response.json()

prompt = "Write a poem about a robot who dreams of becoming a chef."
response = query_gemini(prompt)
print(response)

```



***

Created: 10/15/2024 (C. Lizárraga); 
Last update: 10/17/2024 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
