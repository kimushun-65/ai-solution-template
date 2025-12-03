---
theme: default
background: https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=1920
title: AI Solution Template
info: |
  ## AI Solution Template
  StarUp開発の新たなスタンダード
class: text-center
highlighter: shiki
drawings:
  persist: false
transition: slide-left
mdc: true
---

# AI Solution Template

StarUp開発の新たなスタンダード

<div class="pt-12">
  <span class="px-2 py-1 rounded text-sm opacity-75">
    Create by Tanaka, Chigusa, Kimura
  </span>
</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  目次
</h1>

<div class="grid grid-cols-2 gap-8">

<div class="p-6 bg-slate-100 rounded-lg border-t-4 border-sky-500">

### 01. Introduction

- テンプレートの概要
- 開発の背景と目的

</div>

<div class="p-6 bg-slate-100 rounded-lg border-t-4 border-sky-500">

### 02. Significance

- コスト削減
- ナレッジ共有
- 品質保証

</div>

<div class="p-6 bg-slate-100 rounded-lg border-t-4 border-sky-500">

### 03. Architecture

- Backend (Onion Arch)
- Frontend (FSD)
- Infrastructure (AWS CDK)

</div>

<div class="p-6 bg-slate-100 rounded-lg border-t-4 border-sky-500">

### 04. Usage

- 利用ガイドライン
- 導入手順

</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">2</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  Purpose
</h1>

<div class="flex items-center justify-center h-80">
  <div class="text-center">
    <div class="w-24 h-1 bg-sky-500 mx-auto mb-8"></div>
    <div class="text-2xl leading-relaxed max-w-2xl mx-auto">
      本スライドの目的は、<br>
      AI-Solution Templateの<br>
      <span class="font-bold text-sky-600">「意義・中身・使い方」</span>を<br>
      深く理解してもらうこと
    </div>
  </div>
</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">3</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  このテンプレートについて
</h1>

<div class="grid grid-cols-2 gap-8">

<div>

### StarUpの未来を創る基盤

田中、千種、木村の3名が設計・開発した。これからのStarUpの開発における「スタンダード」となることを目指したレポジトリである。

<div class="mt-6">

**Evolutionary:**

これは完成形ではない。StarUpのエンジニアの成長、技術の進歩とともに、このテンプレートも進化し続ける。

</div>

</div>

<div class="flex items-center">
  <img src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?w=600" class="rounded-lg shadow-lg" />
</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">4</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  意義 1: コスト削減
</h1>

<div class="grid grid-cols-2 gap-8">

<div>

### 無駄なセットアップを排除

案件ごとに発生する「環境構築」や「Linter, CI/CD, Docker」といった初期設定の繰り返し作業を極限まで排除する。

面倒な0→1の立ち上げをスキップし、プロジェクト開始初日からビジネスロジックの実装という「価値創出」に着手できる。

</div>

<div class="flex items-center">
  <img src="https://images.unsplash.com/photo-1516321497487-e288fb19713f?w=600" class="rounded-lg shadow-lg" />
</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">5</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  意義 2: ナレッジの共有
</h1>

<div class="grid grid-cols-2 gap-8">

<div class="flex items-center">
  <img src="https://images.unsplash.com/photo-1552664730-d307ca884978?w=600" class="rounded-lg shadow-lg" />
</div>

<div>

### 属人化の排除と標準化

技術スタックとディレクトリ構成をStarUp標準として統一する。

- **直感的な構造:** どのプロジェクトを見ても「どこに何があるか」が即座にわかる
- **迅速なオンボーディング:** メンバーの入れ替わりやスポット参画時のキャッチアップコストを劇的に下げる
- **チーム力向上:** チーム全体でのナレッジ共有を加速させる

</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">6</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  意義 3: 品質の保証
</h1>

<div class="grid grid-cols-2 gap-8">

<div>

### 一定水準以上の成果物を

個人のスキルレベルに依存せず、StarUpとして担保すべき品質基準を最初からクリアした状態で開発をスタートできる。

<div class="mt-6">

- ✅ セキュリティ設定済み
- ✅ AWSのベストプラクティス適用
- ✅ 拡張性のあるアーキテクチャ

