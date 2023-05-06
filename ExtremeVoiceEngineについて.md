- ExtremeRolesの状況や会議チャット等を合成音声ソフトを使うことで読み上げてくれるExtremeRoles専用のクライアント専用アドオンです
  - これによってスキン会議チャットしか出来ないようなプレイヤーが居ても状況を確認しやすくなります
    - 音声合成ソフトのインストールやライセンス認証等は必要になります
- 設定はコマンドによる操作のシンプル設計(一回設定すれば再設定の必要ありません)
## コマンド
- /ExtremeVoiceEngine, /eve
  - コマンドのヘルプが見れます
- /ExtremeVoiceEngine --init エンジン名, /ExtremeVoiceEngine -i エンジン名, /eve --init エンジン名, /eve -i エンジン名
  - ExtremeVoiceEngineで使用する音声合成ソフトを「エンジン名」で設定します
  - エンジン名一覧
    - VOICEVOX (省略系として「vv」等が使用できます)
      - VOICEVOXを使った読み上げを使用します
  - エンジン名を「NONE」とすると読み上げを無効化します

## 対応合成音声ソフト(今後も対応していきます)
- VOICEVOX
  - [公式サイト](https://voicevox.hiroshiba.jp/)
  - 利用規約及び構成等は上記サイトをご確認ください