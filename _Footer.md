# 概要
GitHub Actions を題材に、ソフトウェア開発の CI/CD 導入を解説している。
どちらかというとハウツーものだが、ノウハウについてもある程度学べる。そして説明が非常にわかりやすい。

ある程度読んでいくと、この著者は主張->理由->補足のスタイルで文章を書くタイプの人だとわかる。


> コードを一行も変えていなくても、ソフトウェアは壊れます。なぜかといえば、ソフトウェアを取り巻く周辺環境が変化するためです

Kindle 版の P270より

## サンプルコード
[GitHub - tmknom/example-github-cicd: 『GitHub CI/CD実践ガイド』サンプルコード](https://github.com/tmknom/example-github-cicd)

----

# はじめに
GItHub の CI/CD の中核技術が GitHub Actions

## 対象読者
Git と GitHub の知識(Pull Request の利用経験)はあるソフトウェアエンジニア

- GitHub で Pull Request くらいしか使っていない
- CI/CD を自分で設計したことがない
- GitHub Actions を雰囲気で運用している

# 第1章 ソフトウェア開発と GitHub

## 1.1 ソフトウェア開発
ソフトウェアエンジニアの仕事：ソフトウェアを通してユーザーに価値を届けること

その中心的な活動としてプログラミングが位置付けられる。

### 仕事を完遂するための2つの活動
1. コードをソフトウェアへ変換し、正しく動作することを検証
2. ソフトウェアをユーザーが使える状態にする

### ソフトウェア開発が抱える特性
1. 複雑性と変化：予期せぬ振る舞いをしうる
2. 品質と期待値：正しく動き、使いやすいことが期待される。期待に応えられないソフトウェアはあっさり見捨てられる
3. 不可避な試行錯誤：何度も繰り返すからソフトウェア開発は継続的(Continuous)にならざるを得ない

## 1.2 CI/CD

### ソフトウェア開発サイクル
計画->開発->ビルド->テスト->リリース->運用

CI/CDはビルドからリリースまでを自動化

### 継続的インテグレーション(Continuous Integration)
変更したコードをコードベースへ取り込み、正しく動作することを検証する

### 継続的デリバリー(Continuous Delivery)
ソフトウェアごとに作業が違い、手順が複雑でヒューマンエラーが発生しやすく、しかも頻度の高いリリース作業を自動化する

### CI/CD の目的
> ソフトウェア開発の持続可能性を高め、長期に渡る価値提供を実現する

これはソフトウェアエンジニアリング全体の目的と考えてOK

### バージョン管理システム
- CI/CDの前提
- 現代は Git を使うのが一般的で、この本でも Git を想定

### GitHub
- Git をサポートするコードのリモート保管ホスティング機能
- 複数人でのバージョン管理を可能とする

#### アカウント
1. 個人
2. Organization(企業・団体)
3. Enterprise(複数の Organization、Enterpriseプランへの加入が必要)

#### 料金プラン
- GitHub Free：大半の個人アカウントはこれ、機能の制限がある
- GitHub Pro：個人向けの有料プラン
- GitHub Team：Organization アカウント向け有料プラン、企業はこれを使うことが多い
- GitHub Enterprise：Enterprise アカウントが使えるほか、SSOなどの高度機能も利用でき、ホスティング先をクラウドやオンプレで選択可能に

#### リポジトリ
コードの管理単位、複数人が共同開発する場所を提供

- public: インターネットに公開される
- private: 限られた人だけがアクセスできる。Organization 配下の private repo は Organization 所属のユーザーだけがアクセス可能、これを使うなら有料プランを検討
- internal: Enterprise アカウント内の複数 Organization で共有可能

## 1.4 環境構築
GitHub CLI の説明

# 第2章 GitHub Actions の基礎概念

## 2.1 GitHub Actions をはじめよう
GitHub Actions は汎用的なワークフローエンジン、以下のようなタスクを自動化できる

- PRが作成されたら build と test を実行
- release タグが作成されたらコンテナーイメージを deploy
- issue が作成されたらランダムにメンバーをアサイン

### ワークフローファイル

#### 規約
- 拡張子は .yml か .yaml
- ファイルは .github/workflows 直下に配置：構造化ができない
- 配置先フォルダーと拡張子以外は任意の名前を使用可能

## GitHub Actions の構成要素
- push などのイベントをきっかけにワークフローが起動
- ワークフローは指定したランナーで1つ以上のジョブを実行
- ジョブは複数のステップで構成
- 各ステップで具体的な処理を実行

### ワークフロー
- 1つの YAML にワークフローは1つ
- 指定したイベントで起動しジョブを実行
- 名前は name キーで指定(省略可能)、命名規則を決めておくとよい

### イベント
- ワークフロー実行の起点
- on キーで指定(例：on: [push, pull])

### ジョブ
- ワークフローの実行単位
- job キー配下へ記述
- 複数定義可能、IDで区別

### ランナー
- ジョブの実行環境
- runs-on キーで指定(例：runs-on: ubuntu-latest)

### ステップ
- ワークフローの処理の最小単位
- 複数定義可能
- 上から記述順に逐次実行
- 任意のシェルコマンドかアクションで実装

#### シェルコマンド例

```yaml
- run: |
    git log -1
    tree -a .
```

#### アクション例

```yaml
- uses: actions/checkout@v4
  with:
    ref: main
```

よくある処理を自分で実装しなくていい

## 2.3 GitHub Actions の実行

### 実行時エラー
- コマンドの終了ステータス(Termination status)を見て成功(0)・失敗(0以外)を判定
- Unix 系OSでは「$?」に直前の実行コマンドの終了ステータスが入っている

## 2.5 ワークフローの起動方法

### 図2.9 GitHub Actions がサポートしている GitHub イベントの一覧

- branch_protection_rule 
- check_run 
- check_suite 
- create 
- delete 
- deployment 
- deployment_status 
- discussion 
- discussion_comment 
- fork 
- gollum 
- issue_comment 
- issues 
- label 
- merge_group 
- milestone 
- page_build 
- project 
- project_card 
- project_column 
- public 
- pull_request 
- pull_request_comment 
- pull_request_review 
- pull_request_review_comment 
- pull_request_target 
- push 
- registry_package 
- release 
- repository_dispatch 
- schedule 
- status 
- watch 
- workflow_call 
- workflow_dispatch 
- workflow_run

### 手動実行
on に workflow_dispatch を指定することで手動実行を可能にする。パラメーターも input で指定可能

```
on:
  workflow_dispatch:
```

- type: データ型(boolean/number/string/choice/environment) 
- default: 入力パラメータ省略時のデフォルト値 
- required:入力パラメータの指定は必須か(trueなら必須) 
- description:入力パラメータの概要

入力パラメーターは ${{ inputs.greeting }}の形式で参照可能(GitHub Actions の独自記法)

#### choice 型
- 列挙型
- 取りうる値を options で指定可能

```
type: choice
options:
  - apple
  - orange
  - pear

### 定期実行
- on に schedule を指定すると定期実行が可能
- 起動タイミングは cron 形式で記述
- タイムゾーンは UTC
- 分単位での指定が可能だが、時間ぴったりには動かない。厳格な時間指定を必要とする作業には不向き

```yaml
name: scheduled-workflow
on:
  schedule:
    - cron: '*/15 * * * *' # 15分ごとに実行
```

## 2.7 ジョブの実行環境
GitHub Actions のランナーは2種類に大別可能

1. GitHub-Hosted Runner: GitHub の用意する環境
2. Self-Hosted Runner: 自分で用意した実行環境

### サポートOS
latest は常に最新バージョン、というわけではないので公式ドキュメントを確認する

Linux(Ubuntu), Windows, macOS など

### 表2.2 インストール済みソフトウェア(一部) 
[GitHub - actions/runner-images: GitHub Actions runner images](https://github.com/actions/runner-images) で確認可能


| 種別 | インストール済みソフトウェアの例
|:---|:---
| Language and Runtime | Node.js Java Python Go Ruby.NET・Rustなど
| Package Management | npm Maven pip RubyGems NuGet Helmなど
| Tools | jq OpenSSL Docker Kubectl GitHub CLI・AWS CLIなど
| Browsers and Drivers | Selenium server Google Chrome Microsoft Edgeなど

バージョン更新は自動なので非互換の変更が入ってビルドが動かなくなる危険性もある。
それが困る場合は自分でインストールするジョブを書く。

### エフェメラル
- 毎回クリーンな環境でジョブを実行し、終わったら破棄される特性
- ジョブの一貫性を大幅に高める
- 生成されたデータも一緒に破棄されるので、参照する場合は明示的に実装する

## 2.8 アクション
GitHub Actions で再利用可能なコンポーネント

### 探し方
GitHub Marketplace が便利

[Marketplace Tools to improve your workflow  GitHub](https://github.com/marketplace)

## 2.9 GitHub Actions の課金モデル
- public リポジトリーは無料で使える
- private リポジトリーは使用時間とストレージ使用量に応じた従量課金モデル
- 月ごとの無料枠を超過すると請求
- 支払い設定をしていない場合は実行ができなくなる

### 使用時間
- 実際の時間にランナーごとの乗数をかけて算出する。ランナーによって異なる
- Ubuntu が1で最も小さく、Windows が2、macOS が10
- コストを抑えたいなら可能な限り Ubuntu を使う

### ストレージ使用量
- アーティファクトを利用すると増加
- よほど大きなファイルを扱わない限り無料枠を超える可能性は低い

# 第3章 ワークフロー構文の基礎

## コンテキスト(Contexts)
- 実行時の情報やジョブの実行結果などを保持するオブジェクト
- 値を取り出すには `${{ github.actor }}` のように記述

### 図3.1 コンテキストの一覧
- github
- env
- vars
- job
- jobs
- steps
- runner
- secrets
- strategy
- matrix
- needs
- inputs


### github コンテキスト
ワークフロー実行時の情報やトリガーになったイベントの情報を保持

#### 図3.2 github コンテキストのプロパティ一覧 

- github.action 
- github.action_path 
- github.action_ref 
- github.action_repository 
- github.action_status 
- github.actor 
- github.actor_id 
- github.api_url 
- github.base_ref 
- github.env 
- github.event : トリガーになったイベント(これだけオブジェクト型)
- github.event_name 
- github.event_path 
- github.graphql_url 
- github.head_ref : Pull Request のソースブランチ
- github.job 
- github.path 
- github.ref 
- github.ref_name 
- github.ref_protected 
- github.ref_type 
- github.repository : リポジトリー名
- github.repository_id 
- github.repository_owner : リポジトリーのオーナー名
- github.repository_owner_id 
- github.repositoryUrl 
- github.retention_days 
- github.run_id : ワークフローの実行ID
- github.run_number 
- github.run_attempt 
- github.secret_source 
- github.server_url 
- github.sha 
- github.token 
- github.triggering_actor 
- github.workflow 
- github.workflow_ref 
- github.workflow_sha 
- github.workspace : ステップのワーキングディレクトリー

### runner コンテキスト

#### 表3.2 runner コンテキストのプロパティー一覧

| プロパティー | 概要
|:---|:---
| runner.name | 名前
| runner.os | OS
| runner.arch | CPUアーキテクチャー(X86/X64/ARM/ARM64)
| runner.temp | 一時フォルダーのパス
| runner.tool_cache | インストール済みツールのフォルダーパス
| runner.debug | デバッグログ(第5章)が有効な場合のみ1

## 3.2 環境変数
env キーで定義

```
env:
  BRANCH: main
```

### 環境変数のオーバーライド
- スコープの短い方が優先
- オーバーライドするとコードが読みづらくなるので多用は控える


### 図3.3 デフォルト環境変数の一覧 
GitHub Actions から提供されている。

- CI 
- GITHUB_ACTION 
- GITHUB_ACTION_PATH 
- GITHUB_ACTION_REPOSITORY 
- GITHUB_ACTIONS 
- GITHUB_ACTOR 
- GITHUB_ACTOR_ID 
- GITHUB_API_URL 
- GITHUB_BASE_REF 
- GITHUB_ENV 
- GITHUB_EVENT_NAME 
- GITHUB_EVENT_PATH 
- GITHUB_GRAPHQL_URL 
- GITHUB_HEAD_REF 
- GITHUB_JOB 
- GITHUB_OUTPUT 
- GITHUB_PATH 
- GITHUB_REF 
- GITHUB_REF_NAME 
- GITHUB_REF_PROTECTED 
- GITHUB_REF_TYPE 
- GITHUB_REPOSITORY 
- GITHUB_REPOSITORY_ID 
- GITHUB_REPOSITORY_OWNER 
- GITHUB_REPOSITORY_OWNER_ID 
- GITHUB_RETENTION_DAYS 
- GITHUB_RUN_ATTEMPT 
- GITHUB_RUN_ID 
- GITHUB_RUN_NUMBER 
- GITHUB_SERVER_URL 
- GITHUB_SHA 
- GITHUB_STEP_SUMMARY 
- GITHUB_TRIGGERING_ACTOR 
- GITHUB_WORKFLOW 
- GITHUB_WORKFLOW_REF 
- GITHUB_WORKFLOW_SHA 
- GITHUB_WORKSPACE 
- RUNNER_ARCH 
- RUNNER DEBUG 
- RUNNER_NAME 
- RUNNER_OS 
- RUNNER_TEMP 
- RUNNER_TOOL_CACHE

### 中間環境変数
- コンテクストをシェルコマンドに直接埋め込むのはアンチパターン、特殊文字が含まれるとシェルの実行に悪影響も
- 環境変数に値を入れ、 "" でその環境変数を囲って使う

```yaml
env:
  ACTOR: ${{github.actor}}
steps:
  - run: echo "${ACTOR}"
```

## 3.3 Variables
- 複数のワークフローで同じ値を使いたくなるケースで使える
- ${{ vars.USERNAME }} の形で参照できる

## 3.4 Secrets
パスワードやキーなど機密情報を扱う。

- Secrets に登録した値は暗号化され GitHub 内で安全に管理される
- Secrets はログ出力時に自動でマスク
- 登録後に値が確認できなくなる
- ${{ secrets.CREDENTIAL }} の形で参照できる
- ログマスクは完全一致のアルゴリズム、あまり当てにしない。まずログ出力しないよう気を付ける

## 3.5 式
`${{<expression>}}` のような記法

### リテラル(Literals)
表3.3 リテラル

| データタイプ | リテラル値
|:---|:---
| null | null
| boolean | true/false
| number | JSONがサポートする数値(整数/浮動小数点)
| string | 任意の文字列

### 演算子
式で利用できる

表3.4 演算子

| 種類 | 演算子
|:---|:---
| 論理演算 | !/&&/||
| 比較演算 | ==/!=/>=/<=/>/<
| グルーピング | ( )
| インデックス | [ ]
| プロパティーデリファレンス | .

異なる型で比較したら勝手に値が変換される。true と数値を比較したら true は1に解釈される

### オブジェクトフィルター
- コンテキスト参照の特殊記法
- 配列やオブジェクトから指定したプロパティーのみ抜き出して配列を生成
- `${{ github.event.*.html_url }}`: * でオブジェクトフィルターを定義

## 3.6 関数
表3.5 関数

| 種類 | 関数
|:---|:---
| 文字列比較 | contains()/startsWith()/endsWith()
| 文字列生成 | format()/join()
| JSON操作 | toJSON()/fromJSON()
| ハッシュ生成 | hashFiles()

### contains
文字列だけでなく配列も比較可能

### fromJSON
用途が特殊(第14章参照)

### hashFiles()
SHA-256 でハッシュ値を生成

## 3.7 条件分岐

### ステータスチェック関数
if キーとセットで使用する特別な関数、これを使うと失敗時のみ実行できる処理を実装できる。

1. success(): 手前の処理が成功したら true
2. failure(): 手前の処理が失敗したら true
3. cancelled()：手前の処理がキャンセルされたら true
4. always(): 常に true

### ワークフロー実行のスキップ
最初のジョブへ条件分岐を定義すると、特定の条件でワークフロー実行をスキップできる。
許可しないユーザーからのワークフロー実行を阻止できたりする。

```yaml
jobs:
  skip-or-run:
    if ${{ github.actor == 'octocat' }} # octocat 以外は実行をスキップ
```

## 3.8 ネーミング
> 適切な命名はプログラミングにおいて、基本にして奥義です。

### ワークフロー実行名
run-name キーを使ってワークフローの実行名を指定できる。ログを探しやすくするのに有用

## 3.9 ステップ間のデータ共有
ステップ間で値を受け渡したい場合には工夫が必要

### GITHUB_OUTPUT 環境変数
GitHub Actions が管理する特殊なファイルパスが格納されている

#### 受け渡し

```yaml
steps:
  - id: source # ステップID
    run: echo "result=Hello" >> "${GITHUB_OUTPUT}"
  - env: RESULT: ${{ steps.source.outputs.result }}
    run: echo "${RESULT}"
```

#### 受け取り

```yaml
${{ steps.<step-id>.outputs.<key> }}
```

上記のケースでは `${{ steps.source.outputs.result }}` で参照可能

### GITHUB_ENV 環境変数
グローバル変数のように使える。

```yaml
steps:
  - run: echo "RESULT=hello" >> "${GITHUB_ENV}"
  - run: echo "${RESULT}" # 書き込んだステップIDなしで、キーだけで参照可能
```

ワークフローが大きくなるとバグの温床になりやすいので、使用は控えめに

## 3.10 GitHub API の実行
Pull Request へのコメントやラベル付与などを curl を通して実行可能

### GITHUB_TOKEN シークレット
- GitHub API を実行するために GitHub Actions が提供するクレデンシャル
- ワークフロー開始時に自動生成され、終了時に自動破棄される。漏洩しても影響が限定的
- `${{ secrets.GITHUB_TOKEN }}` か `${{ github.token }} `で参照可能、どっちかに統一した方が〇

### パーミッション
- GITHUB_TOKEN の権限を制御
- ジョブレベルとワークフローレベルで定義可能
- read/write/none が指定可能
- ワークフロー実行リポジトリー以外のアクセスは不許可

#### 例：Pull Request の書き込みとソースコードの読み込みを許可するパーミッション

```yaml
permissions:
  pull-request: write
  contents: read
```

#### 図3.12 パーミッションのスコープ一覧
- actions
- attestations
- checks
- contents
- deployments
- discussions
- id-token
- issues
- packages
- pages
- pull-requests
- repository-projects
- security-events
- statuses

#### 一括指定
まとめての設定も可能だが、非常手段とした方が良い

```
permissions: read-all
```

```
permissions: write-all
```

### contents スコープ
- ソースコードのアクセスに必要
- 明示的に定義しない場合はソースコードの読み込みが暗黙的に許可
- 明治的に記述した場合は暗黙的な挙動が無効化される(記述した場合は明示的に読み取り権限を与える必要あり)

#### ソースコードの読み込み権限を無効化する例

```yaml
permissions:
  pull-requests: write
    # contents: read
```

#### COLUMN ソースコードの読み込み権限とリポジトリの種類
- private repo ではソースコードが参照不可に
- public repo では参照可能

## 3.11 スターターワークフロー
GitHub が提供するリファレンス実装のコレクション

# 第4章 継続的インテグレーションの実践

## 4.3 イベントのフィルタリング

### フィルター
paths のような指定でワークフローの起動を制御

```yaml
on:
  pull_request:
    paths: ['src/**']
```

#### 表4.1 フィルターの種類

| フィルター名 | ワークフローの起動条件
|:---|:---
| paths | 指定したファイルパスのみ
| paths-ignore | 指定したファイルパス以外
| branches | 指定したブランチのみ
| branches-ignore | 指定したブランチ以外
| tags | 指定したタグのみ
| tags-ignore | 指定したタグ以外

#### 注意
- 通常のフィルターとignore フィルターは同時使用できない： Glob を使う
- paths 系とそれ以外のフィルターを同時使用したら AND 条件になる

### Glob

#### 表4.2 サポートされている Glob

| 特殊文字 | 挙動
|:---|:---
| * | /を除くゼロ字以上の文字列にマッチ
| ** | /を含むゼロ字以上の文字列にマッチ
| ? | 直前に指定した文字に対し、ゼロ字か1字にマッチ
| + | 直前に指定した文字に対し、1字以上にマッチ
| [] | 指定した文字範囲のみ含まれる文字列にマッチ
| ! | 手前でマッチしたパターンを、!以降の定義で否定

### アクティビティタイプ
- イベントの種類に応じた制御を可能にする
- 省略したら全部指定したと解釈
- pull_request だけ、省略した場合は `types: [opened, synchronize, reopened]` を指定したのと同じに

#### 例：Issue 作成時と編集時のみワークフローを起動

```yaml
on:
  issues:
    types: [opened, edited]
```

## 4.4 セットアップアクション
- 使用するソフトウェアを明示的にインストールするアクション
- GitHub Actions ではデフォルトでインストールされているバージョンは使わない。実行環境とバージョンが異なることが多いから
- キャッシュを無効化できる。これによりダウンロード時間を削減して高速化可能

### Java
`actions/setup-java@v4` を使う

```yaml
- uses: actions/setup-java@v4
  with:
    distribution: remurin # 必須
    java-version: '21'
    cache: gradle
```

### バージョンファイル
リポジトリー内のファイルを使ってバージョンを指定可能

```:yaml
- uses: actions/setup-go@v5
  with:
    go-version-gile: go-version
```

.go-version

```
1.22
```

## 4.5 静的解析
- バグを誘発しやすいコードや可読性を損なうコードを警告
- コンパイラー等の実行を伴わないので一般的に動作は高速
- ソースコードを解析する特性上、基本的にプログラミング言語固有

## 4.6 タイムアウト
- timeout-minutes キーで分単位のタイムアウトを設定可能
- ジョブかステップで設定できる
- 常に設定すべき（GitHub Actions のデフォルトが360分と非常に長いため）

```yaml
jobs:
  step:
    runs-on: ubuntu-latest
    timeout-minutes: 1
    steps:
      - run: sleep 120
```

## 4.7 シェル
起動シェルはステップごとに変更可能

```yaml
shell: bash
```

### 表4.4 サポートされているシェル

| 指定できるシェル | ランナー
|:---|:---
| bash | Ubuntu/macOS/Windows
| python | Ubuntu/macOS/Windows
| pwsh | Ubuntu/macOS/Windows
| sh | Ubuntu/macOS
| cmd | Windows
| powershell | Windows

### bash の起動オプション

- 省略時： bash -e {0}
- 記述時： bash --noprofile --nor -eo pipefail {0}

特に pipefail が重要、明示的に指定する

### デフォルトシェル
全ステップでまとめて指定するには以下の通り

```yaml
defaults:
  run:
    shell: bash
```

## 4.8 Concurrency
ワークフローが同時実行されると問題な場合は Concurrency グループを定義

```yaml
concurrency: <name>
```

値が同じワークフローは同一グループとなり、多重起動が抑制される

```yaml
name: Concurrency
on: push
concurrency: ${{ github.workflow }}
```

### 自動キャンセル
古いワークフローは実行をキャンセル

```yaml
concurrency:
  group: <group_name>
  cancel-in-progress: true
```

## 4.9 継続的インテグレーションの黄金律
1. クリーンに保つ：Pull Request をマージするのはすべてのステータスチェックが成功した時だけ
2. 高速に実行する：5分から10分以内が理想、10分以上かかるならチューニングする
3. ノイズを減らす：ノイズはシグナルも無視させる

## 4.10 自動テストの運用プラクティス
1. ユニットテストを中心にする
2. たまに落ちるテストをリトライでごまかさない
3. リファクタリングで壊れるテストを根絶する
4. スローテストの実行タイミングをずらす：Pull Request の際はスローテストを切り離すことを検討
5. テスト実行時の挙動を制御する：部分実行、並列実行、シャッフル実行、カテゴリー実行(スローテストの切り離しなど)
6. チームでテスト設計を学ぶ

### テストピラミッド
- OK: ユニット 80%、インテグレーション 15%、E2E 5%
- OK: ユニット 60%、インテグレーション 30%、E2E 10%

### フレーキーテスト(Flaky tests)
- 非決定性が原因：並行処理、時刻依存、ネットワーク遅延などがもたらす
- 放置されやすいのが問題：リトライでごまかすため。リトライでの成功が偽りの勝利
- 数が1%超になるとテスト全体が信頼されなくなる

**テストを成功させること自体はテストの目的ではない**

### フラジャイルテスト(Fragile tests)
- リファクタリングで壊れるテスト
- 振る舞いではなく実装の詳細をテスト(ホワイトボックステスト)すると壊れやすくなる

## 4.11 静的解析の運用プラクティス
1. 不要な警告は無視せず抑止する：無視される警告はノイズだから抑止する(理由は書き残しておくこと)
2. 新規の警告を増やさない：なるべく最初から入れてゼロを保ちたいところ、無理なら途中で入れた時点よりは増やさない
3. 警告理由を理解する

# 第5章 運用しやすいワークフローの設計

## 5.1 ワークフロー設計の道具箱

1. デベロッパーエクスペリエンス：ロギング/レポーティング/チャット通知
2. ジョブ管理：複数ジョブの実行制御/マトリックス/Environments
3. データ管理：キャッシュ/アーティファクト

## 5.2 ロギング

### デバッグログ
- ステップデバッグログ： Secrets か Variables に "ACTIONS_STEP_DEBUG: true" を登録すると有効化
- ランナー診断ログ： Secrets か Variables に "ACTIONS_RUNNER_DEBUG: true" を登録すると有効化、ダウンロードしないと読めない

### ワークフローコマンド
echo 経由でランナーに特殊な操作を指示

```yaml
::debug: <message>
```

### bash のトレーシングオプション
`set -x` コマンドで有効化

```yaml
name: BashTracing
on: push
jobs:
  log:
    runs-on: ubuntu-latest
    steps:
      - run: |
        set -x
        date
        hostname
```

### ログのグループ化
ログ流量が多いと、目的の情報を探すのは大変なので意味のある単位にまとめる

```
::group::<group-name>
::endgroup::
```

### ログの手動マスク
任意の値にマスクをかける。

```
::add-mask::<secret-value>
```

## 5.3 レポーティング
- ジョブのページに任意のメッセージを出力できる
- エラーメッセージや警告メッセージの確認に使える

```
::error::<message>
::warning::<message>
::notice::<message>
```

```yaml
steps:
  - run: echo "::error::This build contains an error"
```

### ジョブサマリー
Markdown (GFM) 形式でリッチテキストを表示

```yaml
steps:
  - run: echo "# Title" >> "${GITHUB_STEP_SUMMARY}"
```

## 5.4 チャット通知
チャットサービスによって異なる。

## 5.5 複数ジョブの実行制御
- GitHub Actions では単純に複数のジョブを定義するだけで並列実行される
- 逐次実行は needs キーを使って配列でジョブIDを指定する

```yaml
needs: [job1, job2]
```

### ジョブ間のデータ共有

```yaml
jobs:
  before:
    runs-on: ubuntu-latest
    steps:
      - id: generate
        run: echo "result=Hello" >> "${GITHUB_OUTPUT}"
    outputs:
      result: ${{ steps.generate.outputs.result }}
  after:
    runs-on: ubuntu-latest
    needs: [ before ]
    steps:
      - env:
        RESULT: ${{ needs.before.outputs.result }}
      run: echo "${RESULT}"
```

### ジョブのデータ出力
- 受け渡し側ジョブが値を outputs キーに指定
- ほとんどの場合はステップで生成した値をセット

#### 典型的な構造
1. ステップに id キーを設定
2. ステップ内で GITHUB_OUTPUT 環境変数へ値を書き出し
3. 出力値をジョブの outputs キーへ steps コンテキスト経由でセット

## 5.6 マトリックス
- 1つのジョブ定義で複数のジョブを実行
- 「同じジョブを複数OSで動かす」ようなケースで使う

```yaml
strategy:
  matrix:
    os: [ ubuntu-latest, windows-latest, macos-latest ]
```

### 多次元マトリックス
複数定義すると多次元になる

```yaml
strategy:
  matrix:
    os: [ ubuntu-latest, windows-latest, macos-latest ]
    version: [18, 20]

# ...

  steps:
    - uses: actions/setup-node@v4
      with:
        node-version: ${{ matrix.version }}
```

### マトリックスジョブと使用時間
- 分単位で切り上げ(1秒でも実行したら1分扱い)
- 切り上げはジョブ単位
- 1秒で完了するジョブを100個起動したら使用時間は100分と計上される

## 5.7 Environment
環境ごとに異なるデータを管理できる。ただし無料プランでは public repository のみ使える。

- Environment variables
- Environment secrets

## COLUMN Variables と Secrets は3種類ある
どれも登録先が異なるだけで参照方法は同じ、同名の値がある場合はスコープが短いものを優先(Environment が最優先)

1. Organization
2. Repository
3. Environment

## 5.8 キャッシュ
セットアップアクションで十分なら別に何もしなくていい。
任意のファイルをキャッシュしたい場合はキャッシュアクションを使う。

### キャッシュキーの設計
- プラットフォーム(OS)ごとに異なるキャッシュを利用： `key: example-${{ runner.os}}-${{ runner.arch }}`
- 依存関係を更新したときだけキャッシュも変更

### キャッシュの削除
- 7日以上アクセスされていないキャッシュは自動削除
- キャッシュの合計サイズはリポジトリーごとに10GBまで

## 5.9 アーティファクト
- ワークフローで生成したファイルのこと
- GitHub が管理するストレージに一時的に保存可能
- actions/upload-artifact アクションを使う
- retention-days で日数を指定(デフォルト90日、無制限にはできない)
- private repo の場合は短くすることで課金を節約可能

# 第6章 アクションによるモジュール化

## 6.1 アクションの分類

1. Composite Action
2. JavaScript Action
3. Docker Container Action

## 6.2 Composite Action
- メタデータファイル(action.yaml)が必要
- 入出力インターフェイス、メインロジック、エントリーポイントなどを記述
- メタデータファイルは任意のディレクトリへ配置可能、ワークフローファイルの近くがおすすめ

### コード 6.1 ダンプアクション 

```
name: Dump 
description: | 
  環境変数と github コンテキストをログへ出力します。
  「ワークフローのデバッグに便利です。
inputs: 
  enable-context 
    default: 'true 
    required: false 
    description: コンテキストをログ出力するか 
outputs: 
  dumped-date: 
    value: ${{ steps.current.outputs.date }} 
    description: ダンプ日時 
runs: 
  using: composite 
  steps: 
    - run: printenv | sort 
      shell: bash 
    - run: echo "$(CONTEXT}" 
      if: ${{ inputs.enable-context == 'true' }} 
      env
        CONTEXT: $({ toJSON(github))) 
      shell: bash 
    - id: current 
      run: echo "date=$(date)" >> "${GITHUB_OUTPUT}"
      shell: bash
```

### ローカルアクションの呼び出しで守るルール
- 呼び出す前にソースコードをチェックアウト
- uses キーには ./ で始まるパスを指定

## 6.3 メタデータ構文
アクションの入力パラメーターは inputs キーに map で指定

```yaml
inputs:
  enable-context:
    default: 'true'
    required: false
```

出力の場合はこちら

```yaml
outputs:
  dumped-date:
    value: ${{ steps.current.outputs.date }}
```

```yaml
runs:
  using: composite // ここで指定
  steps
//...
```

### JavaScript Action
using キーにランタイムバージョンを指定


```yaml
runs:
  using: node20
  main: main.js
```

### Docker Container Action
using キーに「docker」と指定

```yaml
runs:
  using: docker
  image: Dockerfile # 使用するコンテナーイメージ

```

## 6.4 メタデータ構文とワークフロー構文の違い
- メタデータ構文ではシェル指定を省略不可（省略するとアクションが起動しない）
- メタデータ構文ではデフォルトシェルの指定も不可（すべてのステップで指定が必要）
- メタデータ構文では permission を定義できず、アクションの呼出し側のワークフローで定義する

## 6.5 アクションの設計プラクティス

### 認知負荷の低減
> 実装者にとってアクションの挙動は自明です。そのため「コードを読めば分かる」 とつい考えてしまいます。
> しかしこの考え方はアンチパターンです。利用者はアクションを使いたいだけで、コードを読みたいわけではありません。
> そこで重要なのが「名前」です。優れた名前は認知負荷を下げ、利用者の仕事を楽にします。

ジョシュアツリーの法則

### GITHUB_ACTION_PATH 環境変数とスクリプトの切り出し
step の実装が長くなってきたら別ファイルに切り出すとメンテナンスしやすくなる。

切り出したスクリプトを実行する際は GITHUB_ACTION_PATH 環境変数を使う。action.yaml と同じフォルダーに置いた `sibling.sh` を使う場合は以下の通り

```yaml
steps:
  - run: "${GITHUB_ACTION_PATH}/sibling.sh"
  shell: bash
```

## COLUMN アクションと Node.js のバージョン
Runner にインストールされた Node.js が更新されるとアクションの利用者も影響を受ける。
Node.js の変更に合わせて Action もメジャーバージョンを上げることが多いため

# 第7章 クリーンなリポジトリの維持

## 7.1 コードレビュー
GitHub のデフォルト設定ではコードレビューなしでマージ可能

## 7.2 ブランチの保護
ブランチプロテクションルールを使う。

- Require a pull request before merging: マージ前の Pull Request 作成を必須にする
- Require approvals: 承認を必須とする。Pull Request 作成者は承認者にはなれないので、事実上コードレビューを必須とする
- Dismiss stale pull request approvals when new commits are pushed: 承認後に新しい commit が push されたら approvals を取り消す
- Require status checks to pass before merging: すべてのステータスチェック成功時のみマージ可能
- Do not allow bypassing the above settings: リポジトリーの管理者にもルールを強制

## 7.3 オーナーシップの維持
オーナーシップは簡単に失われ、リカバリーが極度に難しくなる。そのため、オーナーシップを失わないようにする。

### コードオーナー
- ファイルやフォルダーのオーナーを明示的に指定
- 対象コードへの Pull Request が自動的にコードオーナーへ通知
- CODEOWNERS ファイルに記述して .github か root か docs に配置する。特に拘りがないなら `.github` がお勧め

#### リポジトリー全体のコードオーナーを設定

```
* @octcat
```

## 7.4 クレデンシャルの混入防止
クレデンシャルはバージョン管理してはいけない。

### シークレットスキャン
- commit や Issue 等からクレデンシャルを発見したらメールでアラート
- GitHub 上のリポジトリーページから Settings > Code security and analysis > Secret scanning を Enable
- 検出は事後的

### Push protection
コードが push されるタイミングでクレデンシャルが入っていたら、その push を拒否

### クレデンシャルを検出したら速やかにローテーションする
ローテーション：現在のクレデンシャルを無効化または削除し、新しいクレデンシャルを生成

- 必ず無効化＆作り直しをして不正利用を最小限に防ぐ
- 一度でも public で公開したクレデンシャルは即座に奪われる

## 7.5 ドキュメンテーション
- 書き方については『エンジニアのためのドキュメントライティング』を参照
- 大事なことは「読者のことを考える」

### README.md

#### public repo で OSS を提供する場合はソフトウェア利用者向けの情報をメインに

- 概要：なにができて、どのような存在意義があるか
- セットアップ：必須要件やソフトウェアのインストール方法
- 使い方：オーソドックスなユースケースでの利用方法
- 参考情報：LICENSE や CONTRIBUTING 、リリースノートなどへのリンク

#### private repo で社内の開発メンバーが主要な読者なら Onboarding 情報を手厚くする
- 全体設計：システム構成、主要コンポーネントの図と説明
- 環境構築：実装を開始するための手順
- 開発方法：コンパイルやテストの実行方法、ローカル環境の立ち上げ方法
- リリース：リリースプロセスやリリース後の確認手順
- 相談窓口：リポジトリー全体のコードオーナーやトラブル発生時の連絡先

### LICENSE
権利を強く主張しないなら MIT License や Apache License 2.0 などを選ぶ人が多い。大雑把にいうと「責任は取らないが利用は自由」

GitHub で公開しているコードは権利を放棄しているわけではない

### GitHub の Community health files

- CONTRIBUTING.md: Issue や Pull Request の出し方、コーディング規約など
- CODE_OF_CONDUCT.md: 行動規範を記述
- SECURITY.md: 脆弱性の報告方法を記述……脆弱性を発見した場合はいきなり公表せず、責任者にクローズドに連絡することを第一とする

# 第8章 Dependabot による依存関係バージョンアップ

## 8.1 依存関係
- ソフトウェアは何もしなければ壊れる。ソフトウェアを取り巻く周辺環境が変化するため
- ソフトウェアを安定させる唯一の方法は変更し続けること

## 8.2 Dependabot
依存の管理をサポートする機能を提供

- Dependabot version updates: 最新バージョンへの自動アップデート
- Dependabot security updates: 脆弱性を含むバージョンの自動アップデート
- Dependabot alerts: 脆弱性が含まれるバージョンのアラート通知

### Dependabot version updates
1. 新しいバージョンを定期的に確認
2. 検知したらバージョン更新の Pull Request を作成

#### 表8.1 Dependabot がサポートする主要な言語とパッケージマネージャー

| 言語 | パッケージマネージャー
|:---|:---
| JavaScript | npm/yarn/pnpm
| Python | pip/poetry/pip-compile/pipenv
| Java | Maven/Gradle
| Ruby | Bundler
| Go | Go_modules
| .NET | NuGet
| PHP | Composer
| Rust | Cargo

#### 設定ファイル
.github/dependabot.yml に以下のように書く。

```yaml
version: 2 # 設定ファイルの書式バージョン
updates:
  - package-ecosystem: github-actions
    directry: /
    schedule:
      interval: daily # daily, weekly, monthly が指定可能
```

##### package-ecosystem に指定可能な識別子

- bundler
- cargo
- composer
- devcontainers
- docker
- elm
- github-actions
- gitsubmodule
- gomod
- gradle
- maven
- mix
- npm
- nuget
- pip
- pub
- swift
- terraform

#### Dependabot コマンド
Pull Request 上で "@dependabot <command>" という形式でコメントすると Dependabot を操作可能

- @dependabot merge: ステータスチェックがすべて成功ならマージ
- @dependabot close: Pull Request をクローズ
- @dependabot merge: Pull Request を再作成

覚えなくても Pull Request 概要の下部にある "Dependabot commands and options をクリックすればヘルプを参照可能"

## 8.3 GitHub Actions による自動マージ
ブランチプロテクションルールと自動マージは相性が悪い。

### コード 8.4 自動マージワークフロー

```yaml
name: Auto merge
on: pull_request
jobs:
  merge:
    if: ${{ github.actor == 'dependabot[bot]' }}
    runs-on: ubuntu-;atest
    permissions:
      contents: write
      pull-requests: write
    env:
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    steps:
      - uses: actions/checkout@v4
      - run: gh pr merge "${GITHUB_HEAD_REF}" --merge --auto
```

### Dependabot のフィルタリング
実行者のチェックを追加する。

```
if: ${{ github.actor == 'dependabot[bot]' }}
```

GitHub Actions でマージをするには contents と pull-requests 両方のスコープの write 権限が必要

### マージ方式

1. --merge: merge commit を作成
2. --rebase: rebase してからマージ
3. --squash: すべての commit を単一 commit にまとめてマージ

### Auto フラグ
全ワークフローの実行完了を待つには、 gh pr merge に --auto を追加する

## 8.6 自動マージ戦略

### パッチバージョンの変更は自動マージ

```yaml
if: ${{ steps.meta.outputs.update-type == 'version-update:semver-patch' }}
```

### 開発環境向けの変更は自動マージ

```yaml
if: >-
  ${{ steps.meta.outputs.dependency-type == 'direct:development' && steps.meta.outputs.update-type != 'version-update:semver-major' }}
```

'direct:development' をサポートしているのは npm, Maven, pip など一部に限られる

### GitHub Actions 向けの変更は自動マージ

```yaml
if: >-
  ${{ steps.meta.outputs.package-ecosystem == 'github_actions' && steps.meta.outputs.update-type != 'version-update:semver-major' }}
```

# 第9章 GitHub Releases によるリリース自動化

## 9.2 バージョニング
- ソフトウェアの一意性を区別するために使う
- 連番や日付などを含めて、順序性を持たせることが多い

### セマンティックバージョニング(Semantic versioning)
1.2.3 のようなバージョン付け

1. メジャーバージョン：後方互換性のない大きな変更
2. マイナーバージョン：後方互換性がある機能追加や改善
3. パッチバージョン：後方互換性があり、機能追加のない修正

信頼性は高くない。後方互換性の扱いがソフトウェア提供者の考え方やスキルに依存するため

### Git タグ
git tag で作成して push すればいい。

```
$ git tag v1.2.3
$ git push origin v1.2.3
```

## 9.3 アナウンス

### リリースノート
前のバージョンからの変更内容や、後方互換の有無を書く。

#### よくあるカテゴリー
- 破壊的な変更(Breaking Changes)：後方互換を損なうもの
- 新機能の追加(New Features)
- 既存機能の改善(Enhancement)：新機能と機能改善の差は主観による
- 不具合修正(Bug Fixes)

### Changelog
- 主にソフトウェアの変更内容を記載
- テキストファイルに記述し、コードと一緒にバージョン管理する

## 9.4 GitHub Releases
単純にファイルがダウンロードできればいいケース(例：コマンドラインツールの配布)で使える

### GitHub CLI でリリースノートを作成

```
$ gh release create v0.1.0 --title "v0.1.0" --notes "Any note text"
```

- --title: リリースノートのタイトル
- --notes: Markdown で記述したリリースノートの中身

### GitHub CLI で Assets をアップロード

```
$ gh release upload v0.1.0 path/to/file.txt
```

create の最後にファイルパスを指定することでリリース作成と同時に Assets をアップロードできる。

```
$ gh release create v0.1.0 --title "v0.1.0" --notes "Any note text" path/to/file.txt
```

## 9.5 リリースノートの自動作成
- リリースノートの内容は Pull Request に基づいて決定
- デフォルトは全 Pull Request のタイトルを記載

### リリースノート設定ファイル
.github/release.yml に記載する。

#### カテゴリー設定

```yaml
changelog:
  categories: #リリースノートのカテゴリ設定
    - title: Enhancement #リリースノートへ 「Enhancement」 というカテゴリを作成する 
    labels:
      - enhancement # 「Enhancement」 へ掲載するプルリクエストのラベルを指定する 
    - title: Bug Fixes 
      labels: # プルリクエストのラベルは複数定義できる 
        - bug
        - fixes 
```

#### 除外設定

```yaml
changelog: 
  categories 
    - title: Enhancement 
      labels: 
        - enhancement #リリースノートの除外設定 
  exclude: 
    labels: # 除外するラベル 
      - dependencies 
    authors: #除外するプルリクエスト作成者 
      - dependabot
```

ドキュメント作成の文脈で、完全な自動化は幻想

## 9.6 リリースの自動化

```yaml
name: Release 
on: 
  push: 
    tags: 
      - 'v[0-9]+[0-9]+.[0-9]+' # v1.2.3 のような Git タグがブッシュされたら起動 
jobs 
  release: 
    runs-on: ubuntu-latest 
    env:
      VERSION: ${{ github.ref_name}} # v1.2.3のような値を Gitタグから取得 
    permissions: 
      contents: write #リリースノートの作成に必要なパーミッション 
    steps. 
      - uses: actions/checkout@v4 
      - uses: actions/setup-go@v5 
        with: 
          go-version: '1.22'
      - run: | #リリース対象アプリケーションのビルド
        go build -Idflags "-X main.version=$(VERSION)" -o "${RUNNER_TEMP}/example" go example/main.go 
      - run: | #リリースノートの作成とアセットのアップロード 
        gh release create "${VERSION}" --title "${VERSION}" --generate-notes 
        gh release upload "${VERSION}" "${RUNNER_TEMP}/example" 
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

RUNNER_TEMP はデフォルトの環境変数、一時フォルダーのパスを参照できる

# 第10章 GitHub Packages によるパッケージ管理

## 10.2 GitHub Packages

### 表10.1 GitHub Packages がサポートしているパッケージレジストリー

| パッケージレジストリー | 言語 | パッケージエコシステム
|:---|:---|:---
| npm Registry | JavaScript | npm
| Apache Maven Registry | Java | Maven
| Gradle Registry | Java | Gradle
| RubyGems Registry | Ruby | RubyGems
| NuGet Registry | .NET | NuGet
| Container Registry | なし | Docker

### 課金モデル
- Public repo は無料
- Private repo はストレージ使用量とデータ転送量に応じた従量課金(無料枠あり)

## 10.3 Container Registry
Docker コンテナーイメージを管理するレジストリー

### GitHub CLI のクレデンシャル
GitHub Packages へのアクセスがデフォルトでは拒否される。以下の権限追加が必要

```
$ gh auth refresh --scopes write:packages
```

### Container Registry へのログイン

```
$ gh auth token | docker login ghcr.io -u ${GHCR_USER} --password-stdin
```

### Container Registry へ push

```
$ docker push ghcr.io/${GHCR_USER}/example:latest
```

## 10.4 GitHub Packages の管理
- パッケージとリポジトリーは論理的に独立したリソースで、アクセス制御も別々にやる
- デフォルトではパッケージ作成者以外はアクセスできない

### 設定変更
Package settings から変更

- Manage Actions access: GitHub Actions へのアクセス許可
- Manage Codespaces access: GitHub Codespaces へのアクセス許可
- Manage access: 個人アカウントまたは Team へのアクセス許可

#### 表10.2 パッケージの Permission

| Permission | 許可される操作
|:---|:---
| Read | パッケージのダウンロード・メタデータの読み込み
| Write | Read | とパッケージのアップロード、メタデータの書き込み
| Admin | Write | とパッケージの管理・削除、アクセス権付与

### Granular Permission
リポジトリーと切り離したアクセス制御

### パッケージの可視性
- private がデフォルト
- 一度可視性を public にしたら private には戻せない。どうしても戻したい場合は一度削除して再作成

## 10.6 コンテナーイメージの自動リリース

### コード 10.2 パブリッシュワークフロー

```yaml
name: Publish
on:
  workflow_dispatch:
    inputs:
      version: #ワークフロー起動時に指定するバージョン
        type: string
        required: true
        description: バージョン (例: 1.2.3)
env:
  IMAGE_NAME: gha-image #コンテナイメージ名 
jobs: 
  publish: 
    runs-on: ubuntu-latest 
    permissions: 
      packages: write  #GitHub Packages への書き込みを許可 
      contents: read #ソースコードのチェックアウトを許可 
  steps: 
    - uses: actions/checkout@v4 
    - uses: docker/login-action@v3 #コンテナレジストリへのログイン 
      with: 
        registry: ghcr.io 
        username: ${{ github.actor }} 
        password: ${{ secrets.GITHUB_TOKEN }} 
    - uses: docker/metadata-action@v5 #コンテナイメージのメタデータ生成 
      id: meta 
      with: 
        images: ghcr.io/${{ github.repository_owner }}/${{ env.IMAGE_NAME}}
      tags:
        type=semver.pattern={{version}}.value=v${{ inputs.version}} 
        type=raw.value=latest 
    - uses: docker/build-push-action@v5 #コンテナイメージのビルドとプッシュ 
      with: 
        push: true 
        context: docker/example/
        tags: ${{ steps.meta.outputs.tags }} 
        labels: ${{ steps.meta.outputs.labels }} 
```

そして次のようにバージョンを指定して、ワークフローを実行します。 

```
$ gh workflow run publish.yml -f version=0.1.0 
```

# 第11章 OpenID Connect によるセキュアなクラウド連携

## 11.1 クラウドプロバイダーのクレデンシャル

### 知識認証
パスワードなど、「あなた以外は知らないはず」という家庭に基づいて認証

### 静的クレデンシャル
- 長期に渡って変更されないクレデンシャル、パスワードやアクセスキーなど
- 長期に渡って変更されないこと自体が欠点、漏洩時の被害が拡大しやすい
- GitHub Actions でクラウドプロバイダーへのアクセスに静的クレデンシャルは使ってはいけない

### 一時クレデンシャル
使うタイミングで払い出される短命のクレデンシャル、漏洩しても被害が局所的

これを実現するのが OpenID Connect

## 11.2 OpenID Connect (OIDC)
- アイデンティティー連携を実現するオープンなプロトコル
- 複数の異なるドメインで認証結果を共有し、協調してサービスを提供
- 例：Google アカウントで他サービスへログイン
- GitHub 以外でも広く採用実績あり

### GitHub OIDC Provider
1. GitHub OIDC Provider から OIDC トークンを取得
2. OIDC トークンとクラウドプロバイダーの一時クレデンシャルを交換
3. 一時クレデンシャルを使ってクラウドプロバイダーを操作

### クラウドプロバイダーで準備するコンポーネント
1. OIDC Trust: クラウドプロバイダーが信頼する OpenID Provider を設定
2. Cloud Roles: 一時クレデンシャルのアクセス先とアクセス元を制御

## 11.3 検証作業のリスクヘッジ

- Private repository の作成：手っ取り早くリスクを低減できる。
- 認証パラメーターの Secrets 管理

### COLUMN クラウドセキュリティー
クラウドプロバイダー側のセキュリティー対策も重要

AWS では Amazon GuardDuty(不正アクセスの脅威検出) や AWS Budgets (高額請求の早期発見に寄与)などを提供している。

## 11.6 Cloud Roles のセキュアな運用
Cloud Roles をよりセキュアに運用するためのプラクティスを紹介

- 別リポジトリーからクラウドプロバイダーにアクセスできないことを確認
- Cloud Roles は目的ごとに分離し、それぞれには最小限の権限を付与
- Infrastructure as Code を導入する：インフラストラクチャーをコードでバージョン管理する。コードレビューを通すことでミスを削減でき、横展開も容易となる

# 第12章 コンテナオーケストレーションのデプロイメント

## 12.1 サービス
- ソフトウェアをリモートマシン上で実行し、ユーザーはブラウザーなどからネットワーク経由でアクセスする利用形態
- 検索やチャットなど
- ユーザーは楽に利用できる
- サービス提供者はやることがたくさん

### サービス提供者のやること
- 実行環境の構築
- 高い信頼性の確保：常時稼働するため
- ソフトウェアを実行環境で起動し、ユーザーがアクセスできるようにする
- 障害を監視
- 復旧作業

### 実行環境
本番環境とテスト環境が最小構成

- テスト環境はステージング、QA、評価などに細分化
- 本番環境だけがユーザーに価値を提供する。本番環境がダウンしたらビジネスにならない

### コンテナーイメージ
- アプリケーションとその依存関係をひとまとめにしたもの
- 「ローカルで動くけど本番で動かない」問題を起こりにくくする

### コンテナオーケストレーションの主な役割- 
- クラスター管理：コンテナーを実行するマシン群の管理
- スケジューリング：マシン台数やリソース状況に応じ、適切にコンテナーを配置
- セルフヒーリング：コンテナー異常終了時に新しいコンテナーを起動して自動復旧

## 12.6 デプロイメント設計
デプロイはリスクを伴う。以前と違う振る舞いのソフトウェアを展開するため、どうしても未知の問題が残る。

### デプロイ設計の観点
- ユーザー影響：デプロイ中もユーザーがサービスを利用できること
- ロールバック：問題が発生したら前のバージョンに戻せること

### ローリングアップデート
- ソフトウェアを新しいバージョンへ少しずつ置き換えていくデプロイ方式
- デプロイ中は新旧のソフトウェアが混在
- 無停止でデプロイが可能
- ロールバックの機能は持たない。以前のバージョンに戻す場合は revert commit を追加して前の状態に戻してからデプロイ
- 人間がロールバック判断をしないといけないため、エラー増加に気づくための監視が必須

# 第13章 アクションのオープンソース化

## 13.1 アクションの公開

### リモートアクションの一般的な期待
- 他のステップと組み合わせやすく、独立性の高いタスクを上手く実行する
- v1やv1.2.3のようにバージョンを固定して実行できる
- インターフェイスを理解しやすく、迷わず利用できる

### アクションのファイルレイアウト要件
1. 独立したパブリックリポジトリーで管理
2. メタデータファイル(action.yaml)は1つだけ
3. メタデータファイルはリポジトリーのルートに配置

### 例：Pull Request 作成アクションのおおまかなロジック
1. Git 設定：bot アカウントで Git を操作できるよう設定
2. リポジトリー操作：変更したファイルをすべて commit して push
3. Pull Request 作成：GitHub CLI で実施

#### コード 13.1 プルリクエスト作成アクション 

```yaml
name: Create PR 
description: 
  変更したファイルをコミットし、プルリクエストを作成します。 
  プルリクエストのタイトルや本文には、コミットメッセージがそのまま利用されます。 
  パーミッションに 「contents: write」と「pull-requests: write」が必要です。 
inputs: 
  message: #アクションの入カ
    required: true 
    description: コミットメッセージ
outputs: 
  branch: #アクションの出力 
    value: ${{ steps.pr.outputs.branch }} 
    description: プルリクエストのブランチ 
runs: 
  using: composite 
  steps: 
    - id: pr 
      shell: bash 
      env 
        USERNAME: github-actions[bot] 
        EMAIL: 41898282+github-actions[bot]@users.noreply.github.com 
        MESSAGE: ${{ inputs.message ]] 
        BRANCH: auto/${{ github.run_id }}/${{ github.run_attempt }} 
        GITHUB_TOKEN: ${{ github.token }} 
      run: |
        echo "branch=$(BRANCH)" >> "${GITHUB_OUTPUT)" 
        git config --global user.name "${USERNAME}" # Gitのユーザー設定 
        git config --global user.email "${EMAIL}" 
        git switch -c "${BRANCH}" # コミットとプッシュ
        git add .
        git commit -m "${MESSAGE}"
        git push origin "${BRANCH}"
        gh pr create --head "${BRANCH}" --title "${MESSAGE}" --body "${MESSAGE}"
```

### アクションの命名規則案
1. アクション名をすべて小文字に変換
2. スペースはハイフンに置換
3. -action の suffix を付与

## 13.2 アクションのテスト
アクションでテストはあまり書かれない。

### 4フェイズテスト
古典的な設計パターン

1. Setup：テストの準備
2. Exercise：テスト対象コードの実行
3. Verify：実行結果の検証
4. Teardown：テストの後始末

## 13.3 アクションのリリースマネジメント
アクションの新バージョンをリリースしたいなら新しい Git タグを push すればOK、これを自動化する。

## 13.4 アクションのドキュメンテーション
自分には自明なことでも他人がそうだとは限らない

### README- 
- 概要
- 使い方
- 必須要件：少ないほどよい
- 入出力インターフェイス
- 環境変数：アクションが依存するものを明記
- GITHUB_TOKEN のパーミッション：コードから読み取りにくいので必ず書く
- よくある質問：運用しながら追加していく

## 13.5 GitHub Marketplace への公開
アクションを広く使ってほしいなら Marketplace に登録する。GitHub アカウントがあれば無料で利用可能

### ブランディング
branding キーでやる。

```yaml
branding:
  color: green # white, yellow, blue, green, orange, red, purple, gray-dark
  icon: shield # Feather から選択
```

### 名前
GitHub Marketplace 内のアクション名は全世界で Unique

## 13.6 アクションの進化プロセス
Unix の「1つのことをうまくやる」がアクションでも有用

- いきなりアクションを実装しない。最初はワークフローに直接書き、運用しながらユースケースを明確化していく
- 同じユースケースでコードが重複しているならローカルアクションとして共通化：ユースケースが不一致なら共通化してはいけない
- あらゆるエッジケースに対応したくなる誘惑に打ち勝つ：API設計の原則「なにかを足すことはいつでもできるが、なにかを削ることはけっしてできない」

# 第14章 GitHub Actions の高度な使い方

## 14.1 Reusable Workflows
- ワークフロー全体をまるごとカプセル化
- 複数のリポジトリーに同じワークフローファイルをコピーするようならこれを使う
- 単体で完結させた方がよい：Reusable Workflows の出力値は受け渡しできるがコードはあまり読みやすくない
- 呼び出し側のワークフローのコンテキストを直接参照できる。ただし `github.event` には注意
- 呼び出し側の Secrets を直接参照できない( GITHUB_TOKEN は除く)ので渡す
- ネストはできるが有用なケースは限定される
- 可視性はリポジトリーと連動

### 起動順序

call.yml -> reusable-workflows.yml

### 最大の特徴
Reusable Workflows を独立したジョブとして扱う。 Step からは呼び出せない

```yaml
uses: ./.github/workflows/reusable-workflows.yml
```

### Permission
定義を省略したら呼出し側ワークフローの Permission を暗黙的に継承するが、Reusable Workflows の方で Permission を明示した方がいい。

- 省略すると利用者の認知負荷が上がる
- GITHUB_TOKEN の Permission は呼出し側 Workflow に制約される
- 呼出し側よりも厳しい Permission は設定可能

## 14.2 動的なワークフロー定義
fromJSON を使うと動的にワークフロー定義を生成可能(例：動的なマトリックス生成)

## 14.3 エラーハンドリング

### continue-on-error
エラーを握りつぶして次の処理に進む。ただしエラーが発生しても正常終了扱いされるので、エラーに気づけなくなる。

```yaml
continue-on-error: true
```

リカバリーが不要なケースでのみ使う。

### マトリックスのフェイルファスト
マトリックスで複数ジョブを並列に動かした場合、どれかが失敗すると別のも止まる。
それをしたくない場合は fail-fast を false に設定

```yaml
strategy:
  fail-fast: false
```

## 14.4 コンテキストによるフロー制御
終了状態はコンテキストからも取得可能

- steps: ステップの終了状態を保持
- needs: 依存しているジョブの終了状態を保持

### 表14.2 終了状態

| 値 | 意味
|:---|:---
| success| 成功
| failure| 失敗
| cancelled| キャンセル
| skipped | スキップ

## 14.5 プライベートアクションとプライベート Reusable Workflows
Private repo に実装する。アクセス制御に注意が必要

# 第15章 GitHub Actions のセキュリティ
セキュリティの目的：脅威から資産を保護

## 15.1 ソフトウェアサプライチェーン
コードを書いてから実行環境へリリースするまでに含まれる一連のアクティビティ

### セキュリティのCIA
- 機密性(Confidentiality): データを許可された人へ開示し、他の人へ漏らさない
- 完全性(Integrity): データを正確に管理し、不正な変更や削除は許さない 
- 可用性(Availability): データを利用可能に保ち、他者から利用を阻害されない

## 15.2 セキュリティの設計原則
- 攻撃される可能性を下げる 
- 攻撃を困難にする 
- 攻撃された場合の被害を小さくする

### 具体
- アタックサーフェス (Attack surface)：攻撃される恐れのある場所、攻撃者にとっては侵入口、これを最小化
- 多層防御(Defense in depth)：単一の手法に頼るのではなく、複数の防御策を組み込むこと
- 最小権限(Least privilege) ：作業に必要な権限だけを、ユーザーやシステムに与えること

## 15.3 GitHub のサービス特性
- 論理的には「コードの変更権限」と「ワークフローの実行権限」は別物
- GitHub のリポジトリーではこれらが密結合：コードを push できる人は任意の Workflow を起動可能

## 15.4 リポジトリーの保護
リポジトリーはセキュリティー境界になる。

### アクセス制御
RBAC(Role Based Access Control) が用いられる

### OpenSSF Scorecards
リポジトリーのセキュリティーリスクをチェックするツール

Docker 経由で実行すると簡単

```
$ docker run -e GITHUB_AUTH_TOKEN=${gh auth token} gcr.io/openssl/scorecard:stable --repo="<OWNER>/<REPO>"
```

実行するとスコアが算出され、同時に推奨事項が表示される。

## 15.5 サードパーティーアクションのセキュリティー
- 見知らぬ第三者が提供するアクション
- GitHub Actions でもっとも大きなアタックサーフェスでもある
- 大半のアクションはコードを参照可能
- Private repo の場合、見知らぬ人に NDA なしでコードを見せている状態に近い

### 結論
サードパーティーを信頼できるアクションだけを使う。

### サードパーティーアクションの利用制限
- リポジトリページから [Settings] > [Actions] > [General] を選択
- 「Actions permissions」 で [許可するポリシー]を選び、Save をクリック

### ポリシー詳細
- Allow all actions and reusable workflows：なにも制限を設けたくない場合に使います。GitHub のデフォルトポリシーです。 
- Disable actions：GitHub Actions を無効化し、ワークフローの実行自体を禁止
- Allow OWNER actions and reusable workflows：自アカウントで実装されたものだけ許可し、他者が実装したものはいっさい許可しません。もっとも厳しいポリシーで、サードパーティアクションのリスクを完全に排除できます。ただしチェックアウトすら自前実装になるため、利便性がかなり低下します。 
- Allow OWNER, and select non-OWNER, actions and reusable workflows：自アカウントと指定したサードパーティを許可します

### コミットハッシュによる固定
```yaml
uses: actions/checkout@0ad4b8fadaa221de15dcec353f45205ec38ea70b #v4.1.4 
```

- コミットハッシュを使っても、 Dependabot の自動バージョンアップは問題なく機能
- コミットハッシュのバージョンが安全か、確認するのはあなたの仕事

### 車輪の再発明
リスクを受け入れられない場合、不足している機能は自分で作らなければいけない。これが車輪の再発明に違反する。

すべてはトレードオフ

GitHub Actions の場合、よっぽど複雑なことをしようと考えない限りは自作の方がよい。
ほとんどのケースではサードパーティーアクションを使うメリットをデメリットが超過するため

## 15.6 スクリプトインジェクション

### 例：外部から入ってくるデータは信頼できない

```
- run: echo "${{ github.event.pull_request.title }}"
```

Pull Request のタイトルが「inject"; printenv:#」だった場合、ワークフローの実行ログに環境変数が出力される。

### 信頼できないデータの例
プロパティー名に body, branch, email, ref, label, message, name, title といったユーザーの自由入力が可能なものは、
攻撃を受ける恐れがある。

- github.event.issue.title
- github.event.pull_request.body
- github.head_ref: ブランチ名

### 中間環境変数による無害化
以下のように書けば防げる。

```yaml
- run: echo "${PR_TITLE}"
  env:
    PR_TITLE: ${{ github.event.pull_request.title }}
```

### ShellCheck による静的解析
GitHub-Hosted Runner にインストールされているシェルスクリプト向けのツールを使う。

```yaml
- run: shellcheck script.sh
```

## 15.7 最小権限のパーミッション

### デフォルトパーミッション
リポジトリ単位で設定

1. Read and write permissions: すべてのパーミッションで読み書きを許可 
2. Read repository contents and packages permissions: コンテンツ (コード)とパッケージの読み取りのみ許可

セキュアなのは後者

ただし歴史的経緯から、古くからあるリポジトリは前者に設定されている可能性が高い。

### 現在の設定を確認
リポジトリページから [Settings] > [Actions] [General] を選択し、GitHub Actions 設定ページを開いて、「Workflow permissions」 までスクロール

「Read and write permissions」 が設定されていたら変更

### 明治的なパーミッション定義の習慣化
デフォルトパーミッションと明示的なパーミッション定義は多層防御の役割

#### ワークフローレベルのパーミッションをすべて無効化

```
permissions: {}
```

そして各ジョブに必要な Permission を定義する。

### ジョブ分割によるパーミッションの分離
パーミッションのスコープでとくに注意すべきは次の4つ

1. contents: 改ざんされたコードをプッシュされるリスク 
2. packages:悪意あるパッケージをパブリッシュされるリスク 
3. actions: 別のワークフローを意図せず起動されるリスク 
4. id-token: OpenID Connect でクラウドプロバイダヘアクセスされるリスク

## 15.8 シークレットマネジメント
クレデンシャルの洗い出しをしてから、必要なものには情報を書き残す。

- 概要と漏洩時の影響範囲
- 有効期限と緊急時の失効方法
- ローテーション方法とローテーション後のテスト方法
- クレデンシャルの管理者とアクセス権限

### クレデンシャルの適切な運用
- 最小権限の徹底
- 一時クレデンシャルの優先
- 定期的なローテーション

### 構造化データの不使用 
> Secrets には JSONやYAML、XMLなどの構造化データを保存してはいけません。 
> Secrets のログマスクは完全一致です。構造化データから一部要素を取り出した場合、 ログマスクは機能しません。
> クレデンシャルは個別に Secrets へ登録しましょう。

## 15.9 Fork プルリクエスト対策 

### Fork プルリクエストのワークフロー起動制限 
- Fork リポジトリのプルリクエストをトリガーに、任意のワークフローが起動できると攻撃し放題
- デフォルトでは起動が制限されており、明示的に承認するまでワークフローは実行されない

### Fork プルリクエストのデフォルト設定

1. Require approval for first-time contributors who are new to GitHub 
2. Require approval for first-time contributors：デフォルト、リポジトリへのコントリビュートがはじめてなら承認を必須
3. Require approval for all outside collaborators：心配な人向け、都度承認を必須に

### pull_request_target イベントの不使用
pull_request イベントは Fork プルリクエストの場合、次のような制限がつく

- コードの変更はできない 
- Secrets の読み込みはできない

この制限は pull_request_target イベントだと回避される。というわけで pull_request_target は使ってはいけない

## 15.10 OpenID Connect ハードニング

### JWT (JSON Web Token)
- ID トークンの実体
- ヘッダー・ペイロード・署名で構成
- ヘッダーやペイロードはJSON形式のデータ
- 各要素は Base64URL エンコードし、. で連結

#### GitHub OIDC Provider の JWT
- 暗号化されていない
- 簡単にデコード可能

#### JWT Claims
JSON の各フィールド

##### 表15.1 ID トークンの必要クレーム

| クレーム名 | クレーム名の由来 | 概要
|:---|:---|:---
| sub | Subject | 認証された主体(エンドユーザー)の識別子、最重要の検証対象、GitHub Actions ではワークフローの属性情報を連結したものが入る
| aud | Audience | IDトークン利用者の識別子
| iss | Issuer | IDトークン発行者の識別子
| exp | Expiration time | IDトークンの有効期限
| iat | Issued at time | IDトークンの発行日時

##### 表15.2 sub クレーム

| ワークフローの実行方法 | sub クレームの値(例)
|:---|:---
| ブランチのプッシュ | repo: octo-org/octo-repo: ref:refs/heads/main 
| Gitタグのプッシュ | repo: octo-org/octo-repo: ref:refs/tags/demo-tag 
| プルリクエスト | repo:octo-org/octo-repo:pull_request 
| Environments を参照 | repo: octo-org/octo-repo: environment:prod

##### 表15.3 GitHub のカスタムクレーム

| クレーム名 | セットされる属性情報 
|:---|:---
| actor | ワークフローを実行したGitHub アカウント名
| environment | ジョブが使用している Environments名 
| event_name | ワークフローのトリガーになったイベント名 
| job_workflow_ref | 使用している Reusable WorkflowsのReference パス 
| ref | ワークフロー実行時のGit Reference 
| repository_id | リポジトリの識別子 
| workflow_sha | ワークフローファイルのコミットハッシュ

##### 一時クレデンシャルを払い出す手順

1. ワークフローは GitHub OIDC Provider から ID トークンを取得 
2. ワークフローはID トークンをクラウドプロバイダへ送信 
3. クラウドプロバイダはID トークンに含まれる署名を検証 
4. クラウドプロバイダはID トークンに含まれる JWT クレームを検証 
5. クラウドプロバイダは検証に成功したら、一時クレデンシャルを返送 

# 第16章 セキュリティのシフトレフト

## 16.1 シフトレフト(Shift left)
> 「後回しにせず、早めに取り組む」

> あとで大変な目にあうくらいなら、前倒しで対処しようというだけの話

### セキュリティの自動化戦略
自動化できるのは主に問題の検出、検出された問題を実際に改善することは人間でないとできない。

- 依存関係の脆弱性スキャン：依存関係の脆弱性チェックとアラートの送信
- シークレットスキャン：クレデンシャルのハードコードを検出
- アプリケーションセキュリティ：SAST によるチェックとイメージスキャン
- Infrastructure as Code セキュリティ：設定ミスの検出と Policy as Code

## 16.2 依存関係の脆弱性スキャン

### Dependency graph 
- リポジトリ内のコー 「ドを自動的にスキャンし、依存しているものを一覧表示
- 技術スタックによらず、横断的な依存関係の確認が可能
- パブリックリポジトリでは Dependency graph が自動で有効化

#### 確認
リポジトリページから [1 Insights] タブを開き、左メニューの Dependency graph] を選択

