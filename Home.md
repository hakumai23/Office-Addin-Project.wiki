# Office-Addin-Project wikiへようこそ！
## 目次
* [概要](#概要)
* [開発方法](#開発方法)
## 概要
このプロジェクトは漢文アドインを作るプロジェクトです。
## 開発方法
デバッグ段階ではgithub codespacesを使用します。
> codespacesの使いすぎに注意してください。月９０時間までしか使用できません。

codespacesの使い方については[セットアップ](#セットアップ)で紹介します。
## セットアップ
セットアップ方法には以下の二つがあります。
* [codespacesで開発](#codespacesで開発)
* ローカルで開発
### codespacesで開発
1. まずリポジトリのメイン画面に戻る。
2. 緑色のCodeボタンからCodespacesタブに変えてdevelopを押す。
3. 完了。

***

**実行方法**
1. kanbun-addinディレクトリに移動する。  
`cd kanbun-addin`
2. ビルドする  
`npm run build`
3. zip化する  
`zip -r dist.zip dist/`
4. デプロイする  
あとで書きます。
## ブランチについて
ブランチの管理方法についてはまだ未定です。
ただコミットするときmainはやめて欲しいです。  
ブランチの説明は[こちら](https://github.com/hakumai22/Office-Addin-Project/wiki/ブランチとは？)