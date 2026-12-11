FROM rockylinux/rockylinux:10

SHELL ["/bin/bash", "-c"]

# the default of 3 parallel downloads lets a single slow file stall dnf
RUN echo 'max_parallel_downloads=10' >> /etc/dnf/dnf.conf

RUN dnf upgrade -y --refresh

RUN dnf install -y epel-release https://rpms.remirepo.net/enterprise/remi-release-10.rpm

RUN dnf install -y --nobest \
    git \
    glibc-langpack-de \
    langpacks-de \
    libatomic \
    nmap-ncat \
    php86-php-ast \
    php86-php-bcmath \
    php86-php-cli \
    php86-php-devel \
    php86-php-gd \
    php86-php-intl \
    php86-php-mbstring \
    php86-php-opcache \
    php86-php-pecl-amqp \
    php86-php-pecl-apcu \
    php86-php-pecl-memcached \
    php86-php-pecl-mongodb2 \
    php86-php-pecl-pcov \
    #php86-php-pecl-rdkafka6 \
    php86-php-pecl-redis \
    #php86-php-pecl-swoole6 \
    php86-php-pecl-xdebug3 \
    php86-php-pecl-zip \
    php86-php-pgsql \
    php86-php-sodium \
    php86-php-xml \
    procps-ng \
    sudo \
    unzip \
    vim \
    zsh

RUN ln -sf /usr/bin/php86 /usr/bin/php \
    && rm /etc/opt/remi/php86/php.d/15-xdebug.ini \
    && rm /etc/opt/remi/php86/php.d/40-pcov.ini

ENV TZ=Europe/Zurich

RUN echo "LANG=de_CH.UTF-8" > /etc/locale.conf \
    && cp -f /usr/share/zoneinfo/${TZ} /etc/localtime

RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/bin --filename=composer

COPY docker/php/files /

ARG USER_ID
ARG GROUP_ID

RUN getent group ${GROUP_ID} >/dev/null || groupadd -g ${GROUP_ID} php \
    && useradd -u ${USER_ID} -g ${GROUP_ID} -s /bin/bash -M php \
    && chown -Rf php: /home/php \
    && echo 'php ALL=(ALL) NOPASSWD: ALL' > '/etc/sudoers.d/php'

USER php

WORKDIR /home/php

RUN curl -fsSL https://fnm.vercel.app/install | bash -s -- --install-dir "$HOME/.fnm" --skip-shell \
    && source ~/.bashrc \
    && fnm install 26 \
    && fnm default 26 \
    && fnm use 26 \
    && npm install -g npm@latest \
    && npm install -g corepack@latest

RUN source ~/.bashrc \
    && set -o pipefail \
    && curl -fsSL https://antigravity.google/cli/install.sh | bash \
    && mkdir -p "$HOME/.gemini" \
    && mkdir -p "$HOME/.config/antigravity"

# npm runs install scripts only of allowed packages: the harnesses need theirs (native binaries, prebuilt modules),
# also when they update themselves (a plain `npm install -g`), so the permission goes into npm's global config of the
# image (not ~/.npmrc, that one is mounted from the host); allow-scripts is a single list, so each harness appends to it

# claude code puts its native binary in place by its postinstall
RUN source ~/.bashrc \
    && allowed="$(npm config get allow-scripts --location=global)" \
    && npm config set allow-scripts "${allowed:+$allowed,}@anthropic-ai/claude-code" --location=global \
    && npm install -g @anthropic-ai/claude-code \
    && mkdir -p "$HOME/.claude"

RUN source ~/.bashrc \
    && npm install -g @openai/codex \
    && mkdir -p "$HOME/.codex"

RUN source ~/.bashrc \
    && allowed="$(npm config get allow-scripts --location=global)" \
    && npm config set allow-scripts "${allowed:+$allowed,}@github/keytar,node-pty" --location=global \
    && npm install -g @google/gemini-cli \
    && mkdir -p "$HOME/.gemini"

RUN source ~/.bashrc \
    && allowed="$(npm config get allow-scripts --location=global)" \
    && npm config set allow-scripts "${allowed:+$allowed,}opencode-ai" --location=global \
    && npm install -g opencode-ai@latest \
    && mkdir -p "$HOME/.config/opencode" \
    && mkdir -p "$HOME/.local/share/opencode"

RUN source ~/.bashrc \
    && allowed="$(npm config get allow-scripts --location=global)" \
    && npm config set allow-scripts "${allowed:+$allowed,}@google/genai,protobufjs" --location=global \
    && npm install -g @earendil-works/pi-coding-agent \
    && mkdir -p "$HOME/.pi/agent" \
    && pi install git:github.com/huggingface/pi-llama

WORKDIR /app

CMD ["/bin/bash", "-c", "trap 'exit 0' TERM INT; sleep infinity & wait"]