### Dependabot alerts
依存関係の脆弱性を発見するとアラートを送信するサービス

#### Dependabot alerts は次のタイミングでリポジトリをチェック
- 新たなコードのプッシュにより、Dependency graph が更新されたとき
- 脆弱性データベース 「GitHub Advisory Database」に脆弱性が登録されたとき

#### 確認
- リポジトリページから [Settings] > [Code security and analysis] を選択し、下ヘスクロール
- 「Dependabot alerts」 の[Enable] をクリックすれば有効化

### Dependabot security updates
必ずしも最新版にバージョンアップするわけではない

#### Dependabot version updates との比較
- Dependabot version updates: 常に最新バージョンへ上げる 
- Dependabot security updates: 脆弱性のパッチを当てたバージョンへ上げる

バージョンアップ時の影響が、可能な限り小さくなるよう設計

#### 確認
- [Settings] > [Code security and analysis] を選択し、下ヘスクロール
- 「Dependabot security updates」の [Enable] をクリックすれば有効化

## 16.3 シークレットスキャン
クレデンシャルがコードに含まれていないかチェックする。
検出されたら手動でコードから削除し、ローテーションする。

### コード 16.1 シークレットスキャンワークフロー

```yaml
name: Secret scan
on: pull_request
jobs: 
  scan: 
    runs-on: ubuntu-latest 
    steps: 
      - uses: actions/checkout@v4 
      - run: | # Secretlint の実行 
        docker run --rm -v "$(pwd):$(pwd)" -w "$pwd)" secretlint/secretlint secretlint-maskSecrets '**/*'
```

