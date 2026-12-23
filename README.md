# 栗林公園 秋 — 歩ける日本庭園

香川県高松市の栗林公園を、秋の紅葉の季節で再現したWindows用アプリです。園内を自由に歩けます。

A walkable recreation of Ritsurin Garden (Takamatsu, Japan) in autumn, for Windows. English notes are at the bottom.

![南湖と和船](images/south-pond.jpg)

> 個人がAI（Claude）を使って作った作品です。栗林公園・香川県の公式のものではありません。

## ダウンロード

[Releases](../../releases/latest) から次の2つを両方ダウンロードし、同じフォルダーに置いてください（合計約2.3GB）。

- `Ritsurin-Garden.zip.001`
- `Ritsurin-Garden.zip.002`

**7-Zipを使う場合**：`Ritsurin-Garden.zip.001` を右クリックして展開します。2つ目は自動で読み込まれます。

**7-Zipを使わない場合**：2つを置いたフォルダーでコマンドプロンプトを開き、次を実行してから、できた `Ritsurin-Garden.zip` を展開します。

```bat
copy /b Ritsurin-Garden.zip.001+Ritsurin-Garden.zip.002 Ritsurin-Garden.zip
```

展開したフォルダーの `Ritsurin.exe` を起動します。署名のないアプリなので、Windowsの警告が出ることがあります。ファイルが正しいかは `SHA256SUMS.txt` で確かめられます。

## 操作

| キー | 動き |
|---|---|
| W A S D | 歩く |
| Shift | 押しながら走る |
| マウス / ホイール | 見回す / ズーム |
| 1〜9 | 見どころへ移動（1 飛来峰、2 南湖、3 偃月橋、4 掬月亭、5 掬月亭の庭、6 楓岸、7 北湖と梅林橋、8 箱松、9 商工奨励館） |
| T | 昼・朝・夕の切り替え |
| F | 空中移動（E 上がる、Q 下がる） |
| P | 4K写真を保存（`%LOCALAPPDATA%\Ritsurin\Saved\Screenshots\Windows`） |
| H | 操作説明の表示 |
| Esc | 終了 |

## 動作環境

Windows（64ビット）と、DirectX 12に対応したGPUが必要です。動作を確かめたのは GeForce RTX 3090 の1台だけです。

## 再現の範囲

- 地形、池、道、橋、建物の位置は、国土地理院の標高データとOpenStreetMapをもとにしています。
- 木の1本ごとの位置と樹形、建物の細部は、写真を参考にした推定です。実際の園内とは違う所があります。

| | |
|---|---|
| ![掬月亭](images/kikugetsutei.jpg) | ![偃月橋](images/engetsukyo.jpg) |
| ![空から見た庭](images/from-above.jpg) | |

出典と利用条件は [CREDITS.md](CREDITS.md) にあります。

## English

Download both parts from [Releases](../../releases/latest), put them in one folder, and extract `Ritsurin-Garden.zip.001` with 7-Zip (or join them with the `copy /b` command above and unzip). Run `Ritsurin.exe`. Requires 64-bit Windows and a DirectX 12 GPU; tested only on a GeForce RTX 3090.

WASD to walk, Shift to run, mouse to look, 1–9 to jump to a sight, T for time of day, F to fly (E up, Q down), P to save a 4K photo, Esc to quit.

This is a personal project made with AI (Claude). It is not affiliated with Ritsurin Garden or Kagawa Prefecture. Tree positions and building details are estimates based on photos.
