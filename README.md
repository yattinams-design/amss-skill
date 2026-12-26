# Amss Lite（アムス・ライト）— 人とAI分身の体制をつくる参謀スキルの入口版

> **考案者：藤井康裕（株式会社フカラボ） / Yasuhiro Fujii (FukaLabo)**
>
> Amss は、藤井康裕が考え、実際の仕事の中で育ててきた「人とAI分身の体制づくり」の型です。

ライセンス: FukaLabo Restricted License 1.0 / バージョン: 2.6.17-lite（入口版）

---

## 日本語

### この版の位置づけ

このリポジトリの公開版は、Amss の **入口版（Lite）** です。Amss の基本の考え方を、無料で試せる形に絞っています。

Lite 版に入っているもの：

- **5本柱** と **18の動作** の基本フレーム
- **赤操作ハードストップ**：送信・削除・本番反映・お金・機密など、戻せない操作の手前で必ず止まる決まり
- **簡易組閣チェック**：人と AI 分身の担当の漏れ・重なり・権限の広すぎを点検する入口の手順

完全版（Pro）には、4つのモード（組閣・分身工房・振り返り・伴走と9マス目標設計）、組閣・スキル最適化の5原則、判断・編集と組閣運用の行動原則、話者判定の安全設計、Claude Code 用の分身テンプレートと自己監査チェックリストが含まれます。完全版は、この入口版とは別の版として提供します。

### 使い方

1. このリポジトリの `SKILL.md` を、使う AI ツールのスキル置き場に置く（置き場所はツールごとに異なる）。
2. `SKILL.md` の「使う前の設定」にある差し込み口を、自分の環境に合わせて決める。鍵や個人の連絡先は設定に書かない。
3. 「組閣して」または「体制を点検して」と話しかけ、対象のプロジェクトを伝える。

### 含めないもの

個人の情報、連絡先、鍵や認証情報、手元の環境に固有の置き場所、個人の声の特徴データ、実際の案件名や関係者の名前は、このリポジトリに含めません。

---

## English

### What this edition is

The public edition in this repository is **Amss Lite**, the free entry edition of Amss. It keeps the basic ideas of Amss in a form you can try at no cost.

Amss Lite includes:

- The basic frame of the **five pillars** and the **18 actions**.
- A **hard stop before irreversible actions**: the assistant stops before sending, deleting, changing production, spending money, or exposing confidential information, until the human explicitly approves.
- A **simple formation check**: an entry-level review of gaps, overlaps, and overly broad permissions across people and AI agents.

The complete edition (Pro) adds the four modes (formation, agent workshop, retrospective, and coaching with 9-Grid goal design), the five principles for organizing and refining skills, the principles for judgment, editing, and team operation, the safety design for telling speakers apart, and Claude Code agent templates with a self-audit checklist. Pro is offered separately from this entry edition.

### Getting started

1. Place `SKILL.md` in the skill directory of the AI tool you use.
2. Fill the placeholders under "使う前の設定" for your own environment. Do not put secrets or personal contact details in settings.
3. Ask the assistant to form a team ("組閣して") or to review a team ("体制を点検して"), and describe the project.

### What is not included

Personal information, contact details, credentials, machine-specific private paths, personal voice-feature data, and names of real projects or collaborators are not part of this repository.

---

## 考案者 / Author

- **考案者：藤井康裕（株式会社フカラボ） / Yasuhiro Fujii (FukaLabo)**
- Amss の考え方、5本柱、18の動作、組閣の型は、藤井康裕が考案しました。
- Amss, including its five pillars, 18 actions, and formation method, was conceived by Yasuhiro Fujii (FukaLabo).

## License

FukaLabo Restricted License 1.0. Copyright (c) 2026 Yasuhiro Fujii / FukaLabo.

個人・非商用での利用と、自分だけで使うための改変はできます。商用利用、改変版の再配布、製品やサービスへの組み込みには、書面による事前の許諾が必要です。
Personal and noncommercial use, and modification for your own use, are allowed. Commercial use, redistribution of modified versions, and embedding in products or services require prior written permission.

以前 MIT License で公開した v2.6.16 を受け取った方の、そのコピーに対する MIT の権利は変わりません。
Copies of v2.6.16 received under the MIT License remain under the MIT License.

See [LICENSE](LICENSE).