#### 検出したクレデンシャルをログ出力しないよう注意
Secretlint の場合は、`--maskSecrets` でログ出力をマスク可能

### ヒストリースキャン
Gitleaks でサポート、実行時間は長め

```
$ docker run -rm -v "$(pwd):$(pwd)" -w "$(pwd)" zricethezav/gitleaks detect-source="$(pwd)" --verbose --redact --log-opts="--all --full-history" 
```

### Git hook
- .git/hooks/pre-commit にコマンドを入れる
- チーム全体に強制力を持たせるのは難しい
- Git 操作時のオーバーヘッドにストレスを感じる人もいる
- あくまで個々人にやってもらうものに留め、シークレットスキャンワークフローをメインにする

## 16.4 アプリケーションセキュリティ
比較的導入のハードルが低い方法を紹介

### Static Application Security Testing (SAST)
- コードをスキャンしてセキュリティー問題を検出する静的解析
- Python の Bandit など、プログラミング言語ごとに違う

### コンテナーイメージの脆弱性スキャン
誤検出の少ない Trivy が運用しやすい

#### 定期的に実行
脆弱性が埋め込まれるタイミングと発見されるタイミングは異なる。OpenSSL の HeartBleed はバグが追加されてから1年以上見つからなかった。

## 16.5 Infrastructure as Code セキュリティ
作業ミスは抑制できるが、セキュリティー設定ミスは防げない。レビューで見逃したらそのまま実行環境に到達する。

