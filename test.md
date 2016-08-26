<!-- #toc -->
* [test](#test)
* [slack Email appとは](#slack-email-app%E3%81%A8%E3%81%AF)
* [slackとGmail連携の設定の流れ](#slack%E3%81%A8gmail%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%81%AE%E6%B5%81%E3%82%8C)
* [連携できないEmailの条件](#%E9%80%A3%E6%90%BA%E3%81%A7%E3%81%8D%E3%81%AA%E3%81%84email%E3%81%AE%E6%9D%A1%E4%BB%B6)

<!-- /toc -->


以下のファイルには、キャプチャがあります。
https://docs.google.com/spreadsheets/d/1bEED-0cpVoZrBX8u2SzwjphkHHEfpbJioSKrp4g2ofQ/edit?usp=sharing


**slackとGmailは、いい感じに連携できます。**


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




# 連携できないEmailの条件
- 一つのメールのヘッダーとボディが　512kb以上であるとダメ。
- 一つのメールの25mb以上だとダメ。
- １つのメールにつき、最大20の添付ファイル。

連携できないEmailの場合、slackbotのDMに連携できなかった旨のメッセージが来ます。
[シート]表示できないパターンに画面キャプチャがあります。


既存のメールだと、logwatchが「連携できません。」


- 参考URL
  - https://syskey.slack.com/apps/new/A0F81496D-email


test<a id="test"></a>
---
あいうえお
