# Next2D Player - メディア・テキスト（クイックリファレンス）

テキスト・音声・動画のAPI選びと主要ポイント。完全なAPIはクラス別フルAPIファイルを参照。

## どのAPIを使うか

| 要件 | API | フルAPI |
|------|-----|---------|
| テキスト表示 / 入力 | `TextField` / `TextFormat` | [player-text-field.md](player-text-field.md) |
| タイプライター演出 | `TextField.stopIndex` + `Tween` | player-text-field.md の「RPGゲーム風台詞アニメーション」 |
| BGM / 効果音 | `Sound` / `SoundMixer` | [player-sound.md](player-sound.md) |
| 動画再生 | `Video` / `VideoEvent` | [player-video.md](player-video.md) |

## 主要ポイント

- **stopIndex タイプライター**: デフォルト `-1`（全文字表示）、`0` で全非表示。`Tween.add(textField, { stopIndex: 0 }, { stopIndex: text.length }, 遅延, 時間).start()` で動かす。遅延を付ける場合は、先に `textField.stopIndex = 0` を代入する（代入しないと、遅延中は全文が見える）
- **書式**: `setTextFormat()` と `textColor` は無い。`defaultTextFormat` は複製を返すので、変更したら再代入する
- **パスワード入力**: `displayAsPassword` は無い
- **効果音を同時に複数回鳴らす**: `sound.clone()` してから再生
- **BGM ループ**: `new Sound({ mode: "stream" })` で作り、`loopCount = 9999`（実質無限ループ。0 でループなし）。Player 3.40.0 時点の buffer モード（既定）では `loopCount` を指定しても繰り返されない
- **音量**: 再生中に `SoundMixer.volume` を変えると、個別の音量も上書きされる。BGM と効果音の比率は自分で保存しておき、設定し直す
- **Video**: 準備完了は `Event.COMPLETE`、終了は `VideoEvent.ENDED`、一時停止は `VideoEvent.PAUSE` で受け取る。Player 3.40.0 時点では、`VideoEvent.PLAY` は再生中に何度も届き、`PLAYING` は届かない
- **Video の位置とサイズ**: `duration` / `currentTime` は秒。位置の移動は `seek()` を使う（`currentTime` への代入では動かない）。表示サイズは `Event.COMPLETE` の後に `width` / `height` で決める。addChild 不可
