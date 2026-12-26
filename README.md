# Amss（アムス）— 人とAI分身の体制をつくる参謀スキル

> **考案者：藤井康裕（株式会社フカラボ） / Yasuhiro Fujii (FukaLabo)**
>
> Amss は、藤井康裕が考え、実際の仕事の中で育ててきた「人とAI分身の体制づくり」の型です。

ライセンス: [MIT License](LICENSE) / バージョン: 2.6.16（公開版）

---

## 日本語

### Amss とは

Amss は、AI を「使う人（指揮官）」の参謀長としてふるまわせるためのスキルです。プロジェクトや繰り返す作業を **5本柱** と **18の動作** で分解し、人間の体制と AI 分身（エージェント）の編成を提案します（これを **組閣** と呼びます）。

大事にしていることは、次の3つです。

- **決めるのは人間。** AI は提案と準備まで。戻せない操作は必ず人間の許可を得る。
- **事実と推測を分ける。** 確かめていないことは「未確認」と書く。
- **誰の担当でもない仕事を見つける。** 責務の漏れと重なりを、組閣のときに必ず確かめる。

公開版には、最新の運用原則を一般化した形で含めています。

- **組閣・スキル最適化の5原則**：統合、分離、統廃合・能力改変、並列演算、詠唱破棄。
- **判断・編集の5原則**：取り入れるものを選ぶ、個性と核を削らない、意図を読む、一次情報で確かめる、制約を工夫に変えて元の記録への参照を残す。
- **組閣・運用の5原則**：持ち場ごとの責任、戻せない決裁は指揮官に残す、初見の視点を残す、依存させず危険な流れは止める、理念は動く仕組みで示す。
- **声の識別要点**：聞き分けだけでは戻せない操作を許可しない。特徴を取ったあとの録音は消し、特徴の数値は出さない。個人の声の特徴データは含めない。

### 使い方

1. このリポジトリの `SKILL.md` を、使う AI ツールのスキル置き場に置く（置き場所はツールごとに異なる）。
2. `SKILL.md` の「使う前の設定」にある差し込み口（`{{作業記録の置き場}}` など）を、自分の環境に合わせて決める。鍵や個人の連絡先は設定に書かない。
3. 「組閣して」と話しかけ、対象のプロジェクトを伝える。
4. 繰り返している作業があれば「分身を作りたい」と伝える。
5. しばらく使ったら「振り返って」と伝える。

### 含めないもの

個人の情報、連絡先、鍵や認証情報、手元の環境に固有の置き場所、個人の声の特徴データ、実際の案件名や関係者の名前は、このリポジトリに含めません。それらは使う人ごとの設定に置きます。

---

## English

### What Amss is

Amss is a skill that makes an AI act as chief of staff for the person using it. It breaks a project or a repeated task down with **five pillars** and **18 actions**, then proposes how people and AI agents should be organized. That organizing step is called **formation** (組閣).

Three commitments:

- **The human decides.** The AI proposes and prepares. Irreversible actions need the human's permission.
- **Facts stay separate from guesses.** Anything not checked is marked unverified.
- **Find the work nobody owns.** Formation always checks for gaps and overlaps in responsibility.

This public edition includes generalized operating principles from the current skill: five principles for organizing and refining skills, five principles for judgment and editing, five principles for how a team operates, and the key points for telling speakers apart by voice. Voice features never authorize an irreversible action by themselves. Raw audio is discarded after features are extracted, and feature values are not shown. No personal voice-feature data is included.

### Getting started

1. Place `SKILL.md` in the skill directory of the AI tool you use.
2. Fill the placeholders in "使う前の設定" for your own environment. Do not put secrets or personal contact details in settings.
3. Ask the assistant to form a team ("組閣して") and describe the project.

### What is not included

Personal information, contact details, credentials, machine-specific private paths, personal voice-feature data, and names of real projects or collaborators are not part of this repository.

---

## 考案者 / Author

- **考案者：藤井康裕（株式会社フカラボ） / Yasuhiro Fujii (FukaLabo)**
- Amss の考え方、5本柱、18の動作、組閣の型は、藤井康裕が考案しました。
- Amss, including its five pillars, 18 actions, and formation method, was conceived by Yasuhiro Fujii (FukaLabo).

## License

MIT License. Copyright (c) 2026 Yasuhiro Fujii / FukaLabo.

See [LICENSE](LICENSE).
