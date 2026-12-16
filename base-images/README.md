# Base Images

These images extend Jupyter Docker Stacks with VS Code, nbgitpuller, and optional NVIDIA CUDA support.

## Available variants

The `vscode` image is built for Python 3.14 and 3.15 with these Jupyter and GPU combinations:

| Jupyter variant | GPU variant | Python versions | Image names |
| --- | --- | --- | --- |
| `minimal` | `nocuda` | 3.14, 3.15 | `vscode-minimal-nocuda-3.14`, `vscode-minimal-nocuda-3.15` |
| `scipy` | `nocuda` | 3.14, 3.15 | `vscode-scipy-nocuda-3.14`, `vscode-scipy-nocuda-3.15` |
| `scipy` | `cuda-devel` | 3.14, 3.15 | `vscode-scipy-cuda-devel-3.14`, `vscode-scipy-cuda-devel-3.15` |

Python 3.14 comes from the upstream `lab-4.7.0` Jupyter image. Python 3.15 is installed into that image's Conda environment from conda-forge, since the upstream Jupyter image does not yet publish a Python 3.15 tag.
