---
title: "AI-DLCとSpec Kitで同じTODOのMCPサーバを作ってみたメモ"
emoji: "📝"
type: "tech"
topics: ["aidlc", "speckit", "claudecode", "mcp", "仕様駆動開発"]
published: false
---

## はじめに

AWSの **AI-DLC**（[awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)）と、GitHubの **Spec Kit**（[github/spec-kit](https://github.com/github/spec-kit)）を、同じお題「TODOリストのMCPサーバ」で触ってみました。その記録と感想のメモです。

両者をきちんと比べた記事はすでにいくつもあります（末尾にまとめました）。この記事は比較や優劣を判断するものではありません。1回だけ、小さなお題で、条件も揃えずに試した記録です。数字は「こうだった」という事実として読んでください。

## やったこと

| 項目 | AI-DLC | Spec Kit |
|------|--------|----------|
| バージョン | aidlc-workflows v2.12.0 | specify CLI 1.5.0 |
| 実行した場所 | ローカルPCの Claude Code | Claude Code のクラウドの作業環境 |
| 進め方 | `/aidlc` で express スコープ | constitution → specify → clarify → plan → tasks → implement |

要件の答えは両方とも同じにしました。

- 機能は基本のみ（追加・一覧・完了/未完了の切り替え・編集・削除）
- 保存先は SQLite
- 言語は Python（公式 `mcp` SDK）
- 接続は stdio（Claude Desktop や Claude Code がローカルで起動する形）

Spec Kit は、クラウドの作業環境ではスラッシュコマンドとして呼べませんでした。そこで、各 `SKILL.md` の手順をエージェントに読ませて実行しています。

コードは [ougotti/aidlc-test](https://github.com/ougotti/aidlc-test) にあります。AI-DLC版は `src/todo_mcp`、Spec Kit版は `speckit/` です。

## 進め方の流れ

実際にたどった流れはこうでした。

```mermaid
flowchart LR
  subgraph A["AI-DLC（express）"]
    direction LR
    a0["初期化 3段階<br/>（自動）"] --> a1["要件分析<br/>質問4問"] --> g1{{"承認①"}} --> a2["コード生成"] --> g2{{"承認②"}} --> a3["ビルドとテスト"] --> g3{{"承認③"}} --> a4["運用系 3段階<br/>（条件により自動スキップ）"]
  end
  subgraph S["Spec Kit"]
    direction LR
    s1["/speckit-constitution"] --> s2["/speckit-specify"] --> s3["/speckit-clarify<br/>質問3問"] --> s4["/speckit-plan"] --> s5["/speckit-tasks"] --> s6["/speckit-implement"]
  end
```

**AI-DLC** は、最初に4問の質問に答えました。そのあとエンジンが段階を順に進め、要件分析・コード生成・ビルドとテストの3か所で止まって承認を求めてきました。運用系の3段階は「デプロイ先がない」という理由で、エンジンが自動でスキップしました。

**Spec Kit** は、自分でコマンドを順に実行しました。specify の時点で、不明点3つ（機能範囲・保存先・接続方式）に [NEEDS CLARIFICATION] という印が付きます。それに clarify で答えました。言語は、plan に技術方針として渡しています。承認ゲートのような仕組みはなく、コマンドの区切りで成果物を読んでから次に進みました。

できあがったMCPツールは、どちらも同じ6つ（add / list / complete / reopen / update / delete）でした。お題が小さく、要件の答えを揃えたので、当然といえば当然です。

## 残ったもの

| | AI-DLC | Spec Kit |
|---|---|---|
| 主な成果物 | 要件、トレーサビリティ、コード生成計画、テスト結果 | 憲章、仕様、計画、research、データモデル、ツール契約、quickstart、タスク（22件） |
| 判断の記録 | 監査ログ（今回は88件のイベント） | 成果物の Markdown と git の履歴 |

印象に残ったのは、AI-DLC の監査ログです。承認ゲートで何を選んだかが、選択肢と一緒に残ります。

```md
## Gate Approved
**Stage**: requirements-analysis
**User Input**: Approve
**Options**: ["Approve","Request Changes","Approve, and add User Stories next"]
```

ゲートでは「Approve」のほかに「Request Changes」も選べます。手順書には、あとから段階をやり直す方法（redo / jump / fresh）や、承認済みの入力が変わったら承認を取り消す設定（Guard Policy）も書かれていました。今回は全部 Approve で進めたので、これらは試していません。それでも「あとで判断を覆せて、その経緯が残る」作りになっているのは良いと感じました。

Spec Kit で判断を変えるときは、`spec.md` を直して plan 以降をやり直す流れになるようです。見直し用の `/speckit-analyze` などもありますが、これも今回は使っていません。

## 感想

### AI-DLC の express は思ったより軽かった

AI-DLC は重いという評判を聞いていました。今回の express スコープでは、質問は最初の4問だけ、承認は3回、監査ログ上の所要時間は約23分でした。

ただし express では、Guard Policy・センサー・学習の記録・要約確認・計画の承認が既定でオフになります（スコープ定義より）。今回触ったのは「軽くしたAI-DLC」で、本領はほとんど試せていないと思います。スコープで重さを切り替えられるのは面白い点なので、次はもう少し大きなお題で feature などのスコープを試してみたいです。

### 導入の手間は違った

Spec Kit は `uv tool install specify-cli` と `specify init` で準備が終わりました。AI-DLC は、インストーラで入れたあとにハーネスの設定とフックの承認が必要でした。AI-DLC は承認ゲートをフックで強制する作りなので、そのぶん手間が増えるのだと理解しています。

### 同じリポジトリに両方置くときは注意

比較のため、同じリポジトリの `speckit/` 配下に Spec Kit 版を置きました。このとき、`speckit/` で Claude Code を起動すると、親ディレクトリの `.claude/CLAUDE.md`（AI-DLC の指示）も読み込まれることに気づきました。実際に困ったわけではありませんが、二つの手順の指示が混ざりそうです。両方を試すなら、別のクローンか別のリポジトリに分けるほうが安心だと思います。

## おわりに

お題が小さかったこともあり、どちらでも同じものができました。違いが出たのは、進め方と、何が記録に残るかです。

- 手軽に仕様から実装まで流したいときは Spec Kit
- 判断の経緯を残したい、あとで覆す可能性があるときは AI-DLC

今のところ、こう使い分けるのがよさそうだと感じています。とはいえ1回試しただけの感想なので、規模を変えてまた試してみます。

## 参考：既存の比較記事

きちんとした比較は、こちらの記事が参考になります。

- [Kiroベース・Spec Kit・AI-DLC の開発手法を実践し比較してみた（Qiita）](https://qiita.com/yucca1/items/b4c8fdc10b4c04d609e1)
- [AI-DLC と Spec Kit を比較した時のメモ（Zenn）](https://zenn.dev/91works/articles/11f4316ea9d701)
- [仕様駆動開発ツール対決！AI-DLCワークフロー vs Spec Kitを使い比べてみた（サーバーワークス）](https://blog.serverworks.co.jp/ai-dlc-vs-spec-kit-comparison)
- [仕様駆動開発ツールを比較する — Spec Kit / AI-DLC / Kiro / OpenSpec（サーバーワークス）](https://blog.serverworks.co.jp/spec-driven-development-tools-comparison)
- [Spec Kit vs AWS AI-DLC（Jackie Chen, 英語）](https://jackiechen.blog/2026/09/02/spec-kit-vs-aws-ai-dlc/)
- [AI-DLC vs Spec-Driven Development（Felipe Fontoura, 英語）](https://felipefontoura.com/articles/ai-dlc-vs-spec-driven-development/)
- [Spec-driven development: Spec Kit, AI-DLC and the discipline（Mayur Patil, 英語）](https://mayurpatil.ai/writing/specification-driven-development/)
