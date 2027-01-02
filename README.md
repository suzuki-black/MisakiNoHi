# 岬の灯 — Misaki no Hi (The Light on the Cape)

<p align="center"><img src="docs/media/title.png" width="640" alt="Misaki no Hi title screen"></p>

An interactive movie game for the **MSX turboR**: watch the animation, and press the right key at the right moment.
**MSX turboR** 用のインタラクティブムービーゲームです。動画を見ながら、合図に合わせてキーを押します。

> ⚠️ **Flashing light:** the screen flickers slightly all the time, and some scenes have bright flashes. Please do not play if you are sensitive to flashing light.
> ⚠️ **光の点滅:** 画面はつねに少しちらつき、強く光る場面もあります。光の点滅に敏感な方は、遊ばないでください。

<table>
  <tr>
    <td><img src="docs/media/opening.png" width="320" alt="Opening"></td>
    <td><img src="docs/media/workshop.png" width="320" alt="Workshop"></td>
  </tr>
  <tr>
    <td><img src="docs/media/scene7.png" width="320" alt="Scene 7"></td>
    <td><img src="docs/media/scene10.png" width="320" alt="Scene 10"></td>
  </tr>
</table>
<sub>Recorded in openMSX, not on real hardware. The two alternating images are blended into one, close to what the eye sees.<br>
openMSX の録画から取った画面です。実機の画面ではありません。交互に出る 2 枚を、目で見た感じに近くなるよう 1 枚に重ねています。</sub>

**Language:** [🇬🇧 English](#english) · [🇯🇵 日本語](#japanese)

---

<a name="english"></a>
## English

### Story
On a stormy night the lighthouse on the cape goes dark, and the last ship carrying the townspeople must pass the rocks before dawn.
Isari, an apprentice lamp maker, puts the newly repaired core of the light in a box and runs for the lighthouse alone. On the way
waits Horoba, a huge shadow that swallows the lights of the town.

### How to play
| Key | Action |
|---|---|
| Arrow keys | Move that way |
| Space | Use the hand lamp · start · skip the opening |

- When an arrow or a round button appears, press that key before time runs out. It blinks faster when little time is left.
- A wrong key, or no key, is a miss. You have three lives. After a miss you start the same scene again.
- There are 10 scenes. There is no save, no pause and no difficulty menu.
- A joystick in port 1 should also work, but this is untested.

### Running
You need an MSX turboR with 256 KB of RAM or more, or [openMSX](https://openmsx.org/) 20.0 or later with a turboR machine.
The turboR system ROM is **not** included.
```bash
openmsx -machine Panasonic_FS-A1ST -carta MisakiNoHi.rom
```
If the ROM type is not detected, add `-romtype ASCII16-X`.

### What has been tested
- **openMSX 22.0:** every scene, with success and failure, on turboR machines with 256 KB and 512 KB of RAM.
- **Real hardware: this ROM has not been tested.** It is 5 MB and needs an ASCII16-X cartridge.
- Some video converters and capture devices show horizontal stripes, because the picture is made by swapping two images 60 times a second.

### Credits
- **Original Concept / Direction:** suzuki-black
- **Program / Story / Animation / Music / Sound:** Claude Code (Anthropic Claude)
- **Illustrations:** Microsoft Copilot (edited and animated for this game)
- **Tools:** Python, FFmpeg, pasmo, openMSX

The game was made with [Interactive Movie Maker (prototype)](https://github.com/suzuki-black/InteractiveMovieMakerProto), a tool for the MSX turboR by the same author. The maker is public under the MIT license, and this game is its sample.

### License
**MIT** © 2026 suzuki-black. See [LICENSE](LICENSE).

The illustrations were generated using Microsoft Copilot and subsequently edited for use in this game.

### Disclaimer
MSX and MSX turboR are trademarks of their respective owners; this project is not affiliated with them. The characters and places are fictional.

---

<a name="japanese"></a>
## 日本語

### あらすじ
嵐の夜、岬の灯台が消えました。町の人を乗せた最後の船が、夜明け前に岩場を通ります。
灯具工房の見習いイサリは、直したばかりの「灯の芯」を箱に入れ、ひとりで灯台へ走ります。
行く先には、町の明かりを飲みこむ大きな影、ホロバが待っています。

### 遊び方
| キー | すること |
|---|---|
| カーソルキー | その向きへ動く |
| スペース | 手灯りを使う・始める・オープニングを飛ばす |

- 矢印か丸いボタンが出たら、時間内にそのキーを押します。残り時間が少ないと、点滅が速くなります。
- 違うキーを押すか、何も押さないと失敗です。残機は 3 つで、失敗すると同じ場面をやり直します。
- 全部で 10 シーンです。セーブ、一時停止、難しさを選ぶ画面はありません。
- 1 番の口のジョイスティックでも遊べるように作りましたが、確かめていません。

### 動かし方
RAM 256KB 以上の MSX turboR か、turboR の機械を用意した [openMSX](https://openmsx.org/) 20.0 以降が必要です。
turboR の本体 ROM は**入っていません**。
```bash
openmsx -machine Panasonic_FS-A1ST -carta MisakiNoHi.rom
```
ROM の形式が見分けられないときは、`-romtype ASCII16-X` を付けてください。

### 確かめたこと
- **openMSX 22.0:** RAM 256KB と 512KB の turboR で、全シーンの成功と失敗を確かめました。
- **実機では、この ROM を確かめていません。** 5MB あり、ASCII16-X のカートリッジが必要です。
- 2 枚の絵を毎秒 60 回入れ替えて表示するので、変換機や録画の機械によっては横じまが見えます。

### クレジット
- **原案・ディレクション:** suzuki-black
- **プログラム・物語・アニメーション・音楽・効果音:** Claude Code(Anthropic Claude)
- **イラスト:** Microsoft Copilot(このゲームのために加工して動かしています)
- **制作の道具:** Python、FFmpeg、pasmo、openMSX

同じ作者の、MSX turboR 用インタラクティブムービー制作ツール [Interactive Movie Maker (prototype)](https://github.com/suzuki-black/InteractiveMovieMakerProto) で作りました。ツールは MIT ライセンスで公開しています。このゲームは、そのサンプルでもあります。

### ライセンス
**MIT** © 2026 suzuki-black。[LICENSE](LICENSE) を参照。

イラストは Microsoft Copilot で生成し、このゲームのために加工したものです。

### 免責
MSX・MSX turboR は各権利者の商標で、このプロジェクトは各権利者と関係ありません。人物と場所は架空のものです。
