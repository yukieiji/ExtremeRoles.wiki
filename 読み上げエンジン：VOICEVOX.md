- VOICEVOXによる読み上げを行うエンジン
  - [公式サイト](https://voicevox.hiroshiba.jp/)
  - 利用規約及び構成等は上記サイトをご確認ください
  - デフォルトでは「ずんだもん」の「あまあま」で読み上げを行うように設定しています
  - ここで使用しているキャラはVOICEVOXより

## 設定コマンド
- /ExtremeVoiceEngine VOICEVOX
- /eve vv
  - コマンドのヘルプが見れます
- /ExtremeVoiceEngine VOICEVOX --char キャラ名 --style スタイル名 --volume ボリューム(数値) --speed スピード(数値)
- /eve vv -c キャラ名 -s スタイル名 --volume ボリューム(数値) --speed スピード(数値)
  - 読み上げに使うキャラやスタイルを設定するコマンドです
  - 各種値は省略可能で省略した場合は現在設定されている値を使用します
  - 使用例：
    - /eve vv -c 四国めたん -s ノーマル
      - 「四国めたん」の「ノーマル」で設定します（音量や話速は変更されません）


## デフォルト設定値
- --char ずんだもん
- --style あまあま
- --volume 2.5
- --speed 1.0