# Base Images

These images extend Jupyter Docker Stacks with VS Code, nbgitpuller, and optional NVIDIA CUDA support.

## Available variants

The `vscode` image is built for Python 3.14 with these Jupyter and GPU combinations:

| Jupyter variant | GPU variant | Python versions | Image names |
| --- | --- | --- | --- |
| `minimal` | `nocuda` | 3.14 | `vscode-minimal-nocuda-3.14` |
| `scipy` | `nocuda` | 3.14 | `vscode-scipy-nocuda-3.14` |
| `scipy` | `cuda-devel` | 3.14 | `vscode-scipy-cuda-devel-3.14` |

Python 3.14 comes from the upstream `lab-4.7.0` Jupyter image.
