# zmk-dya-common

moNa2 / torabo-tsuki LP / 小人キーで共有する ZMK の定義置き場。

## 入っているもの

| ファイル | 内容 |
|---|---|
| `dts/dya-common/gestures.dtsi` | トラックボールのマルチレイヤージェスチャー (6セット) と `exp_normalize` マクロ |

## 使い方

`config/west.yml` に追加する (SHA 固定)。

```yaml
    - name: zmk-dya-common
      remote: Daytona0306
      revision: <SHA>
```

keymap で機種ごとの値を定義してから include する。

```c
#define DYA_GESTURE_LISTENER   pointing_listener
#define DYA_GESTURE_BASE_LAYER 7
#include <dya-common/gestures.dtsi>
```

| マクロ | 必須 | 意味 |
|---|---|---|
| `DYA_GESTURE_LISTENER` | ○ | ルートをぶら下げる input listener のラベル |
| `DYA_GESTURE_BASE_LAYER` | ○ | 矢印ジェスチャーのレイヤー番号。ここから連番で6枚使う |
| `DYA_GESTURE_TRANSFORM` | | ルート先頭の軸変換。既定は X/Y とも反転 |
| `DYA_GESTURE_LAYER_ARROW` など | | そのセットだけレイヤー番号を変える。`_ARROW` `_TAB` `_VDESKTOP` `_NAV` `_WIN` `_POWERTOYS`。既定は BASE からの連番 |

| 機種 | LISTENER | BASE_LAYER | ほか |
|---|---|---|---|
| torabo-tsuki LP | `pointing_listener` | 7 | |
| 小人キー | `tb_right_listener` | 7 | `TRANSFORM 0` (ドライバ側で向きを合わせている) |
| moNa2 | `trackball_central_listener` | 7 | `LAYER_ARROW 6` (7 は Bluetooth) |

`zmk-mouse-gesture` モジュールが west.yml に入っていることが前提。
