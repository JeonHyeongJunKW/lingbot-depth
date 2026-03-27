FROM nvcr.io/nvidia/l4t-jetpack:r36.3.0

ENV DEBIAN_FRONTEND=noninteractive

# Install Python, pip, system dependencies, and Node.js (for Claude Code)
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 python3-pip libopenmpi-dev libopenblas-dev \
    curl git ca-certificates wget \
    && curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && rm -rf /var/lib/apt/lists/*

# Download and install Jetson GPU-enabled PyTorch and torchvision
RUN cd /tmp \
    && wget -q https://nvidia.box.com/shared/static/mp164asf3sceb570wvjsrezk1p4ftj8t.whl \
       -O torch-2.3.0-cp310-cp310-linux_aarch64.whl \
    && wget -q https://nvidia.box.com/shared/static/xpr06qe6ql3l6rj22cu3c45tz1wzi36p.whl \
       -O torchvision-0.18.0a0+6043bc2-cp310-cp310-linux_aarch64.whl \
    && pip3 install --no-cache-dir \
       torch-2.3.0-cp310-cp310-linux_aarch64.whl \
       torchvision-0.18.0a0+6043bc2-cp310-cp310-linux_aarch64.whl \
    && rm -f /tmp/*.whl

# Pin numpy<2 globally via constraints (PyTorch 2.3 wheel was compiled with NumPy 1.x)
RUN mkdir -p /etc/pip && echo "numpy<2" > /etc/pip/constraints.txt
ENV PIP_CONSTRAINT=/etc/pip/constraints.txt

# Install remaining Python dependencies
COPY requirements.txt /tmp/requirements.txt
RUN pip3 install --no-cache-dir "numpy>=1.23.5,<2" \
    && pip3 install --no-cache-dir -r /tmp/requirements.txt \
    && rm /tmp/requirements.txt

WORKDIR /workspaces/lingbot-depth
