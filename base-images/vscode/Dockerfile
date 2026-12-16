ARG JUPYTER_VARIANT
ARG CUDA_VARIANT
ARG PYTHON_VERSION=3.14

# lab-4.7.0 provides Python 3.14 on Ubuntu 26.04; use Quay, where this tag is
# published for the Jupyter Docker Stacks images.
FROM quay.io/jupyter/${JUPYTER_VARIANT}-notebook:lab-4.7.0 as nocuda
COPY --from=ghcr.io/astral-sh/uv:0.13.13 /uv /uvx /usr/local/bin/

ARG JUPYTER_VARIANT
ARG CUDA_VARIANT
ARG PYTHON_VERSION
USER root
RUN case "$PYTHON_VERSION" in \
    3.14) ln -sf "$CONDA_DIR/bin/python" /usr/local/bin/python-jupyter ;; \
    3.15) python_env="$CONDA_DIR/envs/python315"; \
          if [ "$JUPYTER_VARIANT" = "scipy" ]; then \
              conda create --yes --no-pin --repodata-fn=repodata.json --prefix "$CONDA_DIR/envs/python315" --channel conda-forge \
                  python=3.15.3 ipykernel altair beautifulsoup4 bokeh bottleneck cloudpickle cython dask dill h5py \
                  ipympl ipywidgets 'blas=*=openblas' matplotlib-base numba numexpr openpyxl pandas patsy protobuf \
                  pytables scikit-image scikit-learn scipy seaborn sqlalchemy statsmodels sympy widgetsnbextension xlrd; \
          else \
              conda create --yes --no-pin --repodata-fn=repodata.json --prefix "$CONDA_DIR/envs/python315" --channel conda-forge \
                  python=3.15.3 ipykernel; \
          fi && \
          rm -rf "$CONDA_DIR/share/jupyter/kernels/python3" && \
          "$python_env/bin/python" -m ipykernel install --prefix "$CONDA_DIR" --name python3 --display-name "Python 3.15" && \
          ln -sf "$python_env/bin/python" /usr/local/bin/python-jupyter && \
          fix-permissions "$python_env" && \
          conda clean --all --yes ;; \
    *) echo "Unsupported PYTHON_VERSION: $PYTHON_VERSION" >&2; exit 1 ;; \
    esac
USER $NB_UID

ENV BUILD_CUDA_VARIANT=$CUDA_VARIANT
ENV BUILD_JUPYTER_VARIANT=$JUPYTER_VARIANT
ENV BUILD_PYTHON_VERSION=$PYTHON_VERSION
ENV BUILD_PYTHON_EXECUTABLE=/usr/local/bin/python-jupyter
ENV BUILD_IMAGE_NAME vscode-${BUILD_JUPYTER_VARIANT}-${BUILD_CUDA_VARIANT}-python-${BUILD_PYTHON_VERSION}
ENV PATH=${CONDA_DIR}/envs/python315/bin:$PATH

LABEL maintainer "Fachhochschule Südwestfalen"
LABEL ki.fh-swf.de.jupyterhub.runtime="CPU"
LABEL ki.fh-swf.de.jupyterhub.python="${BUILD_PYTHON_VERSION}"
LABEL ki.fh-swf.de.jupyterhub.namelabel="jupyter/${BUILD_JUPYTER_VARIANT}-notebook"
LABEL ki.fh-swf.de.jupyterhub.description="Based on the original jupyterlab ${BUILD_JUPYTER_VARIANT}-notebook"
LABEL org.opencontainers.image.description="Based on the original jupyterlab ${BUILD_JUPYTER_VARIANT}-notebook"
LABEL org.opencontainers.image.authors="Fachhoschschule Südwestfalen"
LABEL org.opencontainers.image.licenses="MIT"
LABEL org.opencontainers.image.python.version="${BUILD_PYTHON_VERSION}"

###############
#  cuda 
###############
FROM nocuda as cuda

USER root

ENV NVARCH x86_64
# CUDA 13.0 is not published for Ubuntu 26.04; 13.4 is the earliest available.
ENV CUDA_VERSION 13.4

# CUDA 13.x requires an NVIDIA host driver >= 580.65.06.
ENV NVIDIA_REQUIRE_CUDA "cuda>=13.4"
ENV NV_CUDA_CUDART_VERSION 13.4.92-1

