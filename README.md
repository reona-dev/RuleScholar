# RuleScholar

![](logos/nomal/RuleScholar標準アイコン＆ロゴ（クレジット表示・軽量版）.png)

## 概要
RuleScholar（ルールスカラー）は、学校のルールに関する質問をデータベースから検索し、ChatGPTのAPIを利用して回答するシステムです。このプロジェクトは3ヶ月間かけて開発されました。

学校には多くのルールがあり、生徒がすべて覚えるのは困難です。RuleScholar は、必要なときに校則を質問できるチャットボットとして開発されました。

公開版では、学校固有の校則・認証・運用データと、その環境で学習した分類モデルの重みを公開対象から外しています。再構築する場合は、公開ベースモデルを取得し、自分で用意した質問データから11カテゴリの分類器を学習します。画面だけを確認する場合は、モデルや API キーの準備は不要です。

- [画面を確認する](#画面を確認する)
- [アーキテクチャ](#アーキテクチャ)
- [分類モデルを学習する](#分類モデルを学習する)
- [バックエンドを構成して動かす](#バックエンドを構成して動かす)
- [運用上の注意](#運用上の注意)

## 画面を確認する

リポジトリのルートで静的サーバーを起動します。

```sh
python3 -m http.server 3000 --bind 127.0.0.1 --directory var-www-html
```

ブラウザで `http://127.0.0.1:3000/rulescholar3.html` を開き、画面のスイッチをオンにするとログイン画面が表示されます。ログインやチャット操作には、接続先を設定した FastAPI が必要です。ルート URL の `index.html` は Apache のデフォルトページです。

### クラウド環境での動作例

クラウド上の Chromium で RuleScholar を操作して撮影しました。ログイン照合と校則検索は FastAPI の既存処理を使い、認証用と検索用の CSV には架空のデータを入れました。撮影時は分類先を固定し、検索で得た校則をもとに検証用の応答を返しています。OpenAI API と Discord への送信はローカルで代替しています。

**ログイン**　画面のスイッチをオンにして、テンキーで8桁のユーザー ID を入力します。次の画面でパスコードを入力し、ログインに成功するとチャット画面に進みます。

![8桁のユーザー ID を入力するログイン画面](docs/screenshots/login.png)

**校則への質問**　図書室の本の返却期限を質問し、架空の校則 CSV から該当するルールを検索しました。画面には API から返った検証用の応答と、質問の送信回数が表示されます。

![図書室の本の返却期限を質問し、1週間以内という回答が表示されたチャット画面](docs/screenshots/chat.png)

**ヘルプ**　「ヘルプ」と入力すると、利用条件がシステム通知として表示されます。この案内はブラウザ内で表示されます。

![チャット欄に利用回数や提供時間のヘルプが表示された画面](docs/screenshots/help.png)

## アーキテクチャ

RuleScholarは、Apacheから配信される静的なWeb UI、FastAPIで構築されたバックエンド、校則データを検索するローカル検索処理、OpenAI APIによる回答生成で構成されています。

ブラウザは静的サーバーから HTML、CSS、JavaScript を取得し、既定では同じオリジンの `/api/` にリクエストを送信します。元の運用環境では静的配信に Apache を使っていました。

```mermaid
flowchart TD
    Static["静的サーバー"] -->|"HTML・CSS・JavaScript"| Browser["ブラウザ"]
    Browser --> API["FastAPI"]
    API --> Auth["認証・利用制限"]
    Auth --> CSV["ログイン・運用CSV"]
    API --> Search["校則検索・回答生成"]
    Search --> Model["分類モデル・校則CSV"]
    Search --> OpenAI["OpenAI API"]
    API --> Reset["パスワード再設定"]
    Reset --> Redis["Redis"]
    Reset --> Gmail["Gmail SMTP"]
    Reset --> CSV
    API --> Discord["Discord Webhook"]
    Jobs["systemd常駐ジョブ"] --> CSV
    Jobs --> Discord
```

### ディレクトリとコンポーネント

| パス                                                      | 役割                                                                       |
| ------------------------------------------------------- | ------------------------------------------------------------------------ |
| `var-www-html/rulescholar3.html`                        | ログイン画面とチャット画面を提供するメインUIです。ログインAPIと回答生成APIを呼び出します。                        |
| `var-www-html/resetpassword4.5.html`                    | 旧パスコードの確認、新しいパスコードの入力、メールによる6桁コード認証を行います。                                |
| `var-www-html/2passwords.html`                          | 外部の時刻APIを参照し、時間帯に応じてページを切り替える補助画面です。                                     |
| `var-www-html/timeout.html`                             | サービス利用時間外の案内画面です。                                                        |
| `var-www-html/index.html`                               | Apacheのデフォルトページです。ルートURLをRuleScholarへ向ける場合は、Apache側の設定またはファイルの差し替えが必要です。 |
| `home-example-server/FastAPI.py`                        | 認証、利用制限、校則検索、OpenAI API呼び出し、ログ記録、パスワード再設定を担当するバックエンドです。                  |
| `home-example-server/school_rules_corrected_corrected/` | 11カテゴリに分割された校則CSVを配置するディレクトリです。                                          |
| `home-example-server/stsb-xlm-r-multilingual/`          | トークナイザーなど、ベースモデルのファイルを配置するディレクトリです。                                      |
| `home-example-server/classify-net（epoc-10000）/`         | 11カテゴリ分類用に学習したモデルを配置するディレクトリです。                                          |
| `home-example-server/login_data/`                       | ログイン情報、アクセス記録、利用履歴、パスワード変更要求などのCSVを配置します。                                |
| `home-example-server/*.service`                         | FastAPIと定期処理スクリプトをsystemdで常駐させるための設定です。                                  |
| `logos/`                                                | 通常表示用・反転表示用のロゴとアイコンを収録しています。                                             |

リポジトリ上の `home-example-server/` は、実行環境の `/home/example/server/` に対応する想定です。同様に、`var-www-html/` はApacheのドキュメントルートである `/var/www/html/` に対応します。

バックエンドとsystemd設定には絶対パスが記述されているため、別のユーザー名やディレクトリへ配置する場合は、Pythonコードとserviceファイルの両方を変更してください。

### FastAPIのエンドポイント

| エンドポイント                                    | 役割                                             |
| ------------------------------------------ | ---------------------------------------------- |
| `POST /api/validateAndRecordEmail`         | ユーザーIDとパスコードをCSVと照合し、アクセス記録と1日単位の利用記録を保存します。   |
| `POST /api/chatGPTbackend`                 | 質問をフィルタリングし、校則CSVを検索したうえでOpenAI APIから回答を生成します。 |
| `POST /api/validateAndRecordEmailForReset` | 旧パスコードを確認し、6桁の認証コードをRedisへ保存してメール送信します。        |
| `POST /api/ChangePassword`                 | Redis上の認証コードを照合し、パスワード変更要求をCSVへ記録します。          |

### ログインと利用制限

ログイン画面では8桁のユーザーIDと8桁のパスコードを入力します。バックエンドはユーザーIDへ組織用メールドメインを付加し、IDの一部から対象年度のログイン情報CSVを選択して認証します。

認証後は、利用者と日時が運用CSVへ記録されます。この記録は同一利用者の1日単位の利用制限にも使用されます。また、別のCSVの行数を使って短時間のアクセス数を制限し、常駐スクリプトが約5分ごとに記録を消去します。

これらはCSVを利用した簡易的な制御です。厳密な同時接続数の管理や分散環境でのレート制限ではありません。

チャット回数と文字数の一部は `rulescholar3.html` のJavaScriptで制御されています。ブラウザ側の制御はページの再読み込みやAPIの直接呼び出しで回避できるため、本番運用ではバックエンド側にも同等の制限を実装する必要があります。

### 校則検索と回答生成

質問に対する回答は、次の順序で生成されます。

1. 質問をUnicode正規化し、不適切なキーワードが含まれていないか確認します。
2. ローカルの分類モデルで質問を11カテゴリのいずれかへ分類します。
3. 分類結果に対応する校則CSVをBM25で検索します。
4. 全カテゴリのCSVに対してもBM25検索を行います。
5. Janomeで質問から名詞を抽出し、校則文中の出現数を使って追加検索します。
6. 「インスタ」から「SNS」のような言い換え辞書を使って検索語を補完します。
7. 各検索結果と元の質問をまとめ、OpenAI APIへ送信します。
8. OpenAI APIが、取得した校則を根拠として日本語の回答を生成します。
9. 回答をブラウザへ返し、質問・検索結果・回答を運用ログへ記録します。

```mermaid
flowchart TD
    Question["利用者の質問"] --> Filter["入力フィルタリング"]
    Filter --> Classify["11カテゴリ分類"]
    Classify --> BM25["BM25検索"]
    BM25 --> Noun["Janome名詞検索"]
    Noun --> Replace["言い換え検索"]
    Replace --> Prompt["検索結果を統合"]
    Prompt --> LLM["OpenAI API"]
    LLM --> Answer["日本語の回答"]
```

分類モデルの確信度がしきい値を下回った場合は、カテゴリ別検索を省略し、全データ検索などの結果を使用します。実装では最大確率が 0.5 を超えたときにカテゴリ別検索を行います。また、実行環境に `school_rules_additional/patch.csv` が存在する場合は、追加の校則データとして検索対象に加えられます。

PyTorchはCUDAが利用できる場合にGPUを使用し、利用できない場合はCPUへフォールバックします。

### パスワード再設定

パスワード再設定は次の流れで処理されます。

1. ユーザーIDと現在のパスコードをCSVで認証します。
2. バックエンドが6桁の認証コードを生成します。
3. 認証コードをRedisへ10分間の有効期限付きで保存します。
4. GmailのSMTPサーバーから認証コードを送信します。
5. 利用者が入力した認証コードをRedis上の値と照合します。
6. 新しいパスコードを変更要求CSVへ追記します。
7. 定期処理がログイン情報CSVを更新し、処理済みの変更要求を消去します。

現在の実装ではパスコードをCSVで扱っています。公開サービスへ転用する場合は、パスワードハッシュ、サーバー側セッション、CSRF対策、暗号学的に安全な認証コード生成を備えた認証基盤へ置き換えてください。

### バックグラウンド処理

各スクリプトはPythonの `schedule` を使用して処理時刻を管理し、対応するsystemd serviceがプロセスを常駐させます。記載時刻はサーバーのローカル時刻を基準とします。

| スクリプト                                             | 処理                                           |
| ------------------------------------------------- | -------------------------------------------- |
| `access_limit_every_5minutes.py`                  | アクセス制限用CSVを約5分ごとに消去します。                      |
| `mailaddress_everyday_send_and_record.py`         | 1日の利用者記録を23時55分にDiscordへ送信します。               |
| `mailaddress_everyday_remove.py`                  | 1日の利用者記録を0時に消去します。                           |
| `record_everyday_send_and_record.py`              | 質問と回答の履歴を23時55分にDiscordへ送信します。               |
| `record_everyday_send_and_record_new_password.py` | パスワード変更要求を23時30分にDiscordへ送信します。              |
| `new_password_submit.py`                          | パスワード変更要求を23時55分にログイン情報CSVへ反映し、要求ファイルを消去します。 |

## 分類モデルを学習する

ベースモデルには、元の開発で使用した [`sentence-transformers/stsb-xlm-r-multilingual`](https://huggingface.co/sentence-transformers/stsb-xlm-r-multilingual) を使えます。公開リポジトリに含まれるのは推論側の実装と配置の案内です。学習コード、元の教師データ、元の分類器の重みは公開対象外です。以下は現在の推論コードに接続するための学習手順です。

```mermaid
flowchart LR
    Base["公開ベースモデル"] --> Fit["11カテゴリの分類器を学習"]
    Questions["質問文とカテゴリID"] --> Split["学習・検証・テストに分割"]
    Split --> Fit
    Fit --> Eval["カテゴリ別に評価"]
    Eval --> Weights["分類器の設定と重み"]
    Base --> Tokenizer["学習で使ったトークナイザー"]
    Weights --> API["FastAPI"]
    Tokenizer --> API
    Rules["カテゴリIDに対応する校則CSV"] --> API
```

1. 利用対象の校則を11カテゴリに整理し、各カテゴリに整数 ID `0`〜`10` を割り当てます。ID とカテゴリ名の対応表は、学習用データと推論用 CSV で共有します。
2. 利用の許可を得たデータ、または架空の校則をもとに質問文を作成し、正解のカテゴリ ID を付けます。入力形式の一例は下の CSV です。同じ質問やその言い換えが学習用と評価用にまたがらないように分割します。
3. Transformers の `AutoTokenizer.from_pretrained` でベースモデルのトークナイザーを取得します。同じベースモデルを `AutoModelForSequenceClassification.from_pretrained(..., num_labels=11)` で読み込み、質問文をトークン化して整数の `labels` とともに渡し、分類ヘッドを含めて学習します。
4. 検証セットでカテゴリ別の適合率・再現率と macro F1 を確認します。カテゴリ別検索に進む確信度の条件も確認し、最後に保持したテストセットで評価します。分類器の精度に加え、質問に対応する校則を検索結果から取得できるかも確認します。
5. `tokenizer.save_pretrained(...)` と `model.save_pretrained(...)` で保存します。保存先は下表を参照してください。分類器は `config.json` と重みを含むディレクトリ単位で配置し、再読み込みしたモデルが質問1件に対して11個のスコアを返すことを確認します。

```csv
text,label
登校したら自転車はどこに置きますか,0
授業中にスマートフォンを使えますか,1
```

| 成果物 | 元の実行環境での配置先（`/home/example/server/` からの相対パス） |
| --- | --- |
| 学習時と同じトークナイザー | `stsb-xlm-r-multilingual/` |
| 学習済みの11カテゴリ分類器 | `classify-net（epoc-10000）/` |
| 検索対象の校則 | `school_rules_corrected_corrected/rule（0）.csv` 〜 `rule（10）.csv` |
| 追加の検索対象（任意） | `school_rules_additional/patch.csv` |

校則 CSV はヘッダーなしで、第1列に検索対象の校則本文を入れます。ファイル名の括弧は全角です。分類器の出力 ID が、そのまま対応する CSV の選択に使われます。

![テキストの分布を11カテゴリで色分けした t-SNE 散布図](home-example-server/classify-net（epoc-10000）/Epoc10000.png)

元の開発時にテキストの分布を t-SNE で可視化した図です。配置先のディレクトリ名は既存コードに合わせたもので、学習回数は検証結果に基づいて決めてください。

## バックエンドを構成して動かす

### Python 環境

CPU で開発できます。推論時は CUDA が利用可能な場合に GPU を使います。学習に GPU を使用する場合は、PyTorch の配布ビルドを実行環境の CUDA に合わせて選びます。

既存コードは `aioredis` と旧版 OpenAI SDK の `openai.ChatCompletion.create` を使います。以下はクラウド環境で依存関係の整合性を確認した CPU 向けの構成です。Python 3.10 を用意し、リポジトリのルートで実行してください。セットアップ済みの Codex クラウド環境では `/workspace/.rulescholar-dev/venv` を利用できます。

```sh
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install --index-url https://download.pytorch.org/whl/cpu 'torch==2.7.1+cpu'
python -m pip install 'fastapi==0.115.12' 'uvicorn==0.34.3' 'pydantic==1.10.22' \
  'transformers==4.52.4' 'sentencepiece==0.2.0' 'rank-bm25==0.2.2' 'Janome==0.5.0' \
  'pandas==2.2.3' 'openai==0.28.1' 'httpx==0.28.1' 'aioredis==2.0.1' \
  'requests==2.32.5' 'schedule==1.2.2'
python -m pip check
```

### 実行環境の設定

| 設定 | 作業内容 |
| --- | --- |
| モデル・校則・運用 CSV | `/home/example/server/` 以下に配置するか、`FastAPI.py` の参照パスを実際の配置先に合わせます。ログイン CSV は `login_data/` 以下、履歴やアクセス制限などの運用 CSV はコードが参照する場所に置きます。書き込み先の権限も確認します。 |
| API URL と CORS | 同じオリジンで配信する場合は、配信サーバーで `/api/` を FastAPI に転送します。別オリジンで配信する場合の設定は下記を参照してください。 |
| 認証 | 検証用の ID・パスコードと、それに対応する年度のログイン CSV を用意します。メールドメインの組み立てと照合が同じ設定を使うようにします。 |
| OpenAI API | API キーを環境変数などから読み込むように変更し、使用可能なモデルを指定します。現行コードの設定箇所は `get_chatgpt_response` です。 |
| パスワード再設定 | Redis と Gmail SMTP を構成します。送信元とアプリパスワードは実行環境から読み込ませます。 |
| ログと定期処理 | 必要に応じて Discord Webhook と systemd サービスを設定します。運用ジョブを有効にする前に、CSV の送信先、更新、消去の対象を確認します。 |

### API の接続先

静的 UI と FastAPI を別オリジンで動かす場合は、`rulescholar3.html` と `resetpassword4.5.html` の `rulescholar-api-origin` メタタグに API のオリジン（例 `http://127.0.0.1:3001`）を設定します。FastAPI の起動前に `RULESCHOLAR_CORS_ORIGINS` に静的 UI のオリジンを設定します。複数指定する場合はカンマで区切ります。

```sh
export RULESCHOLAR_CORS_ORIGINS=http://127.0.0.1:3000
```

### 起動と確認

モデルの配置と実行環境の設定を済ませたら、仮想環境を有効にした状態でリポジトリのルートから起動します。

```sh
cd home-example-server
python -m uvicorn FastAPI:app --host 127.0.0.1 --port 3001
```

別のシェルから `curl -fsS http://127.0.0.1:3001/openapi.json` を実行し、API 定義を取得できることを確認します。学習済み成果物がない段階では、アプリの読み込み中にモデルまたはトークナイザーの箇所で起動が停止します。

静的サーバーをポート 3000 で起動し、ブラウザでログイン画面を開きます。検証用アカウントでログインし、用意した校則に答えが含まれる質問を送って、対応する校則が検索されることと回答が表示されることを確認します。パスワード再設定を有効にした場合は、テスト用メールアドレスで認証コードの発行・照合・変更要求の記録まで確認します。

## 運用上の注意

* 認証には平文 CSV とブラウザ側の状態を使う箇所があります。実運用前に、パスコードのハッシュ化、サーバー側のセッション管理とレート制限を整え、サンプルの管理者認証を置き換えてください。
* 学校の実データや学習済みの重み、API キー、Webhook URL、メール認証情報は Git 管理と静的配信の対象から外してください。OpenAI や Discord へ送るデータは、利用許可と保存範囲を確認してください。
* LAN 外に公開する場合は、実際のフロントエンドに CORS を限定し、HTTPS を設定してください。Apache の VirtualHost や TLS 設定は配備先で用意します。

## ライセンス

RuleScholarはオープンソース精神に基づき、ロゴ、コードを含むすべてのコンテンツを自由に利用できます。ベースモデルや依存ライブラリの利用条件は、各配布元で確認してください。

---

この README は AI を用いて生成しました。