</div>

</div>

<div class="flex items-center">
  <img src="https://images.unsplash.com/photo-1563986768609-322da13575f3?w=600" class="rounded-lg shadow-lg" />
</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">7</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  利用ガイドライン & 技術選定
</h1>

<div class="grid grid-cols-2 gap-8">

<div class="p-6 bg-slate-100 rounded-lg border-t-4 border-slate-800">

### 前提条件

本テンプレートは、以下の状態のプロジェクトに最適である。

- **要件定義完了:** 「何を作るか」が決まっている
- **開発着手前:** 詳細設計や実装はこれから行う（Greenfield Project）

</div>

<div class="p-6 bg-slate-100 rounded-lg border-t-4 border-slate-800">

### Core Tech Stack

- **Frontend:** Next.js, FSD (Feature-Sliced Design)
- **Backend:** FastAPI (Python), Onion Architecture
- **Infrastructure:** AWS (CDK)
- **Database:** PostgreSQL

</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">8</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  Backend: Onion Architecture
</h1>

<div class="grid grid-cols-2 gap-6">

<div>

**依存ルール:** 外側→内側のみ。内側は外側を知らない。

<div class="mt-4 space-y-2 text-sm">

| Layer | 役割 |
|-------|------|
| **Domain** | Entity, Value Object, Repository Interface |
| **Application** | UseCase, DTO (Pydantic Schema) |
| **Infrastructure** | Repository実装, DB Model, 外部連携 |
| **Presentation** | API Endpoint, DI |

</div>

</div>

<div class="flex items-center justify-center">

```mermaid {scale: 0.55}
graph TB
    subgraph "Presentation"
        A[API Endpoints]
    end
    subgraph "Infrastructure"
        B[Repository Impl]
    end
    subgraph "Application"
        D[Use Cases]
    end
    subgraph "Domain"
        F[Entities]
        H[Repository IF]
    end
    A --> D
    B --> H
    D --> F
    D --> H
```

</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">9</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  Frontend: FSD Architecture
</h1>

<div class="grid grid-cols-2 gap-6">

<div>

**依存ルール:** 上位→下位のみ。下位は上位を知らない。

<div class="mt-4 space-y-2 text-sm">

| Layer | 役割 |
|-------|------|
| **App** | ルーティング、グローバル設定 |
| **Pages** | ページ構成 |
| **Widgets** | 複合UIブロック（Header等） |
| **Features** | ビジネスロジック、Hooks |
| **Entities** | ドメインモデル、API通信 |
| **Shared** | 共有UI、ユーティリティ |

</div>

</div>

<div class="flex items-center justify-center">

```mermaid {scale: 0.55}
graph TB
    A[App] --> B[Pages]
    B --> C[Widgets]
    C --> D[Features]
    D --> E[Entities]
    E --> F[Shared]

    style A fill:#0ea5e9,color:#fff
    style B fill:#38bdf8,color:#fff
    style C fill:#7dd3fc,color:#000
    style D fill:#bae6fd,color:#000
    style E fill:#e0f2fe,color:#000
    style F fill:#f0f9ff,color:#000
```

</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">10</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  Infrastructure: 4-Layer CDK
</h1>

<div class="grid grid-cols-2 gap-8">

<div>

### セキュアでスケーラブルな構成

- ✅ **Layer 1 (Construct):** 単一AWSリソースの抽象化。セキュアなデフォルト設定を内包する
- ✅ **Layer 2 (Resource):** 複数リソースを組み合わせた機能単位（Network, DB等）
- ✅ **Layer 3 (Stack):** デプロイ単位。変更頻度に応じてBackend, Frontend, Data等を分離する
- ✅ **Layer 4 (App):** プロジェクト全体構成

</div>

<div class="flex items-center">
  <img src="https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=600" class="rounded-lg shadow-lg" />
</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">11</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  CI/CD & Automation
</h1>

<div class="grid grid-cols-2 gap-8">

<div>

### 自動化による品質維持

GitHub Actionsを活用し、開発フローに自動化を組み込んでいる。

