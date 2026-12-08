# Start with BioSim base image.
ARG BASE_IMAGE=latest@sha256:9396d59c0b195cb365875343f26a67ef27a6a6260d32be3fcb29323f8bb0ca05
FROM ghcr.io/ccpbiosim/jupyterhub-base:$BASE_IMAGE

LABEL maintainer="James Gebbie-Rayet <james.gebbie@stfc.ac.uk>"

# Switch to jovyan user.
USER $NB_USER
WORKDIR $HOME

# Install workshop deps
RUN conda install -y -c conda-forge \
    conda-forge::nglview=4.0.1 \
    conda-forge::ipywidgets=8.1.9 \
    conda-forge::pymol-open-source=3.1.0
RUN pip install --no-cache-dir \
    openbabel==3.2.1 \
    py3Dmol==2.5.5

# copy fibrilgen source
ARG FIBRILGEN_COMMIT=1149ee77060343dc717b8d7cc3e9ec205facfd3f
RUN git clone https://github.com/ChaoYuYang0/FibrilGen-v1.git ./fibrilgen_local \
    && git -C ./fibrilgen_local checkout --detach "${FIBRILGEN_COMMIT}"

# Clone workshop contents
COPY --chown=1000:100 content/ ./

# Copy lab workspace
COPY --chown=1000:100 docker/default-37a8.jupyterlab-workspace /home/jovyan/.jupyter/lab/workspaces/default-37a8.jupyterlab-workspace

# Always finish with non-root user as a precaution.
USER $NB_USER
