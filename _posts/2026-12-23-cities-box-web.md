---
layout: post
title: "Cities BoxのWeb版を作った"
tags: [Cities Box, C/C++, OpenSiv3D]
feature-img: "/assets/img/feature-img/261223.webp"
thumbnail: "/assets/img/thumbnails/feature-img/261223.webp"
excerpt_separator: <!--more-->
---

またもや久々に Cities Box.cpp の記事です。これまでデスクトップアプリだった Cities Box が Web ブラウザで遊べるようになりました。

**[https://citiesbox.yotiosoft.com/play/](https://citiesbox.yotiosoft.com/play/){:target="_blank"}**

![citiesbox-web](../../../assets/img/post/2026-12-23-cities-box-web/citiesbox-web.webp)

<!--more-->

# 仕組み

Cities Box.cpp はもともと OpenSiv3D で開発しています。本家では Windows 版、Mac 版、Linux 版があり、こちらではデスクトップアプリとしてのビルドが可能です。

一方、OpenSiv3D には Web ブラウザ向けにビルドする OpenSiv3D for Web というがあり、今回はこちらを利用させていただきました。Emscripten を使用して WASM (WebAssembly) によって Web ブラウザ上での実行を実現するものです。開発者様に感謝いたします m(_ _)m

- [OpenSiv3D for Web](https://siv3d.kamenokosoft.com){:target="_blank"} (kamenokosoft 様)

{% github nokotan/OpenSiv3D %}

## Rust ライブラリの扱い方

[前回](/2026/08/14/cities-box-cpp-17.html)の記事に書いた通り、Cities Box.cpp のロジック実装を Rust ライブラリに移植しています。WASM でも動くのか？という点ですが、その点は心配ありませんでした。Rust にも Emscripten 向けの `wasm32-unknown-emscripten` ターゲットが提供されており、このターゲットで生成されるオブジェクトファイルを CMake で OpenSiv3D for Web アプリにリンクさせています。

## 簡単なビルド手順

今後の自分用に導入手順をメモっておきます。

公式様のドキュメントはこちら。

- [https://siv3d.kamenokosoft.com/docs/ja/](https://siv3d.kamenokosoft.com/docs/ja/){:target="_blank"}

### ツールチェーンの用意

Emscripten を使います。

OpenSiv3D for Web の最新版が OpenSiv3D v0.6.5 ベースであることもあり、バージョン依存があります。ご注意ください。

今回用意したのは Emscripten 3.1.20、Rust 1.85.1、Boost 1.74 です。

```bash
cd /path/to/workdir

git clone https://github.com/emscripten-core/emsdk.git opensiv3d-for-web/emsdk
cd opensiv3d-for-web/emsdk
./emsdk install 3.1.20
./emsdk activate 3.1.20

rustup toolchain install 1.85.1 --profile minimal
rustup target add --toolchain 1.85.1 wasm32-unknown-emscripten
```

続いて OpenSiv3D の Web 版の fork を取得します。

```bash
cd /path/to/workdir/opensiv3d-for-web
git clone https://github.com/nokotan/OpenSiv3D.git
cd OpenSiv3D
git checkout c04b342be2439a425b9e71a756a8490bb45a80bc
```

### Boost と OpenSiv3D for Web をビルドする

まずは boost をダウンロードして OpenSiv3D ディレクトリの下に展開します。

```bash
cd /path/to/workdir/opensiv3d-for-web/OpenSiv3D
curl -fL https://archives.boost.io/release/1.74.0/source/boost_1_74_0.tar.gz \
  -o /tmp/boost_1_74_0.tar.gz
tar -xzf /tmp/boost_1_74_0.tar.gz -C Dependencies
```

続いて OpenSiv3D をビルドします。

```bash
source /path/to/workdir/opensiv3d-for-web/emsdk/emsdk_env.sh
embuilder.py build ogg vorbis

emcmake cmake -S Web -B Web/Build -DCMAKE_BUILD_TYPE=Release
cmake --build Web/Build --parallel 4
cmake --install Web/Build
```

### Cities Box.cpp をビルドする

上記でビルドした OpenSiv3D for Web で Cities Box.cpp をビルドします。

```bash
CC=emcc CXX=em++ AR=emar cargo +1.85.1 build --locked \
  --manifest-path /path/to/Cities-Box.cpp/src/citiesbox-rs/Cargo.toml \
  --release --target wasm32-unknown-emscripten

emcmake cmake --fresh \
  -S /path/to/Cities-Box.cpp/Web \
  -B /path/to/Cities-Box.cpp/Web/build \
  -G "Unix Makefiles" \
  -DCMAKE_BUILD_TYPE=Release \
  -DSiv3D_DIR=/path/to/workdir/opensiv3d-for-web/emsdk/upstream/emscripten/cache/sysroot/lib/cmake/Siv3D \
  -DSIV3D_WEB_APP=/path/to/workdir/opensiv3d-for-web/OpenSiv3D/Web/App

cmake --build /path/to/Cities-Box.cpp/Web/build --parallel 4
```

## 配布方法について

WASM、すなわちユーザ環境でのバイナリ実行なのでなので静的サイトとして公開できます。今回は GitHub Pages で公開しています。

## 今後の予定

まずは Web ブラウザ向けの UI 改善を実施しています。スマホでも遊べるよう、画面縁へのマウスオーバーでマップを移動できるようにしたり。

ちょくちょく改善していくので、気が向いたらブラウザでも遊んでみてください。

![image-20261223225848396](../../../assets/img/post/2026-12-23-cities-box-web/image-20261223225848396.webp)
