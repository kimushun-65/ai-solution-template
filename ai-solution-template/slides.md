---
theme: default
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
favicon: favicon.ico
---

<div class="h-full flex flex-col justify-center items-center relative">

<div class="text-4xl font-bold text-slate-600 leading-relaxed">
AI Solution Template
</div>

<div class="text-2xl text-slate-500 mt-2">
～StarUp開発の新たなスタンダード～
</div>

<div class="mt-12 text-lg text-slate-500">
木村 俊介
</div>

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">1</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">目次</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="space-y-6 pl-8 text-xl">

<div class="flex items-center gap-8">
  <span class="text-teal-600 font-bold">01.</span>
  <span>このテンプレートについて</span>
</div>

<div class="flex items-center gap-8">
  <span class="text-teal-600 font-bold">02.</span>
  <span>意義</span>
</div>

<div class="flex items-center gap-8">
  <span class="text-teal-600 font-bold">03.</span>
  <span>技術選定 & アーキテクチャ</span>
</div>

<div class="flex items-center gap-8">
  <span class="text-teal-600 font-bold">04.</span>
  <span>導入手順</span>
</div>

<div class="flex items-center gap-8">
  <span class="text-teal-600 font-bold">05.</span>
  <span>まとめ</span>
</div>

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">2</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">目的</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="flex items-center justify-center h-64">
  <div class="text-center">
    <div class="text-xl leading-relaxed max-w-2xl mx-auto text-slate-700">
      本発表の目的は、<br>
      AI-Solution Templateの<br>
      <span class="font-bold text-teal-600">「意義・使い方」</span>を<br>
      深く理解してもらうこと
    </div>
  </div>
</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">3</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">このテンプレートについて</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="space-y-6">

### **StarUp の未来を創る基盤**

これからの StarUp の開発における「スタンダード」となることを目指したレポジトリ

### **エンジニアの学習教材**

StarUp のフロント・バック・インフラの基本的な技術が詰まっている

### **成長するレポジトリ**

これは完成形ではなく、StarUp のエンジニアの成長とともに、このテンプレートも進化し続ける

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">4</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">意義 1: コスト削減</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="space-y-6">

### **無駄なセットアップを排除**

案件ごとに発生する「環境構築」や「Linter, CI/CD, Docker」といった初期設定の繰り返し作業を排除

面倒な立ち上げをスキップし、プロジェクト開始初日からビジネスロジックの実装という「価値創出」に着手

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">5</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">意義 2: ナレッジの共有</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="space-y-6">

### **属人化の排除と標準化**

技術スタックとディレクトリ構成を StarUp 標準として統一

- **直感的な構造:** どのプロジェクトを見ても「どこに何があるか」が即座にわかる
- **迅速なオンボーディング:** メンバーの入れ替わりやスポット参画時のキャッチアップコストを下げる
- **チーム力向上:** StarUp 全体でのナレッジ共有を加速させる

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">6</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">意義 3: 品質の保証</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="space-y-6">

### **一定水準以上の成果物を**

個人のスキルレベルに依存せず、StarUp として担保すべき品質基準をクリアした状態で開発をスタート

- **セキュリティ設定済み**
- **拡張性のあるアーキテクチャ**
- **AWS のベストプラクティス適用**（まだまだベストからは程遠いが目指してます！）

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">7</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">利用ガイドライン & 技術選定</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="grid grid-cols-2 gap-8">

<div class="p-6 bg-slate-50 rounded-lg border-l-4 border-slate-600">

### **前提条件**

プロジェクトが以下の状態まで進んでいることを前提とする

- **要件定義・設計完了**
- **技術選定済み**
- **実装はまだ初めていない**

</div>

<div class="p-6 bg-slate-50 rounded-lg border-l-4 border-teal-500">

### **技術スタック**

- **Frontend:** Next.js, FSD
- **Backend:** FastAPI, Onion Architecture
- **Infrastructure:** AWS (CDK)
- **Database:** PostgreSQL

</div>

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">8</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">Backend: Onion Architecture</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="grid grid-cols-2 gap-6">

<div>

**依存ルール:** 外側 → 内側のみ。内側は外側を知らない。

<div class="mt-4 space-y-2 text-sm">

| Layer              | 役割                                       |
| ------------------ | ------------------------------------------ |
| **Domain**         | Entity, Value Object, Repository Interface |
| **Application**    | UseCase, DTO (Pydantic Schema)             |
| **Infrastructure** | Repository 実装, DB Model, 外部連携        |
| **Presentation**   | API Endpoint, DI                           |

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

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">9</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">Frontend: FSD Architecture</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="grid grid-cols-2 gap-6">

<div>

**依存ルール:** 上位 → 下位のみ

<div class="mt-4 space-y-2 text-sm">

| Layer        | 役割                          |
| ------------ | ----------------------------- |
| **App**      | ルーティング、グローバル設定  |
| **Pages**    | ページ構成                    |
| **Widgets**  | 複合 UI ブロック（Header 等） |
| **Features** | ビジネスロジック、Hooks       |
| **Entities** | ドメインモデル、API 通信      |
| **Shared**   | 共有 UI、ユーティリティ       |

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

    style A fill:#0d9488,color:#fff
    style B fill:#14b8a6,color:#fff
    style C fill:#2dd4bf,color:#000
    style D fill:#5eead4,color:#000
    style E fill:#99f6e4,color:#000
    style F fill:#ccfbf1,color:#000
