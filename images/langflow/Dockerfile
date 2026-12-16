# Langflow supports Python 3.14; use the current Python 3.14 base image.
ARG BASE_CONTAINER=ghcr.io/fhswf/jupyterhub-k8s/vscode-scipy-nocuda:sha-19919cc
#ARG BASE_CONTAINER=ghcr.io/fhswf/jupyterhub-k8s/vscode-minimal-nocuda:sha-19919cc
FROM $BASE_CONTAINER
ARG BASE_CONTAINER
COPY --from=ghcr.io/astral-sh/uv:0.13.13 /uv /uvx /usr/local/bin/
ENV BUILD_IMAGE_NAME langflow

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

USER root

USER $NB_UID

# Debug
RUN python --version

# Add Langflow proxy
# The proxy requirements contain stale pins for cffi, faiss-cpu, fastavro,
# numpy, onnxruntime, and pypika.
# Override them with versions compatible with Python 3.14 and the locked dependents.
RUN printf 'cffi==2.0.0\nfaiss-cpu==1.16.1\nfastavro==1.14.0\nnumpy==2.5.5\nonnxruntime==1.32.0\npypika==0.51.1\n' > /tmp/uv-overrides.txt && \
    uv pip install --python /opt/conda/bin/python \
      --override /tmp/uv-overrides.txt \
      git+https://github.com/fhswf/Jupyterhub-K8s.git@main#subdirectory=packages/jupyter_langflow_proxy && \
    rm /tmp/uv-overrides.txt

ENV LANGFLOW_AUTO_LOGIN="true"
ENV AUTHENTICATION_DISABLED="true"
ENV DO_NOT_TRACK="false"

# Patch BASE-HREF in der built index.html
# RUN sed -i 's|<base href="/" />|<base href="./" />|' \
#     /app/.venv/lib/python3.14/site-packages/langflow/frontend/index.html
# RUN sed -i \
#   -e 's|http://localhost:7860|.|g' \
#   /app/.venv/lib/python3.14/site-packages/langflow/frontend/assets/*.js

# 2) Frontend‐Assets patchen:
ARG SITE_PACKAGES=/opt/conda/lib/python3.14/site-packages
RUN sed -i 's|<base href="/" />|<base href="./" />|' "$SITE_PACKAGES/langflow/frontend/index.html"
RUN find "$SITE_PACKAGES/langflow/frontend/assets" -type f -name '*.js' -exec sed -i \
    -e 's|http://localhost:[0-9]\+|.|g' \
    -e 's|fetch("/|fetch("./|g' \
    -e 's|axios\.\(get\|post\)("/|axios.\1("./|g' \
    -e 's|/api/|./api/|g' \
    -e 's|/health_check|./health_check|g' \
{} +

LABEL ki.fh-swf.de.jupyterhub.runtime="CPU"
LABEL ki.fh-swf.de.jupyterhub.namelabel="$BUILD_IMAGE_NAME"
LABEL ki.fh-swf.de.jupyterhub.description="Langflow JupyterHub"
LABEL org.opencontainers.image.description="Langflow JupyterHub"
LABEL org.opencontainers.image.authors="Fachhoschschule Südwestfalen"
LABEL org.opencontainers.image.licenses="MIT"
LABEL org.opencontainers.image.base.name=$BASE_CONTAINER
