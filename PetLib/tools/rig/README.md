# PetLib アニメーションリグツール

Blender 5.x で PetLib 用のキャラクターモデルのクリップを作成するためのリグプロジェクトです。**rig.blend は純粋なリグワークスペース**です（スケルトン + メッシュ + 60fps、クリップもアクションもゼロ）：1 本のアニメーションを作り、1 本のアニメーションをエクスポートします。PetLib プリセットに接続する際は、統合者がパラメータを設定します（「プロジェクト統合」参照）。
実行時契約の全文は `../MODEL_CONTRACT.md` を参照してください。

## スケルトン構造

```
blockbench_export（Armature オブジェクト、180°Y ルート回転、構造的に保持）
└── Orbit
    ├── Body ──┬── Head ──────── (Head_2, Hat_Layer)
    │          ├── Left_Arm ──── (Left_Arm_2, Left_Arm_Layer)
    │          ├── Right_Arm ─── (Right_Arm_2, Right_Arm_Layer)
    │          ├── Cape ──────── (Cape_2)
    │          └── (Body_2, Body_Layer)
    ├── Left_Leg ── (Left_Leg_2, Left_Leg_Layer)
    └── Right_Leg ─ (Right_Leg_2, Right_Leg_Layer)
```

- **シーン 60fps**、フレーム範囲 1-250。タイムラインの単位がそのままエクスポート単位です（フレーム f → t=(f−1)/60 秒）。
- **骨＝関節**：1 本の骨を選ぶとそのパーツ全体を選択したことになります（二重レイヤーメッシュの骨は関節骨を親とします）。
  骨の表示名 = 関節名で、パーツごとに配色されます。
- **メッシュ原点 = 関節ピボット**：骨もメッシュもピボットを中心に回転します。

## コマンドライン環境（Windows cmd）

以下のコマンドはすべて **Windows `cmd`** の構文です。まず `cmd` を開き、本ディレクトリに移動してから
リポジトリルートと Blender コマンドを設定します（`set` は現在のウィンドウでのみ有効）：

```bat
cd /d "C:\path\to\ZalithLauncher2\PetLib\tools\rig"
set "REPO_ROOT=..\..\.."
set "BLENDER=blender"
```

1 行目のパスをローカルのリポジトリパスに置き換えてください。`REPO_ROOT=..\..\..` は
`PetLib/tools/rig` からリポジトリルートを指し、スクリプトが自動的に絶対パスに変換します。デフォルトでは
`blender.exe` と `python` が `PATH` に追加されている必要があります。Blender が `PATH` にない場合は、3 行目を
実際のプログラムパスに変更してください。例：

```bat
set "BLENDER=C:\Program Files\Blender Foundation\Blender 5.0\blender.exe"
```

## クリップの制作

`rig.blend` を開き、Animation ワークスペースに移動します。自動キーフレームは有効になっています。リグプロジェクトにはクリップが一切含まれていないため、すべてのトラックはあなたの自由です。

### 1 本のクリップの完全な流れ

1. **ポーズを付ける**：ビューポートでアーマチュア `blockbench_export` を選択し、`Ctrl+Tab` で Pose Mode に入り、アニメーションを作り始めます。
2. **action の命名**：Dope Sheet → Action Editor の左側で action を任意の名前に変更します。これがエクスポートされる GLB のアニメーション名になるため、自由に命名してください。
3. **NLA にプッシュ**：Action Editor 右上のメニュー `Action → Push Down`（または NLA エディターでその action に対して Push Down）を実行し、action と同名のトラックを生成します。トラックがエクスポートのサンプリング単位です。
4. **再生確認**：対象トラックだけミュートを解除してスペースキーで再生します。確認後は再度ミュートします。1 本作り終えるごとに 1 本プッシュすれば、プロジェクト内に複数本を同時に保持できます。
5. **エクスポート**：次の節を参照してください。名前でサンプリングし、コマンド 1 つで単一アニメーションの GLB を出力します。

### ポイントと推奨事項

