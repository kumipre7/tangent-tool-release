# 接線ツール（TangentTool）

接線ツールは、2 点間の接線を引く Adobe Illustrator 用のプラグインです。

![接線ツールの動作](demo.gif)

[English](#english)

## できること

- 曲線をクリックしてカーソルを動かすと、カーソル位置から曲線への接線をプレビューします（青）
- 別の曲線に近づけると、2 本の曲線の共通接線にスナップします（ピンク）。角に接する線にも対応しています
- アンカーポイントに近づけると、そのアンカーを通る接線になります（緑）
- 候補が複数あるときは、キー操作で切り替えたり、全候補を表示したりできます
- もう一度クリックすると、その線が通常のパスとして作られます
- 設定により、接点にアンカーポイントを追加できます

## 動作環境

- Adobe Illustrator 2024〜2027
- macOS 15〜27（Apple シリコン・Intel）／ Windows 11
- 日本語・英語

上記以外の環境は未検証です。

## ダウンロード

BOOTH にて有料で配布しています。

**https://kumipre.booth.pm/items/9271621**

- Mac：`TangentTool-x.x.x-AI2024-2027-mac.zip`
- Windows：`TangentTool-x.x.x-AI2024-2027-win.zip`

## インストール

Illustrator を終了してから、インストーラーを使って案内に従い導入してください。

Windows では、次の警告が出ることがあります。

- ブラウザで「一般的にダウンロードされていません」：「…」＞ **「保持する」** を選びます。
- 「Windows によって PC が保護されました」：**「詳細情報」**＞ **「実行」** を押します。

## 使い方

1. ツールバーの「接線ツール」を選びます（見当たらない場合は、ツールバー下部の「…」の中にあります）。
2. 曲線の上をクリックし、カーソルを動かします。
3. もう一度クリックすると、線が作られます。

| 操作 | Mac | Windows |
|---|---|---|
| 次の候補 | option を押して離す | Alt を押して離す |
| 前の候補 | option＋shift を押して離す | Alt＋Shift を押して離す |
| 前／次の候補 | `[` `]` | `[` `]` |
| 全候補を表示 | control を押している間 | Shift を押している間 |
| 設定 | Illustrator ＞ 設定 ＞ 接線ツール… | 編集 ＞ 環境設定 ＞ 接線ツール… |

## アンインストール

Illustrator を終了してから行ってください。

- Mac：「アプリケーション」＞「Adobe Illustrator 20xx」＞「Plug-ins」の中の「TangentTool」フォルダーをゴミ箱に入れます。
- Windows：スタートを右クリックし、「インストールされているアプリ」から「TangentTool」をアンインストールします。

## 使用許諾

[使用許諾（LICENSE-ja.txt）](LICENSE-ja.txt)をお読みください。営利・非営利を問わず使用でき、1 ライセンスにつき 2 台まで使用できます。第三者への譲渡・再配布・改変は禁止しています。
本ソフトウェアは、利用者の情報や作品を収集・送信しません。インストールの確認のため、PC 固有の情報を PC 内でのみ使用します。

## 作者

chonp — kumipre7@gmail.com
不具合のご報告やご意見は、参考とさせていただきます。

---

Adobe および Illustrator は、Adobe Inc. の米国およびその他の国における登録商標または商標です。
接線ツールは作者が独自に開発したもので、Adobe Inc. が提供・保証・サポートするものではありません。

---

<a id="english"></a>

# TangentTool

TangentTool is a plug-in for Adobe Illustrator that draws tangent lines between two points.

![TangentTool in action](demo.gif)

## Features

- Click a curve and move the pointer to preview a tangent from the pointer to the curve (blue)
- Move near another curve to snap to a common tangent of the two curves (pink), including lines that touch at a corner
- Move near an anchor point to get a tangent through that anchor (green)
- When there are several candidates, switch between them with the keyboard or show them all
- Click again to create the line as an ordinary path
- Optionally, add anchor points at the tangent points

## Requirements

- Adobe Illustrator 2024 to 2027
- macOS 15 to 27 (Apple silicon and Intel) / Windows 11
- English and Japanese

Other environments have not been tested.

## Download

Distributed on BOOTH for a fee.

**https://kumipre.booth.pm/items/9271621**

- Mac: `TangentTool-x.x.x-AI2024-2027-mac.zip`
- Windows: `TangentTool-x.x.x-AI2024-2027-win.zip`

## Installing

Quit Illustrator, then run the installer and follow the instructions.

On Windows, you may see these warnings:

- Your browser says it "isn't commonly downloaded": choose "..." > **"Keep"**.
- "Windows protected your PC": click **"More info"** > **"Run anyway"**.

## Using the tool

1. Choose the Tangent Tool in the toolbar (if you can't see it, look under "..." at the bottom of the toolbar).
2. Click on a curve and move the pointer.
3. Click again to create the line.

| Action | Mac | Windows |
|---|---|---|
| Next candidate | Tap Option | Tap Alt |
| Previous candidate | Tap Option+Shift | Tap Alt+Shift |
| Previous / next candidate | `[` `]` | `[` `]` |
| Show all candidates | Hold Control | Hold Shift |
| Settings | Illustrator > Settings > Tangent Tool... | Edit > Preferences > Tangent Tool... |

## Uninstalling

Quit Illustrator first.

- Mac: Move the "TangentTool" folder in Applications > Adobe Illustrator 20xx > Plug-ins to the Trash.
- Windows: Right-click Start, choose "Installed apps", and uninstall "TangentTool".

## License

Please read the [License (LICENSE-en.txt)](LICENSE-en.txt). TangentTool may be used for commercial or non-commercial purposes; one license covers up to two computers. Transfer to third parties, redistribution, and modification are prohibited.
The Software does not collect or transmit your information or artwork. To confirm the installation, it uses information specific to your computer only on that computer.

## Author

chonp — kumipre7@gmail.com
Bug reports and suggestions will be taken into consideration.

---

Adobe and Illustrator are either registered trademarks or trademarks of Adobe Inc. in the United States and/or other countries.
TangentTool was developed independently by the author and is not provided, endorsed, or supported by Adobe Inc.
