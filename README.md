# 職務経歴書

## 個人データ

  * 氏名：金子 達哉
  * ID: `catatsuy`
  * URL: https://www.catatsuy.org/

## 職務要約

ピクシブ、メルカリ、PR TIMESにおいて、大規模Webサービスの開発・インフラ設計・運用に従事。Webパフォーマンス、ネットワークプロトコル、CDN、Goによるソフトウェア開発を得意とする。2021年4月からPR TIMESのCTOとして、既存サービスの技術基盤の刷新、技術的な意思決定、開発組織のマネジメントに取り組んでいる。業務外でもOSSの開発・メンテナンス、技術書の執筆、ISUCONの出題・運営、技術解説Podcastの配信などを継続している。

## 職務経歴

### 株式会社PR TIMES

  * PR TIMES事業ユニット CTO（2026/04〜）
  * PR TIMES事業ユニット 第一開発部長CTO（2025/01〜2026/04）
  * PR TIMES事業ユニット 開発部 開発部長CTO（2024/05〜2025/01）
  * 開発本部長CTO（2022/04〜2024/04）
  * 執行役員CTO 兼 開発本部長（2021/04〜2022/04）

#### 主な取り組み・実績

CTOとして開発組織のマネジメント、技術方針の策定、技術的な意思決定および各プロジェクトの技術支援を担当。サービスを継続運用しながら変更可能なシステムにする方針で、開発組織とともに段階的な刷新を進めた。

  * レガシーシステム・インフラの刷新
    * 2022年にPR TIMESのオンプレミス環境からAWSへの移行、2023年にデータセンター撤退を完了
    * PHPや各種ミドルウェアのバージョンアップ、検索基盤のOpenSearchへの移行
    * 既存のPHPアプリケーションを活用しながら、フロントエンドをReactベースのコードへ段階的に移行する技術方針を策定
    * Next.jsによるSSRの導入、CDNのCloudFrontからFastlyへの移行、CDNでのキャッシュを前提にしたアクセスログ基盤の刷新を通じて、新しい配信基盤を整備
  * 認証認可・セキュリティ基盤の改善
    * 既存の認証システムの課題を整理し、JWTを利用した認証認可基盤を設計。通常のリクエストを認証サーバーなどに集中させず、各アプリケーションが認証状態を共有しながら個別に認可する構成を採用
    * 外部のセキュリティ診断で判明した課題への対応、二段階認証などのログイン機能の強化、削除済みデータの保持仕様の見直しを推進
    * ファイル改竄検知ツールkekkaiをGoで開発し、実運用に導入
  * 事業基盤の改善
    * 旧社内管理画面の段階的な刷新を進め、2025年に全廃を完了。FAX配信の自動化などの業務改善にもつなげた
    * 企業向け管理画面やプレスリリース掲載ページなどのコード刷新・UIリニューアルを推進
  * 開発組織・開発生産性の改善
    * 月1回のリファクタリングデーを導入・継続し、リファクタリングやライブラリ更新を日常的に行う文化を醸成
    * デプロイ頻度などを計測し、開発生産性の可視化と改善を推進
    * GitHub Pull Requestに対する生成AIを活用した自動レビューの導入
    * 新卒研修・社内ISUCONの開催などのエンジニア教育と、開発者ブログなどを通じた技術発信を推進

#### 公開エントリ