Infrastructure as Code も静的解析する。

### Policy as Code
- Policy は何かを実行する際の方針やルールを規定
- インフラの文脈では「データを暗号化して保存」「管理システムは社内からアクセス」など
- こうした Policy をコードで表現し、条件を満たすことを検証
- Conftest を使って実現可能

### ポリシーの定義

#### コード16.5 パーミッション定義の検証ポリシー

```
package main 

deny [msg] {#ワークフローレベルの permissions が省略されていたら拒否 
  not input.permissions 
  msg = "Workflow permissions are missing" 
}

deny [msg] {#ワークフローレベルの permissions で空以外が指定されていたら拒否 
  input.permissions != {} 
  msg = sprintf("Workflow permissions are not empty: %v", [input.permissions])
}
```

## 16.6 継続的なセキュリティ改善
> 優秀なツールをどれだけ使っても改善自体は我々ソフトウェアエンジニアの役割です

### 誤検出と検出漏れはどちらがより深刻か？
実際に運用したら想像以上に誤検出はストレス、これが多すぎるとツールを使い続けたくなくなる

問題の可視化の際は自分たちのキャパシティーにも気を配る。

# 第17章 GitHub Apps トークンによるクロスリポジトリアクセス

## 17.1 GitHub のクレデンシャル

### GitHub Actions で推奨されるクレデンシャル 
事実上、次の3つだけ

