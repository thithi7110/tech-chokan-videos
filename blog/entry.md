今日のITニュースは、ファミマの印刷アプリの情報漏えいの恐れ、1Passwordへの侵入のきっかけになった偽の採用面接、Anthropicの新言語「Rattle」など全17本です。

[https://youtu.be/8rsaK7qvpyo:embed]

## 今日やること

- セコム系・JPRSのサーバー証明書を使っているなら、発行元を確かめて今日のうちに入れ替える
- Keycloakは26.8.3へ、SonicWallのSMA1000は12.4.3-04052以降へ更新する
- ファミマの印刷アプリを11/30〜12/16に使ったなら、何を送ったかを思い出し、不審な連絡に注意する

## 1. ファミマの印刷アプリ、36万件漏えいか

**何が起きた**：ファミリーマートとシャープマーケティングジャパンは、スマホアプリ「ファミマネットワークプリント」が不正アクセスを受けたと発表しました。印刷番号と縮小画像、36万5303件が漏れた恐れがあります。複数ページの書類で写るのは最初の1ページだけです。

**誰に関係する**：11月30日14時47分から12月16日11時40分までに、アプリから書類を送った人。店頭でのコピーとWeb版は対象外です。

**今日やること**：送った書類を思い出し、名前や連絡先が載っていたなら、不審な連絡に注意してください。

出典：[ファミマの印刷アプリに不正アクセス（MediaDogs）](https://mediadogs.jp/2026/12/18/familymart-network-print-data-leak/)、[NHK（はてブ56）](https://news.web.nhk/newsweb/na/nd-20261218de93978)

## 2. 1Password侵入、始まりは偽の採用面接

**何が起きた**：1Passwordが、11月の侵入の経緯を公表しました。開発者が偽の採用面接の課題コードを私物のPCで動かして感染し、SSHでつながっていた会社の端末、GitHub、本番へと侵入が進みました。顧客の名前やメールアドレスが盗まれましたが、保管庫の中身は取られていないと説明しています。

**誰に関係する**：1Password.com（米国の環境）の利用者と、私物のPCから仕事の端末につなぐことがある開発者。

**今日やること**：私物のPCから会社の端末につながる設定が残っていないか、承認なしで本番に公開できないかを確かめます。

出典：[1Password links November security breach to fake job interview（BleepingComputer）](https://www.bleepingcomputer.com/news/security/1password-links-november-security-breach-to-fake-job-interview/)

## 3. AIのコードを証明する新言語「Rattle」

**何が起きた**：Anthropicが、Rustに似た新しい言語「Rattle」をGitHubで公開しました。プログラムが仕様どおりに動くことを、数学的に証明するための言語です。研究用の試作で、保守はしないと明記されています。

**誰に関係する**：AIにコードを書かせていて、確認のしかたに悩んでいる人。

**今日やること**：本番では使えません。仕様を先に書いて機械に確かめさせる考え方を知る材料として、説明書きを読んでみてください。

出典：[Anthropic Releases Rattle（officechai）](https://officechai.com/ai/anthropic-releases-rattle-a-rust-like-language-built-to-prove-ai-written-code-is-correct/)

## 4. サーバー証明書が今日一斉に失効、一部は22日へ（要対応）

**何が起きた**：セコムトラストシステムズの仕組みで発行された証明書が、12月19日に失効します。JPRSは、9時時点で入れ替えが済んでいない従来版について、失効を22日まで延ばすと発表しました。人命や重要インフラに影響が出る恐れがあるためです。

**誰に関係する**：セコム系やJPRSの証明書を使うサイトとシステムの担当者。

**今日やること**：証明書の発行元を確かめ、対象なら延期を待たずに入れ替えます。

出典：[サーバ証明書の一斉失効、一部を22日に延期（ITmedia NEWS・はてブ30）](https://www.itmedia.co.jp/news/article/2612/18/2000004197/)

## 5. えきねっと、JRE ID 1万3336人分が漏えい

**何が起きた**：JR東日本の「えきねっと」が不正アクセスを受け、ログインに使うJRE ID（メールアドレスなど）が漏れました。JRE IDでのログインは停止中で、乗車用の「えきねっとQチケ」も表示できません。

**誰に関係する**：JRE IDでえきねっとを使っている人。

**今日やること**：週末に乗るなら、出発前に公式サイトで乗り方とログイン方法を確かめてください。

出典：[「えきねっと」への不正アクセスでJRE IDが漏えい（INTERNET Watch・はてブ139）](https://internet.watch.impress.co.jp/docs/news/2166125.html)

## 6. Keycloak、他人の管理者権限を奪える弱点（要対応）

**何が起きた**：社内のログインをまとめるKeycloakに、別の利用者や管理者になりすませる弱点（CVE-2026-127227）が見つかりました。攻撃の手順を示すコードも公開されています。

**誰に関係する**：外部サービスのアカウントでログインできる設定にしている現場。

**今日やること**：26.8.3へ更新します。Red Hat版は26.4.19、RH-SSOは7.6.15で直っています。

出典：[Ostorlab](https://blog.ostorlab.co/keycloak-broker-account-takeover-cve-2026-127227.html)、[Outpost24](https://outpost24.com/blog/keycloak-cve-2026-127227-who-is-exposed/)（HN 370pt）

## 7. ジモティー、名前と生年月日で会員とわかる仕様

**何が起きた**：名前と生年月日を入力すると、一致した会員の表示名が出る仕様が悪用され、9351人分が漏えいしました。別の弱点で、保存された検索条件も約2000件読み出されています。

**誰に関係する**：ジモティーの利用者と、会員向けサイトの運営者。

**今日やること**：運営者は、登録画面やログイン画面の返事から、登録の有無がわからないか点検します。

出典：[お詫びとお知らせ（ジモティー公式）](https://jmty.co.jp/archives/27260/news_release/)

## 8. Redis社に侵入、配布用の署名鍵を交換（要対応）

**何が起きた**：盗まれたGitHubのトークンで不正な自動処理が追加され、26の顧客データベースのバックアップが盗まれました。配布物の改ざんは見つかっていませんが、署名の鍵は交換されています。

**誰に関係する**：Redis公式のAPT・RPMの配布元からインストールしている人。

**今日やること**：古い鍵を信頼の一覧から削除し、新しい鍵を登録します。

出典：[Redis suffers security breach（BleepingComputer）](https://www.bleepingcomputer.com/news/security/redis-suffers-security-breach-exposing-customer-database-backups/)

## 9. メルカリ、社内用の窓口が外から使える状態に

**何が起きた**：社内の記録を見るためのAPIの一部が、外部からアクセスできる設定になっていました。管理メモに氏名や連絡先などが含まれていた人は7216人です。カード番号やパスワードは含まれていません。

**誰に関係する**：メルカリの利用者と、社内向けのAPIを持つ会社。

**今日やること**：利用者は公式のセルフチェックページを、担当者は社内専用のAPIが外の回線から開けないかを確かめます。

出典：[メルカリ公式](https://about.mercari.com/press/news/articles/20261218_incidentreport/)、[INTERNET Watch（はてブ19）](https://internet.watch.impress.co.jp/docs/news/2166126.html)

## 10. SonicWallの社外接続機器に重大な弱点（要対応）

**何が起きた**：SMA1000シリーズに、ログインせずに機器を乗っ取られる恐れのある弱点が見つかりました。攻撃の試みとみられる動きもあります。

**誰に関係する**：SMA 6210・7210・8200vを使う会社。

**今日やること**：12.4.3-04052以降へ更新します。すぐにできないなら、管理画面とSSHに外からつながらないようにします。

出典：[SonicWall warns of critical SMA1000 flaw（BleepingComputer）](https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-critical-sma1000-flaw-targeted-in-attacks/)

## 11. 年末年始、サービスをあえて止める会社が続く

**何が起きた**：Forkwellは12月29日夜から1月3日朝まで全面停止、カオナビは夜間だけ停止します。国家サイバー統括室とIPAも、止めることを選択肢の一つとして挙げました。

**誰に関係する**：年末年始に監視が手薄になるシステムの担当者。

**今日やること**：休み中に誰も見ないシステムを書き出し、止められるものがないか相談します。

出典：[年末年始は「サービスを止める」（ITmedia NEWS・はてブ130）](https://www.itmedia.co.jp/news/article/2612/18/2000004180/)

## 12. 手元のPCで動くAI、2026年のまとめ

**何が起きた**：ローカルLLMの1年を振り返る記事です。小型のGPUでもコードを書けるモデルが出た一方、RTX 5090は6月の60万円から12月の130万円に上がったと紹介しています。

**誰に関係する**：社外にデータを出さずにAIを使いたい人。

**今日やること**：機材を買う前に、手持ちのPCで小さいモデルを動かしてみます。

出典：[2026年のローカルLLMまとめ（きしだのHatena・はてブ227）](https://nowokay.hatenablog.com/entry/2026/12/18/030822)

## 13. Yahoo!の新規登録、LINE連携は「必須ではない」

**何が起きた**：LINEヤフーが、Yahoo! JAPAN IDの新規登録時にLINE連携を「原則必要にした」とする17日の告知を修正しました。方針の変更ではなく、誤解を招く表現を直したと説明しています。

**誰に関係する**：これからYahoo! JAPAN IDを作る人。

**今日やること**：登録の画面で、連携するかどうかを自分で選んでください。

出典：[「Yahoo! JAPAN ID」新規登録時のLINE連携「必須ではない」（ITmedia NEWS・はてブ155）](https://www.itmedia.co.jp/news/article/2612/18/2000004184/)

## 14. Mistral 5、中身を公開した2つのモデル

**何が起きた**：Mistral AIが、NVIDIAと開発したNanoとFlashを試験公開しました。Nanoは業務用のGPU1枚で動きます。大きな収益を得る会社の利用には条件があります。

**誰に関係する**：自社のサーバーでAIを動かしたい会社。

**今日やること**：性能を比べる前に、自社が利用条件に当てはまるかを読みます。

出典：[Mistral 5 Nano and Flash（Mistral AI・HN 1340pt）](https://mistral.ai/news/mistral-5/)

## 15. AWS、作り直さずに構成の名前を変えられる

**何が起きた**：CloudFormationのスタックに別名を付けられるようになりました。中のリソースには影響せず、古い名前も使えます。追加料金はかかりません。

**誰に関係する**：CloudFormationを長く使っている現場。

**今日やること**：わかりにくい名前のスタックを一つ選び、別名を付けてみます。

出典：[CloudFormation introduces stack alias（AWS）](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudformation-stack-aliases/)

## 16. AI時代でも、土台の知識は学び続ける

**何が起きた**：知識があるから、AIの答えの違和感に気づけるという記事です。すぐ古くなる使い方より、データベースなどの原理を学ぶことを勧めています。

**誰に関係する**：AIに任せる範囲が広がっているエンジニア。

**今日やること**：今週AIに任せた部分を一つ選び、仕組みを自分の言葉で説明してみます。

出典：[AI時代でも学び続ける（note・はてブ128）](https://note.com/suthio/n/n0d5f1fd7ea09)

## 17. DeNA、Mac約2200台のログインを自社製に

**何が起きた**：DeNAが、Macのログイン認証をOktaから自社製の仕組みへ切り替えました。特定の会社への依存を避け、費用を管理しやすくするためです。新しい端末で試してから、既存の端末に広げています。

**誰に関係する**：認証サービスの費用や乗り換えを考えている情シス。

**今日やること**：移行するなら、影響の小さい新しい端末から試します。

出典：[約2200台のMacの認証先を「内製IdP」へ（＠IT・はてブ30）](https://atmarkit.itmedia.co.jp/ait/articles/2612/16/news103.html)

## 今後のイベント

- 12/19(土) JAWS-UG Presents - AI Builders Day 2026（AWS Japan 麻布台オフィス）：[公式サイト](https://jawsug.connpass.com/event/401200/)
- 1/6(水)〜1/8(金) Regional Scrum Gathering Tokyo 2027（ベルサール羽田空港＋オンライン）：[公式サイト](https://2027.scrumgatheringtokyo.org/)
- 1/8(金)〜1/9(土) BuriKaigi 2027（富山国際会議場）：[公式サイト](https://burikaigi.dev/)

## 60秒でわかる図解

[https://youtube.com/shorts/NUQ9rHTKF10:embed]

[https://youtube.com/shorts/Eg_IwA9iGag:embed]

---

TECH朝刊は、エンジニア向けのテックニュースを毎朝6時にYouTubeで届けています。
[チャンネルはこちら](https://www.youtube.com/channel/UCVCr_XoHmUprtcAaychZmZw)
