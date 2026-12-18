# Catherine English Suite

猫のCatherineと英会話を練習する、2つのブラウザアプリのセットです。

- **Catherine StepUp**（`catherine_stepup.html`）：中学入学レベルから日常英会話の第一歩へ、全45フレーズ・5段階・15レッスン。単語カード並べ替え、ふりがな・訳表示、読み上げとマイク入力（端末依存）。
- **Catherine Talk Pro**（`catherine_talk_pro.html`）：24の生活場面、1日体験、弱点SRS、分析グラフ、アクセント切替（US/UK/AU）。
- `index.html` は入口ページ、`manual.html` は使い方マニュアルです。

## 動作環境

- 最新の Chrome / Edge / Safari。外部CDNには依存しません（オフラインでも画面は開きますが、読み上げ・マイクは端末機能に依存します）。
- 音声認識は端末・ブラウザによって使えない場合があります（特にiPhoneでは不安定なことがあります）。単語カードと文字入力だけでも最後まで進められます。
- 学習記録はブラウザの localStorage にのみ保存され、外部送信されません。
- 料金プラン画面は表示例で、課金は行われません。外部AIサーバーにも接続していません。

## 公開

GitHub Pages（main / root）にそのまま置けます。推奨リポジトリ名：`catherine-english-suite`。