- **8 本すべての関節骨をカバーする**：クリップのキーは絶対値であり、キーのない骨は再生時に直立の rest にフォールバックします。一部のパーツだけを動かしたい場合でも、他の骨の最初のフレームに静止キーを入れてください。
- **毎フレーム打鍵は必須ではない**：エクスポートは毎フレームサンプリングするため、カーブの補間タイプ（BEZIER/LINEAR）は出力結果の形状に影響しません。疎な打鍵 + デフォルト補間で十分で、見たままが得られます。
- **内蔵アニメーションをベースに改造したい場合**：`script/rebuild_actions.py` が classic GLB の参考クリップを rig.blend に毎フレームで再構築します（NLA トラック 1 本に 1 クリップ）。その上で変更してからエクスポートすればよく、使い終わったら該当トラックを削除すればプロジェクトは元の状態に戻ります。

  ```bat
  rem まず実際の Rig の静止基準をエクスポートし、再構築とサンプリングで関節フレーム補正を共有
  "%BLENDER%" -b --factory-startup rig.blend -P script/export_base.py -- "%REPO_ROOT%"
  "%BLENDER%" -b --factory-startup rig.blend -P script/rebuild_actions.py -- "%REPO_ROOT%"
  ```

## エクスポートと検証

2 つのパスは共通のリグ版基準 GLB を使用します。`out/` ディレクトリ全体は git で無視され、`export_base.py` / `sample_clips.py` / `reference_clips.py` が自動作成します。

### 日常：アニメーションを 1 本エクスポート

```bat
rem 1. 基準 GLB：ノードツリー / メッシュ / 静止 TRS（アニメーションなし）
"%BLENDER%" -b --factory-startup rig.blend -P script/export_base.py -- "%REPO_ROOT%"

rem 2. 名前でサンプリング：指定した NLA トラックのみ（通常は 1 本）→ JSON
rem idle を実際の NLA トラック名に置き換えてください。複数のトラック名をコマンド末尾に順に並べられます
set "CLIP_NAME=idle"
"%BLENDER%" -b --factory-startup rig.blend -P script/sample_clips.py -- "%REPO_ROOT%" "%CLIP_NAME%"

rem 3. マージ → out/rig-export.glb（アニメーションちょうど 1 本）
python script/merge_channels.py "%REPO_ROOT%"

rem 4. 契約検証
python script/validate_glb.py out\rig-export.glb
```

`out/` の成果物は次回のエクスポートで上書きされます。複数のアニメーションを同時に保存したい場合は自分でリネームしてコピーしてください。
2 番目の手順では複数のクリップ名を同時に渡せますが、出力は複数アニメーションの GLB になります。ただし本ツールの位置づけとしては、
1 回のエクスポート = 1 本のアニメーションであり、複数アニメーションはプロジェクト統合側で組み合わせてください。2 番目の手順は 1 番目の手順の
`out/rig-base.glb`（関節フレーム補正の自己チェック）に依存します。サンプリング前にリグの姿勢はゼロに戻され（キーのない
骨は契約に従い直立 rest にフォールバック）、他のトラックはサンプリング中に自動的にミュートされます。

### ゲート用サンプル：5 本の参考クリップ

Rust のゲート（後述の `cargo test` コマンド）には idle + interact を含むゲート用サンプルが必要です。
参考クリップは blend 内には置かず、classic GLB から純 Python で直接サンプリングします（内蔵モデルのレンダリングとビット単位で一致）：

```bat
"%BLENDER%" -b --factory-startup rig.blend -P script/export_base.py -- "%REPO_ROOT%"
rem classic GLB → JSON（5 本）
python script/reference_clips.py "%REPO_ROOT%"
rem out/rig-export.glb にマージ
python script/merge_channels.py "%REPO_ROOT%"
cargo test --manifest-path "%REPO_ROOT%\PetLib\rust\Cargo.toml" --lib rig_tool
```

### スキンテクスチャのプレビュー

マテリアルは最近傍サンプリング、背面カリング、`DITHERED` 透明に固定され、透明な背面は無効になっています。
アニメーターは画像テクスチャノードの画像を差し替えるだけでよく、マテリアルを `BLENDED` に変更したり
`Show Transparent Back` を再度有効にしたりしないでください。そうしないとスキンの外側レイヤーの透明領域から反対側の表面が見えてしまう可能性があります。

マテリアルを変更した場合やワークスペースを再構築した場合は、個別に検証できます：

```bat
"%BLENDER%" -b rig.blend --python-exit-code 1 -P script/validate_rig.py
```

## パイプラインがこうなっている理由

Blender の glTF エクスポーターは「骨を親とするメッシュ + NLA アニメーション」のシリアライズが PetLib ランタイムの合成規約と整合せず、
直接エクスポートすると体系的なずれが生じます（歴史的には 4cm のメッシュドリフトと 2 倍速アニメーションを引き起こしました）。
そのためパイプラインはエクスポーターのアニメーション/メッシュ経路を回避します：