* PR TIMESの認証認可を再設計するときに考えたこと | PR TIMES 開発者ブログ https://developers.prtimes.com/2026/08/24/authentication-authorization-redesign/
* PR TIMESがPHPを使い続ける判断軸 | PR TIMES 開発者ブログ https://developers.prtimes.com/2026/01/07/prtimes-php-technology-choice/
* 変わらないサービスから、変えていけるサービスへ ──「そのままにしない」を続けてきた4年半 | PR TIMES 開発者ブログ https://developers.prtimes.com/2025/12/24/cto_activities_2025/
* 2024年のPR TIMES開発者ブログ振り返り | PR TIMES 開発者ブログ https://developers.prtimes.com/2024/12/27/cto_activities_2024/
* PR TIMES開発本部2023年振り返り | PR TIMES 開発者ブログ https://developers.prtimes.com/2023/12/28/cto_activities_2023/
* PR TIMES開発本部2022年振り返り | PR TIMES 開発者ブログ https://developers.prtimes.com/2022/12/28/cto_activities_2022/
* 挑戦する組織にするためにCTOになってからやったこと | PR TIMES 開発者ブログ https://developers.prtimes.com/2021/12/28/cto_activities_2021/
* ソフトウェアエンジニアが執行役員CTOになった理由 - catatsuy - Medium https://catatsuy.medium.com/ソフトウェアエンジニアが執行役員ctoになった理由-3474c638fa18
* 「一人じゃない」と思えるチームビルディングが鍵　PHPバージョンアップのために欠かせない“精神論” | PR TIMES 開発者ブログ https://developers.prtimes.com/2021/08/20/php-versionup-kickoff/
* PR TIMESの開発本部が目指すこと−PR TIMES 開発者ブログ開設に寄せて− | PR TIMES 開発者ブログ https://developers.prtimes.com/2021/04/23/goals_dev_div/

### 株式会社グルコース（2023/03〜）

  * 技術顧問

### 株式会社メルカリ（2018/06〜2021/03）

  * メルカリSREチーム → Developer Productivity Engineering Networkチーム
  * Software Engineer, Infrastructure
  * Goを中心に開発、CDNの管理・運用やログデータ基盤などを担当
  * Google Cloud FunctionsとSlackを利用したCDNキャッシュ削除の仕組みなど、CDN運用の効率化に関わる
  * プッシュ通知配信基盤gaurunへのOSS貢献（APNsのトークン認証対応、HTTP/2通信のGo標準ライブラリへの移行）
  * メルカリ越境ECのリリースなどを担当

#### 公開エントリ

* Webサービス上の画像変換とWebPの利用について | メルカリエンジニアリング https://engineering.mercari.com/blog/entry/20201211-image-optim-webp/
* gaurunとGoのHTTP/2事情について | メルカリエンジニアリング https://engineering.mercari.com/blog/entry/2019-12-13-110000/
* Google Cloud Functionsを使ってSlackで簡単にCDN上のキャッシュを消せるようにする話 | メルカリエンジニアリング https://engineering.mercari.com/blog/entry/2019-09-20-110000/
* Goでproxy serverを作るときにハマるポイント | メルカリエンジニアリング https://engineering.mercari.com/blog/entry/2018-12-05-105737/

### ピクシブ株式会社（2013/10〜2018/06）

  * 数ヶ月間pixivの開発を行った後、インフラ部に異動
  * 2016年4月に開発部に再び異動、様々な開発に関わる
    * pixivのPHP7.1化やHTTPS化、pixivFANBOXリリースなど多数
    * 広告サーバーの新機能リリースも担当
  * インフラ部でオンプレミスでのインフラ運用、PHPのアプリケーションサーバーやMySQLサーバーの構築・運用を担当
    * 新しい広告サーバーのリリースにインフラ担当として関わり、一部の配信サーバーの実装も担当

## ピクシブでの主なソフトウェア開発

### 社内広告サーバーのリリース・運用・開発

  * 管理サーバーをRuby on Rails、配信サーバーをGo言語で開発
  * リリース時はインフラ全般と配信サーバーを中心に担当、その後は運用・新機能仕様策定・配信サーバーの機能追加を担当
  * 公開資料多数
    * テクノロジー x ビジネスで広告を本気で変革する。pixiv流 広告プロダクトの作り方 - pixiv inside https://inside.pixiv.blog/yattyo/3587
    * logrotateの設定とファイルのアクセスモードについて – Tatsuya Kaneko – Medium https://catatsuy.medium.com/logrotateの設定とファイルのアクセスモードについて-f9719352dada
    * ピクシブ社内広告サーバーに新機能を追加するためにボクがやったこと - pixiv inside [archive] https://devpixiv.hatenablog.com/entry/2015/12/15/180227
    * ピクシブ社内広告サーバーでのGoの開発・運用 #gocon /p_ads_server_gocon2015 // Speaker Deck https://speakerdeck.com/catatsuy/p-ads-server-gocon2015
    * ピクシブ新広告サーバー構築物語 // Speaker Deck https://speakerdeck.com/catatsuy/pikusibuxin-guang-gao-sabagou-zhu-wu-yu
    * Golang_ads_deliver // Speaker Deck https://speakerdeck.com/catatsuy/golang-ads-deliver