1. GITHUB TOKEN 
2. デプロイキー  (Deploy keys) ：特定リポジトリ専用のSSH キー、Git 操作しかできない
3. GitHub Apps トークン：有効期限が短くセキュア

## 17.2 GitHub Apps トークン
- 利用時に都度生成
- 下準備として、事前に GitHub Apps へ秘密鍵を登録
- 「長命な秘密鍵」 と 「短命な GitHub Apps トークン(最大で1時間有効)」

### トークンの利用
1. GitHub Apps を作成
2. App ID を取得してトークン生成用の秘密鍵を作成
3 .GitHub Apps をアカウントにインストール
4. Secrets に App ID と秘密鍵を登録

## 17.3 クロスリポジトリアクセス
GitHub Apps トークンを生成するには、 App ID と秘密鍵が必要

### 次のコマンドで Secrets へ登録

```
$ gh secret set APP_ID-body "<App ID>" 
$ gh secret set PRIVATE_KEY < "< ダウンロードした秘密鍵のファイルパス>" 
```

- APP_ID: 17.6でコピーした App ID 
- PRIVATE_KEY: 図 17.7でダウンロードした GitHub Apps の秘密鍵

### COLUMN 秘密鍵は速やかに削除

- GitHub Apps の秘密鍵は、絶対に奪われてはいけないクレデンシャル
- 本章のハンズオンが終了したら、 ローカル環境から速やかに削除
- ゴミ箱にも残らないよう注意
- バックアップなども基本的に不要
- 削除後に GitHub Apps の秘密鍵が必要になったら、もう一度作成


