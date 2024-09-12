### Self-Guided Introductory Session on PyTorch


<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c6/PyTorch_logo_black.svg/640px-PyTorch_logo_black.svg.png" width=640>

***

**1. Advantages of Using PyTorch for Deep Learning Tasks:**
- **Dynamic Computational Graphs:** PyTorch uses dynamic computation graphs, allowing for flexibility in model building and debugging.
- **Pythonic Nature:** PyTorch integrates seamlessly with Python, making it easy to learn and use, especially for those familiar with Python.
- **Strong Community and Ecosystem:** A large, active community with extensive resources, tutorials, and libraries that enhance productivity.
- **Interoperability with Other Libraries:** PyTorch works well with other libraries, like NumPy and sci-kit-learn, enabling smooth integration of various tools.
- **GPU Acceleration:** PyTorch has built-in support for CUDA, allowing models to run on GPUs for faster computation.
- **Extensive Model Zoo:** Access to a wide variety of pre-trained models that can be easily fine-tuned for specific tasks.

**2. Sequential Gradual List of Short PyTorch Examples:**

**Step 1: Installing PyTorch**
```bash
pip install torch torchvision torchaudio
```

**Step 2: Importing PyTorch and Checking for GPU Availability**
```python
import torch

# Check for GPU
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print(f'Using device: {device}')
```

**Step 3: Creating Tensors**
```python
# Create a 2x3 tensor
tensor = torch.tensor([[1, 2, 3], [4, 5, 6]])
print(tensor)

# Creating a random tensor with GPU support
tensor_gpu = torch.randn((3, 3), device=device)
print(tensor_gpu)
```

**Step 4: Basic Operations with Tensors**
```python
# Addition
tensor_sum = tensor + tensor
print(tensor_sum)

# Element-wise multiplication
tensor_mul = tensor * tensor
print(tensor_mul)

# Matrix multiplication
tensor_matmul = torch.matmul(tensor, tensor.T)
print(tensor_matmul)
```

**Step 5: Building a Simple Neural Network**
```python
import torch.nn as nn

# Define a simple feedforward neural network
class SimpleNN(nn.Module):
    def __init__(self):
        super(SimpleNN, self).__init__()
        self.fc1 = nn.Linear(3, 2)
        self.fc2 = nn.Linear(2, 1)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = torch.sigmoid(self.fc2(x))
        return x

# Initialize the model, loss function, and optimizer
model = SimpleNN().to(device)
loss_fn = nn.BCELoss()
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)
```

**Step 6: Training the Neural Network**
```python
# Dummy input and target
input_data = torch.tensor([[1.0, 2.0, 3.0]], device=device)
target = torch.tensor([[1.0]], device=device)

# Forward pass
output = model(input_data)
loss = loss_fn(output, target)

# Backward pass and optimization
optimizer.zero_grad()
loss.backward()
optimizer.step()

print(f'Output: {output.item()}, Loss: {loss.item()}')
```

**Step 7: Saving and Loading the Model**
```python
# Saving the model
torch.save(model.state_dict(), 'simple_nn.pth')

# Loading the model
model_loaded = SimpleNN()
model_loaded.load_state_dict(torch.load('simple_nn.pth'))
model_loaded.to(device)
```

**3. PyTorch Learning Resources:**
- **Books:**
  - ["Deep Learning with PyTorch"](https://github.com/deep-learning-with-pytorch/dlwpt-code) by Eli Stevens, Luca Antiga, and Thomas Viehmann.
  - ["Programming PyTorch for Deep Learning"](https://github.com/falloutdurham/beginners-pytorch-deep-learning) by Ian Pointer.
  - ["Machine Learning with PyTorch and Scikit-Learn"](https://github.com/rasbt/machine-learning-book) by Sebastian Raschka and Yuxi (Hayden) Liu.
- **Online Courses:**
  - [PyTorch: Deep Learning and Artificial Intelligence](https://www.udemy.com/course/pytorch-deep-learning/) – A comprehensive course on Udemy.
  - [Fast.ai's Practical Deep Learning for Coders](https://course.fast.ai/) – An in-depth course that uses PyTorch.
  - [Deep Learning with PyTorch: A 60 Minute Blitz](https://pytorch.org/tutorials/beginner/deep_learning_60min_blitz.html) – A quick, hands-on introduction.
- **Documentation:**
  - [Official PyTorch Documentation](https://pytorch.org/docs/stable/index.html) – The primary resource for all things PyTorch.
  - [PyTorch Tutorials](https://pytorch.org/tutorials/) – A variety of tutorials ranging from beginner to advanced topics.
  - [PyTorch Lightning](https://lightning.ai/docs/pytorch/stable/)
- **Tutorials and Blogs:**
  - [Primers: PyTorch](https://aman.ai/primers/pytorch/). Aman.AI.
  - [Deep Learning with PyTorch: A 60 Minute Blitz](https://pytorch.org/tutorials/beginner/deep_learning_60min_blitz.html). PyTorch. 
  - [PyTorch Blog](https://pytorch.org/blog/) – Updates, tutorials, and case studies related to PyTorch.
  - [Towards Data Science](https://towardsdatascience.com/) – Numerous articles and tutorials on PyTorch and deep learning.

**4. General References:**
- Paszke, A., et al. (2019). [PyTorch: An Imperative Style, High-Performance Deep Learning Library](https://proceedings.neurips.cc/paper_files/paper/2019/file/bdbca288fee7f92f2bfa9f7012727740-Paper.pdf). *NeurIPS*.
- He, K., et al. (2016). [Deep Residual Learning for Image Recognition](https://www.cv-foundation.org/openaccess/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf). *Proceedings of the IEEE conference on computer vision and pattern recognition (CVPR)*.
- Zhang, Aston and Lipton, Zachary C. and Li, Mu and Smola, Alexander J., et al. (2023). [Dive into Deep Learning](https://d2l.ai/index.html). *Cambridge University Press*.
- Goodfellow, I., et al. (2016). [Deep Learning](https://www.deeplearningbook.org/). *MIT Press*.


***

Created: 08/18/2024 (C. Lizárraga)

Updated: 09/11/2024 (C. Lizárraga)

[DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute,
University of Arizona. 


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)