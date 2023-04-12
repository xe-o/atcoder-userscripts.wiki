## 概要

AtCoderの開始前のコンテストページへ、A問題のページを開くリンクを追加します。

具体的には `https://atcoder.jp/contests/{コンテストID}/tasks/{コンテストID}_a` を開くリンクを追加します。

ユーザースクリプトマネージャは [Tampermonkey](https://www.tampermonkey.net/index.php) の使用を推奨します。

## インストール

1. ブラウザへ任意のユーザースクリプト管理ツールをインストールします。

   - [Tampermonkey](https://www.tampermonkey.net/) (推奨)
   - [Violentmonkey](https://violentmonkey.github.io/get-it/)

2. [Greasy Fork のページ](https://greasyfork.org/ja/scripts/463845-atcoder-crouch-start) からインストールするか、[Install](https://greasyfork.org/scripts/463845-atcoder-crouch-start/code/AtCoder%20Crouch%20Start.user.js) をクリックして直接インストールします。

## 注意点

- 本スクリプトは、コンテスト開始直前の `F5` や `Ctrl` + `R` の連打を助長するものではありません。過度なリロードは控えましょう。
    - 過度にページをリロードしても、問題の閲覧速度にはほとんど寄与しないと思います。
- 本スクリプトによって開かれたページが、必ずしもそのコンテストにおけるA問題のリンクであるとは保証されません。予告なく問題ページのURL構造が変わることは考えにくいですが、「このスクリプトで開いたページが間違っていて、提出が遅れた！」などの事故に対しては責任を負いかねます。