- **アーキテクチャチェック:** オニオンアーキテクチャやFSDの依存ルール違反を自動検知する
- **Lint & Test:** コード品質を維持する
- **デプロイフロー:** 自動デプロイと手動承認デプロイを選択可能

</div>

<div class="flex items-center">
  <img src="https://images.unsplash.com/photo-1618401471353-b98afee0b2eb?w=600" class="rounded-lg shadow-lg" />
</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">12</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  導入手順 (Getting Started)
</h1>

<div class="space-y-6">

<div class="flex items-start gap-4">
  <div class="w-10 h-10 rounded-full bg-sky-500 text-white flex items-center justify-center font-bold flex-shrink-0">1</div>
  <div>
    <div class="font-bold text-lg">クローン & 新規リポジトリ作成</div>
    <div class="text-slate-600">テンプレートをクローンし、新しいgitリポジトリとして初期化する</div>
  </div>
</div>

<div class="flex items-start gap-4">
  <div class="w-10 h-10 rounded-full bg-sky-500 text-white flex items-center justify-center font-bold flex-shrink-0">2</div>
  <div>
    <div class="font-bold text-lg">不要なスタックの削除</div>
    <div class="text-slate-600">プロジェクト要件に合わせて、使わない機能を削除しスリム化する</div>
  </div>
</div>

<div class="flex items-start gap-4">
  <div class="w-10 h-10 rounded-full bg-sky-500 text-white flex items-center justify-center font-bold flex-shrink-0">3</div>
  <div>
    <div class="font-bold text-lg">設計情報の確定</div>
    <div class="text-slate-600">DB設計(ER図)、API設計、インフラ構成図を作成する</div>
  </div>
</div>

<div class="flex items-start gap-4">
  <div class="w-10 h-10 rounded-full bg-sky-500 text-white flex items-center justify-center font-bold flex-shrink-0">4</div>
  <div>
    <div class="font-bold text-lg">実装 & カスタマイズ</div>
    <div class="text-slate-600">Domain層から順にビジネスロジックを実装し、CDKでデプロイする</div>
  </div>
</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">13</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  まとめ
</h1>

<div class="grid grid-cols-2 gap-8">

<div class="p-6 bg-slate-100 rounded-lg border-t-4 border-sky-500">

### AI Solution Templateとは

StarUp開発の「スピード」「品質」「ナレッジ」を最大化するための、進化する標準レポジトリである。

</div>

<div class="p-6 bg-slate-100 rounded-lg border-t-4 border-sky-500">

### Next Actions

新規プロジェクト立ち上げ時は、まずこのテンプレートをCloneすることから始める。改善点は積極的にフィードバックし、共に育てていく。

</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">14</div>

---
layout: default
---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<h1 class="flex items-center gap-0 text-4xl font-bold mb-10">
  <span class="w-2 h-12 bg-sky-500 mr-4"></span>
  フィードバックのお願い
</h1>

<div class="grid grid-cols-2 gap-8">

<div>

### 共に育てていく

このテンプレートは発展途上である。実際に案件で使用してみて、以下のような点があればフィードバックをお願いしたい。

- ここが使いづらかった
- この設定は最初から入れておいてほしい
- ドキュメントのここが分かりにくかった

**改善の積み重ねがStarUpの力になる**

</div>

<div class="flex flex-col justify-center">

<div class="p-6 bg-sky-50 rounded-lg border-2 border-sky-500 text-center">

### フィードバック先

<div class="mt-4 text-lg">

[Notionページ](https://www.notion.so/2b74f9d89717800a8424c6a169975515?v=2b74f9d89717804c97f2000caf0b5e70)

</div>

<div class="mt-2 text-sm text-slate-500">
↑ こちらに追記してください
</div>

</div>

</div>

</div>

<div class="absolute bottom-4 right-6 text-slate-400 text-sm">15</div>

---
layout: center
class: text-center
background: https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=1920
---

<div class="bg-white/90 rounded-full w-80 h-80 flex flex-col items-center justify-center mx-auto shadow-2xl">

# Q&A

<div class="text-slate-600 mt-4">ご清聴ありがとうございました</div>

</div>

<div class="absolute bottom-4 right-6 text-white text-sm">16</div>
