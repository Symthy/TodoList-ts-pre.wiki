## 開発記録

開発開始：2020/5/3  月曜～日曜の1週間スプリント区切り

完了目標：2020/7E

### 予定/実績

- 5/4週：
  - 実績
    - webpack ビルド環境構築 
      - https://github.com/Symthy/TodoList-ts-pre/tree/record/first-webpack-introduction
      - https://qiita.com/SYM_simu/items/831c13606df8bc1d7baf
    - HTML記述
- 5/11週：
  - 実績
    - CSSコーディング(一通り完-PR)　
      - PR Open: https://github.com/Symthy/TodoList-ts-pre/pull/2
      - 修正前ソース：https://github.com/Symthy/TodoList-ts-pre/tree/record/before-refactor-flocss-modoki
- 5/18週：
  - 予定
    - CSS設計勉強、HTML/CSS見直し
  - 実績 
    - CSS設計勉強、HTML/CSS見直し、**CSS修正(開始)**
- 5/25週
  - 予定
    - CSS修正、TS勉強
  - 実績
    - CSS修正(完了-PRマージ)、TS勉強
      - PR Closed: https://github.com/Symthy/TodoList-ts-pre/pull/2
      - 修正後ソース：https://github.com/Symthy/TodoList-ts-pre/tree/record/after-refactor-flocss-modoki-to-precss
      - TS勉強開始： https://www.udemy.com/course/typescript-complete/learn/lecture/17877666#overview
      - クラス設計開始
- 6/1週 (以降DBの勉強優先のため速度落とす）
  - 予定
    - TS勉強/実装
    - クラス設計
  - 実績
    - クラス設計(完了 ※View部分だけは実装しながら適宜クラス分け)
      - /doc/class.pu
    - TS勉強(ひとまず完了)： https://www.udemy.com/course/typescript-complete/learn/lecture/17877666#overview
      - **練習としてお試しリファクタ**： https://github.com/Symthy/TS-practice_HelthManageApp
- 6/8週
  - 予定
    - 実装(View～ViewModel) ：Create Task
  - 実績
    - 実装(View～ViewModel) ：Create Task 途中まで
      - タスク詳細入力用ウィンドウを出す機能作っていたが途中で不要だと気付き時間喰った
      - クラス設計時の検討不足
        - シングルトンの排除ができなかったからFactoryクラス用意して依存関係切り離さないをとダメだった
          - シングルトン使い方簡易メモ：https://twitter.com/SYM_souten/status/1271748830124404736
      - TypeScriptのBuilderパターンの最適な書き方分からず時間を喰った
        - https://github.com/Symthy/TodoList-ts-pre/issues/4
- 6/15週
  - 予定
    - 実装(View～ViewModel) Create Task 完了　~~続き + Delete Task~~ 
- 6/22週
  - 予定
    - 実装(View～ViewModel)