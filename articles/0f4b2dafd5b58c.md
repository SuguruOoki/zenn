---
title: "iPadでVSCodeを運用する"
emoji: "🤖"
type: "tech"
topics: []
published: false
---

# 概要

iPad自体をサーバーとして見立てて、VSCodeを立ててみました。
補完も効くし、速度だけの問題なのでは？と思っています。


# セットアップ

採用するにあたって、まずは、iPad自体をサーバーとして機能するようにせねばなりません。
iSHというアプリがありまして、そちらではなんとうまくすれば、ターミナル自体が利用可能です。
ただし、bashではなく、ashなので、コマンドは apk add になります。
yum installや apt-get install ではないので悪しからず。