```

</div>

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">10</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">Infrastructure: 4-Layer CDK</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="space-y-4">

### **セキュアでスケーラブルな構成**

- **Layer 1 (Construct):** 単一 AWS リソースの抽象化。セキュアなデフォルト設定を内包
- **Layer 2 (Resource):** 複数リソースを組み合わせた機能単位（Network, DB 等）
- **Layer 3 (Stack):** デプロイ単位。変更頻度に応じて Backend, Frontend, Data 等を分離
- **Layer 4 (App):** プロジェクト全体構成

### **プロジェクトに合わせた Stack 選択**

- **必要な Stack のみを選択してデプロイ可能**
- **毎度同じ Construct を定義する手間の削減**
- **不要なリソースを省き、コストとシンプルさを両立**

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">11</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">CI/CD</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="space-y-4">

### **自動化による品質維持**

GitHub Actions を活用し、品質維持のための自動チェック

- **アーキテクチャチェック:** オニオンアーキテクチャや FSD の依存ルール違反を自動検知
- **Lint & Build Test:** コード品質を維持
- **デプロイフロー:** 自動デプロイと手動承認デプロイを選択可能（プロジェクトの方針に合わせて選択）

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">12</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">導入手順</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="space-y-5">

<div class="flex items-start gap-4">
  <div class="w-10 h-10 rounded-full bg-teal-500 text-white flex items-center justify-center font-bold flex-shrink-0">1</div>
  <div>
    <div class="font-bold text-lg">要件・設計情報の確定</div>
    <div class="text-slate-600">要件定義書、DB設計(ER図)、API設計、インフラ構成図</div>
  </div>
</div>

<div class="flex items-start gap-4">
  <div class="w-10 h-10 rounded-full bg-teal-500 text-white flex items-center justify-center font-bold flex-shrink-0">2</div>
  <div>
    <div class="font-bold text-lg">クローン & 新規リポジトリ作成</div>
    <div class="text-slate-600">テンプレートをクローンし、新しいgitリポジトリとして初期化</div>
  </div>
</div>

<div class="flex items-start gap-4">
  <div class="w-10 h-10 rounded-full bg-teal-500 text-white flex items-center justify-center font-bold flex-shrink-0">3</div>
  <div>
    <div class="font-bold text-lg">不要なスタックの削除</div>
    <div class="text-slate-600">プロジェクト要件に合わせて、使わない機能を削除</div>
  </div>
</div>

<div class="flex items-start gap-4">
  <div class="w-10 h-10 rounded-full bg-teal-500 text-white flex items-center justify-center font-bold flex-shrink-0">4</div>
  <div>
    <div class="font-bold text-lg">カスタマイズ</div>
    <div class="text-slate-600">docs/operations/CUSTOMIZATION.mdを参考にプロジェクトごとのカスタマイズ</div>
  </div>
</div>

<div class="flex items-start gap-4">
  <div class="w-10 h-10 rounded-full bg-teal-500 text-white flex items-center justify-center font-bold flex-shrink-0">5</div>
  <div>
    <div class="font-bold text-lg">実装</div>
    <div class="text-slate-600">domain層から実装</div>
  </div>
</div>

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">13</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">使用上の注意点</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="space-y-6">

### **技術選定をテンプレートに寄せすぎない**

- **本テンプレートはあくまで「出発点」**
- **プロジェクトの要件に合わせて技術スタックを柔軟に選定**
- **テンプレートに合わせるために不適切な技術を選ぶのは本末転倒**

### **利用制限**

- **本テンプレートは StarUp での案件のみで使用可能**
- **個人のプロジェクトや他社案件での無断使用は禁止**

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">14</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">まとめ</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="space-y-4">

### **AI Solution Template とは**

StarUp の開発の「スピード」「品質」「ナレッジ」を最大化するための、進化する標準レポジトリ

- **コスト削減:** セットアップ作業を排除し、初日から価値創出に集中
- **ナレッジ共有:** 技術スタックとディレクトリ構成を標準化し、チーム全体の生産性向上
- **品質保証:** セキュリティ設定・ベストプラクティスを最初からクリア

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">15</span>
</div>

---

<div class="absolute top-4 right-6">
  <img src="/starup-logo-横.svg" class="h-4" />
</div>

<div class="flex items-center gap-0 mb-2">
  <span class="w-1.5 h-8 bg-teal-500 mr-3"></span>
  <span class="text-2xl font-bold text-slate-700">次やって欲しいこと</span>
</div>
<div class="border-b border-slate-300 mb-8"></div>

<div class="grid grid-cols-2 gap-8">

<div class="p-6 bg-slate-50 rounded-lg border-l-4 border-teal-500">

### **Next Actions**

- **新規プロジェクトでテンプレートを使用**
- **勉強用にもおすすめ！**
- **フィードバックのお願い！**

</div>

<div class="p-6 bg-teal-50 rounded-lg border-2 border-teal-500 text-center">

### **フィードバック先**

<div class="mt-4 text-lg">

[フィードバック ページ](https://www.notion.so/2b74f9d89717800a8424c6a169975515?v=2b74f9d89717804c97f2000caf0b5e70)

</div>

<div class="mt-2 text-sm text-slate-500">
↑ こちらに追記してください
</div>

</div>

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">16</span>
</div>

---

<div class="h-full flex flex-col justify-center items-center relative">

<h1 class="text-7xl font-bold text-teal-500 mb-6">Q&A</h1>

<p class="text-xl text-slate-600">ご清聴ありがとうございました。</p>

</div>

<div class="absolute bottom-0 left-0 right-0 h-12 bg-teal-500 flex items-center justify-between px-8">
  <span class="text-white text-sm">2025/12/03</span>
  <span class="text-white text-sm">17</span>
</div>
