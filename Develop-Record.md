## 開発記録

開発開始：2020/5/3  月曜～日曜の1週間スプリント区切り

完了目標：~~2020/7E~~ 2020/8E  ※ViewModel部の実装量が予想より多かったんで無理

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
  - 実績
    - 実装(View～ViewModel) Create Task 完了 + ViewModelの基盤機構完成
      - ソース：https://github.com/Symthy/TodoList-ts-pre/commit/7b9226937508dce162486429920bafedaf3c235f
      - ViewModel部分のクラス設計が大雑把すぎたんで、Create Taskの実装が1週間程で終わると誤認していた
      - View～ViewModel～Modelでやり取りするデータ形式をどうするかが、ふわっとしていたのもある
        - そこを今回の実装で固めた。**※まだしっくり来てないので後で変えるかも**
      - 6/8週の遅延の実態は、ViewModelの基盤機構を完成させるのに必要な実装量の多さが見えてなかっただけ
        - ふわっとした部分があるのは分かっていたから、そこを固めるためにある程度時間喰う前提でいるべきだった
      - 2週間での実装量
        - TypeScript: 601 [step]  20 [file]　　※クラス設計時：9 [file]
     
- 6/22週
  - 予定
    - 実装(View～ViewModel)：Delete Task (HTML/CSSに追加要) **ViewModelBuilder周りにミスあったため修正**
  - 実績
    - 実装(View～ViewModel)
      - ViewModelBuilder周りのミス修正＆リファクタ 
        - https://github.com/Symthy/TodoList-ts-pre/blob/eb2f47c0d4150f93d463fd431232ba9748181fcd/src/ts/main/viewModelBuilderFactory.ts
      - Delete Task ほぼ完成（一部バグ残し）
        - コンテキストメニュー追加：https://twitter.com/SYM_souten/status/1277200311229116419
          - MutationObserverで CreateTask で後から追加した要素にもイベントリスナー設定
          - event.currentTargetでクリックされたTask要素を特定/取得
        - イベントリスナーの登録し直しが上手く行かず、多重登録になっている
  - 実装量
    - TypeScript：738 (+127) [step]、SCSS：641 (+42) [step]、HTML：279 (+19) [step]   
- 6/29週
  - 予定
    - 実装(View～ViewModel)：Delete Task 続き
  - 実績
    - 実装(View～ViewModel)：
      - Delete Task 続き
        - イベントリスナー多重登録問題解決：https://github.com/Symthy/TodoList-ts-pre/issues/11
      - **Task State Change**
        - コンテキストメニューに追加
        - イベントリスナー登録機構をちゃんと考えて組まないと拡張が辛くなりそう（どっかでリファクタ）
  - 実装量
    - TypeScript：851 (+113) [step]、SCSS：641 (+0) [step]、HTML：279 (+0) [step] 

- 7/6週
  - 予定
    - 実装(View～ViewModel)：
      - **View部のリファクタ（イベントリスナー登録機構定義）**
      - Update Task 途中まで (HTML/CSS修正込)
        - ダブルクリックで要素を入力フォームに変換/他領域クリックで元に戻る
  - 実績
    - 実装(View～ViewModel)：
      - View部のリファクタ（イベントリスナー登録機構定義）
        - https://github.com/Symthy/TodoList-ts-pre/commit/54178b6143ef5c94ef04ce9979a8cf43b2db95e2
        - ※ViewModelへの依存一極化し忘れたので Update Task 終わったらリファクタ
      - Update Task 途中まで (HTML/CSS修正込)
        - ダブルクリックで要素を入力フォームに変換 実装中（まだ動かず
  - 実装量
    - TypeScript：1087 (+186) [step]、SCSS：641 (+0) [step]、HTML：281 (+2) [step] 

- 7/13週
  - 予定
    - 実装(View～ViewModel)：Update Task 続き
  - 実績
    - 実装(View～ViewModel)：Update Task 続き
      - ダブルクリックで要素を入力フォームに変換： タイトルのみ完了、他一通り実装/動作未確認
      - Union型とstring型の比較時に出たエラー解消：https://github.com/Symthy/TodoList-ts-pre/issues/15
        - 結論：Union型の引数にstringの互換性あると明示するだけだった（難しく考えすぎて時間喰った）
    - TSLint → ESLint 移行 & 警告潰し
  - 実装量
    - TypeScript：1216 (+129) [step]、SCSS：655 (+14) [step]、HTML：281 (+0) [step] 

- 7/20週　※本SprintはDB勉強に専念
  - 予定：なし
  - 実績：DB勉強Only

- 7/27週  ※DB勉強＋アーキテクチャ勉強に専念
  - 予定：なし
  - 実績：OSS-DB Silver取った、クリーンアーキテクチャ勉強中


- 8/3週
  - 予定
    - 実装(View～ViewModel)：Update Task 続き
      - ダブルクリックで要素を入力フォームに変換: タイトル以外の残り
      - 入力フォームから元の要素に戻す
  - 実績
    - 実装(View～ViewModel)：Update Task 続き
      - 以下の実装のみ、動確は未実施
        - ダブルクリックで要素を入力フォームに変換/入力フォームから元の要素に戻す
  - 実装量：
    - TypeScript：1308 (+92) [step]、SCSS：655 (+0) [step]、HTML：281 (+0) [step] 

- 8/10週
  - 予定：
    - 実装(View～ViewModel)：~~Update Task 続き~~ View周りリファクタ
      - ~~動確：ダブルクリックで要素を入力フォームに変換/入力フォームから元の要素に戻す~~
      - ~~(やる余裕あれば) 上記のViewの変更をViewModelに反映する処理追加~~
  - 実績：
    - 実装(View～ViewModel): View周りリファクタ
      - Todoコンポーネントのダブルクリックで変換する要素を（子コンポーネント）クラス化
        - それに伴い、ComponentとHandlerの依存関係を一点に集約
        - 教訓：何かしら操作できる要素は最初からクラス化しといて損はなさそう
  - 実装量：
    - TypeScript：1540 (+232) [step]、SCSS：655 (+0) [step]、HTML：281 (+0) [step] 

- 8/17週
  - 予定：
    - 実装(View～ViewModel)：Update Task 続き
      - 動確：ダブルクリックで要素を入力フォームに変換/入力フォームから元の要素に戻す
      - (やる余裕あれば) 上記のViewの変更をViewModelに反映する処理追加 & ViewとViewModel間の依存関係一点集約


## TODO
- パッケージ構成見直し
- ViewとViewModel間の依存関係一点集約
