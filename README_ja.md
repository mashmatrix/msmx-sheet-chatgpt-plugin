# Mashmatrix Sheet プラグイン（ChatGPT 用）

- [README (English)](./README.md)

ChatGPT デスクトップアプリから、会話で [Mashmatrix Sheet](https://www.mashmatrix.co.jp/) を操作するためのプラグインです。普段の言葉で依頼すると、ChatGPT が、開いているブックとシートを操作します。

## 依頼できること

- 画面のブック、シート、レコードを読み取り、質問に答える
- ブックを開く、シートを切り替える
- シートのレコードをソートする、フィルタをかける、行をグループ化する
- 条件付き書式を追加・削除し、条件に合うレコードに色を付ける
- 注目したいレコードをハイライトする、選択する
- 複数のレコードのセルの値をまとめて編集する（ルックアップの列を含む）。編集は、「保存」が押されるまで未保存のまま残ります

プラグインは、ChatGPT に次のことを伝えます。

- どの依頼が Mashmatrix Sheet で扱うものか
- Mashmatrix Sheet を内蔵ブラウザで開く方法
- 画面のクリックや文字の読み取りではなく、Mashmatrix Sheet が提供するツールで操作すること
- 「保存」と「元に戻す」は、保存を頼まれた場合も、利用者に任せること

## 前提

- ChatGPT デスクトップアプリ
- Salesforce 組織に Mashmatrix Sheet 39.0 以降がインストールされていること
- Mashmatrix Sheet の管理コンソールで、**AI エージェント連携**（「ブラウザ内の AI エージェントによる Mashmatrix Sheet の操作を許可（WebMCP）」）が有効であること。Salesforce の管理者にご確認ください。

## インストール

次のどちらかの方法で、ChatGPT デスクトップアプリにプラグインを追加します。アプリの画面はバージョンによって変わるため、操作の手順は [ChatGPT のプラグインのドキュメント](https://learn.chatgpt.com/docs/plugins)を参照してください。

### このリポジトリから

このリポジトリをプラグインのマーケットプレイスとして追加し、**Mashmatrix Sheet** をインストールします。

```text
mashmatrix/msmx-sheet-chatgpt-plugin
```

### ZIP ファイルから

[最新のリリース](https://github.com/mashmatrix/msmx-sheet-chatgpt-plugin/releases/latest)から `mashmatrix-sheet.zip` をダウンロードし、プラグインとしてアップロードします。更新するときは、新しいリリースの ZIP ファイルをアップロードします。

## 使い方

ChatGPT に、レコードについて依頼します。例:

- 商談のシートを、金額の大きい順にソートして
- 今月完了予定で、次のステップが空の商談に色を付けて
- 選択した行の完了予定日を変更して。保存は自分でします

ChatGPT が、内蔵ブラウザで Mashmatrix Sheet を開きます。どの Salesforce 組織を開くかが分からないときは、アドレスを尋ねます。ログイン画面が出たら、ご自身でログインしてください。

## 補足

- 編集したセルは、「保存」が押されるまで未保存のまま画面に残ります。ChatGPT には、頼まれた場合も含めて「保存」と「元に戻す」を押さないよう指示しています。ただし、これは保証ではありません。ChatGPT は利用者と同じ画面を操作するため、押してしまうことがあります。保存する前に、必ずご自身で編集内容を確認してください。
- Lightning のページで Mashmatrix Sheet を開いている場合、ChatGPT は新しいタブで開き直して操作します。Lightning のページで選んでいた行や、未保存の編集は、引き継がれません。
- どのシートのことか分からない依頼（「このシートを整理して」など）では、Mashmatrix Sheet が使われないことがあります。「Mashmatrix Sheet の」と添えて依頼してください。
- ブックやシートの作成、列の追加はできません。Mashmatrix Sheet で行ってください。
- 組織でツールが使えないときは、ChatGPT はその旨を伝えて止まります。

## ライセンス

[MIT](./LICENSE)
