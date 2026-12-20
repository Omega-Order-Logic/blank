FROM lscr.io/linuxserver/webtop:ubuntu-xfce

ENV DEBIAN_FRONTEND=noninteractive

# 日本語ロケール・フォント・Mozc・Chromiumのインストール
RUN apt-get update && apt-get install -y \
    locales \
    language-pack-ja \
    fonts-noto-cjk \
    fcitx5 \
    fcitx5-mozc \
    software-properties-common \
    && locale-gen ja_JP.UTF-8 \
    && add-apt-repository -y ppa:xtradeb/apps \
    && apt-get update \
    && apt-get install -y chromium \
    && sed -i 's|Exec=/usr/bin/chromium|Exec=/usr/bin/chromium --no-sandbox|g' /usr/share/applications/chromium.desktop \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# 日本語環境とIMEのシステム全体設定
ENV LANG=ja_JP.UTF-8
ENV LANGUAGE=ja_JP:ja
ENV LC_ALL=ja_JP.UTF-8
ENV GTK_IM_MODULE=fcitx
ENV QT_IM_MODULE=fcitx
ENV XMODIFIERS=@im=fcitx

# コンテナ起動時にFcitx5（Mozc）が自動起動するようにXFCEの自動起動に登録
RUN mkdir -p /etc/xdg/autostart \
    && printf '[Desktop Entry]\nType=Application\nName=Fcitx5\nExec=fcitx5 -d\n' > /etc/xdg/autostart/fcitx5.desktop