### pixivのHTTPS化

  * PHPで構築された大規模サービスのHTTPS化
    * pixivを常時HTTPS化するまでの道のり（前編） - pixiv inside https://inside.pixiv.blog/catatsuy/1746
    * pixivを常時HTTPS化するまでの道のり（後編） - pixiv inside https://inside.pixiv.blog/catatsuy/1872

### pixivのPHP7.1化

  * PHP7.1化の前にKyoto Tycoon廃止とpeclのmemcacheを廃止
    * 開発基盤チームが目指す事 #pixiv_night - Qiita https://qiita.com/catatsuy/items/f1338f6f3206b829120d
    * 私とHTTPS化とnginx-luaとPerl - Qiita https://qiita.com/catatsuy/items/33d2615ea03c484dbdad
  * Kyoto Tycoon廃止完了後にすべてのサーバーの移転計画を立てて実施

### pixivのHTTP/2化

  * pixivでは障壁があったHTTP/2を有効にする
    * pixivのHTTP/2有効化の軌跡 - pixiv inside https://inside.pixiv.blog/catatsuy/4091

## 業務外活動

### 著作

* 改訂新版 達人が教えるWebパフォーマンスチューニング 〜ISUCONから学ぶ高速化の実践｜技術評論社 https://gihyo.jp/book/2026/978-4-297-16013-5
  * 共著 (2026)
  * 執筆章：5章 リバースプロキシの利用・6章 キャッシュの活用・7章 押さえておきたい高速化手法
  * TLS・HTTP/2・HTTP/3・nginxの実運用に関する内容を更新し、103 Early Hintsの解説を追加
  * ISUCON本を4年ぶりに改訂します｜catatsuy https://note.com/catatsuy/n/n48f0bfffa7b2
* Software Design 2023年10月号｜技術評論社 https://gihyo.jp/magazine/SD/archive/2023/202310
  * 執筆章：第2特集 速習HTTP/3 次世代プロトコルに対応するための知識を身につけよう 第3章：実践HTTP/3 HTTP/3の現状と対応方法を知ろう
* 達人が教えるWebパフォーマンスチューニング 〜ISUCONから学ぶ高速化の実践：書籍案内｜技術評論社 https://gihyo.jp/book/2022/978-4-297-12846-3
  * 共著 (2022)
  * 執筆章：6章 リバースプロキシの利用・7章 キャッシュの活用・8章 押さえておきたい高速化手法
  * 「達人が教えるWebパフォーマンスチューニング」という本を執筆しました #ISUCON本 #isucon｜catatsuy｜note https://note.com/catatsuy/n/nae62e6b7f710
* pixivエンジニアが教えるプログラミング入門 | 星海社 https://www.seikaisha.co.jp/information/2015/03/09-pixiv.html
  * 単著 (2015)
  * 自分が発案した社内のプログラミング研修の内容の書籍化

以下はレビューを行ったもの

* nginx実践入門 (WEB+DB PRESS plus) 技術評論社 久保達彦 道井俊介
* WEB+DB PRESS Vol.100 特集2 対応必須！ 完全HTTPS化 移行手順からつまずくポイントまで
  * コラムでpixivの事例紹介あり
