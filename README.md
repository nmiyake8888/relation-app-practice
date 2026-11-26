# relation-app-practice

## 概要
COACHTECH 教材 Tutorial 9-5「リレーション ハンズオン演習」で作成した成果物です。
LaravelのEloquent ORMを使用して、投稿とコメント、投稿とタグを関連付けたブログシステムを作成しました。投稿一覧・詳細の表示や、タグによる投稿の絞り込み機能を実装しています。

## 使用技術
- PHP 8.2
- Laravel 10.x
- Eloquent ORM（hasMany / belongsTo / belongsToMany）
- MySQL
- Laravel Sail
- Docker
- Blade

## 学んだこと
- 1対多（hasMany / belongsTo）と多対多（belongsToMany）のリレーションを定義し、テーブル同士のデータを関連付ける方法
- リレーションを利用することで、投稿に紐づくコメントやタグを簡単に取得できること
- Eager Loading（with / withCount）を使用して、N+1問題を防ぎながら関連データを効率よく取得する方法や、whereHas()を使ったリレーション先のデータによる絞り込み方法

## 動作確認
DockerおよびLaravel Sailを起動し、以下のURLにアクセスして動作を確認できます。
- http://localhost/posts：投稿一覧の表示、コメント数・タグの確認
- http://localhost/posts/{id}：投稿詳細とコメント一覧の表示
- http://localhost/posts?tag=Laravel：タグによる投稿の絞り込み
※ テストデータはLaravel Tinkerを使用して作成しています。