# NOTICE

Zalith Launcher 2 は、以下のサードパーティプロジェクトの TextMate 文法およびテーマファイルを
同梱しています。これらのファイルは MIT ライセンスで再配布され、その全文は本通知の
末尾に記載しています。

1. Visual Studio Code — https://github.com/microsoft/vscode
   Copyright (c) Microsoft Corporation.
   ファイル：c.tmLanguage.json、cpp.tmLanguage.json、css.tmLanguage.json、
   html.tmLanguage.json、java.tmLanguage.json、javascript.tmLanguage.json、
   json.tmLanguage.json、markdown.tmLanguage.json、python.tmLanguage.json、
   shellscript.tmLanguage.json、sql.tmLanguage.json、typescript.tmLanguage.json、
   xml.tmLanguage.json、dark_vs.json、light_vs.json。
   注記：markdown.tmLanguage.json は tm4e/joni の制限を回避するためローカルで変更されています：
   `bold` と `italic` ルールの `end` パターンは後方参照を使わずに記述され、
   `strikethrough` ルールは簡略化されたパターンを使用し、`fenced_code_block_kotlin` ルールが追加されています。

2. vscode-kotlin — https://github.com/fwcd/vscode-kotlin
   Copyright (c) 2016 George Fraser
   Copyright (c) 2018 fwcd
   ファイル：kotlin.tmLanguage.json。

3. vscode-logfile-highlighter — https://github.com/emilast/vscode-logfile-highlighter
   Copyright (c) 2015 emilast
   ファイル：log.tmLanguage.json。上流のファイルは plist 形式ですが、
   意味を変えずに JSON に変換されています。

4. YAML-Syntax-Highlighter — https://github.com/RedCMD/YAML-Syntax-Highlighter
   Copyright (c) 2021 RedCMD
   ファイル：yaml.tmLanguage.json、yaml-1.2.tmLanguage.json、
   yaml-embedded.tmLanguage.json。YAML 文法は階層化された
   インジェクション文法として実装されています：シェルの `yaml.tmLanguage.json` は
   `source.yaml.1.2` と `source.yaml.embedded` を参照し、これらは残り 2 つのファイルで提供されます。
   `beginCaptures` 内の余計な `comment` エントリ（仕様ドキュメントへのリンク）は、
   tm4e が受け付けないため、yaml-1.2.tmLanguage.json と
   yaml-embedded.tmLanguage.json から削除されています。

MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