* Software Design 2017年10月号 第1特集 個人でも会社でも使える！ これだけは知っておきたいGitのキホン 第6章：Git活用の実例［1］ クラウド=GitHubとオンプレ=GitLabを使い分けるピクシブ

### Podcast

* 八百万のOSS https://yaoyorozu-oss.henteko07.com/
  * 2026年5月から共同ホストとして運営するOSS技術解説Podcast
  * OSSの設計・実装・運用を深掘りし、OSSの作者・メンテナーもゲストとして招いている
  * 2026年は34回配信

### ISUCON

ISUCON公式Blog https://isucon.net/

#### 出題・運営・アドバイザー

  * ISUCON13 アドバイザー
  * ISUCON9 運営・予選出題
  * ISUCON6 運営・本選出題

#### 競技参加

  * ISUCON2026 個人で参加（AIを活用）
  * ISUCON14 予選敗退
  * ISUCON12 予選敗退
  * ISUCON11 予選敗退
  * ISUCON10 予選敗退・並行チームとして本選参加
  * ISUCON8 3位
  * ISUCON7 予選敗退
  * ISUCON5 本選出場
  * ISUCON4 準優勝

#### private-isu (2016〜)

ISUCON運営準備として社内ISUCONを作成し、private-isuとして公開。企業の社内ISUCONやエンジニア研修での採用実績が多数あり、書籍の題材にも採用されている。2026年現在もOS・ミドルウェア・各言語の実行環境などの更新を継続している。

https://github.com/catatsuy/private-isu

  * 問題の発案、Rubyの初期実装作成
  * Goによるベンチマーカー作成
  * Goの参照実装作成

など多数のことを行った。

  * ISUCON6出題チームが社内ISUCONを開催！AMIも公開！！ - pixiv inside [archive] https://devpixiv.hatenablog.com/entry/2016/05/18/115206
  * 社内ISUCONを公開したら広く使われた話 - pixiv inside [archive] https://devpixiv.hatenablog.com/entry/2016/09/26/130112
    * このエントリー公開後にも増えている

過去ISUCON公式で練習問題として推奨されたことがある。

* ISUCON初心者のためのISUCON7予選対策 : ISUCON公式Blog https://isucon.net/archives/50697356.html

その後、2021年にもう一度社内ISUCONとして復活させた。

* 社内ISUCON “TIMES-ISUCON” を開催しました！ | PR TIMES 開発者ブログ https://developers.prtimes.com/2021/06/04/times-isucon-1/
* TIMES-ISUCON開催のために5年前のリポジトリに入れた変更を紹介！ | PR TIMES 開発者ブログ https://developers.prtimes.com/2021/06/07/times-isucon-1-appendix/

2022年の初版および2026年の改訂新版で書籍の題材として利用。

  * 達人が教えるWebパフォーマンスチューニング 〜ISUCONから学ぶ高速化の実践：書籍案内｜技術評論社 https://gihyo.jp/book/2022/978-4-297-12846-3
  * tatsujin-web-performance/tatsujin-web-performance: 達人が教えるWebパフォーマンスチューニング〜ISUCONから学ぶ高速化の実践 https://github.com/tatsujin-web-performance/tatsujin-web-performance
  * 「達人が教えるWebパフォーマンスチューニング」という本を執筆しました #ISUCON本 #isucon｜catatsuy｜note https://note.com/catatsuy/n/nae62e6b7f710

その他の利用事例：

  * インフラ研修 | Progate Path https://app.path.progate.com/tasks/8ybBQYEXl73ajnNRGc-E0/preview
  * 日本CTO協会による合同ISUCON研修の紹介 - Pepabo Tech Portal https://tech.pepabo.com/2024/02/16/isucon-2023/
  * private-isuのベンチマーカーをLambdaで実行する仕組みを公開しました | PR TIMES 開発者ブログ https://developers.prtimes.com/2024/01/29/private-isu-bench-lambda/

#### ISUCON9 (2019)

運営として予選の問題を出題

https://github.com/isucon/isucon9-qualify

