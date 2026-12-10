
FROM ghcr.io/fhswf/jupyterhub-docker-stacks/scipy-notebook:latest
COPY --from=ghcr.io/astral-sh/uv:0.13.13 /uv /uvx /usr/local/bin/

LABEL maintainer="FH SWF"

USER root

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    fonts-dejavu \
    tzdata \
    gfortran \
    gcc \
    scilab \
    pari-gp \
    libpari-dev \
    libgmp-dev \
    htop \
    wget \
    curl \
    iputils-ping \
    && apt-get clean && \
    rm -rf /var/lib/apt/lists/*

USER $NB_UID

# Keep these versions compatible with the Ubuntu 18.04 base image (glibc 2.27).
RUN uv pip install --python /opt/conda/bin/python --upgrade jupyterhub && \
    uv pip install --python /opt/conda/bin/python nbgitpuller ipywidgets && \
    uv pip install --python /opt/conda/bin/python torch torchvision torchaudio \
        --extra-index-url https://download.pytorch.org/whl/cu117 && \
    uv pip install --python /opt/conda/bin/python transformers 'datasets<4.1' 'pyarrow<21' metrics tokenizers && \
    uv pip install --python /opt/conda/bin/python spacy && \
    uv pip install --python /opt/conda/bin/python nltk && \
    uv pip install --python /opt/conda/bin/python gensim && \
    uv pip install --python /opt/conda/bin/python rasa 'confluent-kafka<2.5' && \
    uv pip install --python /opt/conda/bin/python scikit-learn

USER root

ENV LD_LIBRARY_PATH=${CONDA_DIR}/lib/:${LD_LIBRARY_PATH}
RUN echo LD_LIBRARY_PATH="${LD_LIBRARY_PATH}" >> /etc/environment 
ENV CPATH=$CONDA_DIR/include
RUN echo CPATH="${CPATH}" >> /etc/environment

USER $NB_UID

ENV CPATH=$CONDA_DIR/include:$CPATH

# the label fhswf.jupyterhub.runtime has to be present for runtime detection of available images 
LABEL fhswf.jupyterhub.runtime="NVIDIA-GPU"
LABEL fhswf.jupyterhub.namelabel="Jupyter NLP"
LABEL fhswf.jupyterhub.description="Custom JupyterLab image for natural language processing."
LABEL org.opencontainers.image.description="Custom JupyterLab image for natural language processing."
LABEL org.opencontainers.image.authors="Fachhoschschule Südwestfalen"
LABEL org.opencontainers.image.licenses="MIT"
