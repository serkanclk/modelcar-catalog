# Base image for the modelcar Granite image
FROM quay.io/redhat-ai-services/huggingface-modelcar-builder:latest as base
USER root
# The model repo to download
ENV MODEL_REPO="RedHatAI/gemma-3-27b-it-quantized.w4a16"

# Download the necessary model files
RUN python3 download_model.py --model-repo ${MODEL_REPO}

# Final image containing only the essential model files
FROM registry.access.redhat.com/ubi9/ubi-micro:9.5
# FROM quay.io/quarkus/ubi9-quarkus-micro-image:2.0
# Copy only the necessary model files from the base image
COPY --from=base /models /models

# Set the user to 1001
USER 1001