ISUCON9 予選問題の解説と講評 : ISUCON公式Blog https://isucon.net/archives/53789931.html

  * 参照実装の実装・ベンチマーカーの実装など多数
    * ISUCON9予選の出題と外部サービス・ベンチマーカーについて - catatsuy - Medium https://catatsuy.medium.com/isucon9-qualify-969c3abdf011
    * ISUCONのベンチマーカーとGo https://gist.github.com/catatsuy/74cd66e9ff69d7da0ff3311e9dcd81fa
    * isucandarとISUCON9予選ベンチマーカーについて https://zenn.dev/catatsuy/articles/500a437427fedf281c23
  * インタビュー記事
    * メルカリもイベント協賛するISUCONの魅力は？毎年参加しているメンバーに聞いてみた #isucon | mercan (メルカン) https://mercan.mercari.com/articles/24262/

#### ISUCON6 (2016)

運営として本選の問題を出題

https://github.com/isucon/isucon6-final

  * ansibleやGoの参照実装作成など多数
    * ISUCON6が終わったので出題した感想ポエム #isucon - catatsuyとは https://catatsuy.hateblo.jp/entry/2016/10/23/223202
    * ISUCON6本選のベンチマークでconsulを使用してクラスタを構築した話 / isucon6-night // Speaker Deck https://speakerdeck.com/catatsuy/isucon6-night

### オープンソース貢献

日常的に行っている。いくつかリンクを紹介する。

  * Fixed server name in HTTP/1.x with "server_tokens off;". · freenginx/nginx@4686993 https://github.com/freenginx/nginx/commit/4686993116523d684fc1ca4a914a66c0a4858ed4
  * Update PCRE2 source URLs to use the new repository by catatsuy · Pull Request #126 · openresty/openresty-packaging https://github.com/openresty/openresty-packaging/pull/126
  * update config.sub and config.guess for M1 Mac by catatsuy · Pull Request #800 · libressl-portable/portable https://github.com/libressl-portable/portable/pull/800
  * middleware: fix broken comment on go doc by catatsuy · Pull Request #735 · go-chi/chi https://github.com/go-chi/chi/pull/735
  * Remove xerrors dependency by catatsuy · Pull Request #292 · google/go-cmp https://github.com/google/go-cmp/pull/292
  * net/http: fix the old url about deflate (Iaa146829) · Gerrit Code Review https://go-review.googlesource.com/c/go/+/155217
  * support to add relative path dynamic-module in configure by catatsuy · Pull Request #343 · openresty/openresty https://github.com/openresty/openresty/pull/343
  * fix data race by catatsuy · Pull Request #164 · sideshow/apns2 https://github.com/sideshow/apns2/pull/164
  * Can not execute code written in README by catatsuy · Pull Request #187 · pelletier/go-toml https://github.com/pelletier/go-toml/pull/187
  * support token based provider for APNs by catatsuy · Pull Request #138 · mercari/gaurun https://github.com/mercari/gaurun/pull/138
  * remove golang.org/x/net/http2 by catatsuy · Pull Request #130 · mercari/gaurun https://github.com/mercari/gaurun/pull/130
  * Support for LibreSSL by catatsuy · Pull Request #23 · cubicdaiya/nginx-build https://github.com/cubicdaiya/nginx-build/pull/23
  * replace wget with the implementation of go by catatsuy · Pull Request #25 · cubicdaiya/nginx-build https://github.com/cubicdaiya/nginx-build/pull/25
  * save it as a temporary file during downloading by catatsuy · Pull Request #40 · cubicdaiya/nginx-build https://github.com/cubicdaiya/nginx-build/pull/40
  * remove cgo by catatsuy · Pull Request #5 · cubicdaiya/cachectl https://github.com/cubicdaiya/cachectl/pull/5
  * add unixtimestamp_key_names by catatsuy · Pull Request #47 · tagomoris/fluent-plugin-mysql https://github.com/tagomoris/fluent-plugin-mysql/pull/47


