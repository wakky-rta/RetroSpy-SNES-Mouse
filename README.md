# RetroSpy-SNES-Mouse

[English](#english) · [変更履歴](CHANGELOG.md) · [ライセンス](LICENSE)

## 概要

SFCマウスの左右クリック、移動方向、移動量を表示する RetroSpy 用のモノクロスキンです。表示サイズは **480×200 px** です。左側の2つの枠はクリックに合わせて白くなり、右側の円には移動方向を示す白い輪と、移動量を示す白い点が出ます。

## 開発の意図・背景

ゲーム映像の横や下に入力表示を置きやすいように、[RetroSpy v6.11 の原作スキン](https://github.com/retrospy/RetroSpy/tree/v6.11/RetroSpyX/skins/snes-mouse)のボタンと円を横一列に並べました。小さな動きも見分けやすいよう、移動量を示す点の動きを大きくしています。ゲーム内のマウス感度は変わりません。

## 使い方・クイックスタート

1. [スキンフォルダー](snes-mouse-mono-480x200-v5/)を、`skin.xml` と PNG 画像5点が入った状態で RetroSpy の `skins` フォルダーにコピーします。別の場所に置く場合は、**Options → Custom Skin Path...** でスキンフォルダーの**親フォルダー**を指定します。
2. RetroSpy v6.11 で **Tools → Reload Skins** を選ぶか、アプリを再起動します。
3. **Controller Source** で **Nintendo SNES**、ポート欄で受信機のポート、**Viewer Skin** で **SNES Mouse Mono 480x200 v5 (9x)** を選び、**Go!** を押します。
4. 左右を別々にクリックし、対応する枠が白くなることを確認します。ゆっくり動かして輪と点を確認し、止めると両方が中央で重なって白い点に見えることを確認します。

一覧に出ない場合は、入力元、読み込み先、`skin.xml` と画像5点が同じフォルダーにあるかを確認してください。大きく動かしたときに白い点だけが見えなくなるのは、点が円の外に移動し、手前の画像に隠れるためです。

## 内部処理の詳細

[skin.xml](snes-mouse-mono-480x200-v5/skin.xml) は RetroSpy が計算した入力値を画像の座標と表示状態に割り当てます。以下の数値は等倍表示時のものです。

| 表示 | 画像 | 設定 |
| --- | --- | --- |
| 背景 | `background.png` | 黒地にクリック枠と円を描いた 480×200 px の画像です。 |
| 方向の輪 | `direction.png` | 16×16 px。移動中は中心 (360, 100) から半径 50 px の位置に表示します。 |
| 移動量の点 | `amount.png` | 16×16 px。X・Y 各軸の移動量に 450 を掛けて中心からの変位を求めます。 |
| 円の外側 | `face.png` | 輪と点の上に重ね、円の外に出た部分を隠します。 |
| クリック | `pressed.png` | 62×100 px。左は `visname="x"`、右は `visname="a"` で表示します。 |

- **「9x」の意味**　点と輪の表示倍率の比は `450 ÷ 50 = 9` です。原作の移動量の設定値は 90 なので、原作と比べた点の変位は同じ入力で5倍です。
- **移動量の計算**　RetroSpy v6.11 は [SNES の読み取り処理](https://github.com/retrospy/RetroSpy/blob/v6.11/RetroSpyX/Readers/SuperNESandNES.cs#L332-L349)でマウスの各軸の値を 127 で割ります。[SignalTool](https://github.com/retrospy/RetroSpy/blob/v6.11/RetroSpyX/Readers/SignalTool.cs#L90-L128) が各軸の直近3サンプルの中央値を取り、方向を単位ベクトルに変換し、移動量ベクトルの長さを最大1に制限します。停止時は両ベクトルがゼロになります。

原作の作者 zoggins のクレジットと変更日（2026年12月23日）は XML に記載しています。[上流の GPL v3](LICENSE) を同梱しています。

## 免責事項

- 本プロジェクトの成果物は現状のまま提供されます。ご自身の責任でご利用ください。利用により生じたいかなる損害や不利益についても、法令で認められる範囲で、作者は一切の責任を負わず、補償も行いません。
- 十分なテストを行っていないため、不具合が残っている可能性があります。不具合をご報告いただいても、返信・調査・修正などの対応ができない場合があります。

---

# English

[Changelog](CHANGELOG.md#english) · [License](LICENSE)

## Overview

This **480×200 px** monochrome RetroSpy skin displays Super NES mouse clicks, direction and movement magnitude. The two boxes on the left turn white when clicked. The circle on the right shows direction as a white ring and magnitude as a solid white dot.

## Motivation and background

The buttons and circle from the [original RetroSpy v6.11 skin](https://github.com/retrospy/RetroSpy/tree/v6.11/RetroSpyX/skins/snes-mouse) sit side by side to fit alongside or below gameplay footage. The dot travels farther to make small movements easier to see. In-game sensitivity stays the same.

## Quick start and usage

1. Copy the [skin folder](snes-mouse-mono-480x200-v5/) into RetroSpy's `skins` directory with `skin.xml` and all five PNG files inside. For a custom location, select the skin folder's **parent directory** under **Options → Custom Skin Path...**.
2. In RetroSpy v6.11, choose **Tools → Reload Skins** or restart the app.
3. Set **Controller Source** to **Nintendo SNES**, choose the receiver's port and select **SNES Mouse Mono 480x200 v5 (9x)** under **Viewer Skin**. Click **Go!**.
4. Click each mouse button separately and check that its box turns white. Move slowly to see the ring and dot. When you stop, they overlap at the center and look like one solid white dot.

If the skin is missing, check the input source, the search path and whether all five PNGs are next to `skin.xml`. During large movements, the dot can move outside the circle and disappear behind the foreground image.

## Implementation details

[skin.xml](snes-mouse-mono-480x200-v5/skin.xml) maps values calculated by RetroSpy to image positions and visibility. The following dimensions assume the original display size.

| Element | Image | Behavior |
| --- | --- | --- |
| Background | `background.png` | A 480×200 px black background with two button outlines and a circle. |
| Direction ring | `direction.png` | A 16×16 px ring moves on a radius of 50 px around (360, 100). |
| Magnitude dot | `amount.png` | A 16×16 px dot moves from the center by 450 times the magnitude vector's X and Y components. |
| Mask | `face.png` | Covers the parts of the markers that extend outside the circle. |
| Clicks | `pressed.png` | A 62×100 px overlay uses `visname="x"` for the left button and `visname="a"` for the right. |

- **What “9x” means.** The dot and ring use a display scale ratio of `450 ÷ 50 = 9`. The original skin's magnitude scale is 90, so the dot travels five times as far as in the original for the same input.
- **Movement calculation.** RetroSpy v6.11's [SNES reader](https://github.com/retrospy/RetroSpy/blob/v6.11/RetroSpyX/Readers/SuperNESandNES.cs#L332-L349) divides each mouse axis by 127. [SignalTool](https://github.com/retrospy/RetroSpy/blob/v6.11/RetroSpyX/Readers/SignalTool.cs#L90-L128) takes the median of the last three samples on each axis, normalizes nonzero direction to unit length and limits the magnitude vector to a length of 1. Both vectors are zero at rest.

The XML credits the original author, zoggins, and records the modification date of December 23, 2026. The [upstream GPL v3](LICENSE) is included.

## Disclaimer

- This project is provided “as is”. Use it at your own risk. To the extent permitted by applicable law, the author accepts no liability and provides no compensation for any damage, loss or other adverse consequences arising from its use.
- Testing has been limited, and bugs may remain. The author may be unable to respond to bug reports, investigate issues or provide fixes.
