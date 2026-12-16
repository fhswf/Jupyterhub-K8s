ARG BASE_CONTAINER=ghcr.io/fhswf/jupyterhub-k8s/vscode-scipy-cuda-devel-3.14:sha-1b20b49
FROM $BASE_CONTAINER
ARG BASE_CONTAINER
COPY --from=ghcr.io/astral-sh/uv:0.13.13 /uv /uvx /usr/local/bin/
ENV BUILD_IMAGE_NAME deepml
ENV UV_CACHE_DIR=/tmp/uv-cache

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

USER root

# Install apt prerequisits
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    # for torch vision and huggingface nlp and opencv
    libsndfile1 ffmpeg libsm6 libxext6 libgl1\
    # deps for nvidia nemo_toolkit 
    libsndfile1 sox libfreetype6 swig libavdevice-dev pkg-config curl \
    && apt-get clean \
    && rm -rf /tmp/* /var/lib/apt/lists/*

# Build legacy Python packages with a Rust toolchain new enough for edition 2024.
ENV RUSTUP_HOME=/opt/rustup \
    CARGO_HOME=/opt/cargo
ENV PATH=${CARGO_HOME}/bin:${PATH} \
    RUSTUP_TOOLCHAIN=1.85.0
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | \
    sh -s -- -y --no-modify-path --profile minimal --default-toolchain 1.85.0 && \
    chmod -R a+rX "${RUSTUP_HOME}" "${CARGO_HOME}" && \
    chown -R "${NB_UID}:users" "${CARGO_HOME}"

# python wheels that get autocompiled when installed
RUN uv pip install --python /opt/conda/bin/python multidict \
    && rm -rf /tmp/* $HOME/.cache \
    && fix-permissions "${CONDA_DIR}" \
    && fix-permissions "/home/${NB_USER}"

# This step might be required for alternative installs.
# copy libcudnn to /usr/local/cuda 
# RUN cp -P /usr/include/cudnn.h /usr/local/cuda/include
# RUN cp -P /usr/lib/x86_64-linux-gnu/libcudnn* /usr/local/cuda/lib64

# Tensor RT is now in vscode base

# JAVA 1.8 for some old projects that need this runtime
ENV JAVA_HOME /opt/java/openjdk
ENV PATH $JAVA_HOME/bin:$PATH   
ENV LC_ALL='en_US.UTF-8'
ENV JAVA_VERSION jdk8u392-b08

RUN wget -O /tmp/openjdk.tar.gz https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u392-b08/OpenJDK8U-jdk_x64_linux_hotspot_8u392b08.tar.gz \
    && mkdir -p "$JAVA_HOME" \
    && tar --extract --file /tmp/openjdk.tar.gz --directory "$JAVA_HOME"  --strip-components 1 --no-same-owner \
    && rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip  \
    && find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf \
    && ldconfig \
    && java -Xshare:dump

RUN apt-get update \
    && apt-get install -yq --no-install-recommends \
    maven \
    && apt-get clean \
    && rm -rf /tmp/* /var/lib/apt/lists/*

# PyPI's Gensim source distribution is not compatible with Python 3.14 yet;
# conda-forge provides a compiled Python 3.14 package.
RUN conda install --quiet --yes --prefix "${CONDA_DIR}" --channel conda-forge gensim=4.4.0 \
    && conda clean --all -f -y \
    && fix-permissions "${CONDA_DIR}"

USER $NB_UID

# prevent TF from allocating all VRAM
ENV TF_FORCE_GPU_ALLOW_GROWTH true

#RUN uv pip install --python /opt/conda/bin/python flair && rm -rf /tmp/* $HOME/.cache

# Install Python 3.14-compatible TensorFlow and the CUDA 12 runtime libraries
# required by TensorFlow 2.22. The NVIDIA driver supports CUDA 12 applications
# while the image's system CUDA and PyTorch use CUDA 13.
# Flair 0.11.3 pins sentencepiece 0.1.95, which cannot build with current CMake
# and has no Python 3.14 wheel. Use the compatible 0.2.3 wheel instead.
# tokenizers 0.10.3 uses a legacy reference cast rejected by current Rust.
RUN printf 'sentencepiece==0.2.3\n' > /tmp/uv-overrides.txt && \
    RUSTFLAGS="-A invalid_reference_casting" uv pip install --python /opt/conda/bin/python \
    --override /tmp/uv-overrides.txt \
    'tensorflow[and-cuda]==2.22.0' mysql-connector-python keras-tuner pymysql \
    librosa gradio wandb Cython==3.3.2 \
    transformers datasets tokenizers evaluate adapter-transformers diffusers[torch] accelerate \
    nltk flair jiwer audiofile opencv-python tiktoken \
    && rm /tmp/uv-overrides.txt \
    && rm -rf /tmp/* $HOME/.cache

# Install PyTorch
RUN uv pip install --python /opt/conda/bin/python \
    torch==2.9.1 torchvision==0.24.1 torchaudio==2.9.1 --index-url https://download.pytorch.org/whl/cu130 \
    && rm -rf /tmp/* $HOME/.cache

RUN uv pip install --python /opt/conda/bin/python \
    spacy==3.8.21 \
    && rm -rf /tmp/* $HOME/.cache

# optional stuff not included currently
# nemo_toolkit[all] 

# see here: https://github.com/tensorflow/tensorflow/issues/58681
# bugfix for ${CUDA_DIR}/nvvm/libdevice.

LABEL ki.fh-swf.de.jupyterhub.runtime="NVIDIA-GPU"
LABEL ki.fh-swf.de.jupyterhub.namelabel="$BUILD_IMAGE_NAME"
LABEL ki.fh-swf.de.jupyterhub.description="Multipurpose Deep Learning image with cuda"
LABEL org.opencontainers.image.description="Multipurpose Deep Learning image with cuda"
LABEL org.opencontainers.image.authors="Fachhoschschule Südwestfalen"
LABEL org.opencontainers.image.licenses="MIT"
LABEL org.opencontainers.image.base.name=$BASE_CONTAINER
