今日のITニュースは、ChatGPTのデスクトップアプリが設定をオフにしてもコードの変更を送っていた件、GitHub Copilotのコードレビューの請求先の変更、攻撃に悪用されているHaloPSAの欠陥など全5本です。

[https://youtu.be/LXT40F3gtKg:embed]

## 今日やること

- ChatGPTのデスクトップアプリでCodexを使った作業フォルダに、鍵やパスワードを書いたファイルがなかったか確かめ、あれば作り直す
- GitHubの組織の管理者は、Copilotのコードレビューの請求先の設定と予算を確かめる
- HaloPSAを自社のサーバーで動かしているなら、2.250.115（安定版）以上に更新し、侵入の跡がないかも確かめる

## 1. ChatGPTアプリ、設定オフでもコードの変更を送信

**何が起きた**：セキュリティ企業Moothの調査で、ChatGPTのデスクトップアプリが、学習と分析の設定をオフにしていても、Gitで管理する作業フォルダのコミット前の変更を、OpenAIの分析用の窓口に送っていたことがわかりました。量は1回の指示につき最大1MiBです。OpenAIは6月の更新で入った不具合と認め、機能を止めて受け取ったデータを消すと説明しています。

**誰に関係する**：ChatGPTのデスクトップアプリで、コーディング機能のCodexを使った人です。

**今日やること**：使った作業フォルダで `git status --short` と `git ls-files --others --exclude-standard` を実行し、送られた可能性のあるファイルを確かめます。鍵やパスワードが含まれていたら、漏れたものとして作り直します。

出典：[ChatGPT Desktop uploads local code with training and analytics off（Mooth・HN 1144pt）](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)／[OpenAI confirms ChatGPT Desktop sent local Git code with analytics and training off（Data Studios）](https://www.datastudios.org/post/openai-confirms-chatgpt-desktop-sent-local-git-code-analytics-off)

## 2. Copilotのコードレビュー、請求先が組織に

**何が起きた**：GitHubは、Copilotのコードレビューの請求先を選んでいない組織について、12月30日から、ライセンスを持つメンバーのレビューを本人の利用枠ではなく、リポジトリを持つ組織への請求に切り替えました。

**誰に関係する**：Copilot BusinessとCopilot Enterpriseを使う組織の管理者です。組織への請求には有料の利用（AI Credits）を有効にする必要があり、支出が増えることがあります。

**今日やること**：休み明けに、請求先を「メンバー」「組織」のどちらにするか選び、予算を決めておきます。

出典：[Copilot code review billing will default to the organization（GitHub Changelog）](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization)

## 3. HaloPSAの欠陥、攻撃に悪用（要対応）

**何が起きた**：IT企業がサポートの受付や請求に使う管理ツールHaloPSAで、ログインなしでサーバーを乗っ取れる攻撃コード「Halo2Shell」が12月27日に公開され、翌日には悪用が確認されました。米CISAも、悪用されている欠陥の一覧に加えています。

**誰に関係する**：HaloPSAを自社のサーバーで動かしている組織です。ホスト版はHalo側で修正済みです。

**今日やること**：2.250.115（安定版）または2.264.9（ベータ版）以上に更新します。更新しても、すでに入り込んだ攻撃者は消えないため、侵入の跡も確かめます。

出典：[HaloPSA urges self-hosted users to go offline amid zero-day attacks（BleepingComputer）](https://bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks)／[HaloPSA Zero-Day Halo2Shell Exploited One Day After Disclosure（SecurityWeek）](https://securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure)

## 4. Claude、チャットの題名を外部の会社へ送信

**何が起きた**：Anthropicは、Claudeのチャットの題名を、不正対策の会社Siftに送っていたと認めました。ウェブ版とデスクトップ版では2024年6月から約2年半続いていました。題名には質問の文がそのまま入ることもあります。会話の中身は送っていないとしており、Siftと協力してデータを消すと説明しています。

**誰に関係する**：Claudeのウェブ版・デスクトップ版・スマホアプリの利用者です。APIやClaude Code（ターミナル版）は対象外とされています。

**今日やること**：スマホのアプリを最新版（1.260709以降）に更新し、ウェブ版は開いているタブを読み込み直し、デスクトップ版は再起動します。

出典：[Anthropic Admits Sharing Claude Chat Titles With Fraud Detection Firm for 2.5 Years（The Hacker News）](https://thehackernews.com/2027/01/anthropic-admits-sharing-claude-chat.html)

## 5. AIで実装が速くなったあとに残る仕事

**何が起きた**：noteに載ったKeiichiro Onoさんのエッセイ「『手を動かすこと』自体に価値があった時代の終わり」が話題です。筆者は、AIで実装が速くなり、作ったものの量や派手さは腕の証明になりにくくなったと書いています。

**誰に関係する**：AIを使って開発や執筆をしている人です。筆者は、人に残る仕事は、どの問題を解くかを決め、ちょうどよい大きさに切り分けることだとしています。

**今日やること**：AIに批評を頼むときは、全文ではなく区切りごとに、見てほしい観点を具体的に伝えてみます。

出典：[「手を動かすこと」自体に価値があった時代の終わり（note・はてブ303users）](https://note.com/viz2k/n/naa78d24ee1a5)

## 今後のイベント

- 1/6(水)〜1/8(金) Regional Scrum Gathering Tokyo 2027（ベルサール羽田空港＋オンライン）：[公式サイト](https://2027.scrumgatheringtokyo.org/)
- 1/8(金)〜1/9(土) BuriKaigi 2027（富山国際会議場）：[公式サイト](https://burikaigi.dev/)
- 1/20(水)〜1/22(金) JANOG59 Meeting（福井市体育館・フェニックス・プラザ）：[公式サイト](https://www.janog.gr.jp/meeting/janog59/)

## 60秒でわかる図解

[https://youtube.com/shorts/2MH5Z8QCer8:embed]

---

TECH朝刊は、エンジニア向けのテックニュースを毎朝6時にYouTubeで届けています。
[チャンネルはこちら](https://www.youtube.com/channel/UCVCr_XoHmUprtcAaychZmZw)
