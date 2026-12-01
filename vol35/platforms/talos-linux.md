# Talos Linux（Kubernetes を動かすためだけの、書き換えられない最小限の Linux）

> 非公式の解説です（Thoughtworks とは関係がありません）。Claude Code（AI）が作成しました。状態が「公開承認済み」の解説は人が公開を承認していますが、内容の正確さを人が個別に確かめてはいません。「下書き」の解説は承認前の作成中のものです。詳しくは [README](../../README.md) を参照してください。

| 項目 | 内容 |
|---|---|
| 版 | Technology Radar Vol.35（2026年11月） |
| 象限 | Platforms（アプリケーションを載せて動かす基盤・サービス） |
| リング | Trial（新規か移動かは Radar のページに明記なし） |
| 状態 | 下書き |
| 図解ページ | [図と動きで見る図解ページ](talos-linux-intro.html)（この解説の内容を図と動きで見せるページ。サイトで表示。GitHub のリポジトリではソースが表示されます） |

## 1. 一言でいうと

**名前の手がかり**: Talos〈ギリシャ神話で、クレタ島を守った青銅の巨人の名。名前の由来は確かめていない〉＋ Linux（OS の名前）

Talos Linux は、**Kubernetes を動かすことだけに絞った Linux** のディストリビューション（OS としてまとめて配られる形）です。公式は、安全・イミュータブル（書き換えられない）・最小限の OS だとしています（[GitHub: siderolabs/talos](https://github.com/siderolabs/talos)）。SSH もシェルも無く、管理はすべて API を通して行います（[GitHub: siderolabs/talos](https://github.com/siderolabs/talos)、[設計の考え方](https://docs.siderolabs.com/talos/v1.14/learn-more/philosophy)）。パッケージも無く、設定できることはすべて1つの YAML の文書に書きます（[設計の考え方](https://docs.siderolabs.com/talos/v1.14/learn-more/philosophy)）。

開発元は Sidero Labs で、ライセンスは MPL-2.0 です（[GitHub: siderolabs/talos](https://github.com/siderolabs/talos)）。ほかのディストリビューションを土台にせず、OS の利用者側の部分（ユーザー空間）を主に Go で一から書いています（[設計の考え方](https://docs.siderolabs.com/talos/v1.14/learn-more/philosophy)）。

たとえるなら、ふつうの Linux が「工具箱つきの作業部屋」だとすると、Talos は「Kubernetes という機械が1台だけ置かれた、扉に鍵のかかった機械室」です。中に入って手でいじることはできず、外の操作盤（API）からだけ指示を出します（たとえは筆者の見立て）。

## 2. 解決する課題（なぜ生まれたか）

Kubernetes のノード（クラスタを構成する1台1台の機械）に汎用の Linux を使うと、SSH で入って手で設定を変える、パッケージを足す、といった操作が積み重なります。その結果、ノードごとに少しずつ設定がずれ（構成のずれ）、攻撃を受けうる入口も増えます（筆者の見立て）。

Talos は、そもそも手で入る手段を無くし、設定は1つの YAML の文書で宣言し、更新は OS のイメージを丸ごと入れ替える形にしています（[設計の考え方](https://docs.siderolabs.com/talos/v1.14/learn-more/philosophy)、[Talos の更新](https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/lifecycle-management/upgrading-talos)）。ノードは「直して使うもの」ではなく「同じ設定から作り直せるもの」になります（筆者の見立て）。

## 3. 仕組みの概要

### 3.1 書き換えられないルートファイルシステム

OS の本体は、読み取り専用の SquashFS（圧縮された読み取り専用のファイルシステム）で、メモリに載せて使います。主な書き込み領域は、起動のたびに作り直されるメモリ上の一時的な領域（`/system` など）と、ディスク上の `/var` です。ほかに、残す必要のある一部のフォルダ（`/etc/kubernetes` など）は、重ねる形のファイルシステム（overlayfs）で書き込めるようにしています（[アーキテクチャ](https://docs.siderolabs.com/talos/v1.14/learn-more/architecture)）。公式は、イメージの大きさを SquashFS で80MB未満としています（[設計の考え方](https://docs.siderolabs.com/talos/v1.14/learn-more/philosophy)）。

ディスクは役割ごとに分かれています（[アーキテクチャ](https://docs.siderolabs.com/talos/v1.14/learn-more/architecture)）。

| パーティション | 中身 |
|---|---|
| BOOT など | 起動に使う部分 |
| META | ノードのメタデータ |
| STATE | マシンの設定とノードの識別情報 |
| EPHEMERAL | `/var` として使う書き込み領域。kubelet・etcd・コンテナの実行環境のデータが置かれる |

### 3.2 systemd の代わりの machined

カーネルが最初に起動するのは、systemd ではなく `machined` という Talos 独自のプロセスです（[設計の考え方](https://docs.siderolabs.com/talos/v1.14/learn-more/philosophy)）。etcd や kubelet はこの machined がシステムのサービスとして管理し、Kubernetes のコントロールプレーンの部品（API サーバーなど）は、Talos が中で作る定義をもとに static Pod として動きます（[既定の堅牢化と CIS](https://docs.siderolabs.com/talos/v1.14/security/talos-default-hardening-and-cis-compliance)）。内部の部品どうしは、ローカルのソケットの上の gRPC で通信します（[アーキテクチャ](https://docs.siderolabs.com/talos/v1.14/learn-more/architecture)）。

### 3.3 API と talosctl での管理

管理の操作は、相互 TLS（双方が証明書で相手を確かめる暗号化通信）で守られた API を通して行い、手元からは `talosctl` というコマンドを使います（[GitHub: siderolabs/talos](https://github.com/siderolabs/talos)、[Talos の更新](https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/lifecycle-management/upgrading-talos)）。パスワードは無く、証明書は短い期限で自動的に入れ替わります（[設計の考え方](https://docs.siderolabs.com/talos/v1.14/learn-more/philosophy)）。

### 3.4 OS の更新は A/B の入れ替え

更新は、新しいインストーラーのイメージを指定して API を呼ぶだけです。ノードは自分の上の Pod を退避させてから新しいイメージで起動し直し、前の版のイメージも残します。新しい版で起動できなければ、前の版に戻ります（[Talos の更新](https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/lifecycle-management/upgrading-talos)）。

コントロールプレーンでは、etcd の過半数を失うような更新を拒み、1台ずつ更新します。OS を更新しても Kubernetes の版は変わらず、Kubernetes の更新は別に行います（[Talos の更新](https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/lifecycle-management/upgrading-talos)）。

### 3.5 足りない部品は Image Factory で足す

システムの拡張（ドライバーなど）やカーネルの引数を足したいときは、**Image Factory** に「どの拡張を入れるか」を書いた設計図（schematic）を渡し、それを含むイメージを作ってもらいます。ISO・ディスクのイメージ・インストーラーのイメージなどを作れ、Image Factory を自分たちで動かすこともできます（[Image Factory](https://docs.siderolabs.com/talos/v1.14/learn-more/image-factory)）。

### 3.6 第2節の課題への答え

- **手で入って設定を変える操作が積み重なり、ノードごとに設定がずれる（構成のずれ）**: SSH もシェルも無く、手で入る手段そのものがありません。設定は1つの YAML の文書に宣言します（[設計の考え方](https://docs.siderolabs.com/talos/v1.14/learn-more/philosophy)）。OS の本体は読み取り専用で（[アーキテクチャ](https://docs.siderolabs.com/talos/v1.14/learn-more/architecture)）、更新はイメージを丸ごと入れ替えます（[Talos の更新](https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/lifecycle-management/upgrading-talos)）。そのため、同じ文書とイメージから作ったノードは、同じ構成のまま保たれます（筆者の見立て）
- **攻撃を受けうる入口が増える**: SSH・シェル・パッケージが無く、管理の入口は相互 TLS で守られた API だけです。パスワードは無く、証明書は短い期限で自動的に入れ替わります（[設計の考え方](https://docs.siderolabs.com/talos/v1.14/learn-more/philosophy)、[GitHub: siderolabs/talos](https://github.com/siderolabs/talos)）。カーネルは KSPP の推奨に沿って設定されています（[既定の堅牢化と CIS](https://docs.siderolabs.com/talos/v1.14/security/talos-default-hardening-and-cis-compliance)）

## 4. アーキテクチャ上の位置づけとトレードオフ

**位置づけ**: Kubernetes のノードの OS の層です。クラウドの管理された Kubernetes では利用者がノードの OS を選ばないことが多く、Talos が効いてくるのは、自分でノードを持ってクラスタを組む場合です（筆者の見立て）。

**得られるもの**

- **攻撃の入口が少ない**: SSH・シェル・GNU の道具が無く、カーネルは KSPP（カーネルの自己防御の取り組み）の推奨に沿って設定されています（[設計の考え方](https://docs.siderolabs.com/talos/v1.14/learn-more/philosophy)、[既定の堅牢化と CIS](https://docs.siderolabs.com/talos/v1.14/security/talos-default-hardening-and-cis-compliance)）
- **構成がずれない**: 設定は宣言した文書だけで決まり、手での変更が入りません（[設計の考え方](https://docs.siderolabs.com/talos/v1.14/learn-more/philosophy)）
- **更新を戻せる**: A/B の入れ替えで、起動に失敗しても前の版に戻れます（[Talos の更新](https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/lifecycle-management/upgrading-talos)）

**代わりに失うもの・注意点**

- **調べものの作法が変わる**: 中に入って道具を使うことはできません。道具が要るときは、自分で用意したイメージの調査用のコンテナを特権つきで動かします（[talosctl debug](https://docs.siderolabs.com/talos/v1.14/troubleshooting/talosctl-debug)）。手に慣れた運用からの切り替えには学び直しが要ります（筆者の見立て）
- **設定の形式が動いている**: 1.14 では、これまでの設定の文書（v1alpha1）の一部の項目が非推奨になり、新しい種類の文書へ移り始めています（今は、まだ使えます。[Talos の更新](https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/lifecycle-management/upgrading-talos)）
- **版の追従**: 1.14 のコミュニティの支援は、次の小版の 1.15.0 が出るまでの予定です（対応表のほかの版も同じ形です）。Talos 1.14 が対応する Kubernetes は 1.33〜1.37 です（[対応表](https://docs.siderolabs.com/talos/v1.14/getting-started/support-matrix)）
- **一斉に再起動しない**: 公式は、全ノードを同時に更新しないよう注意しています。Rook/Ceph のような保存の仕組みは、何台もの再起動に耐えられないことがあるためです（[Talos の更新](https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/lifecycle-management/upgrading-talos)）

## 5. 採用を判断するときの観点

- **ノードを自分で持つか**: クラウドの管理された Kubernetes を使い、ノードの OS に触れないなら、得るものは小さいです。物理サーバーや自前の仮想基盤でクラスタを組むなら候補になります（筆者の見立て）
- **動かす場所**: amd64 と arm64 に対応し、主なクラウド、VMware や Proxmox などの仮想基盤、物理サーバー、Raspberry Pi などの小型のボードで動きます。公式が最も優先して自動で試験している（Tier 1）のは、物理サーバー・AWS・GCP です（[対応表](https://docs.siderolabs.com/talos/v1.14/getting-started/support-matrix)）
- **更新の体制**: 小版を飛ばさずに、各小版の最新の修正版を順にたどって上げるよう、公式は勧めています（[Talos の更新](https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/lifecycle-management/upgrading-talos)）。2026年12月1日の時点で "Latest" の印が付いた版は v1.14.7（2026-11-24）で、次の小版のプレリリース（v1.15.0-beta.1）も出ています（[リリース](https://github.com/siderolabs/talos/releases)）
- **費用**: Talos そのものは MPL-2.0 で無料です。開発元は、多数のクラスタの用意・更新・設定・バックアップをまとめて扱う **Omni**（[Omni](https://www.siderolabs.com/omni/)。10ノード・2人までの無料のプラン、50ノードまで1ノード月25ドルのプランなど）と、Omni・FIPS 140-3 に準拠したビルド・支援をまとめた有料の版（1コア年25ドルから）を売っています（[料金](https://www.siderolabs.com/pricing)）。価格は確認日の時点のものです
- **開発元への依存**: OS もその管理の道具も1社が中心に作っています。その開発元の Sidero Labs は、2026年に Yardi に買収されました（[Radar のページ](https://www.thoughtworks.com/en-us/radar/platforms/talos-linux)）。新しい持ち主の方針の変化を見ておく必要があります（筆者の見立て）

## 6. 関連技術・代替技術

- **イミュータブルサーバー（Immutable servers）**: 動いているサーバーに手を入れず、変えるときは新しく作り直して入れ替えるやり方です。Radar のこの項目のページで、関連の項目になっています（2013年5月の版の Tools で Adopt。[Radar のページ](https://www.thoughtworks.com/en-us/radar/platforms/talos-linux)）。Talos は、このやり方を OS の作りで守らせるものとみなせます（筆者の見立て）
- **Kubernetes**: Talos が動かす対象です。Radar のこの項目のページで、関連の項目になっています（2018年5月の版の Platforms で Adopt。[Radar のページ](https://www.thoughtworks.com/en-us/radar/platforms/talos-linux)）
- **AWS**: Talos が動く主なクラウドの1つで、公式が最も優先して試験する環境に入っています（[対応表](https://docs.siderolabs.com/talos/v1.14/getting-started/support-matrix)）。Radar のこの項目のページで、関連の項目になっています（2018年11月の版の Platforms で Trial。[Radar のページ](https://www.thoughtworks.com/en-us/radar/platforms/talos-linux)）
- **Bottlerocket**: コンテナを動かすことに特化した、Linux をもとにした OS です。サイトの著作権の表示は Amazon です（[Bottlerocket](https://bottlerocket.dev/)）。Radar のこの項目のページの本文で、似た取り組みとして挙がっています（[Radar のページ](https://www.thoughtworks.com/en-us/radar/platforms/talos-linux)）
- **Flatcar Container Linux**: コンテナを動かすための、自動で更新される最小限の Linux です（[Flatcar](https://www.flatcar.org/)）。Radar のこの項目のページの本文で、似た取り組みとして挙がっています（[Radar のページ](https://www.thoughtworks.com/en-us/radar/platforms/talos-linux)）
- **汎用の Linux と kubeadm など**: 手慣れた道具と自由がある代わりに、ノードの設定をそろえ続ける手間を自分で負います（筆者の見立て）

## 7. Radar での扱い

- Vol.35（2026年11月）: **Trial**（新規か移動かは Radar のページに明記なし）
- 過去の版: Radar のページの推移には、今回の版だけが載っています
- Thoughtworks の評価の要旨: 大規模な物理サーバーの群れで自前の Kubernetes を Talos で動かし、コントロールプレーンを楽に用意できた経験から、Trial としています。主に自分でノードを動かすチーム向けとし、開発元の Sidero Labs が2026年に Yardi に買収されたため、MPL-2.0 のままでも新しい持ち主の方向を見ておくよう注意しています
- Radar のページ: https://www.thoughtworks.com/en-us/radar/platforms/talos-linux

## 8. 深掘りするときの一次情報

- [GitHub: siderolabs/talos](https://github.com/siderolabs/talos) と [リリース](https://github.com/siderolabs/talos/releases)
- [Talos のドキュメント](https://docs.siderolabs.com/talos/) と [設計の考え方](https://docs.siderolabs.com/talos/v1.14/learn-more/philosophy)
- [アーキテクチャ](https://docs.siderolabs.com/talos/v1.14/learn-more/architecture) と [Talos の更新](https://docs.siderolabs.com/talos/v1.14/configure-your-talos-cluster/lifecycle-management/upgrading-talos)
- [既定の堅牢化と CIS](https://docs.siderolabs.com/talos/v1.14/security/talos-default-hardening-and-cis-compliance) と [対応表](https://docs.siderolabs.com/talos/v1.14/getting-started/support-matrix)

## 9. 確認日

- 内容の確認日: 2026-12-01（2026-11-12 に書き、2026-12-01 に名前の手がかり・課題ごとの答え・関連の項目・元の語を足し、最新の版・料金などを改めて、全体を点検し直した）
- Radar の評価の確認日: 2026-12-01

## 用語集

用語の説明の冒頭の「元の語」は、覚えるための手がかりとして、元の語（英単語の意味・略語の元の綴り・名前の元になった語）を短く示したものです。

| 用語 | 説明 |
|---|---|
| ディストリビューション | 元の語: distribution〈配ること・配布〉。Linux のカーネルに、道具や設定をまとめて、OS として配る形にしたもの |
| イミュータブル | 元の語: immutable〈変えられない。im〈否定〉＋ mutable〈変えられる〉〉。動かしている間に中身を書き換えない性質。変えたいときは丸ごと新しいものに入れ替える |
| ノード | 元の語: node〈結び目・節〉。Kubernetes のクラスタを構成する1台1台の機械（物理サーバーや仮想マシン） |
| コントロールプレーン | 元の語: control〈制御〉＋ plane〈面・層〉。Kubernetes のクラスタ全体を管理する部品の集まり（API サーバー・etcd など）と、それが動くノード |
| 構成のずれ | 元の語: configuration drift〈構成の漂流〉。同じはずの機械どうしで、手作業の変更などにより設定が少しずつ食い違っていくこと |
| YAML | 元の語: YAML Ain't Markup Language の略（YAML はマークアップ言語ではない）。字下げで入れ子を表す、人が読み書きしやすい設定の書式 |
| SquashFS | 元の語: squash〈押しつぶす〉＋ FS〈File System の略〉。圧縮された、読み取り専用のファイルシステム |
| systemd | 元の語: system〈仕組み〉を含む名前。多くの Linux で最初に起動し、ほかのサービスを起動・管理するプログラム |
| etcd | 元の語: Unix の設定のフォルダ /etc ＋ d〈distributed（分散した）〉。Kubernetes がクラスタの状態を保存する、分散型のキーと値のデータベース |
| kubelet | 元の語: kube〈Kubernetes の略〉。kubelet は、これを含む名前。各ノードで動き、割り当てられた Pod を実際に起動・監視する Kubernetes の部品 |
| static Pod | 元の語: static〈静的な・動かない〉＋ pod〈さや〉。Kubernetes の API を通さず、ノードの上の定義から kubelet が直接起動する Pod |
| gRPC | 元の語: RPC は Remote Procedure Call の略（離れた場所の手続きの呼び出し）。プログラムどうしが互いの関数を呼び出すための通信の仕組み |
| 相互 TLS | 元の語: mutual〈相互の〉＋ TLS〈Transport Layer Security の略（通信の層の安全）〉。通信の両側が証明書を出し合い、互いに相手を確かめたうえで暗号化する方式 |
| KSPP | 元の語: Kernel Self-Protection Project の略（カーネルの自己防御の取り組み）。Linux のカーネル自身を攻撃から守る設定や機能を進める取り組み |
| FIPS 140-3 | 元の語: FIPS は Federal Information Processing Standards の略（米国連邦の情報処理の標準）。米国政府が定める、暗号のモジュールの安全性の基準 |
