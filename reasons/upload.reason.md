# アップロードの準備の理由

[判断ファイル](../references/upload.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. Selected Avatar が、アップロードしたいアバターかを確かめる

1. （原因）配布アバターに付いてきたシーンに4体並んでいて、Builder の Selected Avatar が、アップロードしたいものとは別の着せ替え違いのアバターになっていた。（発生日：2026-11-29）

### 2. 配布アバターの blueprint ID は、自分で消さない

1. （原因）Builder を開いたら、SDK が「Loaded data for an avatar we do not own, clearing blueprint ID」を出し、自分で外した。（発生日：2026-11-29）

### 3. サムネイルは、シーンビューが見える状態で Capture In Scene で撮る

1. （原因）SDK のパネルを最大化したまま撮ったら、NullReferenceException が出て、サムネイルが入らなかった。パネルを浮かせて撮り直したら入った。（発生日：2026-11-29）

### 4. 撮影に失敗したら、ヒエラルキーに残った `TempCamera` を消す

1. （原因）撮影に2回失敗したら、シーンに `TempCamera` が2つ残った。（発生日：2026-11-29）

### 5. Review Any Alerts の警告は、Build を止めるものかで見分け、Auto Fix を押す前に変わる所を確かめる

1. （原因）配布アバターをそのまま上げたら、コンストレイント・Write Defaults・性能の目安などの警告が14件出たが、Build & Publish は止まらず、アップロードできた。（発生日：2026-11-29）

## 判断定数の理由

なし
