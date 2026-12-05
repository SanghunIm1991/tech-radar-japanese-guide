# Coding harness for general-purpose agents（コーディングエージェントの実行基盤を汎用のエージェントに使う）

> 非公式の解説です（Thoughtworks とは関係がありません）。Claude Code（AI）が作成しました。状態が「公開承認済み」の解説は人が公開を承認していますが、内容の正確さを人が個別に確かめてはいません。「下書き」の解説は承認前の作成中のものです。詳しくは [README](../../README.md) を参照してください。

| 項目 | 内容 |
|---|---|
| 版 | Technology Radar Vol.35（2026年11月） |
| 象限 | Techniques（開発や運用の進め方・手法） |
| リング | Trial（新規か移動かは Radar のページに明記なし） |
| 状態 | 下書き |
| 図解ページ | [図と動きで見る図解ページ](coding-harness-for-general-purpose-agents-intro.html)（この解説の内容を図と動きで見せるページ。サイトで表示。GitHub のリポジトリではソースが表示されます） |

## 1. 一言でいうと

**名前の手がかり**: Coding〈コードを書くこと〉＋ harness〈馬具・装着具〉＋ for general-purpose〈汎用の用途向けの〉＋ agents〈代わりに動くもの〉

Coding harness for general-purpose agents は、コード以外の仕事（調べもの、データの整理、業務の手続きなど）をする **AI エージェント**を作るときに、ゼロから組み立てるのではなく、Claude Code や Codex のような**コーディングエージェントの実行基盤（ハーネス）**を部品として使う手法です。

ハーネスとは、LLM（大規模言語モデル）を「考える→ツールを使う→結果を見る」の繰り返しで動かすための周りの仕組み一式です。会話の状態の管理、ツールの実行、権限の確認、長い会話の扱いなどを含みます。たとえるなら、車を作るのにエンジンから設計するのではなく、実績のある車台（シャシー）を買ってきて、上に載せる荷台だけを自分の用途に合わせて作るようなものです（筆者の見立て）。

## 2. 解決する課題（なぜ生まれたか）

AI エージェントを自分で作る場合、LLM を呼ぶ部分は簡単でも、その周りに必要なものが多くあります。主なものは次の3つです。

1. **繰り返しの処理とツール**: LLM がツールを選び、実行し、結果を読んで次を決める繰り返しと、ファイルやコマンドを扱うツールを用意する
2. **長い仕事の扱い**: 会話が長くなって LLM が一度に読める量を超えそうになったときの扱いと、途中で止まった仕事を続きから始める仕組み
3. **危ない操作の前の確認**: ファイルの書き換えやコマンドの実行を、どこまで自動で許し、どこで人に確かめるか

これらを毎回作り、試し、直すのは手間がかかります（筆者の見立て）。

