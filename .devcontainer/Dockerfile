# Astral公式イメージ (Python 3.12同梱版)
FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim

# 非ルートユーザー設定
ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=$USER_UID

RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME \
    && apt-get update && apt-get install -y sudo \
    && echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME \
    && rm -rf /var/lib/apt/lists/*

# 作業ディレクトリの準備
WORKDIR /workspace
RUN chown $USERNAME:$USER_GID /workspace

# ユーザー切り替え
USER $USERNAME

# uvの設定
ENV UV_PROJECT_ENVIRONMENT=/workspace/.venv \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# 【重要】ビルド時に依存関係をまとめて追加
COPY --chown=$USERNAME:$USERNAME pyproject.toml* uv.lock* ./

# pyproject.tomlがあれば同期、なければ新規作成してML基本セットをインストール
RUN if [ -f pyproject.toml ]; then \
        uv sync --frozen; \
    else \
        uv init --no-workspace && \
        uv add ipykernel numpy pandas matplotlib scikit-learn torch torchvision; \
    fi

CMD ["bash"]