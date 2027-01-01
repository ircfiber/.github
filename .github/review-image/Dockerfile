# linux/amd64 child of ggml-org/llama.cpp b13741 (96585a55b40f7262bffabb0093e13ed3de24f4e7).
FROM ghcr.io/ggml-org/llama.cpp@sha256:4224552e8c8a32dccb32d6344b54b28c1c473800d3946449ed1c4c10eb44a7b1
LABEL org.opencontainers.image.source="https://github.com/ircfiber/.github" \
      org.opencontainers.image.title="review-qwen7b" \
      org.opencontainers.image.description="Qwen2.5-Coder-7B-Instruct Q4_K_M and llama.cpp CPU runtime"

RUN apt-get update && apt-get install -y --no-install-recommends python3 libseccomp2 \
    && rm -rf /var/lib/apt/lists/* && mkdir -p /opt/llama

# No build-context files, launcher, runner or credentials. Keep the upstream notices.
WORKDIR /usr/share/doc/review-qwen7b
ADD --checksum=sha256:832dd9e00a68dd83b3c3fb9f5588dad7dcf337a0db50f7d9483f310cd292e92e --chmod=0444 https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct-GGUF/resolve/13fb94bfda8c8cf22497dc57b78f391a9acb426a/LICENSE LICENSE-Qwen
ADD --checksum=sha256:94f29bbed6a22c35b992c5c6ebf0e7c92f13b836b90f36f461c9cf2f0f1d010d --chmod=0444 https://raw.githubusercontent.com/ggml-org/llama.cpp/96585a55b40f7262bffabb0093e13ed3de24f4e7/LICENSE LICENSE-llama.cpp
ADD --checksum=sha256:c0d068392ea65358b798b8c165103560f06e9e3b38c4ab4e2d8810a7b931af86 --chmod=0444 https://raw.githubusercontent.com/ggml-org/llama.cpp/96585a55b40f7262bffabb0093e13ed3de24f4e7/licenses/LICENSE-jsonhpp LICENSE-jsonhpp
ADD --checksum=sha256:41441f1c0fbb0da00f21c706a4a7ef1bc1e83327161520d59f7ae75eaef3b256 --chmod=0444 https://raw.githubusercontent.com/ggml-org/llama.cpp/96585a55b40f7262bffabb0093e13ed3de24f4e7/licenses/LICENSE-shaderc LICENSE-shaderc
ADD --checksum=sha256:4b45cbe16d7b71b89ae6127e26e0d90a029198ca5e958ad8e3d0b8bbed364d8b --chmod=0444 https://raw.githubusercontent.com/ggml-org/llama.cpp/96585a55b40f7262bffabb0093e13ed3de24f4e7/vendor/cpp-httplib/LICENSE LICENSE-cpp-httplib
ADD --checksum=sha256:ca0b44aec101afb6b46f4c39b23369fa06a64fb9c0add37c2689d702156fee55 --chmod=0444 https://raw.githubusercontent.com/ggml-org/llama.cpp/96585a55b40f7262bffabb0093e13ed3de24f4e7/vendor/hash/rotate-bits/LICENSE.md LICENSE-rotate-bits
ADD --checksum=sha256:b81d0022ca6367918c67b57e9647d3513ee58809fd4b0ef0b3492f1356bced25 --chmod=0444 https://raw.githubusercontent.com/ggml-org/llama.cpp/96585a55b40f7262bffabb0093e13ed3de24f4e7/vendor/hash/sha256/LICENSE LICENSE-sha256
ADD --checksum=sha256:6ffedbc0f7878612d2b23589f1ff2ab15633e1df7963a5d9fc750ec5500c7e7a --chmod=0444 https://raw.githubusercontent.com/ggml-org/llama.cpp/96585a55b40f7262bffabb0093e13ed3de24f4e7/vendor/hash/xxhash/LICENSE LICENSE-xxhash
ADD --checksum=sha256:f8ac2c75e7f629a87565c80d61ff9fe5aa15cdea0bda997d52a4dc13fdbd19cb --chmod=0444 https://raw.githubusercontent.com/ggml-org/llama.cpp/96585a55b40f7262bffabb0093e13ed3de24f4e7/vendor/wuffs/LICENSE LICENSE-wuffs

WORKDIR /app
ADD --checksum=sha256:509287f78cb4d4cf6b3843734733b914b2c158e43e22a7f4bf5e963800894d3c --chmod=0444 https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct-GGUF/resolve/13fb94bfda8c8cf22497dc57b78f391a9acb426a/qwen2.5-coder-7b-instruct-q4_k_m.gguf /opt/llama/model.gguf
