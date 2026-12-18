# php-form-practice

## 概要
COACHTECH 教材 Tutorial 7-4「フォームとデータ受け渡し ハンズオン演習」で作成した成果物です。
入力→確認→完了の3ステップで動作するユーザー登録フォームを作成しました。
3つのPHPファイルを連携させて、データを受け渡します。

## 使用技術
- PHP 8.x
- HTML5（フォーム要素）

## 学んだこと
- 入力画面では<form action="confirm.php" method="post">を使い、データの送信先と送信方法を定義すること。
- 入力画面から送信されたデータを$_POSTで受け取れるようにすること。
- htmlspecialcharsでXSS対策をすること。（例）<?php echo htmlspecialchars($name, ENT_QUOTES, 'UTF-8'); ?>
- <input type="hidden"で隠しフィールドを作成すること。
- <a href="input.php">最初に戻る</a>

## 動作確認
http://localhost:8000/7-4-3_hands-on/practice/input.phpで
入力画面でお名前・メールアドレス・年齢を入力できること、確認画面に入力内容が正しく表示されること、
「戻る」ボタンで入力画面に戻れること、「登録する」ボタンで完了画面に遷移すること、
完了画面に名前とメールアドレスが表示されることを確認しました。

## 詰まったポイントと解決方法
- 入力画面において<p>や<label>を忘れていた。
- 入力必須項目にrequiredをつけ忘れてた。
- <table border="1">、<tr>、<th>、<td>など知らなかったが、調べたところ、HTMLで表を作成するためのタグと属性だとわかった。