- **アニメーション**：`sample_clips.py`（または `reference_clips.py`）が毎フレームの関節
  ワールド行列（純 glTF 空間）を出力します。`merge_channels.py` は純粋な数学
  `local = world(parent)⁻¹ @ world(joint)` で各関節のローカルチャンネルを再求解し、基準 GLB に書き込みます——数値的には参考実装とビット単位で一致します。
- **メッシュ**：blend 内のメッシュはワールドバウンディングボックスの自己チェックにより参考モデルと同一ジオメトリであることが確認され、エクスポート時は
  名前で参考モデルの頂点シリアライズに置き換えられます。

### Blender 5.0 バックグラウンドモードの癖（スクリプトで回避済み、スクリプトを書き換える際は注意）

- `frame_set` だけではスケルトン姿勢が再評価されません：サンプリング時は毎フレームでトラックのミュートをトグル
  （mute→update→unmute→update）して強制的に評価します。すべてのトラックがミュートされている場合も再評価されない
  ——静止評価でもトグルが必要です（ミュート状態で終了）。
- 残留しているアクティブアクション（`animation_data.action`）は、トラックごとの評価を最初のサンプリングトラック
  のデータに固定してしまいます：サンプリング/保存の前に必ず `None` に設定してください。
- 評価のウォームアップ（unmute→評価→remute）は姿勢を恒久的に汚染するため、使用しないでください。
- ボーン座標系の Y は常に「頭→尾」方向です：`pose_bones[].matrix` が読み取るのはボーンフレームであり
  関節ピボットフレームではありません（骨の尾はスケルトンの +Z を向き、ボーンフレームは常に 90° 傾いています——これはエクスポーターの
  骨→ノード変換に必要な規約であり、内蔵モデルの関節ノードもこの前提で作られています。骨尾の
  向きを変更しないでください）。サンプラーは基準 GLB の関節ノードに基づいて自動補正（ボーンフレーム→関節フレーム）と
  静止自己チェックを行うため、2 番目の手順は 1 番目の手順の成果物に依存します。

## プロジェクト統合

エクスポートするアニメーション名は自由です。PetLib ランタイム（待機ローテーション、クリック反応などの自動
スケジューリング）に接続する場合は、下表に従って命名/設定してください。ランタイムは名前で識別します：

| アニメーション名 | 用途 | 参考時間 |
|--------|------|----------|
| `idle` | 基本待機ループ | 3.0s（181 フレーム） |
| `idle_sub_*` | ランダム待機サブアニメーション（8 秒ごとにランダムに1つ選択、連続重複なし） | 参考クリップ 3.0s |
| `interact` | クリック反応（実行時に先頭 0.5s を切り出し） | 0.85s（51 フレーム） |

参考クリップの時間/テンポは `script/reference_clips.py` の出力から直接取得できます。

## ファイル

| ファイル | 役割 |
|------|------|
| `rig.blend` | 純粋なリグワークスペース（生成物、git に含む）：スケルトン + 参考メッシュ、クリップなし、60fps |
| `script/build_rig.py` | `../../rust/src/assets/classic-player.glb` から rig.blend を再構築（自己チェック：ワールド行列不変、頂点ワールド不変、直立対称、向き） |
| `script/rebuild_actions.py` | classic 参考クリップを rig.blend に毎フレームで再構築（改造の起点、使用後はトラックを削除） |
| `script/export_base.py` | 基準 GLB：ノードツリー/メッシュ/静止 TRS |
| `script/sample_clips.py` | 名前で rig.blend の NLA トラックをサンプリング → JSON（単一アニメーション出力） |
| `script/reference_clips.py` | classic GLB から純 Python で参考クリップをサンプリング → JSON（ゲート用サンプル/参考取得） |
| `script/merge_channels.py` | 基準 GLB + JSON → 単一アニメーション/参考 GLB |
| `script/validate_glb.py` | 契約検証（純 Python、Blender 不要） |
| `script/validate_rig.py` | スケルトン構造とスキンプレビューマテリアルの検証（Blender バックグラウンド実行） |
| `out/` | エクスポート成果物ディレクトリ（git 無視）：rig-export.glb / rig-base.glb / clip-samples.json |

`out/rig-export.glb` は Rust テストゲートのサンプルファイル（読み込み + アニメーション駆動 +
内蔵モデルのレンダリングとの比較）で、ゲート用サンプルのパスで生成されます。

## リグの再構築

```bat
"%BLENDER%" -b --factory-startup -P script/build_rig.py -- "%REPO_ROOT%"
```
