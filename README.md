# Zalith Launcher 2
![Downloads](https://img.shields.io/github/downloads/ZalithLauncher/ZalithLauncher2/total)
[![Sponsor](https://img.shields.io/badge/sponsor-30363D?logo=GitHub-Sponsors)](https://afdian.com/a/MovTery)

[English](README_EN_US.md) | [繁體中文](README_ZH_TW.md) | 日本語


> [!IMPORTANT]
> このプロジェクトは [ZalithLauncher](https://github.com/ZalithLauncher/ZalithLauncher) とは **完全に別プロジェクト** です。

**Zalith Launcher 2** は、**Android デバイス** 向けに設計された全新設計の [Minecraft: Java Edition](https://www.minecraft.net/) ランチャーです。本プロジェクトは起動コアエンジンとして [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher/tree/v3_openjdk/app_pojavlauncher/src/main/jni) を使用し、**Jetpack Compose** と **Material Design 3** によるモダンな UI 体験を構築しています。
現在、公式ウェブサイト [zalithlauncher.cn](https://zalithlauncher.cn) を構築中です。
また、第三者が「Zalith Launcher」の名称を使用して公式に見えるウェブサイトを構築していることを確認しています。ご注意ください：**このサイトは我々が作成したものではありません**。名称を悪用して広告を表示し利益を得ています。我々はこのような行為に**関与せず、支持せず、信頼しません**。
くれぐれもご注意いただき、**個人情報の漏洩にご注意ください**！


## 🌐 言語と翻訳サポート

Zalith Launcher 2 の翻訳には Weblate プラットフォームを使用しています。ぜひ [Weblate プロジェクト](https://hosted.weblate.org/projects/zalithlauncher2) にご参加いただき、翻訳にご協力ください！
Zalith Launcher 2 をより多言語化し、グローバル化するのにご協力いただいたすべての言語貢献者に感謝します！




## 📦 ビルド手順（開発者向け）

> 以下の内容は、開発に参加したい方、またはローカルでアプリをビルドしたい方向けです。

### 必要環境

* Android Studio Bumblebee 以降
* Android SDK：
    * **最小 API レベル**：26
    * **ターゲット API レベル**：35
* JDK 11

### ビルド手順

```bash
git clone git@github.com:ZalithLauncher/ZalithLauncher2.git
# Android Studio でプロジェクトを開いてビルド
```




## 📜 ライセンス

本プロジェクトのコードは **[GPL-3.0 ライセンス](LICENSE)** の下でライセンスされています。

### 追加条項（GPLv3 ライセンス第7条に基づく）

1. このプログラムの改変版を配布する場合、元のバージョンと区別できるよう、プログラム名またはバージョン番号を合理的に変更しなければなりません。（[GPLv3, 7(c)](https://github.com/ZalithLauncher/ZalithLauncher2/blob/969827b/LICENSE#L372-L374) による）
   - 改変版は **元のプログラム名「ZalithLauncher」やその略称「ZL」を名称に含めてはならず、公式名と混同する恐れのある類似名を使用してはなりません**。
   - すべての改変版は **起動画面またはメインインターフェースに「非公式改変版」であることを明確に表示しなければなりません**。
   - アプリケーション名は [gradle.properties](./ZalithLauncher/gradle.properties) で変更できます。

2. プログラムが表示する著作権表示を削除してはなりません。（[GPLv3, 7(b)](https://github.com/ZalithLauncher/ZalithLauncher2/blob/969827b/LICENSE#L368-L370) による）

3. ユーザー規約とプライバシーポリシーは本プロジェクトの独自の法的文書であり、**GPL-3.0 ライセンスの対象外**です：公式ビルドにのみ付属し、改変版はこれらのファイルをバンドル、コピー、模倣してはなりません；これらのファイルを含まないビルドでは、起動時に規約同意画面がスキップされます。

## 引用したオープンソースプロジェクト

本ソフトウェアは以下のオープンソースライブラリを使用しています：

| ライブラリ | 著作権 | ライセンス | 公式リンク |
|---------------------------------------|---------------------------------------------------------------------------------------------------------------|----------------------|----------------------------------------------------------------------------------|
| androidx-appcompat                    | Copyright © The Android Open Source Project                                                                   | Apache 2.0           | [リンク↗](https://developer.android.com/jetpack/androidx/releases/appcompat)         |
| androidx-constraintlayout-compose     | Copyright © The Android Open Source Project                                                                   | Apache 2.0           | [リンク↗](https://developer.android.com/develop/ui/compose/layouts/constraintlayout) |
| androidx-webkit                       | Copyright © The Android Open Source Project                                                                   | Apache 2.0           | [リンク↗](https://developer.android.com/jetpack/androidx/releases/webkit)            |
| ANGLE                                 | Copyright 2018 The ANGLE Project Authors                                                                      | BSD 3-Clause License | [リンク↗](http://angleproject.org/)                                                  |
| Apache Commons Codec                  | -                                                                                                             | Apache 2.0           | [リンク↗](https://commons.apache.org/proper/commons-codec)                           |
| Apache Commons Compress               | -                                                                                                             | Apache 2.0           | [リンク↗](https://commons.apache.org/proper/commons-compress)                        |
| Apache Commons IO                     | -                                                                                                             | Apache 2.0           | [リンク↗](https://commons.apache.org/proper/commons-io)                              |
| ByteHook                              | Copyright © 2020-2024 ByteDance, Inc.                                                                         | MIT License          | [リンク↗](https://github.com/bytedance/bhook)                                        |
| BuildKeys                             | Copyright © 2026 MovTery                                                                                      | Aoache 2.0           | [リンク↗](https://github.com/MovTery/BuildKeys)                                      |
| Coil Compose                          | Copyright © 2025 Coil Contributors                                                                            | Apache 2.0           | [リンク↗](https://github.com/coil-kt/coil)                                           |
| Coil Gifs                             | Copyright © 2025 Coil Contributors                                                                            | Apache 2.0           | [リンク↗](https://github.com/coil-kt/coil)                                           |
| Coil SVG                              | Copyright © 2025 Coil Contributors                                                                            | Apache 2.0           | [リンク↗](https://github.com/coil-kt/coil)                                           |
| Fishnet                               | Copyright © 2025 Kyant                                                                                        | Apache 2.0           | [リンク↗](https://github.com/Kyant0/Fishnet)                                         |
| gl4es_extra_extra                     | Copyright © 2016-2018 Sebastien Chevalier; Copyright (c) 2013-2016 Ryan Hileman                               | MIT License          | [リンク↗](https://github.com/PojavLauncherTeam/gl4es_extra_extra)                    |
| Gson                                  | Copyright © 2008 Google Inc.                                                                                  | Apache 2.0           | [リンク↗](https://github.com/google/gson)                                            |
| kotlinx.coroutines                    | Copyright © 2000-2020 JetBrains s.r.o.                                                                        | Apache 2.0           | [リンク↗](https://github.com/Kotlin/kotlinx.coroutines)                              |
| ktor-client-content-negotiation       | Copyright © 2000-2023 JetBrains s.r.o.                                                                        | Apache 2.0           | [リンク↗](https://ktor.io)                                                           |
| ktor-client-core                      | Copyright © 2000-2023 JetBrains s.r.o.                                                                        | Apache 2.0           | [リンク↗](https://ktor.io)                                                           |
| ktor-client-okhttp                    | Copyright © 2000-2023 JetBrains s.r.o.                                                                        | Apache 2.0           | [リンク↗](https://ktor.io)                                                           |
| ktor-http                             | Copyright © 2000-2023 JetBrains s.r.o.                                                                        | Apache 2.0           | [リンク↗](https://ktor.io)                                                           |
| ktor-serialization-kotlinx-json       | Copyright © 2000-2023 JetBrains s.r.o.                                                                        | Apache 2.0           | [リンク↗](https://ktor.io)                                                           |
| LWJGL - Lightweight Java Game Library | Copyright © 2012-present Lightweight Java Game Library All rights reserved.                                   | BSD 3-Clause License | [リンク↗](https://github.com/LWJGL/lwjgl3)                                           |
| material-color-utilities              | Copyright 2021 Google LLC                                                                                     | Apache 2.0           | [リンク↗](https://github.com/material-foundation/material-color-utilities)           |
| Maven Artifact                        | Copyright © The Apache Software Foundation                                                                    | Apache 2.0           | [リンク↗](https://github.com/apache/maven/tree/maven-3.9.9/maven-artifact)           |
| Media3                                | Copyright © The Android Open Source Project                                                                   | Apache 2.0           | [リンク↗](https://developer.android.com/jetpack/androidx/releases/media3)            |
| Mesa                                  | Copyright © The Mesa Authors                                                                                  | MIT License          | [リンク↗](https://mesa3d.org/)                                                       |
| MobileGlues                           | Copyright © 2025-2026 MobileGL-Dev                                                                           | LGPL-2.1 License     | [リンク↗](https://github.com/MobileGL-Dev/MobileGlues)                         |
| MMKV                                  | Copyright © 2018 THL A29 Limited, a Tencent company.                                                          | BSD 3-Clause License | [リンク↗](https://github.com/Tencent/MMKV)                                           |
| Navigation 3                          | Copyright © The Android Open Source Project                                                                   | Apache 2.0           | [リンク↗](https://developer.android.com/jetpack/androidx/releases/navigation3)       |
| NG-GL4ES                              | Copyright © 2016-2018 Sebastien Chevalier; Copyright © 2013-2016 Ryan Hileman; Copyright (c) 2025-2026 BZLZHH | MIT License          | [リンク↗](https://github.com/BZLZHH/NG-GL4ES)                                        |
| OkHttp                                | Copyright © 2019 Square, Inc.                                                                                 | Apache 2.0           | [リンク↗](https://github.com/square/okhttp)                                          |
| Okio                                  | Copyright © 2013 Square, Inc.                                                                                 | Apache 2.0           | [リンク↗](https://square.github.io/okio/)                                            |
| OpenNBT                               | Copyright © 2013-2021 Steveice10.                                                                             | MIT License          | [リンク↗](https://github.com/GeyserMC/OpenNBT)                                       |
| Process Phoenix                       | Copyright © 2015 Jake Wharton                                                                                 | Apache 2.0           | [リンク↗](https://github.com/JakeWharton/ProcessPhoenix)                             |
| proxy-client-android                  | -                                                                                                             | LGPL-3.0 License     | [リンク↗](https://github.com/TouchController/TouchController)                        |
| Reorderable                           | Copyright © 2023 Calvin Liang                                                                                 | Apache 2.0           | [リンク↗](https://github.com/Calvin-LL/Reorderable)                                  |
| sdl2-compat                           | Copyright (C) 2026 Sam Lantinga <slouken@libsdl.org>                                                          | Zlib License         | [リンク↗](https://github.com/libsdl-org/sdl2-compat)                                 |
| SDL3                                  | Copyright (C) 1997-2026 Sam Lantinga <slouken@libsdl.org>                                                     | Zlib License         | [リンク↗](https://github.com/libsdl-org/SDL)                                         |
| SimpleFPEWrapper                      | Copyright © 2026 MobileGL-Dev                                                                                | LGPL-3.0 License     | [リンク↗](https://github.com/MobileGL-Dev/SimpleFPEWrapper)                    |
| sora-editor                           | Copyright (C) 2020-2026  Rosemoe                                                                              | LGPL-2.1 License     | [リンク↗](https://github.com/Rosemoe/sora-editor)                                    |
| StringFog                             | Copyright © 2016-2023, Megatron King                                                                          | Apache 2.0           | [リンク↗](https://github.com/MegatronKing/StringFog)                                 |
| tm4e (TextMate for Eclipse)           | Copyright © Eclipse Foundation                                                                                | EPL-2.0 License      | [リンク↗](https://github.com/eclipse-tm4e/tm4e)                                      |
| XZ for Java                           | Copyright © The XZ for Java authors and contributors                                                          | 0BSD License         | [リンク↗](https://tukaani.org/xz/java.html)                                          |
