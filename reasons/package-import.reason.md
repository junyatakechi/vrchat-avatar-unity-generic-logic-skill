# パッケージの取り込みの理由

[判断ファイル](../references/package-import.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. Unity CLI の `unity run` には、`-quit` を渡さない

1. （原因）`-quit` を渡したら、Unity CLI が「Forwarded argument '-quit' conflicts with a reserved Unity flag managed by this command」で止め、Unity を起動しなかった。（発生日：2026-11-29）

### 2. バッチモードがライセンスの確認で終わったら、Unity の画面から取り込む

1. （原因）`unity run` のバッチモードが、「LicensingClient has failed validation」などのライセンスのエラーを出して、コード1で終わった。パッケージは1つも取り込まれていなかった。（発生日：2026-11-29）

### 3. 取り込みの確認に依存パッケージのインストールが出たら、入れる版を控えておく

1. （原因）ギミックを取り込んだら、自動のインストーラーの確認が出て、プロジェクトの Modular Avatar が新しい版に上がり、NDMF も新しく入った。（発生日：2026-11-29）

## 判断定数の理由

なし
