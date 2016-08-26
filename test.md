目次
---
* slack Email appとは
* slackとGmail連携の設定の流れ
* 連携できないEmailの条件

---

- slackをGmailに連携するとできること
  - Gmailのメールをすべて、slackのチャンネルに通知することができます。
  - Gmailのフィルタによって、slackのチャンネルに通知することができます。

**slackとGmailは、いい感じに連携できます。**

以下のファイルには、slackとキャプチャがあります。  
https://docs.google.com/spreadsheets/d/1bEED-0cpVoZrBX8u2SzwjphkHHEfpbJioSKrp4g2ofQ/edit?usp=sharing


slack Email appとは
---
https://get.slack.help/hc/en-us/articles/206819278-Sending-emails-to-Slack

slack純正のアプリかと思われます。

**Email appsの前提条件：Standard Plan 以上であること。**


slackとGmail連携の設定の流れ
---
slackに転送したいチャンネルを作成する。
↓
作成したチャンネルに、Emailアプリを連携させる
↓
連携させたチャンネルの設定をする。(転送するメールアドレス(slackドメイン)、アイコンなど。)
↓
Gmailの転送設定をする(フィルタも可)
↓
連携させたいチャンネルとGmailを連携する。(確認コード)
↓
Gmailと連携したかどうかを確認をするのに、テストメールを送る
↓
連携したチャンネルに、テストメールが送られることを確認する




連携できないEmailの条件
---
- 一つのメールのヘッダーとボディが　512kb以上であるとダメ。
- 一つのメールの25mb以上だとダメ。
- １つのメールにつき、最大20の添付ファイル。

連携できないEmailの場合、slackbotのDMに連携できなかった旨のメッセージが来ます。
[シート]表示できないパターンに画面キャプチャがあります。


既存のメールだと、logwatchが「連携できません。」


- 参考URL
  - https://syskey.slack.com/apps/new/A0F81496D-email