## 17.5 GitHub Apps トークンの運用プラクティス
- GitHub Apps の秘密鍵は無期限だが、定期ローテーションは有益
- GitHub の公式ドキュメントでは年1程度のローテーションを推奨
- 秘密鍵は複数登録可能、新しいものを登録して動作確認後に古い方を削除すれば安全にローテーションできる

### アクションのコードリーディング
GitHub Apps トークン生成アクションをバージョンアップする際は変更箇所を極力読む

### GitHub Apps トークンの即時失効
GitHub API で可能、放置しても1時間で失効する

```yaml
- run: | # 即時失効 API の実行 
  curl --location -silent-request DELETE -url "${GITHUB_API_URL}/installation/token" --header "Accept: application/vnd.github+json"--header "X-GitHub-Api-Version: 2022-11-28" --header "Authorization: Bearer ${TOKEN}" 
env: 
  TOKEN: ${{ steps.create.outputs.token }} # GitHub Apps トークン 
```

### 動的なクレデンシャルのログマスク 
- JWT や GitHub Apps トークンの有効期限は短いが、不用意な漏えいは抑止すべき
- 万が一漏洩すると、短時間とはいえ攻撃される恐れ
- 意図しないログ出力に備え、5.2.5項で登場したログマスクを組み込み

# 第18章 継続的デリバリーの実践