### OSS開発・メンテナンス

  * cubicdaiya/nginx-build: provides a command to build nginx seamlessly https://github.com/cubicdaiya/nginx-build
    * nginx・OpenResty・freenginxなどをビルドするGo製CLIのメンテナンスを担当
  * catatsuy/purl: Streamlining Text Processing https://github.com/catatsuy/purl
    * sedやgrepの代替として使えるpurlを作りました https://zenn.dev/catatsuy/articles/71a51c47a3b7fa
  * catatsuy/bento: Bundled ENhancements for Tasks and Operations https://github.com/catatsuy/bento
    * ChatGPTのAPIを利用してGitのブランチ名・コミットメッセージを自動生成するbentoを作りました https://zenn.dev/catatsuy/articles/1b64fc13d2e0b9
  * catatsuy/kekkai: A lightweight Go tool for detecting file tampering by comparing content-based hashes stored securely in S3 https://github.com/catatsuy/kekkai
    * ソースコード改竄検知ツールkekkaiの設計と導入・運用 | PR TIMES 開発者ブログ https://developers.prtimes.com/2025/09/22/kekkai-design-and-deployment/
    * レガシーPHP環境向けにGo製のファイル改竄検知CLIを開発し、ファイル内容のSHA256ハッシュを比較する仕組みをOSSとして公開
    * デプロイサーバーでマニフェストファイルを作成し、アプリケーションサーバーでマニフェストファイルの検証を行う仕組み
    * マニフェストファイルはS3に保存し、IAMで権限を管理
    * キャッシュや速度抑制などの仕組みがあり、実際の運用を実現
  * catatsuy/notify_slack: post to Slack on the command line https://github.com/catatsuy/notify_slack
    * 2017年から開発・メンテナンスを継続しているGo製のCLI
    * notify_slackの使い方 https://zenn.dev/catatsuy/articles/81cd35d09402bc2edf5d
    * ISUCONの情報共有にはこれ！notify_slack！/isucon_notify_slack - Speaker Deck https://speakerdeck.com/catatsuy/isucon-notify-slack
    * 標準入力を適当にまとめてSlackに通知するnotify_slackを作りました – Tatsuya Kaneko – Medium https://catatsuy.medium.com/標準入力を適当にまとめてslackに通知するnotify-slackを作りました-e2e725a91c64
  * catatsuy/lls: you can get a list of files in a directory that contains a large number of files https://github.com/catatsuy/lls
    * ファイルが多すぎてlsが打てなくなったディレクトリでファイル名のリストを出すllsを作りました https://zenn.dev/catatsuy/articles/e5f3bc7944f9fe
    * 旧ストレージ廃止大作戦−2900万超のファイルリストを取得する | PR TIMES 開発者ブログ https://developers.prtimes.com/2021/09/15/decommissioning_old_storage_list_a_dir_29million/
    * lls v0.0.2をリリースしました https://zenn.dev/catatsuy/articles/7e3292778396b4
  * catatsuy/cache: Cache Library for Go https://github.com/catatsuy/cache
    * GoのGenericsを利用したインメモリキャッシュのライブラリ
    * シンプルなキャッシュの他、singleflightより約2倍高速で使いやすい機能も提供

### 登壇

社内外の勉強会、カンファレンスで発表を行っている。

* 帰ってきた『ISUCON2026』。運営×作問担当×参加者で語り合うAI時代の戦い方 - レバテックLAB https://levtech.jp/media/detail_956/
  * ISUCON2026関連イベントのパネルディスカッションでモデレーターを担当
* Goと一緒に育つCLI — 9年のOSS保守で見た標準ライブラリとtestingの進化 #gocon26 https://zenn.dev/catatsuy/articles/254b155f8d5992
  * Go Conference 2026での発表
* Webアプリケーションにおけるキャッシュ戦略 https://zenn.dev/catatsuy/articles/8e2c1cf3d8083c
  * 2026年3月の発表
