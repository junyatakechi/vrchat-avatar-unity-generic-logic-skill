---
sources:
  S1:
    name: "Unity Manual: Local folder or tarball paths"
    version: "2022.3"
    url: "https://docs.unity3d.com/2022.3/Documentation/Manual/upm-localpath.html"
    checked: "2026-11-29"
---

# ローカルパッケージの参照の理由

[判断ファイル](../references/local-packages.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. `file:` の参照先は、`Packages` フォルダからの相対パスで書き、絶対パスにしない

1. （知見）相対パスは、プロジェクトのルートではなく `Packages` フォルダから解決される。スラッシュ区切りの相対パスは、別のマシンやOSでも使い回しやすい。（出典：S1）
2. （原因）プロジェクトとパッケージを入れた親フォルダの名前を変えたら、絶対パスで書いた参照が切れ、Unityが「Project has invalid dependencies」と「package.json cannot be found」を出してプロジェクトを開けなかった。（発生日：2026-11-29）

### 2. 参照が切れて開けないときは、エラーのダイアログで Quit し、`manifest.json` を直してから開き直す

1. （原因）参照の切れたプロジェクトを開いたら、ダイアログが、Continue で開くと一部のパッケージが取り込まれず、コンパイルエラーになりうると書いていた。（発生日：2026-11-29）
2. （原因）`manifest.json` だけを相対パスに直して開き直したら、Unityが `packages-lock.json` の参照先も同じ相対パスに書き直した。（発生日：2026-11-29）

## 判断定数の理由

なし