一方、コーディングエージェントでは、まさにこうした仕組みが、日々の開発の中で使われてきました（筆者の見立て）。そして、その実行基盤をプログラムから呼べる形で公開するものが出ています（第3節）。Anthropic は、Claude Code のエージェントを、自分の Python や TypeScript のアプリに組み込める、と説明しています（[Claude Agent SDK: Overview](https://code.claude.com/docs/en/agent-sdk/overview)）。

## 3. 仕組みの概要

コーディングエージェントの実行基盤を、自分のプログラムから呼び出します。第2節の課題には、次のように答えます。

- **課題: 繰り返しの処理とツールを用意する手間** → 基盤の持つものをそのまま使う。Claude Agent SDK では、Claude がツールを呼び、結果を受け取り、仕事が終わるまで繰り返します。ファイルの読み書き（Read・Edit・Write）、コマンドの実行（Bash）、Web の検索などの組み込みのツールがあり、独自のツールや **MCP**（外部のツールをつなぐ共通の約束事）のサーバーも足せます（[Agent loop](https://code.claude.com/docs/en/agent-sdk/agent-loop)）。Codex のハーネスは、エージェントの繰り返しの処理とツールのやりとりを扱います（[Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform)）。Pi は、エージェントの繰り返しの処理を部品に含み、SDK では使うツールの組を指定でき、ツールの実行はイベントとして受け取れます（[Pi: README](https://github.com/earendil-works/pi)、[Pi: SDK](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md)）
- **課題: 長い仕事の扱い** → 基盤が会話を管理する。Claude Agent SDK は、会話が上限に近づくと自動で**圧縮**（compaction。古いやりとりを要約して縮める処理）し、**セッション**（一続きの会話の記録）をディスクに自動で保存して、続きからの再開や分岐ができます（[Agent loop](https://code.claude.com/docs/en/agent-sdk/agent-loop)、[Sessions](https://code.claude.com/docs/en/agent-sdk/sessions)）。Pi の SDK も、セッションを既定で保存し、圧縮の状態を持ちます（[Pi: SDK](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md)）。Codex の SDK は、仕事の開始や再開ができます（[OpenAI: Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform)）
- **課題: 危ない操作の前の確認** → 基盤の権限の仕組みに、自分の規則を乗せる。Claude Agent SDK では、フック、拒否の規則、確認の規則、権限のモード、許可の規則、最後にアプリが用意する確認の関数（`canUseTool`）の順に、ツールを使ってよいかを判断します。`default` モードでは、前の段で許可も拒否もされず確認が要る呼び出しは、この関数に回ります。このモードでは、確認が要る呼び出しは、フック・許可の規則・この関数などのどれかで承認されないかぎり、拒否されます（[Permissions](https://code.claude.com/docs/en/agent-sdk/permissions)）。Codex のハーネスは、設定した**サンドボックス**（動ける範囲を閉じ込める仕組み）と承認の方針を強制します（[Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform)）。ただし、この答えは基盤によって違います。Pi は、ファイル・プロセス・ネットワーク・認証情報への操作を制限する組み込みの権限の仕組みを持たず、コンテナなどの外側の囲いと組み合わせる方法を案内しています（[Pi: README](https://github.com/earendil-works/pi)）

**主な提供の形**は次のとおりです。

- **Claude Agent SDK**（Anthropic）: Python と TypeScript のライブラリで、Claude Code の本体（バイナリ）を同梱しています。プロジェクトの `.claude/` フォルダからスキルや指示（メモリ）を読み込むのも Claude Code と同じです（[Overview](https://code.claude.com/docs/en/agent-sdk/overview)、[Agent loop](https://code.claude.com/docs/en/agent-sdk/agent-loop)）
- **Codex SDK と app-server**（OpenAI）: SDK はプログラムから Codex の仕事を始め、再開し、途中の出力を受け取るものです。app-server は、製品に組み込むための窓口で、アプリから会話を保ち、承認の求めに答えられます。画面なしで範囲を区切った仕事を流す `codex exec` もあります（[Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform)）
- **OpenCode の SDK**: `@opencode/sdk` は、OpenCode をアプリの中で直接動かすライブラリで、HTTP の受け口を開きません。セッションの作成、指示の送信、イベントの購読などができます（[OpenCode: SDK](https://opencode.ai/docs/sdk/)）
- **Pi の SDK**: Pi を Node.js や Bun のプロセスに組み込み、セッション・ツール・モデルに TypeScript から触れられるようにします。会話を分岐させることもできます（[Pi: SDK](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md)）

**使い方の流れ（例）**

1. 自分のアプリから SDK でセッションを作り、仕事の指示を送る
2. エージェントは、与えたツール（ファイル、コマンド、MCP でつないだ社内のシステムなど）を使いながら作業を進める
3. 承認の仕組みがある基盤では、確認が要る操作の前にアプリ側で承認の求めを受け、人に確かめるか、規則で許可・拒否する（組み込みの仕組みが無い基盤では、確認の仕組みは拡張などで用意し、触れる範囲は外側の囲いで限る。筆者の見立て）
4. 結果やイベントを受け取り、画面に出したり次の処理に回したりする

OpenAI は、配送の運用のアプリの見本（架空のデータ）で、ダッシュボードの横に Codex を組み込み、アプリが持つ MCP のツールを使わせ、配送の予約を取り直す前には人の承認を求める例を示しています（[Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform)）。

## 4. アーキテクチャ上の位置づけとトレードオフ

**位置づけ**: エージェントの「実行の層」を、自分で作る（エージェントの枠組みのライブラリで繰り返しの処理を組む）か、既存のコーディングエージェントから借りるか、という選択です。後者を選ぶと、アプリのコードは「何をさせるか」（指示・ツール・権限）に集中できます（筆者の見立て）。

**得られるもの**

- **実行基盤を作らずに済む**: 会話の状態、ツールの実行、サンドボックスと承認などを、自分で作らずに済む（Codex の場合。[Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform)）
- **開発の資産をそのまま使える**: Claude Agent SDK は、Claude Code と同じくプロジェクトのスキルや指示を読み込める（[Overview](https://code.claude.com/docs/en/agent-sdk/overview)）。開発で育てた設定を、そのまま業務のエージェントに持ち込める（筆者の見立て）

**代わりに失うもの・注意点**

- **細かい制御**: 繰り返しの処理の中身は基盤の側が決めるので、自作するより自由が利かない（筆者の見立て）
- **コード向けの前提**: 中身はコーディング用に作られているので、組み込みの指示やツールが業務に合うか確かめ、要らないツールは外す（筆者の見立て）
- **安全の仕組みの差**: サンドボックスや承認の仕組みの有無・作りは、基盤ごとに違う。Pi は組み込みの権限の仕組みを持たない（[Pi: README](https://github.com/earendil-works/pi)）。Radar は、Pi が安全の歯止めを意図して拡張に任せている、と述べています（[Radar のページ](https://www.thoughtworks.com/en-us/radar/techniques/coding-harness-for-general-purpose-agents)）
- **機能の差**: Pi は、サブエージェントや計画モード（plan mode）のような機能を標準では省いている（パッケージなどで足せる）（[Pi: README](https://github.com/earendil-works/pi)）
- **費用**: 繰り返しの処理と長い組み込みの指示で、トークン（LLM が文章を数える単位で、料金の基準）が増えやすい（筆者の見立て）
- **利用条件**: Claude Agent SDK で作ったエージェントを他者に提供する場合、事前の承認が無い限り、その製品で claude.ai のログインや利用枠を提供することは認められておらず、Quickstart に示された API キーの認証方法を使います。製品の中で「Claude Code」という呼び方をすることも認められていません（[Overview](https://code.claude.com/docs/en/agent-sdk/overview)）

同様の注意点（制御との引き換え、組み込みの指示やツールの見直し、トークンの費用）は、Radar も挙げています（[Radar のページ](https://www.thoughtworks.com/en-us/radar/techniques/coding-harness-for-general-purpose-agents)。第7節）。

## 5. 採用を判断するときの観点

- **仕事の性質**: ファイルを読み書きし、コマンドや外部のツールを何度も使う、手順の長い仕事ほど向く。1回の質問と答えで済む仕事なら、LLM の API を直接呼ぶほうが簡単（筆者の見立て）
- **制御の必要度**: 処理の流れを細かく決めたい、決まった手順を必ず踏ませたい場合は、エージェントの枠組みで自作するほうが合うことがある（筆者の見立て）
- **安全**: サンドボックス、承認の方針、ツールの許可・拒否の規則を、使う基盤で確かめる（第3節・第4節）。承認する人がいない無人の実行では、先に許可と拒否の規則を決める。Claude Agent SDK には、そのための `dontAsk` というモードがある（[Permissions](https://code.claude.com/docs/en/agent-sdk/permissions)）
- **依存先**: 選んだ基盤の SDK に依存し、基盤によっては LLM の提供元も限られる（筆者の見立て）。OpenCode のように、複数の提供元の LLM を選べる基盤もある（[OpenCode の解説](../tools/opencode.md)）
- **費用の測り方**: 実際の仕事でトークンの量を測り、組み込みの指示の大きさも含めて見積もる（筆者の見立て）

## 6. 関連技術・代替技術

Radar のこの項目のページの「関連の項目」の欄には、次の1つが載っています。第3節の4つの SDK の名前は、欄ではなく今回の版の説明文の中に出ます。

- **Agent Skills**（Techniques の Trial。欄の日付は2026年4月）: 手順書をフォルダにまとめる形式です。今回の版の説明文は、ハーネスがスキルをそのまま使い回す点に触れています（[Radar のページ](https://www.thoughtworks.com/en-us/radar/techniques/coding-harness-for-general-purpose-agents)）

そのほかの関連技術・代替技術:

- **エージェントの枠組みで自作する**: 繰り返しの処理を自分で組む、従来の作り方。この手法の代替（筆者の見立て）
- **MCP**: 社内のシステムをエージェントのツールとしてつなぐ共通の約束事（[Model Context Protocol](https://modelcontextprotocol.io/)）
- **Agent sandboxing**: エージェントの動ける範囲を閉じ込める手法（[解説](agent-sandboxing.md)）

### 実現するための道具の例

次は、この手法で部品として使える実行基盤の例です。推奨でも網羅でもなく、2026-12-05 時点のものです。Radar の同じ版に載っている OpenAI Codex・OpenCode・Pi は、このリポジトリに解説があります（[OpenAI Codex](../tools/openai-codex.md)、[OpenCode](../tools/opencode.md)、[Pi](../tools/pi.md)）。

| 名前 | 提供の形 | 何をするか |
|---|---|---|
| [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) | 商用（利用は Anthropic の商用利用規約に従う。一部の部品は別のライセンス） | Claude Code のエージェントを Python・TypeScript のアプリに組み込む |
| [Codex SDK と app-server](https://github.com/openai/codex) | OSS（Apache-2.0。Codex のリポジトリ） | Codex のハーネスをプログラムや製品から呼ぶ |
| [OpenCode](https://github.com/anomalyco/opencode) | OSS（MIT） | OpenCode を SDK でアプリに組み込む |
| [Pi](https://github.com/earendil-works/pi) | OSS（MIT） | Pi を Node.js・Bun のアプリに組み込む |
| [Copilot SDK](https://github.com/microsoft/copilot-sdk) | OSS（MIT）の SDK。利用には GitHub Copilot の契約（利用量の限られた無料枠あり）か、自分の API キー（BYOK）が要る | Copilot CLI と同じエンジンを、Python・TypeScript・Go などのアプリに組み込む。名称は GitHub から Microsoft に移行中 |

## 7. Radar での扱い

- Vol.35（2026年11月）: **Trial**（新規か移動かは Radar のページに明記なし）
- 過去の版: Radar のページの推移には、今回の版だけが載っています
- Thoughtworks の評価の要旨: 自作の自由度をいくらか手放して、実績のある土台を借りる方法と見ており、注意点として、基盤ごとに安全の仕組みが違うこと（Pi は拡張に任せている）、組み込みの指示やツールがコードを書く方向に寄りがちなので用途に合わせて見直すこと、トークンの費用を挙げています
- Radar のページ: https://www.thoughtworks.com/en-us/radar/techniques/coding-harness-for-general-purpose-agents

## 8. 深掘りするときの一次情報

- [Claude Agent SDK: Overview](https://code.claude.com/docs/en/agent-sdk/overview)
- [Claude Agent SDK: Agent loop](https://code.claude.com/docs/en/agent-sdk/agent-loop)
- [Claude Agent SDK: Sessions](https://code.claude.com/docs/en/agent-sdk/sessions)
- [Claude Agent SDK: Permissions](https://code.claude.com/docs/en/agent-sdk/permissions)
- [OpenAI: Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform)
- [OpenCode: SDK](https://opencode.ai/docs/sdk/)
- [Pi: SDK](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md)
- [Pi: README](https://github.com/earendil-works/pi)

## 9. 確認日

- 内容の確認日: 2026-12-05
- Radar の評価の確認日: 2026-12-05

## 用語集

「元の語」は、英語の単語や略語の元の綴りと、その短い意味です。用語を覚える手がかりとして付けています。

| 用語 | 説明 |
|---|---|
| AI エージェント | 元の語: agent〈代わりに動くもの〉。指示を受けて、ツールを自分で使いながら作業を何段階も進める AI の仕組み |
| コーディングエージェント | 元の語: coding agent〈コードを書く＋代わりに動くもの〉。コードの読み書きやコマンドの実行を自分で行いながら、開発の作業を進める AI エージェント |
| ハーネス | 元の語: harness〈馬具・装着具〉。LLM をエージェントとして動かすための周りの仕組み一式。繰り返しの処理、ツールの実行、会話の状態、権限の確認などを含む |
| LLM（大規模言語モデル） | 元の語: Large Language Model の略〈大きな言語のモデル〉。大量の文章で学習し、文章を読んで続きを作り出す AI のモデル |
| SDK | 元の語: Software Development Kit の略〈ソフトウェア開発の道具一式〉。あるサービスや仕組みを、自分のプログラムから使うためのライブラリや道具のまとまり |
| セッション | 元の語: session〈ひと続きの時間・会期〉。エージェントとの一続きの会話。保存しておけば、あとで続きから再開できる |
| 圧縮（compaction） | 元の語: compaction〈押し固めること〉。長くなった会話の古いやりとりを要約して縮め、LLM が一度に読める量に収める処理 |
| サンドボックス | 元の語: sandbox〈砂場〉。プログラムが触れられるファイルや通信の範囲を閉じ込め、外に害が及ばないようにする仕組み |
| 承認の方針 | 元の語: approval policy〈承認の＋方針〉。どの操作を自動で許し、どの操作の前に人の確認を求めるかの決まり |
| フック | 元の語: hook〈鉤（かぎ）・引っ掛けるもの〉。エージェントの動作の特定の時点（ツールを使う前など）で、決めておいた処理を自動で実行する仕組み |
| サブエージェント | 元の語: sub-agent〈下の＋代わりに動くもの〉。親のエージェントから仕事を任される、役割を絞った補助のエージェント |
| MCP | 元の語: Model Context Protocol の略〈モデルに文脈を渡す＋約束事〉。AI のアプリと外部のツールやデータをつなぐための共通の約束事（プロトコル） |
| BYOK | 元の語: Bring Your Own Key の略〈自分の鍵を持ち込む〉。サービスの契約の代わりに、自分で用意した API キーで使う方式 |
| トークン | 元の語: token〈印・しるし〉。LLM が文章を数える単位。多くのサービスの料金はトークンの数で決まる |