* 公式singleflightを約2倍高速化したGenerics対応実装と最適化 #gocon | Zenn https://zenn.dev/catatsuy/articles/901fbb10aa6ff2
* 開発生産性可視化の意義とPR TIMESの事例 発表資料 | PR TIMES 開発者ブログ https://developers.prtimes.com/2024/01/26/developer-productivity-engineering-materials/
* 次世代Webカンファレンス 2023のPerformanceセッションで登壇しました https://zenn.dev/catatsuy/articles/8fcf2e41d9f4d2
* CDNを活用して高速なWebサービスを提供する https://zenn.dev/catatsuy/articles/ea86bdba548ab9
* llsとcachectlから学ぶ、Goでシステムプログラミングをする方法 https://zenn.dev/catatsuy/articles/e15714f8e253d8
* レガシーと戦う開発組織の作り方 https://gist.github.com/catatsuy/dc6762092ad662427982dbcce3f239a3
* データで振り返るエンジニア組織の生産性向上 〜NewsPicks & PR TIMESの事例、DevOpsの取り組みからデプロイ頻度の計測まで〜 | Findy Teams Lab https://engineering-org.findy-teams.com/posts/newspicks-prtimes/
* mercari.go #11を開催しました | メルカリエンジニアリング https://engineering.mercari.com/blog/entry/2019-10-11-160000/
  * 発表資料 ISUCONのベンチマーカーとGo https://gist.github.com/catatsuy/74cd66e9ff69d7da0ff3311e9dcd81fa
* mercari.go #4を開催しました | メルカリエンジニアリング https://engineering.mercari.com/blog/entry/2018-11-16-120000/
  * 発表資料 GoでISUCONを戦う話 https://gist.github.com/catatsuy/e627aaf118fbe001f2e7c665fda48146
* GitLab Meetup Tokyo #1 - connpass https://gitlab-jp.connpass.com/event/49755/
  * ちゃんと復旧できる、GitLabのバックアップ運用方法 ─ GitLab meetup #01レポート - pixiv inside https://inside.pixiv.blog/catatsuy/805
  * GitLabの実践的な運用 #gitlabjp - Qiita https://qiita.com/catatsuy/items/b7fda84ca9cb3dbcdc79
  * GitLabの運用方法をドーンと公開！！ - pixiv inside [archive] https://devpixiv.hatenablog.com/entry/2016/12/17/100000

## 技術系公開エントリ

  * LLMを使って自分専用の推薦システムを作る https://zenn.dev/catatsuy/articles/ae2dcf867e7404
  * Go 1.27のhttptest.NewTestServerをAPIクライアントのテストで使ってみて分かったこと https://zenn.dev/catatsuy/articles/8e8dbf6afd1196
  * CDNを活用した画像配信の設計と最適化 https://zenn.dev/catatsuy/articles/43b5cf583fac76
  * DNSとSNIが見えにくくなる時代に、外部通信をどう見るか https://zenn.dev/catatsuy/articles/566f5e37076e53
  * 開発者が攻撃対象になった時代に、開発環境とCI/CDについて考えていること https://zenn.dev/catatsuy/articles/e2fc71d810613a
  * nginx-buildを使ってnginxでECHを有効化する方法 https://zenn.dev/catatsuy/articles/bd8d6432a3e975
  * Let's Encryptの短期証明書はかなり厳しいのでARI対応クライアントを使った方がよい https://zenn.dev/catatsuy/articles/2ac24bccb4b7d1
  * Goで安全に既存ファイルを更新したり再生成する方法 https://zenn.dev/catatsuy/articles/20833f8b9d5b34
  * MySQLが好きな私が、今はPostgreSQLを勧めたい理由 https://zenn.dev/catatsuy/articles/f3721135c6f8f6
  * memcachedは終わってない：単純なKVキャッシュとしての強さ https://zenn.dev/catatsuy/articles/50d77952394b9f
  * ソースコード改竄検知ツールkekkaiの設計と導入・運用 | PR TIMES 開発者ブログ https://developers.prtimes.com/2025/09/22/kekkai-design-and-deployment/
  * ECH時代のインターネット検閲とその運用的課題 https://zenn.dev/catatsuy/articles/3b1e07e674c875
  * ChatGPT APIを活用したGitHub Pull Request自動レビューの実践 | PR TIMES 開発者ブログ https://developers.prtimes.com/2024/10/16/automating-github-pr-reviews-with-chatgpt-api/
  * 政府によるインターネットの検閲とSNIについて - catatsuy - Medium https://catatsuy.medium.com/政府によるインターネットの検閲とsniについて-5339da2fad7c
  * これからドンドン使われていくSNIについて – catatsuy – Medium https://catatsuy.medium.com/これからドンドン使われていくsniについて-511e42254611

