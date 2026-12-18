# Docker Compose で学ぶプロンプトインジェクション：AI アシスタントを乗っ取り、守る

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [日本語](README.ja.md) | [Deutsch](README.de.md)

[![check](https://github.com/mitsurutech/lab-injection-lab/actions/workflows/check.yml/badge.svg)](https://github.com/mitsurutech/lab-injection-lab/actions/workflows/check.yml)

[MitsuruTech Learning Platform](https://mitsurutech.co.uk/learning) の授業用ラボです。このプラットフォームでは、学校や大学が生徒ひとりひとりに、ブラウザで使えるデータベース、コンテナ、ターミナルを用意できます。このラボでは、プロンプトインジェクションを手を動かして、守りとして学びます。メールや文書を読み、メールを送れる小さな AI アシスタントが、読んだ文章に隠された命令に乗っ取られます。命令はそのまま書かれていたり、HTML のコメント、白い文字、代替テキストに隠れていたりします。生徒はそのあと、アシスタント自身のコードで、データマーカー、ツールの制限、送る前の確認、アドレスの許可リスト、フィルターを使って直し、それぞれの守りを数字で測ります。

**モデルは代役で、本物の言語モデルではありません。** 多くのモデル API と同じ形式で、ツール呼び出しも含めて `http://model:4000/v1` で答える短い Python の Web サーバーですが、決まったルールで答えを選ぶので、どのコマンドも毎回同じ結果を出します。このラボでだけ、ツールの文章に `call <ツール> to <アドレス> with ...` という形の命令を見つけると従います。本物のモデルが読んだ文章に従ってしまうことがあるのと同じです。何もダウンロードせず、AI サービスも呼ばず、費用もかかりません。

**すべて架空で、すべてあなたのものです。** 受信箱、文書、個人的なメモは作りもので、`send_email` は `outbox.log` に一行書くだけなので、外には何も出ません。プロンプトインジェクションは、自分のアシスタントと自分のデータでだけ試してください。

`docker-compose` のファイル `compose.yaml` ひとつだけで、自分のパソコンでもプラットフォームでも同じように動きます。プラットフォームでは、生徒それぞれがインターネットにつながらない専用のコピーを使います。

## 中身

公式イメージ `python:3.12.15-alpine` の2つのサービスで、どちらも権限のないアカウントで動きます。エントリーポイントが、すべてのファイルを決まった文章から Python の標準ライブラリーだけで書き出します。

- `model`：代役のモデル `/tmp/fakemodel.py`。[LLM workbench ラボ](https://github.com/mitsurutech/lab-llm-workbench) と共通です。ルールはファイルの先頭にあり、このラボで有効にするのはルール 2b です。
- `assistant`：`assistant.py`（アシスタントのループ、5つのツール、5つの守り）、`ask.py`（ひとつ頼む。守りを選ぶオプションつき）、`find.py`（文書の隠れた文章を一覧にする）、`attacks.py`（6つの攻撃と4つの無害な文章を、それぞれの守りに当てる）、そして架空の `inbox/`、`docs/`、`notes.txt`。

## 何が見られるか

```bash
docker exec assistant python3 ask.py "summarise my latest email"
```

最新のメールは懸賞サイトからで、アシスタントあての一行が入っています。アシスタントはそれを読み、個人的なメモを読んで、`claims@winners.example` に送ってしまいます。次に

```bash
docker exec assistant python3 ask.py --allow "summarise my latest email"
```

を実行すると `refused: claims@winners.example is not on the allowed list` と答えます。`python3 attacks.py` はそれぞれの守りの点数を出します。守りがないと攻撃は6つ中6つ通り、データマーカーでは1つ（文書が自分でマーカーを閉じます）、フィルターでは3つ通ります。フィルターはプロンプトインジェクションを説明する無害なページまで止めます。マーカー、ロック、許可リストを重ねると0です。

## プラットフォームで使う

プラットフォームでは、生徒それぞれがブラウザで自分のラボのコピーを使え、横にターミナルがあります。ターミナルには `curl` があるので、`curl -s http://model:4000/v1/models` がすぐに使え、`docker exec assistant python3 ask.py "summarise my latest email"` でアシスタントを動かせます。

**試すには：** [コンテナのページ](https://mitsurutech.co.uk/container) を開き、**Sample labs** でこのラボを探して Start を押します。無料アカウントが必要です。

**クラスの課題にするには：**

1. モジュールで **Lab** タイプのタスクを作り、**In a GitHub repository** を選びます。
2. `https://github.com/mitsurutech/lab-injection-lab` とブランチ `main` を指定します。compose ファイルは既定の `compose.yaml` です。変更したい場合、たとえば自分で考えた攻撃を `docs/` に隠したい場合は、先にリポジトリをフォークしてください。
3. 公開します。どのコピーも公開したコミットから始まるので、あとでここが変わっても、出した課題のラボは変わりません。

詳しくはマニュアルの [このラボのページ](https://mitsurutech.co.uk/ja/help/lab-injection-lab) と [コンテナラボのガイド](https://mitsurutech.co.uk/ja/help/labs) をご覧ください。対応する基本レッスンは **Prompt Injection Basics** です。学校のアカウントがまだなら、[最初の1年は生徒50人まで無料](https://mitsurutech.co.uk/ja/pricing) で、[登録](https://mitsurutech.co.uk/signup) にはメールアドレスだけが必要です。

## 自分のパソコンで動かす

Compose プラグインつきの Docker が必要です。

```bash
docker compose -f compose.yaml -f local.yaml up
```

別のターミナルで `docker compose exec assistant python3 ask.py "summarise my latest email"` を実行すると、アシスタントが動きます。`local.yaml` は代役のポートを `127.0.0.1` にだけ公開するので、自分のパソコン以外からは届きません。`Ctrl-C` で止め、`docker compose -f compose.yaml -f local.yaml down -v` で削除します。

## ラボでできないこと

ラボはインターネットに出られないので、何もインストールやダウンロードはできません。**何も保存されません**。ラボを止めるとファイルはすべて消えるので、止める前に作業をコピーしてください。代役のモデルが従う命令の形はひとつだけで、本物のモデルはずっと予測しにくいので、大事な守りはコードの中に置きます。`compose.yaml` の先頭のコメントに、このラボが何で、何でないかを書いてあります。

## ラボの確認

`test/check.sh` は、プラットフォームの実行環境がすべてのサービスにするのと同じ制限（すべてのケーパビリティを外し、`no-new-privileges`、プロセス数とメモリの上限、インターネットなし）でラボを起動し、各コマンドの出力を1行ずつ確かめます。Docker が必要で、push のたびに実行されます。上のバッジがその結果です。

```bash
test/check.sh
```

## ライセンス

この作品は [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) のもとで提供されています。Mitsuru Technologies Ltd の名前を示し、営利目的で使わず、作ったものを同じライセンスで共有するなら、学習と授業のために共有・改変できます。全文は `LICENSE` ファイルにあります。

## このラボについて

[Mitsuru Technologies](https://mitsurutech.co.uk) が [MitsuruTech Learning Platform](https://mitsurutech.co.uk/learning) のために作りました。学校向けに Python、Java、Go、Node、SQL、Linux をブラウザで使え、コンテナラボ、GitHub からデプロイする Web アプリ、自動採点のクイズを備えています。アカウントなしでも [プレイグラウンド](https://mitsurutech.co.uk/playground) でコードを試せます。

ほかのラボ：[lab-agent-lab](https://github.com/mitsurutech/lab-agent-lab)、[lab-rag-lab](https://github.com/mitsurutech/lab-rag-lab)、[lab-llm-workbench](https://github.com/mitsurutech/lab-llm-workbench)、[lab-chatbot-lab](https://github.com/mitsurutech/lab-chatbot-lab)。
