# Base image for the Algorithmic Trading System Cloud Agent environment.
#
# The project pins scientific dependencies (numpy 1.26.4, pandas 2.0.3,
# scipy 1.10.1, scikit-learn 1.3.0, statsmodels 0.14.0, catboost 1.2.1) that
# only publish prebuilt wheels for Python 3.11, so the toolchain is pinned to
# 3.11 here. python:3.11-bookworm already ships git, curl and a C toolchain,
# which are needed for the pandas_ta source install.
FROM python:3.11-bookworm

# Extra OS packages are already present in the base image; refresh the ones the
# install step relies on so the layer is explicit and self-documenting.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        git \
        curl \
        ca-certificates \
        build-essential \
    && rm -rf /var/lib/apt/lists/*

# Non-root user the Cloud Agent runs as (matches "user" in environment.json).
RUN useradd --create-home --shell /bin/bash --uid 1000 ubuntu

USER ubuntu
WORKDIR /home/ubuntu

# Pre-create a virtual environment and bake it onto PATH so every shell,
# terminal and the agent itself resolve `python`/`pip` to it. Project
# dependencies are installed into this venv by the `install` step (after the
# repository is checked out), keeping slow toolchain setup in the image and
# source-dependent installs in `install`.
ENV VIRTUAL_ENV=/home/ubuntu/.venv
ENV PATH="/home/ubuntu/.venv/bin:${PATH}"
RUN python -m venv "${VIRTUAL_ENV}" \
    && pip install --no-cache-dir --upgrade pip setuptools wheel
