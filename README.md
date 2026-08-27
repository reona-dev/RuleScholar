# RuleScholar

![](logos/nomal/RuleScholar標準アイコン＆ロゴ（クレジット表示・軽量版）.png)

## 概要
RuleScholar（ルールスカラー）は、学校のルールに関する質問をデータベースから検索し、ChatGPTのAPIを利用して回答するシステムです。このプロジェクトは3ヶ月間かけて開発されました。

学校には多くのルールが存在し、生徒が全てを覚えることは困難です。RuleScholarは、適宜質問できるチャットボットサービスとして設計されましたが、公開が難しい状況となったため、オープンソース化することにしました。

あくまでこのコードは、ChatGPTによる生成とLinuxが少しできる一般人によるコーディングの成果物であるため、本業としている人にとっては見がたいコードかもしれないことを事前にお伝えしておきます。

## ディレクトリ構成

RuleScholarは以下の2つの主要なディレクトリに分かれています。

1. **ディレクトリA**: Python実行ファイルおよびserviceファイルが含まれています。
   - パス: `home/example/server`（venv名は `server` ）
   - **ポイント**: serviceファイルは常駐サーバー化のために使用します。必要に応じてこれを適切にsystemctlに配置してください。

2. **ディレクトリB**: Apacheサーバー直下のディレクトリ。
   - パス: `/var/www/html`

## 使用環境とツール

RuleScholarの動作には以下の環境およびツールが必要です。

- **OS**: Ubuntu 22.04 LTS
- **GPU**: nVIDIA製のRTXシリーズ以降のGPU
- **Webサーバー**: Apache
- **バックエンドフレームワーク**: FastAPI
- **仮想環境**: venv
- **メール送信**: Gmail（Googleアプリパスワード使用）
- **ログ管理**: Discord

## アーキテクチャ解説

![](Screenshot.png)

## アーキテクチャ解説

![RuleScholarの画面](Screenshot.png)

RuleScholarは、Apacheから配信される静的なWeb UI、FastAPIで構築されたバックエンド、校則データを検索するローカル検索処理、OpenAI APIによる回答生成で構成されています。

ブラウザはApacheからHTML・CSS・JavaScriptを取得し、HTML内に設定されたAPIエンドポイントへ直接リクエストを送信します。リポジトリにはApacheのリバースプロキシ設定は含まれていません。

```mermaid
flowchart TD
    Browser["ブラウザ"] <-->|"HTML・CSS・JavaScript"| Apache["Apache"]
    Browser --> API["FastAPI"]
    API --> Auth["認証・利用制限"]
    Auth --> CSV["ログイン・運用CSV"]
    API --> Search["校則検索・回答生成"]
    Search --> Model["分類モデル・校則CSV"]
    Search --> OpenAI["OpenAI API"]
    API --> Reset["パスワード再設定"]
    Reset --> Redis["Redis"]
    Reset --> Gmail["Gmail SMTP"]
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

分類モデルの確信度がしきい値を下回った場合は、カテゴリ別検索を省略し、全データ検索などの結果を使用します。また、実行環境に `school_rules_additional/patch.csv` が存在する場合は、追加の校則データとして検索対象に加えられます。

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

### 公開版で省略されているもの

このリポジトリは、実際の運用環境から機密情報と組織固有データを取り除いた公開用スナップショットです。そのままでは動作しません。

公開版では、主に次の情報が空欄、プレースホルダー、または案内用ファイルへ置き換えられています。

* フロントエンドから接続するFastAPIのURL
* FastAPIで許可するCORSオリジン
* OpenAI APIキー
* Discord Webhook URL
* Gmail送信元アカウントとアプリパスワード
* 実際のログイン情報と運用ログ
* 実際の校則データ
* ベースモデルと学習済み分類モデル
* ApacheのVirtualHost、TLS、リバースプロキシ設定
* Python依存関係を固定する `requirements.txt` などの環境定義

現行コードからは、独立したAPI設定ファイルを読み込む仕組みは確認できません。設定値はPythonまたはHTML内で空欄・プレースホルダー化されているため、削除された設定ファイルの名前や形式を推測して復元することはできません。

再構築時は空欄へ秘密情報を直接書き戻さず、環境変数やsystemdの `EnvironmentFile` などから読み込むようにコードを変更してください。秘密情報を含むファイルはGitの管理対象外とし、Apacheのドキュメントルートにも配置しないでください。

また、運用時には次の点にも注意が必要です。

* `login_data/` の実データには認証情報や個人情報を保存しない、または適切に暗号化・ハッシュ化する
* 質問、回答、メールアドレス、認証情報をエラーログへ出力しない
* Discordへ送信するログの内容と保存期間を事前に確認する
* OpenAI APIへ送信してよい校則情報・利用者情報の範囲を定める
* FastAPIの8000番ポートを直接公開せず、TLSを有効にしたリバースプロキシの背後へ配置する
* CORSを実際に利用するフロントエンドのオリジンだけに制限する
* ブラウザ上のログインフラグではなく、サーバー側セッションまたはアクセストークンでAPIを保護する

なお、公開リポジトリでは一部の運用CSVが `home-example-server/login_data/` にありますが、Pythonコードは `/home/example/server/` 直下を参照しています。配置時にCSVを想定パスへ移動するか、コード内のパスを統一してください。

## ライセンス

RuleScholarはオープンソース精神に基づき、ロゴ、コードを含むすべてのコンテンツを自由に利用できます。
