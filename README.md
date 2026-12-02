# GradSeed

![GradSeed logo](docs/GradSeed-logo-bg.png)

**Deep learning from first principles.**

GradSeed is a lightweight Python library project for learning how deep learning works. It starts with tensor operations and automatic differentiation, then builds toward trainable neural networks. The goal is to make each step of training easy to follow, from the forward pass to the parameter update.

**Launch on 4th March 2027**
<!-- Replace YOUR-GITHUB-USERNAME with the account that owns the GradSeed repository, or paste the URL from Settings → Pages. -->
[Visit the GradSeed website](https://YOUR-GITHUB-USERNAME.github.io/gradseed/)


## Planned modules

| Area | Planned API | Scope |
| --- | --- | --- |
| Core | `gradseed.Tensor`, `gradseed.autograd` | Tensor operations and automatic differentiation |
| Machine learning | `gradseed.ml` | Regression and clustering |
| Neural networks | `gradseed.nn` | Layers, activation functions, and losses |
| Deep learning models | `gradseed.models` | Complete architectures built from reusable layers |
| Optimization | `gradseed.optim` | Optimizers and learning-rate schedules |
| Data | `gradseed.data` | Datasets, transforms, and batching |

## Proposed API

This example illustrates the planned interface for differentiating \(y = x^2 + x\). GradSeed is in development, and the API may change before release.

```python
from gradseed import Tensor

x = Tensor(3.0, requires_grad=True)
y = x * x + x
y.backward()

print(x.grad)  # Expected gradient: 7.0
```

## Development roadmap

1. Implement tensor operations and verify gradients on small computation graphs.
2. Add layers, losses, and an optimizer to train a first neural network.
3. Build an end-to-end image classification example and document the API.