## メディア記事

* ほんの数行でも、自分のコードが世界を変えられる！ Webサービスに魅せられた20代で技術的に諦めなかったこと - Findy Engineer Lab - ファインディエンジニアラボ https://engineer-lab.findy-code.io/prtimes-catatsuy
  * インタビュー記事
* いちエンジニアからPR TIMES CTOへ。金子さんのキャリアアップ転職“1カ月目”に見る、「メンバーの不安を取り除く視点」の重要性 - エンジニアtype | 転職type https://type.jp/et/feature/19168/
  * インタビュー記事
* 凄腕エンジニアも負ける学生の強さ。『ISUCON11』では勝ち筋をどう見いだす？ - エンジニアtype | 転職type https://type.jp/et/feature/17208/
  * インタビュー記事
* 完全HTTPS化のメリットと極意を大規模Webサービス――ピクシブ、クックパッド、ヤフーの事例から探る：大規模HTTPS導入Night - ＠IT https://atmarkit.itmedia.co.jp/ait/articles/1707/13/news010.html
  * HTTPS化についてヤフー・クックパッド・ピクシブが語る！ - 大規模HTTPS導入Night - connpass https://pixiv.connpass.com/event/57970/

## 技術領域・専門性

  * Webパフォーマンス：CDN、リバースプロキシ、キャッシュ、HTTP圧縮、画像配信
  * ネットワーク・プロトコル：HTTP/1.1・HTTP/2・HTTP/3、TLS、DNS
  * インフラ・SRE：Linux、オンプレミス、AWS、nginx、データベース、ログ基盤
  * セキュリティ：認証認可、セキュリティ診断対応、ファイル改竄検知
  * 技術マネジメント：技術選定、システム刷新、開発組織のマネジメント、開発生産性の改善

### プログラミング言語

  * Go
    * ISUCONのベンチマーカー
    * ISUCON参照実装作成
    * 広告配信サーバー開発
    * OSSの開発・メンテナンス（nginx-build、notify_slack、kekkai、lls、cacheなど）
  * PHP
    * pixivの開発で主に利用
    * PHP7.1化も担当
    * pixivFANBOXのリリース、内部実装の見直しなど、アプリケーションの実装を多数担当
  * Ruby
    * Ruby on Railsのアプリケーションサーバーの運用を担当
    * 社内ISUCONの初期実装に利用
    * 社内プログラミング研修に利用（その後書籍化）
    * Ruby on Rails製のGitLabへのContribute経験あり
      * GitLabのスロークエリを駆逐するマージリクエストを送りました - catatsuyとは https://catatsuy.hateblo.jp/entry/2015/06/16/234243
    * fluentdのpluginへのContribute経験あり
      * fluent-plugin-mysqlへの変更が全部取り込まれました – Tatsuya Kaneko – Medium https://catatsuy.medium.com/fluent-plugin-mysqlへの変更が全部取り込まれました-cfde4526d28b
  * JavaScript
    * ログイン基盤作成に使用
      * ポップアップウィンドウを使用してログイン基盤を作るときにハマるJavaScriptのポイント - Qiita https://qiita.com/catatsuy/items/babce8726ea78f5d25b1
    * 配信広告の挙動調査などで利用
