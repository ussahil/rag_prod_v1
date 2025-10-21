FROM public.ecr.aws/lambda/python:3.12

# Install build tools for C++ extensions
RUN dnf install -y gcc gcc-c++ make cmake \
    && dnf clean all \
    && rm -rf /var/cache/dnf

# Copy requirements and install
COPY requirements.txt ${LAMBDA_TASK_ROOT}/
RUN pip install pysqlite3-binary -U \
    && pip install -r requirements.txt --upgrade

# Copy all source code
COPY src/ ${LAMBDA_TASK_ROOT}/

# Expose port for local testing (optional)
EXPOSE 8000

# Lambda entrypoint
CMD ["app_api_handler.handler"]