## 18.1 組織パフォーマンス
Google の DORA (DevOps Research and Assessment) が組織パフォーマンスとして収益、生産性、顧客満足度の向上を重要視

### 最も重要な研究成果
「ソフトウェアデリバリーパフォーマンスは、組織パフォーマンスと高い相関がある」と学術的な方法で示した

### ソフトウェアデリバリーパフォーマンス
高速かつ安全にソフトウェアを提供する能力、4つの指標で計測

1. 変更リードタイム: コミットからデプロイまでの時間 
2. デプロイ頻度: 本番環境へデプロイする頻度 
3. 変更失敗率: デプロイ起因の障害から、ユーザー体験の低下を招く割合 
4. デプロイ失敗時の回復時間: デプロイ起因の障害から、回復するまでの時間 


DORA の研究では「スピードが速い組織ほど高品質、遅い組織ほど低品質」といわれる

### 継続的デリバリーの練度が高いチームの特性
- 非難が少なくオープンで、創造的な文化が浸透している 
- デプロイに対する恐怖や、予定外の緊急作業が少ない 
- 組織への帰属意識や、仕事満足度が高い


信頼できる情報源は同名の書籍『継続的デリバリー』

## 18.2 バージョン管理戦略

### 包括的なバージョン管理
大原則は「ソフトウェアの実行に必要なあらゆるものをバージョン管理する」こと

