---
sources:
  S1:
    name: "Unity Manual: Local folder or tarball paths"
    version: "2022.3"
    url: "https://docs.unity3d.com/2022.3/Documentation/Manual/upm-localpath.html"
    checked: "2026-11-29"
---

# ローカルパッケージの参照

## 扱うこと

Unityのプロジェクトが、プロジェクトの外のフォルダにあるローカルパッケージを使うとき、`Packages/manifest.json` にどう書き、プロジェクトが開けないときにどう直すか

## 答え方と理由

### 0. 判断全体

なし

### 1. `file:` の参照先は、`Packages` フォルダからの相対パスで書き、絶対パスにしない

`Packages/manifest.json` でローカルパッケージを指す `file:` は、`Packages` フォルダから見た相対パスで、スラッシュ区切りで書く（`file:../../<パッケージのフォルダ>` など）。`file:C:/Users/...` のような絶対パスにしない。

1. （知見）相対パスは、プロジェクトのルートではなく `Packages` フォルダから解決される。スラッシュ区切りの相対パスは、別のマシンやOSでも使い回しやすい。（出典：S1）
2. （原因）プロジェクトとパッケージを入れた親フォルダの名前を変えたら、絶対パスで書いた参照が切れ、Unityが「Project has invalid dependencies」と「package.json cannot be found」を出してプロジェクトを開けなかった。（発生日：2026-11-29）

### 2. 参照が切れて開けないときは、エラーのダイアログで Quit し、`manifest.json` を直してから開き直す

Unityが参照の切れたパッケージのエラーのダイアログを出したら、Continue で開かず、Quit する。`manifest.json` の参照先を直してから、プロジェクトを開き直す。`packages-lock.json` は手で直さない。

1. （原因）参照の切れたプロジェクトを開いたら、ダイアログが、Continue で開くと一部のパッケージが取り込まれず、コンパイルエラーになりうると書いていた。（発生日：2026-11-29）
2. （原因）`manifest.json` だけを相対パスに直して開き直したら、Unityが `packages-lock.json` の参照先も同じ相対パスに書き直した。（発生日：2026-11-29）

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| ローカルパッケージのフォルダと、Unityのプロジェクトのフォルダの位置 | 対象の値 | ○ | 2つのフォルダのパス | 判断できない |

## 計算

なし

## 道具

なし
