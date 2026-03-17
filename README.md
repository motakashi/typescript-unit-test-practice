# TypeScript ユニットテスト練習セット

初級10問 → 中級10問 → 上級10問の順で、TypeScript のユニットテストを練習できる教材です。  
テストフレームワークは **Vitest** を使っています。

## ディレクトリ構成

```txt
typescript-unit-test-practice/
├─ src/
│  ├─ beginner/   # 初級のテスト対象コード 10問
│  ├─ middle/     # 中級のテスト対象コード 10問
│  └─ pro/        # 上級のテスト対象コード 10問
├─ templates/
│  ├─ beginner/   # 学習者向けの空テストテンプレート
│  ├─ middle/
│  └─ pro/
├─ answers/
│  ├─ beginner/   # 回答例テストコード
│  ├─ middle/
│  └─ pro/
├─ package.json
├─ tsconfig.json
└─ vitest.config.ts
```

## 使い方

```bash
npm install
npm test
```

`templates/` にある `.test.ts` は練習用の空テンプレートです。  
まずは `templates/` を埋めて、最後に `answers/` を見て答え合わせする想定です。

## おすすめの進め方

1. `src/beginner` の関数を読む
2. `templates/beginner` の空テストを書く
3. `npm test` で実行
4. `answers/beginner` を見て比較
5. `middle` → `pro` の順に進む

## 出題意図の例

- 初級: 入出力の確認、境界値、分岐、配列・文字列処理
- 中級: 例外、オプション引数、オブジェクト変換、日付文字列、状態変化
- 上級: 依存注入、非同期、リトライ、バリデーション、集計、複雑な分岐

## 補足

- すべて **ユニットテスト向け** に作ってあります。
- 外部 API を直接叩かないよう、必要なところは依存注入できる形にしてあります。
- 回答例は 1 例なので、同じ意図を満たす別解もあります。
# typescript-unit-test-practice
