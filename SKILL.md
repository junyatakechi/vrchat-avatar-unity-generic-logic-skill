---
name: vrchat-avatar-unity-generic-logic-skill
description: "文脈: UnityでのVRChatアバターとギミックの制作・アップロードと、VRChatでの動きの確かめ方。種類: 一般的な業務知識。使う場面: 名前で指名されたときだけ使い、会話の内容からは選ばない。"
metadata:
  skill-version: "0.3.0"
  design-name: "人の判断を切り出すAgent Skillsの設計"
  design-version: "9.0.0"
  design-url: "https://app.notion.com/p/3eaf2fd6925e8102b86fee3b6b3dd5a3"
---

# 索引

| 判断名 | 扱うこと | ファイル | 依存する判断 | 計算 |
|---|---|---|---|---|
| ローカルパッケージの参照 | Unityのプロジェクトが、プロジェクトの外のフォルダにあるローカルパッケージを使うとき、`Packages/manifest.json` にどう書き、プロジェクトが開けないときにどう直すか | [local-packages.md](references/local-packages.md) | — | — |
| パッケージの取り込み | アバターやギミックの `.unitypackage` をUnityのプロジェクトに取り込むとき、Unity CLI のバッチモードと Unity の画面のどちらで取り込み、取り込みのあとに何を確かめるか | [package-import.md](references/package-import.md) | — | — |
| アップロードの準備 | VRChat SDK の Builder でアバターをアップロードするとき、Build & Publish を押す前に何を確かめ、サムネイルをどう撮るか | [upload.md](references/upload.md) | — | — |
| 生成物の作り直し | ギミックの生成物（コントローラー・アニメーション・プレハブ）をエディタのコードで作り直すとき、Unity の画面とバッチモードのどちらで行い、何を保つか | [asset-rebuild.md](references/asset-rebuild.md) | — | — |
| 自分を押す板 | アバターに付けたコライダーで、自分のプレイヤーを乗せたり前へ押したりするギミックを作るとき、板をどこに置き、いつ動かし、何で止めるか | [self-push-collider.md](references/self-push-collider.md) | — | — |
| Desktop モードでの動きの確かめ方 | AIエージェントが VRChat の Desktop モードでギミックの動きを確かめるとき、どう操作し、何を記録し、どう数えるか | [desktop-test.md](references/desktop-test.md) | — | — |

# 手続きに使う道具

なし

# このスキルの設計上の決まりごと

1. このスキルは判断を答えるだけで、判断の対象もデータも持たない。対象の値は、材料の写しとして受け取る。データを取りに行かず、保存もせず、IDも受け取らない。
2. 答える範囲は、聞きたい事を索引の「扱うこと」と照らして決める。索引の「依存する判断」にある判断を、先に出す。
3. 判断ファイルの「求める材料」がそろわなければ答えない。計算がある判断は、`uv run <skill-dir>/scripts/judge.py <判断> <材料.json>` で計算する。<判断> は `references/` のファイル名。依存する判断の材料も、一緒に渡す。
4. 答えは、指定された形にそろえ、当てはめた答え方と組にして返す。理由のファイル（`reasons/<判断>.reason.md`）は、当てはめるときは読まず、判断を足す・直すときと、指示者に理由を聞かれたときだけ読む。
5. 中核判断は、判断ファイルで答えられなければ、一般論で答えず「判断が無い」と返す。「未決」に当たったら、未決であることと、決めるまでの暫定の扱いを含める。一般的な業務知識は、判断ファイルに無いことを一般知識で補ってよい。
6. 読み込まれたら、索引の「扱うこと」に当たる作業で、その判断ファイルに従う。どの道具をどう呼ぶかは、判断ファイルの「道具」が示す。手続きは代わりに行わず、呼び出し側が道具を呼ぶ。操作する対象のIDは、材料ではなく、道具の引数で渡す。
