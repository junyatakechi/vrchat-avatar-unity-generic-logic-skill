# vrchat-avatar-unity-generic-logic-skill

UnityでVRChatアバターにギミックを入れて作り、アップロードし、VRChatで動きを確かめるときの、一般的な判断を持つロジックスキル。
ローカルパッケージの参照の書き方・`.unitypackage` の取り込み方・VRChat SDK でアップロードする前に確かめること・生成物の作り直し方・アバターのコライダーで自分を押す板の作り方・Desktop モードと OSC での動きの確かめ方を答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) か [Codex](https://developers.openai.com/codex)
- Unity と [VRChat Creator Companion](https://vcc.docs.vrchat.com/)
- 動きを確かめるなら、Windows の VRChat（Desktop モード、OSC を有効にする）と Python

## インストール

プロジェクトのフォルダで、Claude Code では `.claude/skills/` に、Codex では `.agents/skills/` にクローンする。

```bash
git clone https://github.com/takechi-labs/vrchat-avatar-unity-generic-logic-skill.git .claude/skills/vrchat-avatar-unity-generic-logic-skill
```

## セットアップ

なし

## 使い方

主に、アプリケーションスキルから呼ばれる。
直接頼むときも、`/vrchat-avatar-unity-generic-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。Codex では、例の `/` を `$` に替えて指名する。

- 「/vrchat-avatar-unity-generic-logic-skill Unityのプロジェクトがパッケージのエラーで開けない」
- 「/vrchat-avatar-unity-generic-logic-skill このギミックをアバターに入れたい」
- 「/vrchat-avatar-unity-generic-logic-skill このアバターをVRChatにアップロードしたい」
- 「/vrchat-avatar-unity-generic-logic-skill ジャンプしたら前へ押されるギミックを作りたい」
- 「/vrchat-avatar-unity-generic-logic-skill このギミックが動くか、Desktop モードで確かめて」
