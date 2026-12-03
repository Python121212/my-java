# サードパーティ通知

本クレートは [Minecraft-Desktop-Pet](https://github.com/DLmember/Minecraft-Desktop-Pet)
レンダリングコアの移植・改変版であり、原プロジェクトは MIT ライセンスで配布されています。ライセンス全文は同ディレクトリの
[LICENSE](LICENSE) を参照してください。

## 依存関係

| コンポーネント | ライセンス | 説明 |
| --- | --- | --- |
| glam | MIT / Apache-2.0 | 線形代数 |
| image | MIT / Apache-2.0 | PNG デコード。その依存チェーン（png、flate2、miniz_oxide、fdeflate、crc32fast、simd-adler32、adler2、zlib-rs 等）は各ライセンスで配布 |
| skinview3d | MIT | Walking アニメーションと slim アーム型検出の数学的出典（[animation.ts / process.ts](https://github.com/bs-community/skinview3d)） |
