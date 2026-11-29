# パッケージの取り込み

## 扱うこと

アバターやギミックの `.unitypackage` をUnityのプロジェクトに取り込むとき、Unity CLI のバッチモードと Unity の画面のどちらで取り込み、取り込みのあとに何を確かめるか

## 答え方と理由

### 0. 判断全体

なし

### 1. Unity CLI の `unity run` には、`-quit` を渡さない

Unity CLI の `unity run <プロジェクト> -- <引数>` でバッチモードの Unity に `-importPackage` を渡すときは、`--` の後ろに `-quit` を書かない。

1. （原因）`-quit` を渡したら、Unity CLI が「Forwarded argument '-quit' conflicts with a reserved Unity flag managed by this command」で止め、Unity を起動しなかった。（発生日：2026-11-29）

### 2. バッチモードがライセンスの確認で終わったら、Unity の画面から取り込む

バッチモードの Unity が、ライセンスのエラーで終わったら、バッチモードをやり直さず、プロジェクトを Unity の画面で開き、Assets の Import Package の Custom Package から取り込む。

1. （原因）`unity run` のバッチモードが、「LicensingClient has failed validation」などのライセンスのエラーを出して、コード1で終わった。パッケージは1つも取り込まれていなかった。（発生日：2026-11-29）

### 3. 取り込みの確認に依存パッケージのインストールが出たら、入れる版を控えておく

ギミックの `.unitypackage` に `vpm-package-auto-installer` が入っていると、取り込んだ直後に、Modular Avatar などの依存パッケージを入れる確認のダイアログが出る。Install で進め、上がった版を控えておく。プロジェクトのほかのアバターで不調が出たら、まずこの更新を疑う。

1. （原因）ギミックを取り込んだら、自動のインストーラーの確認が出て、プロジェクトの Modular Avatar が新しい版に上がり、NDMF も新しく入った。（発生日：2026-11-29）

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 取り込む `.unitypackage` と、取り込み先のプロジェクト | 対象の値 | ○ | ファイルとフォルダのパス | 判断できない |

## 計算

なし

## 道具

なし
