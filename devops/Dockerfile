ARG TERRAFORM_VERSION=1.15.6

FROM hashicorp/terraform:${TERRAFORM_VERSION} AS terraform

FROM debian:trixie-slim
ARG KUBECTL_VERSION=1.36.1
ARG HELM_VERSION=4.2.0
ARG FLUX_VERSION=2.8.5
ARG AWS_CLI_VERSION=2.35.2
# Microsoft does not publish an Azure CLI trixie suite yet.
ARG AZURE_CLI_APT_VERSION=2.87.0-1~bookworm
ARG AZURE_CLI_APT_SUITE=bookworm
ARG SOPS_VERSION=3.13.1
ARG AGE_VERSION=1.3.1
ARG KUSTOMIZE_VERSION=5.8.1
ARG YQ_VERSION=4.53.3
ARG KUBECTX_VERSION=0.11.0

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        apt-transport-https \
        bash \
        ca-certificates \
        curl \
        dirmngr \
        dnsutils \
        git \
        gnupg \
        groff \
        httpie \
        iputils-ping \
        jq \
        less \
        locales \
        locales-all \
        man-db \
        manpages \
        netcat-openbsd \
        openssh-client \
        procps \
        rsync \
        sshuttle \
        tar \
        traceroute \
        unzip \
        wget \
        zip \
        zsh; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    install -m 0755 -d /etc/apt/keyrings; \
    curl -fsSL https://packages.microsoft.com/keys/microsoft.asc \
        | gpg --dearmor -o /etc/apt/keyrings/microsoft.gpg; \
    chmod go+r /etc/apt/keyrings/microsoft.gpg; \
    printf '%s\n' \
        'Types: deb' \
        'URIs: https://packages.microsoft.com/repos/azure-cli/' \
        "Suites: ${AZURE_CLI_APT_SUITE}" \
        'Components: main' \
        "Architectures: $(dpkg --print-architecture)" \
        'Signed-by: /etc/apt/keyrings/microsoft.gpg' \
        > /etc/apt/sources.list.d/azure-cli.sources; \
    apt-get update; \
    apt-get install -y --no-install-recommends "azure-cli=${AZURE_CLI_APT_VERSION}"; \
    rm -rf /var/lib/apt/lists/*

# set to swedish
ENV LC_ALL=sv_SE.UTF-8
ENV LANG=sv_SE.UTF-8
ENV LANGUAGE=sv_SE.UTF-8

COPY --from=terraform /bin/terraform /usr/local/bin/terraform

RUN set -eux; \
    case "$(dpkg --print-architecture)" in \
        amd64) \
            TOOL_ARCH="amd64"; \
            AWS_ARCH="x86_64"; \
            KUBECTX_ARCH="x86_64"; \
            ;; \
        arm64) \
            TOOL_ARCH="arm64"; \
            AWS_ARCH="aarch64"; \
            KUBECTX_ARCH="arm64"; \
            ;; \
        *) echo "Unsupported architecture: $(dpkg --print-architecture)"; exit 1 ;; \
    esac; \
    curl -fsSL "https://dl.k8s.io/release/v${KUBECTL_VERSION}/bin/linux/${TOOL_ARCH}/kubectl" \
        -o /usr/local/bin/kubectl; \
    curl -fsSL "https://dl.k8s.io/release/v${KUBECTL_VERSION}/bin/linux/${TOOL_ARCH}/kubectl.sha256" \
        -o /tmp/kubectl.sha256; \
    echo "$(cat /tmp/kubectl.sha256)  /usr/local/bin/kubectl" | sha256sum --check; \
    chmod +x /usr/local/bin/kubectl; \
    HELM_ARCHIVE="helm-v${HELM_VERSION}-linux-${TOOL_ARCH}.tar.gz"; \
    curl -fsSL "https://get.helm.sh/${HELM_ARCHIVE}" -o "/tmp/${HELM_ARCHIVE}"; \
    curl -fsSL "https://get.helm.sh/${HELM_ARCHIVE}.sha256sum" -o "/tmp/${HELM_ARCHIVE}.sha256sum"; \
    (cd /tmp && sha256sum --check "${HELM_ARCHIVE}.sha256sum"); \
    tar -xzf "/tmp/${HELM_ARCHIVE}" -C /tmp; \
    install -m 0755 "/tmp/linux-${TOOL_ARCH}/helm" /usr/local/bin/helm; \
    FLUX_ARCHIVE="flux_${FLUX_VERSION}_linux_${TOOL_ARCH}.tar.gz"; \
    curl -fsSL "https://github.com/fluxcd/flux2/releases/download/v${FLUX_VERSION}/${FLUX_ARCHIVE}" \
        -o "/tmp/${FLUX_ARCHIVE}"; \
    curl -fsSL "https://github.com/fluxcd/flux2/releases/download/v${FLUX_VERSION}/flux_${FLUX_VERSION}_checksums.txt" \
        -o /tmp/flux_checksums.txt; \
    (cd /tmp && sha256sum --check flux_checksums.txt --ignore-missing); \
    tar -xzf "/tmp/${FLUX_ARCHIVE}" -C /usr/local/bin flux; \
    KUBECTX_ARCHIVE="kubectx_v${KUBECTX_VERSION}_linux_${KUBECTX_ARCH}.tar.gz"; \
    KUBENS_ARCHIVE="kubens_v${KUBECTX_VERSION}_linux_${KUBECTX_ARCH}.tar.gz"; \
    curl -fsSL "https://github.com/ahmetb/kubectx/releases/download/v${KUBECTX_VERSION}/${KUBECTX_ARCHIVE}" \
        -o "/tmp/${KUBECTX_ARCHIVE}"; \
    curl -fsSL "https://github.com/ahmetb/kubectx/releases/download/v${KUBECTX_VERSION}/${KUBENS_ARCHIVE}" \
        -o "/tmp/${KUBENS_ARCHIVE}"; \
    curl -fsSL "https://github.com/ahmetb/kubectx/releases/download/v${KUBECTX_VERSION}/checksums.txt" \
        -o /tmp/kubectx_checksums.txt; \
    (cd /tmp && sha256sum --check kubectx_checksums.txt --ignore-missing); \
    tar -xzf "/tmp/${KUBECTX_ARCHIVE}" -C /usr/local/bin kubectx; \
    tar -xzf "/tmp/${KUBENS_ARCHIVE}" -C /usr/local/bin kubens; \
    chmod +x /usr/local/bin/kubectx /usr/local/bin/kubens; \
    AWS_ARCHIVE="awscli-exe-linux-${AWS_ARCH}-${AWS_CLI_VERSION}.zip"; \
    curl -fsSL "https://awscli.amazonaws.com/${AWS_ARCHIVE}" -o /tmp/awscliv2.zip; \
    unzip -q /tmp/awscliv2.zip -d /tmp; \
    /tmp/aws/install --bin-dir /usr/local/bin --install-dir /usr/local/aws-cli; \
    SOPS_BIN="sops-v${SOPS_VERSION}.linux.${TOOL_ARCH}"; \
    curl -fsSL "https://github.com/getsops/sops/releases/download/v${SOPS_VERSION}/${SOPS_BIN}" \
        -o "/tmp/${SOPS_BIN}"; \
    curl -fsSL "https://github.com/getsops/sops/releases/download/v${SOPS_VERSION}/sops-v${SOPS_VERSION}.checksums.txt" \
        -o /tmp/sops_checksums.txt; \
    (cd /tmp && sha256sum --check sops_checksums.txt --ignore-missing); \
    install -m 0755 "/tmp/${SOPS_BIN}" /usr/local/bin/sops; \
    AGE_ARCHIVE="age-v${AGE_VERSION}-linux-${TOOL_ARCH}.tar.gz"; \
    curl -fsSL "https://github.com/FiloSottile/age/releases/download/v${AGE_VERSION}/${AGE_ARCHIVE}" \
        -o "/tmp/${AGE_ARCHIVE}"; \
    AGE_DIR="$(tar -tzf "/tmp/${AGE_ARCHIVE}" | head -1 | cut -d/ -f1)"; \
    tar -xzf "/tmp/${AGE_ARCHIVE}" -C /tmp; \
    install -m 0755 "/tmp/${AGE_DIR}/age" "/tmp/${AGE_DIR}/age-keygen" /usr/local/bin/; \
    KUSTOMIZE_ARCHIVE="kustomize_v${KUSTOMIZE_VERSION}_linux_${TOOL_ARCH}.tar.gz"; \
    curl -fsSL "https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize/v${KUSTOMIZE_VERSION}/${KUSTOMIZE_ARCHIVE}" \
        -o "/tmp/${KUSTOMIZE_ARCHIVE}"; \
    curl -fsSL "https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize/v${KUSTOMIZE_VERSION}/checksums.txt" \
        -o /tmp/kustomize_checksums.txt; \
    (cd /tmp && sha256sum --check kustomize_checksums.txt --ignore-missing); \
    tar -xzf "/tmp/${KUSTOMIZE_ARCHIVE}" -C /usr/local/bin kustomize; \
    YQ_ARCHIVE="yq_linux_${TOOL_ARCH}.tar.gz"; \
    curl -fsSL "https://github.com/mikefarah/yq/releases/download/v${YQ_VERSION}/${YQ_ARCHIVE}" \
        -o "/tmp/${YQ_ARCHIVE}"; \
    curl -fsSL "https://github.com/mikefarah/yq/releases/download/v${YQ_VERSION}/checksums" \
        -o /tmp/yq_checksums.txt; \
    YQ_SHA256="$(awk -v archive="${YQ_ARCHIVE}" '$1 == archive { print $19 }' /tmp/yq_checksums.txt)"; \
    test -n "${YQ_SHA256}"; \
    echo "${YQ_SHA256}  /tmp/${YQ_ARCHIVE}" | sha256sum --check; \
    tar -xzf "/tmp/${YQ_ARCHIVE}" -C /tmp; \
    install -m 0755 "/tmp/yq_linux_${TOOL_ARCH}" /usr/local/bin/yq; \
    rm -rf /tmp/*; \
    terraform -version; \
    kubectl version --client=true; \
    helm version; \
    flux version --client; \
    aws --version; \
    az version; \
    sops --version; \
    age --version; \
    age-keygen --version; \
    kustomize version; \
    yq --version; \
    kubectx --help >/dev/null; \
    kubens --help >/dev/null; \
    for blocked in vim nvim kr krd; do \
        if command -v "${blocked}"; then \
            echo "${blocked} should not be installed"; \
            exit 1; \
        fi; \
    done

RUN useradd -ms /bin/zsh -u 1000 dev
USER dev
WORKDIR /home/dev

RUN sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended
COPY --chown=dev ./devhome/ /home/dev

CMD ["zsh"]