#### 管理対象
クレデンシャル以外のあらゆるファイルを管理する。

ソフトウェアのソースコード
テスト・ビルド・デプロイ・データベースマイグレーション・運用などに関連するスクリプト
ソフトウェアの設定ファイル
インフラストラクチャの構成ファイル
ドキュメント

など

バージョン管理しているファイルのみから

- リリース対象のソフトウェアを生成できる
- 実行環境をゼロから再構築できる

### 短命なブランチの運用
- プルリクエストで使用するブランチは、 少なくとも一日一度はデフォルトブランチヘマージ
- 頻繁にマージすると、コンフリクトが発生しづらくなる
- コードの変更量が小さくなり、レビューもしやすい
- コードフリーズのような儀式も不要になる

このように短命なブランチで開発する手法は、トランクベース開発(Trunk-based development) 注18.5とも

ビジネス上の理由などで公開前の機能はフィーチャートグル(Feature toggles)を使って、実装途中の機能を一時的に無効化

## 18.3 テスト戦略
探索的テスト (Exploratory testing)は自動化できない

書籍 『LEADING QUALITY注 18.7』によれば、テストの目的は2種類：「調査」と 「検証」

### 探索的テストは「調査」に該当し、人間が手動で未知の問題を探す
- 誰も知らない問題の発見には、創造性の発揮が必要
- 未知の発見は、まだ自動では困難
- 自動テストの目的はあくまでも、既知の問題を「検証」すること
- 探索的テストを含めた包括的なテストブラクティスは、書籍『実践アジャイルテス卜』で体系化


### Testing in Production
リリース後も本番環境でテストする。

#### 本番環境は不確実性の塊
> データ量やトラフィック量は多く、ユーザーは予測不能な行動をします。どれだけ頑張っても、 テスト環境で完全な再現は不可能です。


- A/Bテスト: 異なるバリエーションの要素を比較し、ユーザーの反応を分析 
- カオスエンジニアリング: 本番環境で異常状態を実験し、システムの挙動を検証 
- シンセティック監視: ユーザーを模倣し、システムが期待どおり動作するか監視

## 18.4 リリース戦略

### 恐怖を克服する
> 恐怖を克服する最良の方法は、頻繁に実行して慣れることです。
> 恐怖の根源は「なにが起きるか分からないこと」と「問題発生時に対処する自信がないこと」の大きく2つです。 

> ただしいくら自動化しても、自分で経験しなければ恐怖は薄れません。
> たとえボタンを押すだけでも、 押したことがない人はためらいます。自分の手でリリースすることが大切です。 

### 誰でもロールバック
- リリースだけでなくロールバックにも、 チーム全員が慣れる
- ロールバックは実行頻度が低いため、たまにやり方を知らない人がいる


> 手順を周知し、平時にテスト環境でロールバックの練習をしましょう。
> 本番障害中に未知の手順を実行するのは、本当に恐ろしいです。

### 第12章で登場したローリングアップデートはデプロイとリリースが密結合している
- デプロイに問題があると、全ユーザーが影響を受ける
- ユーザー影響を軽減するには、デプロイとリリースの分離が有効
- 実現方法の1つはカナリアリリース

### デプロイとリリースの分離
- 大部分のユーザーには悪影響を与えずに済む
- リリースプロセス全体の実装は複雑になる
- 監視システムなどとの連携も必要
- 多くのケースでは専用ツールを導入
- リリースが複雑化するなら GitHub Actions の卒業も視野に入れる

## 18.5 データベースの変更管理
リリースで データベースの変更をするのは突出して難しい課題

### マイグレーションスクリプト
大前提として、データベースコマンドを手作業で実行してはいけない。

#### スクリプトを経由することで
- 実行前にレビューできる
- 作業時にヒューマンエラーが発生しない

### 安全なマイグレーション
カラム名変更の場合

1. 新しいカラムの追加
2. 新しいカラムへデータをコピー
3. 古いカラムの削除

1つずつやった方が問題発生時のリカバリーも容易

参考：『データベース・リファクタリング』

### 本番データベースでの問題
- オブジェクトのロック：一時的にテーブル読み書きが不可に
- リソース飽和：大量の I/O 発生で Latency 悪化など
- レプリケーション遅延：データが同期されず fail over できないなど

#### レビュー観点
- WHERE 句のない更新や削除があるか
- 影響する行数
- デフォルト値の有無

## 18.6 Infrastructure as Code の変更管理

### ドライランによる影響範囲の把握
- ドライラン実行結果もレビュー対象にする
- Pull Request 作成時に自動実行して結果をコメントに貼るのがベター

### 守るべき規律
> 本番環境へ適用するのは、デフォルトブランチへマージしたコードのみ

レビューされていないコードが本番環境に適用されると予測不能な問題を引き起こす。

### IaC ツール実行環境のセキュリティ
付与する権限には以下の制約を設ける。

- DB など絶対に消されてはいけないリソースの削除を禁止
- 権限昇格が可能な IAM (Idendity and Access Management) 操作を禁止

### 構成ドリフト(Configuration drift)
コードと実行環境のズレ

## 18.7 疎結合なアーキテクチャ (Loosely coupled architecture)
継続的デリバリーが実践しやすくなる

### 継続的デリバリーにもっとも影響する品質特性
- テスト容易性 (Testability)：外部システムに依存せず、オンデマンドにテストできる
- デプロイ容易性 (Deployability)：ごくわずかなダウンタイムで、オンデマンドにデプロイできる


チーム外との調整や許可を必要としないことがポイント

#### マイクロサービスやモノリスなどの、 アーキテクチャスタイルは関係ないことに注意
たとえマイクロサービスでも独立してテストやデプロイができないなら、疎結合なアーキテクチャとはいえない

### コンウェイの法則 (Conway's law)
> 「システムを設計する組織は、組織のコミュニケーション構造を模倣した構造の設計を生み出す」という主張

コンウェイの法則が示唆するのは、アーキテクチャ設計は組織設計に従属するということ

## 18.8 運用を忘れない

### 運用パフォーマンス(Operational performance)
信頼性を指標に

#### 信頼性
- 可用性やパフォーマンスなどを含んだ、包括的な概念
- ソフトウェアによってユーザーの期待は異なるため、あえて複合的な指標を使う

##### 信頼性で重要なのは、ユーザーの認識
「ユーザーの期待に応えているか」が判断基準

> ユーザー体験が損なわれているなら、信頼性は低い

### 自分で運用する
- 実装者自身が運用すればユーザーフィードバックを直接受け取って価値を最大化できる。
- 運用改善の機運を高めやすい

## 18.9 継続的な学び
- 常にユーザーからフィードバックを得られれば、継続的な学習サイクルを確立できる
- 継続的な学習サイクルを確立すれば、試行錯誤がたくさんできる
- 試行錯誤を増やせれば、生きた知識と多様な経験を得る機会に恵まれる
- こうして獲得した知識や経験はチーム全体のスキルを向上させ、 個人の知的好奇心も満たしてくれる
- そしてなにより大切なことですが、ソフトウェア開発がもっと楽しくなる

