FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

# 1. 基本ツール・デスクトップ環境(XFCE)・音声(PulseAudio)のインストール
RUN apt-get update && apt-get install -y \
    sudo \
    xfce4 \
    xfce4-terminal \
    dbus-x11 \
    pulseaudio \
    pavucontrol \
    curl \
    jq \
    ssl-cert \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# 2. Codespaces用の標準ユーザー(vscode)の作成
RUN useradd -m -s /bin/bash -G sudo,ssl-cert vscode \
    && echo "vscode ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

# 3. KasmVNC (Ubuntu 24.04 noble用) のダウンロードとインストール
RUN HOST="github" \
    && TLD="com" \
    && PATH_PART="kasmtech/KasmVNC/releases/download/v1.4.0/kasmvncserver_noble_1.4.0_amd64.deb" \
    && FULL_URL="https://${HOST}.${TLD}/${PATH_PART}" \
    && curl -fSL -o /tmp/kasmvnc.deb "$FULL_URL" \
    && apt-get update \
    && apt-get install -y /tmp/kasmvnc.deb \
    && rm -f /tmp/kasmvnc.deb \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# 4. 起動スクリプトの作成（仮想オーディオ起動 ＋ KasmVNC起動）
RUN mkdir -p /usr/local/bin && cat << 'EOF' > /usr/local/bin/start-kasmvnc.sh
#!/bin/bash
pulseaudio --start --exit-idle-time=-1
pactl load-module module-null-sink sink_name=DummyOutput sink_properties=device.description="Virtual_Speaker"

mkdir -p ~/.vnc
if [ ! -f ~/.kasmpasswd ]; then
    echo -e "vscode\nvscode\n" | vncpasswd -u vscode -w -r
fi
if [ ! -f ~/.vnc/xstartup ]; then
    echo -e "#!/bin/sh\nunset SESSION_MANAGER\nunset DBUS_SESSION_BUS_ADDRESS\nexec startxfce4" > ~/.vnc/xstartup
    chmod +x ~/.vnc/xstartup
fi

vncserver :1 -select-de xfce -websocketPort 8444 -SecurityTypes VncAuth -disableBasicAuth
EOF

RUN chmod +x /usr/local/bin/start-kasmvnc.sh
