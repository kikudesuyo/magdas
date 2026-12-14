# MAGDAS

九州大学が運用する地磁気観測網 **MAGDAS** の観測データから、磁気赤道域の電離圏電流を評価する指数 **EE-index** を算出し、Web 上で可視化・公開するための宇宙天気データベースシステムです。

本リポジトリは修士論文 ([master_thesis](https://github.com/kikudesuyo/master_thesis)) で開発したシステムと解析コードをまとめたものです。

## 目的

- **EE-index の提供**: MAGDAS の観測データから EE-index (EUEL 指数など) を任意の期間・観測点で算出し、プロットとして確認できるようにする。
- **特異型 EEJ の解析**: 磁気赤道と低緯度域の EUEL の強度差が消失する「特異型赤道ジェット電流 (EEJ)」を自動検出し、未発達型・突発型に分類して発生特性を調べる。
- **研究基盤としての公開**: 算出した指数をクイックルックやデータダウンロードで利用できるようにし、磁気赤道域の研究や宇宙天気モニタリングに役立てる。

## 主な機能

| 画面 | 内容 |
| --- | --- |
| EE-index | 指定した期間・観測点の EE-index の算出とグラフ表示 |
| EEJ | 特異型 EEJ の検出結果の確認 |
| Download | 算出結果のダウンロード (日単位・期間指定の zip) |

## ドキュメント

本プロジェクトの包括的なドキュメントは [docs/00_index.md](./docs/00_index.md) にあります。
システム概要、環境構築、アーキテクチャ詳細などはこちらを参照してください。

## リポジトリ構成

- `backend/` : バックエンド (FastAPI、EE-index・特異型 EEJ の計算、統計解析)
- `frontend/` : フロントエンド (React + TypeScript + Vite)
- `docker-compose.yml` : Docker での一括起動用

### 技術スタック

- **backend**: Python 3.12 / FastAPI / NumPy・pandas・SciPy / uv
- **frontend**: React / TypeScript / Vite / Chart.js / Tailwind CSS

## 環境構築

backend のパッケージ管理には uv を使用しています。

#### 1. uv のインストール

```bash
brew install uv
```

#### 2. ライブラリのインストール

```bash
make init
```

## 開発サーバー起動

### ローカル環境での開発

#### バックエンド

```bash
make be-dev
```

#### フロントエンド

```bash
make fe-dev
```

### Docker 環境

```bash
make up
```

起動後、http://localhost:5173 でフロントエンドを確認できます。

## 統計解析を行う場合

統計解析関連の操作は backend ディレクトリで行います。

```bash
cd backend
```

詳細は [backend/README.md](backend/README.md) を参照してください。

## データについて

MAGDAS の生データ (`.mgd` 形式) はリポジトリに含まれていません。ローカルで開発する場合は、管理者にデータの提供を依頼し、`backend/Storage/` 以下に配置してください。
