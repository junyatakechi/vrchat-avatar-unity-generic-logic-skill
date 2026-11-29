# vrchat-avatar-unity-generic-logic-skill

UnityでVRChatアバターにギミックを入れてアップロードするときの、一般的な判断を持つロジックスキル。
ローカルパッケージの参照の書き方・`.unitypackage` の取り込み方・VRChat SDK でアップロードする前に確かめることを答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- Unity と [VRChat Creator Companion](https://vcc.docs.vrchat.com/)

## インストール

```bash
git clone https://github.com/junyatakechi/vrchat-avatar-unity-generic-logic-skill.git ~/.claude/skills/vrchat-avatar-unity-generic-logic-skill
```

特定のプロジェクトだけで使うなら、`<プロジェクト>/.claude/skills/` の中でクローンする。

## セットアップ

なし

## 使い方

主に、アプリケーションスキルから呼ばれる。
直接頼むときも、`/vrchat-avatar-unity-generic-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。

- 「/vrchat-avatar-unity-generic-logic-skill Unityのプロジェクトがパッケージのエラーで開けない」
- 「/vrchat-avatar-unity-generic-logic-skill このギミックをアバターに入れたい」
- 「/vrchat-avatar-unity-generic-logic-skill このアバターをVRChatにアップロードしたい」