RUN apt-get update && apt-get install -y --no-install-recommends \
    gnupg2 curl ca-certificates && \
    curl -fsSLO https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2604/${NVARCH}/cuda-keyring_1.1-1_all.deb && \
    dpkg -i cuda-keyring_1.1-1_all.deb && \
    apt-get purge --autoremove -y curl \
    && rm -rf /var/lib/apt/lists/*

## For libraries in the cuda-compat-* package: https://docs.nvidia.com/cuda/eula/index.html#attachment-a
RUN apt-get update && apt-get install -y --no-install-recommends \
    cuda-cudart-13-4=${NV_CUDA_CUDART_VERSION} \
    cuda-compat-13-4 \
    && rm -rf /var/lib/apt/lists/*

# Required for nvidia-docker v1
RUN echo "/usr/local/nvidia/lib" >> /etc/ld.so.conf.d/nvidia.conf \
    && echo "/usr/local/nvidia/lib64" >> /etc/ld.so.conf.d/nvidia.conf

# use compat package
# ENV LD_LIBRARY_PATH=/usr/local/cuda/compat:$LD_LIBRARY_PATH

ENV PATH /usr/local/nvidia/bin:/usr/local/cuda/bin:${PATH}
ENV LD_LIBRARY_PATH /usr/local/nvidia/lib:/usr/local/nvidia/lib64

COPY NVIDIA_LICENSE / 

# trigger for nvidia-container-runtime 
ENV NVIDIA_VISIBLE_DEVICES all
ENV NVIDIA_DRIVER_CAPABILITIES compute,utility

USER $NB_UID

# extra nvidia tools (nvidia-ml-py is wrapper for nvml c-library)
RUN uv pip install --python "$BUILD_PYTHON_EXECUTABLE" nvidia-ml-py \
    && rm -rf /tmp/* $HOME/.cache

LABEL ki.fh-swf.de.jupyterhub.runtime="NVIDIA-GPU"
LABEL ki.fh-swf.de.jupyterhub.cuda="${BUILD_CUDA_VARIANT}"
LABEL ki.fh-swf.de.jupyterhub.namelabel="${BUILD_JUPYTER_VARIANT}-${BUILD_CUDA_VARIANT}"
LABEL ki.fh-swf.de.jupyterhub.description="Based on the original jupyterlab ${BUILD_JUPYTER_VARIANT}-notebook with ${BUILD_CUDA_VARIANT}."
LABEL org.opencontainers.image.description="Based on the original jupyterlab ${BUILD_JUPYTER_VARIANT}-notebook with ${BUILD_CUDA_VARIANT}."


###############
#  cuda-runtime 
###############
FROM cuda as cuda-runtime

USER root

ENV NV_CUDA_LIB_VERSION 13.4.3-1

ENV NV_NVTX_VERSION 13.4.92-1
ENV NV_LIBNPP_VERSION 13.2.0.58-1
ENV NV_LIBNPP_PACKAGE libnpp-13-4=${NV_LIBNPP_VERSION}
ENV NV_LIBCUSPARSE_VERSION 12.8.6.72-1

ENV NV_LIBCUBLAS_PACKAGE_NAME libcublas-13-4
ENV NV_LIBCUBLAS_VERSION 13.8.0.4-1
ENV NV_LIBCUBLAS_PACKAGE ${NV_LIBCUBLAS_PACKAGE_NAME}=${NV_LIBCUBLAS_VERSION}

ENV NV_LIBNCCL_PACKAGE_NAME libnccl2
ENV NV_LIBNCCL_PACKAGE_VERSION 2.32.3-1
ENV NCCL_VERSION 2.32.3-1
ENV NV_LIBNCCL_PACKAGE ${NV_LIBNCCL_PACKAGE_NAME}=${NV_LIBNCCL_PACKAGE_VERSION}+cuda13.4

RUN apt-get update && apt-get install -y --no-install-recommends \
    cuda-libraries-13-4=${NV_CUDA_LIB_VERSION} \
    ${NV_LIBNPP_PACKAGE} \
    cuda-nvtx-13-4=${NV_NVTX_VERSION} \
    libcusparse-13-4=${NV_LIBCUSPARSE_VERSION} \
    ${NV_LIBCUBLAS_PACKAGE} \
    ${NV_LIBNCCL_PACKAGE} \
    && rm -rf /var/lib/apt/lists/*

# Keep apt from auto upgrading the cublas and nccl packages. See https://gitlab.com/nvidia/container-images/cuda/-/issues/88
RUN apt-mark hold ${NV_LIBCUBLAS_PACKAGE_NAME} ${NV_LIBNCCL_PACKAGE_NAME}

LABEL ki.fh-swf.de.jupyterhub.namelabel="${BUILD_JUPYTER_VARIANT}-${BUILD_CUDA_VARIANT}"
LABEL ki.fh-swf.de.jupyterhub.description="Based on the original jupyterlab ${BUILD_JUPYTER_VARIANT}-notebook with ${BUILD_CUDA_VARIANT}."
LABEL org.opencontainers.image.description="Based on the original jupyterlab ${BUILD_JUPYTER_VARIANT}-notebook with ${BUILD_CUDA_VARIANT}."
LABEL ki.fh-swf.de.jupyterhub.runtime.cudnn="${NV_CUDNN_VERSION}"

USER $NB_UID

###############
#  cuda-cudnn 
###############
FROM cuda-runtime as cuda-cudnn

USER root

ENV NV_CUDNN_VERSION 9.29.0.40-1
ENV NV_CUDNN_PACKAGE_NAME libcudnn9-cuda-13
ENV NV_CUDNN_PACKAGE libcudnn9-cuda-13=${NV_CUDNN_VERSION}

LABEL com.nvidia.cudnn.version="${NV_CUDNN_VERSION}"

RUN apt-get update && apt-get install -y --no-install-recommends \
    ${NV_CUDNN_PACKAGE} \
    && apt-mark hold ${NV_CUDNN_PACKAGE_NAME} \
    && rm -rf /var/lib/apt/lists/*


# conda LD_LIBRARY_PATH contains conflicting packages 
#ENV LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${CONDA_DIR}/lib/
RUN echo LD_LIBRARY_PATH="${LD_LIBRARY_PATH}" >> /etc/environment 
ENV CPATH=$CONDA_DIR/include
RUN echo CPATH="${CPATH}" >> /etc/environment

LABEL ki.fh-swf.de.jupyterhub.namelabel="${BUILD_JUPYTER_VARIANT}-${BUILD_CUDA_VARIANT}"
LABEL ki.fh-swf.de.jupyterhub.description="Based on the original jupyterlab ${BUILD_JUPYTER_VARIANT}-notebook with ${BUILD_CUDA_VARIANT}."
LABEL org.opencontainers.image.description="Based on the original jupyterlab ${BUILD_JUPYTER_VARIANT}-notebook with ${BUILD_CUDA_VARIANT}."
LABEL ki.fh-swf.de.jupyterhub.runtime.cudnn="${NV_CUDNN_VERSION}"

USER $NB_UID

###############
# cuda-devel
###############

FROM cuda-cudnn as cuda-devel

USER root

ENV NV_CUDA_LIB_VERSION "13.4.3-1"

ENV NV_CUDA_CUDART_DEV_VERSION 13.4.92-1
ENV NV_NVML_DEV_VERSION 13.4.92-1
ENV NV_LIBCUSPARSE_DEV_VERSION 12.8.6.72-1
ENV NV_LIBNPP_DEV_VERSION 13.2.0.58-1
ENV NV_LIBNPP_DEV_PACKAGE libnpp-dev-13-4=${NV_LIBNPP_DEV_VERSION}

ENV NV_LIBCUBLAS_DEV_VERSION 13.8.0.4-1
ENV NV_LIBCUBLAS_DEV_PACKAGE_NAME libcublas-dev-13-4
ENV NV_LIBCUBLAS_DEV_PACKAGE ${NV_LIBCUBLAS_DEV_PACKAGE_NAME}=${NV_LIBCUBLAS_DEV_VERSION}

ENV NV_CUDA_NSIGHT_COMPUTE_VERSION 13.4.3-1
ENV NV_CUDA_NSIGHT_COMPUTE_DEV_PACKAGE cuda-nsight-compute-13-4=${NV_CUDA_NSIGHT_COMPUTE_VERSION}

ENV NV_LIBNCCL_DEV_PACKAGE_NAME libnccl-dev
ENV NV_LIBNCCL_DEV_PACKAGE_VERSION 2.32.3-1
ENV NCCL_VERSION 2.32.3-1
ENV NV_LIBNCCL_DEV_PACKAGE ${NV_LIBNCCL_DEV_PACKAGE_NAME}=${NV_LIBNCCL_DEV_PACKAGE_VERSION}+cuda13.4

RUN apt-get update && apt-get install -y --no-install-recommends \
    cuda-cudart-dev-13-4=${NV_CUDA_CUDART_DEV_VERSION} \
    cuda-command-line-tools-13-4=${NV_CUDA_LIB_VERSION} \
    cuda-minimal-build-13-4=${NV_CUDA_LIB_VERSION} \
    cuda-libraries-dev-13-4=${NV_CUDA_LIB_VERSION} \
    cuda-nvml-dev-13-4=${NV_NVML_DEV_VERSION} \
    ${NV_LIBNPP_DEV_PACKAGE} \
    libcusparse-dev-13-4=${NV_LIBCUSPARSE_DEV_VERSION} \
    ${NV_LIBCUBLAS_DEV_PACKAGE} \
    ${NV_LIBNCCL_DEV_PACKAGE} \
    ${NV_CUDA_NSIGHT_COMPUTE_DEV_PACKAGE} \
    && rm -rf /var/lib/apt/lists/*

# cudnn devel
ENV NV_CUDNN_VERSION 9.29.0.40-1
ENV NV_CUDNN_PACKAGE_NAME libcudnn9-cuda-13
ENV NV_CUDNN_PACKAGE libcudnn9-cuda-13=${NV_CUDNN_VERSION}
ENV NV_CUDNN_PACKAGE_DEV libcudnn9-dev-cuda-13=${NV_CUDNN_VERSION}

RUN apt-get update && apt-get install -y --no-install-recommends \
    ${NV_CUDNN_PACKAGE} \
    ${NV_CUDNN_PACKAGE_DEV} \
    && apt-mark hold ${NV_CUDNN_PACKAGE_NAME} \
    && rm -rf /var/lib/apt/lists/*

# extra Install TensorRT
ENV NV_TRT_VERSION 11.4.0.106
ENV NV_TENSOR_RT_TAG ${NV_TRT_VERSION}-1+cuda13.4

# Install TensorRT runtime/development libraries and Python bindings directly.
# The CUDA 13.4 `tensorrt` metapackage cannot be resolved on Ubuntu 26.04.
RUN apt-get update && apt-get install -y --no-install-recommends \
    libnvinfer-bin=${NV_TENSOR_RT_TAG} \
    libnvinfer11=${NV_TENSOR_RT_TAG} \
    libnvinfer-plugin11=${NV_TENSOR_RT_TAG} \
    libnvinfer-vc-plugin11=${NV_TENSOR_RT_TAG} \
    libnvinfer-lean11=${NV_TENSOR_RT_TAG} \
    libnvinfer-dispatch11=${NV_TENSOR_RT_TAG} \
    libnvonnxparsers11=${NV_TENSOR_RT_TAG} \
    libnvinfer-dev=${NV_TENSOR_RT_TAG} \
    libnvinfer-lean-dev=${NV_TENSOR_RT_TAG} \
    libnvinfer-dispatch-dev=${NV_TENSOR_RT_TAG} \
    libnvinfer-plugin-dev=${NV_TENSOR_RT_TAG} \
    libnvinfer-vc-plugin-dev=${NV_TENSOR_RT_TAG} \
    libnvonnxparsers-dev=${NV_TENSOR_RT_TAG} \
    libnvinfer-cmake-dev=${NV_TENSOR_RT_TAG} \
    libnvinfer-headers-dev=${NV_TENSOR_RT_TAG} \
    libnvinfer-safe-headers-dev=${NV_TENSOR_RT_TAG} \
    libnvinfer-headers-plugin-dev=${NV_TENSOR_RT_TAG} \
    libnvinfer-headers-python-plugin-dev=${NV_TENSOR_RT_TAG} \
    python3-libnvinfer=${NV_TENSOR_RT_TAG} \
    python3-libnvinfer-lean=${NV_TENSOR_RT_TAG} \
    python3-libnvinfer-dispatch=${NV_TENSOR_RT_TAG} \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# trick tf to use newer rt version
#RUN ln -s /usr/lib/x86_64-linux-gnu/libnvinfer.so.8 /usr/lib/x86_64-linux-gnu/libnvinfer.so.7 \
#    && ln -s /usr/lib/x86_64-linux-gnu/libnvinfer_plugin.so.8 /usr/lib/x86_64-linux-gnu/libnvinfer_plugin.so.7 \
#    && ln -s /usr/lib/x86_64-linux-gnu/libnvonnxparser.so.8 /usr/lib/x86_64-linux-gnu/libnvonnxparser.so.7 \
#    && ln -s /usr/lib/x86_64-linux-gnu/libnvparsers.so.8 /usr/lib/x86_64-linux-gnu/libnvparsers.so.7
#not sure if still required

# Keep apt from auto upgrading the cublas and nccl packages. See https://gitlab.com/nvidia/container-images/cuda/-/issues/88
RUN apt-mark hold ${NV_LIBCUBLAS_DEV_PACKAGE_NAME} ${NV_LIBNCCL_DEV_PACKAGE_NAME}
ENV LIBRARY_PATH /usr/local/cuda/lib64/stubs

USER $NB_UID

###############
#  vscode 
###############
FROM ${CUDA_VARIANT}

USER root

### VS-Code install 
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    fonts-dejavu \
    htop \
    build-essential gcc g++ gnupg2 make less cmake \
    wget curl jq moreutils nodejs npm \
    openssh-client \
    iputils-ping \
    && apt-get clean && \
    rm -rf /var/lib/apt/lists/*

#  Code Server server-proxy/vscode-proxy from https://coder.com/docs/code-server/latest
ENV CODE_VERSION=4.92.2 

ENV CODE_BUILTIN_EXTENSIONS_DIR=/usr/lib/code-server/lib/vscode/extensions/
ENV PATH=/opt/code-server/bin:$PATH \
    CS_DISABLE_GETTING_STARTED_OVERRIDE=1

ENV CODE_EXTENSIONSDIR='/home/$NB_USER/.local/share/code-server-$BUILD_IMAGE_NAME/extensions/'
ENV CODE_USERDATADIR='/home/$NB_USER/.local/share/code-server-$BUILD_IMAGE_NAME/'

#ENV SERVICE_URL=https://open-vsx.org/vscode/gallery 
#ENV ITEM_URL=https://open-vsx.org/vscode/item

# maybe create a image specific folder for vs code extensions inside $HOME and install extension at runtime via script
RUN cd /tmp \
    && curl -fOL https://github.com/coder/code-server/releases/download/v${CODE_VERSION}/code-server_${CODE_VERSION}_amd64.deb \
    && curl -sL https://upload.wikimedia.org/wikipedia/commons/9/9a/Visual_Studio_Code_1.35_icon.svg -o vscode.svg \
    && dpkg -i code-server_${CODE_VERSION}_amd64.deb \
    && rm -f code-server_${CODE_VERSION}_amd64.deb \
    && rm -rf /tmp/* $HOME/.config $HOME/.local $HOME/.cache \
    && fix-permissions $HOME && fix-permissions $CONDA_DIR && fix-permissions /home/$NB_USER

RUN code-server --extensions-dir ${CODE_BUILTIN_EXTENSIONS_DIR} --install-extension ms-python.python \
    && code-server --extensions-dir ${CODE_BUILTIN_EXTENSIONS_DIR} --install-extension ms-toolsai.jupyter \
    && code-server --extensions-dir ${CODE_BUILTIN_EXTENSIONS_DIR} --install-extension ms-toolsai.vscode-jupyter-cell-tags \
    && code-server --extensions-dir ${CODE_BUILTIN_EXTENSIONS_DIR} --install-extension humao.rest-client \
    && code-server --extensions-dir ${CODE_BUILTIN_EXTENSIONS_DIR} --install-extension redhat.vscode-yaml \ 
    && code-server --extensions-dir ${CODE_BUILTIN_EXTENSIONS_DIR} --install-extension donjayamanne.githistory \ 
    && code-server --extensions-dir ${CODE_BUILTIN_EXTENSIONS_DIR} --install-extension alefragnani.project-manager \ 
    && code-server --extensions-dir ${CODE_BUILTIN_EXTENSIONS_DIR} --install-extension esbenp.prettier-vscode \  
    ## Create folders temp and tmp for Jupyter extension, 202 shoueld default to the verison 2023-X.XYZ
    && cd ${CODE_BUILTIN_EXTENSIONS_DIR}/ms-toolsai.jupyter-202* \
    && mkdir -m 1777 temp \
    && mkdir -m 1777 tmp \
    # update defualt values 
    && QUERY='.contributes.configuration.properties."python.condaPath".default="/opt/conda/bin/conda"' \
    && jq $QUERY /usr/lib/code-server/lib/vscode/extensions/ms-python.python-*/package.json | sponge /usr/lib/code-server/lib/vscode/extensions/ms-python.python-*/package.json \
    && jq --arg interpreter "$BUILD_PYTHON_EXECUTABLE" '.contributes.configuration.properties."python.defaultInterpreterPath".default=$interpreter' /usr/lib/code-server/lib/vscode/extensions/ms-python.python-*/package.json | sponge /usr/lib/code-server/lib/vscode/extensions/ms-python.python-*/package.json \
    && rm -rf /tmp/* $HOME/.config $HOME/.local $HOME/.cache \
    && fix-permissions $HOME && fix-permissions $CONDA_DIR && fix-permissions /home/$NB_USER \
    && fix-permissions $CODE_BUILTIN_EXTENSIONS_DIR \
    && cd /tmp 

RUN uv pip install --python /opt/conda/bin/python \
    jupyterlab-lsp==5.3.0 \
    jupyter-server-proxy==4.0.0  \
    git+https://github.com/fhswf/Jupyterhub-K8s.git@main#subdirectory=packages/jupyter_vscodeserver_proxy  \
    jedi-language-server \
    nbgitpuller \
    && rm -rf /tmp/* $HOME/.cache

# only install scilab-kernel for scipy notebooks
RUN if [ "$JUPYTER_VARIANT" = "scipy" ]; \
    then uv pip install --python "$BUILD_PYTHON_EXECUTABLE" scilab-kernel && rm -rf /tmp/* $HOME/.cache; \
    fi 

# conda tectlive latex lsp
# conda install --channel conda-forge tectonic texlab chktex
# conda install -c conda-forge texlab chktex

# make /home group writable in case we want to move /home/$NB_USER
RUN chmod g+rwx /home
# copy start scripts
COPY rebind_home.sh /usr/local/bin/before-notebook.d/01_rebind_home.sh
RUN  chmod +x /usr/local/bin/before-notebook.d/01_rebind_home.sh
COPY setup_env.sh /usr/local/bin/before-notebook.d/10_setup_env.sh  
RUN  chmod +x /usr/local/bin/before-notebook.d/10_setup_env.sh
COPY clean_runtime.sh /usr/local/bin/before-notebook.d/40_clean_runtime.sh
RUN  chmod +x /usr/local/bin/before-notebook.d/40_clean_runtime.sh
COPY launch_services.sh /usr/local/bin/before-notebook.d/60_launch_services.sh
RUN  chmod +x /usr/local/bin/before-notebook.d/60_launch_services.sh
# COPY configure_cuda.sh /usr/local/bin/before-notebook.d/80_configure_cuda.sh
# RUN  chmod +x /usr/local/bin/before-notebook.d/80_configure_cuda.sh

# git LFS and other extras
RUN apt-get update \
    && curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash \
    && apt-get install -y --no-install-recommends \
    git-lfs zlib1g-dev git-core bash-completion \
    libncurses-dev \
    && apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# user 
USER $NB_UID

RUN uv pip install --python "$BUILD_PYTHON_EXECUTABLE" bash_kernel \
    && "$BUILD_PYTHON_EXECUTABLE" -m bash_kernel.install --prefix /opt/conda \
    && rm -rf /tmp/* $HOME/.cache

## npm language servers:
ENV npm_config_prefix=/opt/conda \
    npm_config_cache=/opt/conda/npm-cache

RUN npm install -g --prefix /opt/conda --save-dev \
    bash-language-server \
    pyright \
    sql-language-server \
    typescript-language-server \
    unified-language-server \
    vscode-css-languageserver-bin \
    vscode-html-languageserver-bin \
    yaml-language-server \
    vscode-json-languageserver-bin \
    && rm -rf /tmp/* $HOME/.cache

LABEL ki.fh-swf.de.jupyterhub.namelabel="vscode-${BUILD_JUPYTER_VARIANT}-${BUILD_CUDA_VARIANT}"
LABEL ki.fh-swf.de.jupyterhub.description="Based on the original jupyterlab ${BUILD_JUPYTER_VARIANT}-notebook VS Code and ${BUILD_CUDA_VARIANT}."
LABEL org.opencontainers.image.description="Based on the original jupyterlab ${BUILD_JUPYTER_VARIANT}-notebook VS Code and ${BUILD_CUDA_VARIANT}."
