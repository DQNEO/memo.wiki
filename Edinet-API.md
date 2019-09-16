# Edinet API メモ

https://disclosure.edinet-fsa.go.jp/EKW0EZ0015.html

## 概要

> 平成31年3月17日からEDINETに提出された書類をAPIで取得できるようになりました。
「EDINET API」として、次の2つのAPIを提供しています。
・提出された書類を把握するためのAPI （日付ごとに提出された書類の情報を取得するAPI）
・提供された書類を取得するためのAPI （提出本文書、添付文書等を取得するAPI）

## Call example

提出された書類を把握するためのAPI

https://disclosure.edinet-fsa.go.jp/api/v1/documents.json?date=2019-09-10&type=2
