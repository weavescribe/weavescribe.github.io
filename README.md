<h1><picture><source media="(prefers-color-scheme: dark)" srcset="logo/logo_dark.svg"><img src="logo/logo.svg" alt="WeaveScribe" width="360"></picture></h1>

**https://weavescribe.github.io/** (beta 0.92)

[日本語](#日本語)

WeaveScribe records archaeological textiles and plaited work, and draws weave diagrams for publication. By [Rikiya Sato](https://researchmap.jp/dbsmtkc) (Nagoya University).

![The WeaveScribe window: weave samples on the left, a herringbone twill with its draft and cross-section on the right](screenshot.png)

## Use

Open https://weavescribe.github.io/. Nothing is installed. The whole application is the single file `app.html`; download it and open it to work offline. Photographs and records are not sent anywhere; saved and unfinished figures stay in your browser. The interface is in Japanese and English.

| Tab | |
|---|---|
| **Yarns** | Arrange warp and weft as strips of colour, starting from a template if you like |
| **Weave** | Tabby, basket, twill, pointed, herringbone and diamond twill, satin, or your own draft; edges; plaiting |
| **Record** | Inventory number, dimensions, thread count, fibre, spin, ply and diameter; measuring on a photograph with a scale |
| **Style** | Yarn thickness, black-and-white patterns, twist lines, legend |
| **Paper** | Size in mm, resolution, scale bar, draft and cross-section, captions, plates, comparison tables |
| **Library** | Saved figures, CSV, WIF, reopening an exported figure |

Figures are exported as SVG, PNG or JPEG. SVG and PNG files carry the drawing settings, so they can be opened again and edited. The inventory number, context, source, notes and measurements are not included, and the settings can be left out.

## Formula

Each figure has a one-line formula, which can be edited to redraw it.

```
<warp> ; <weft> ; <weave> [ ; <options> ]
```

| | |
|---|---|
| Yarns | `A3` three threads of yarn A; `B4:2` four threads in pairs; `(B A)*4` repeat |
| Extent | <code>&#124; … &#124;</code> both edges kept; <code>&#124; … ?</code> one edge; `? … ?` fragment; `… ~` repeat unit |
| Weave | `1/1` tabby; `2/2` twill; `2/2(3)` step of 3; `B2/2` basket; final `'` reversed; `D:` draft |
| Options | `sv` selvedge; `we` warp ends; `sp` spaced groups; `rw`, `rf` reversal; `pl` plaiting angle; `d` thread count |

Example: `| (A4 B4)*2 A4 | ; B18 ~ ; 1/1`

## Limits

- Tested only in a Chromium-based browser.
- WIF files have not been tested in other weaving software.
- The size presets are a guide. Check the instructions of the journal.

## Citation

> Sato, R. 2026. *WeaveScribe*, v0.92 beta. https://weavescribe.github.io/

Please give the version number.

## Reporting errors

Open an [issue](https://github.com/weavescribe/weavescribe.github.io/issues), or write to the author by way of [researchmap](https://researchmap.jp/dbsmtkc).

## Use of AI

Claude (Anthropic), a generative AI, was used to write the code. The author planned the application, decided its specifications and its release, and is responsible for its content. The application itself does not use AI: figures are computed from what you enter.

## Version

- **0.92 beta** (2026-12-31) Unfinished work is kept in the browser. Threads can be picked on the figure itself. Changes can be undone from the notice. The figure stays in view on phones.
- **0.91 beta** (2026-12-30) First version in this repository.

## Licence

[MIT License](LICENSE) © 2026 Rikiya Sato. Figures made with WeaveScribe may be used freely.

---

# 日本語

考古学の布と編み組み品を記録し、論文に載せる模式図を描くアプリ。[佐藤力矢](https://researchmap.jp/dbsmtkc)（名古屋大学）作成。

## 使い方

https://weavescribe.github.io/ を開く。インストールは要らない。アプリは `app.html` 1 つで完結し、ダウンロードして開けばオフラインでも使える。写真や記録が外部に送られることはなく、保存した図と描きかけの図はそのブラウザの中に残る。画面は日本語と英語。

| タブ | |
|---|---|
| **糸** | 経糸・緯糸の並びを色の帯で組み立てる。ひな型から始めることもできる |
| **組織** | 平織、斜子、綾、山形綾、杉綾、菱綾、朱子、または自分で決めた意匠図。布の端、網代 |
| **記録** | 資料番号、法量、密度、素材、撚り、合糸、糸径。スケール入りの写真の上での計測 |
| **見た目** | 糸の太さ、白黒の描き分け、撚りの線、凡例 |
| **論文** | mm での仕上がり寸法、解像度、スケールバー、組織図と断面、図の説明文、図版、比較表 |
| **保存** | 図の保存、CSV、WIF、書き出した図からの再編集 |

図は SVG・PNG・JPEG で書き出せる。SVG と PNG には作図の設定が入り、開き直して続きを描ける。資料番号・遺構・出典・備考・計測の記録は入らない。設定ごと入れないこともできる。

## 式

図ごとに 1 行の式が付き、書き換えて図を組み直せる。

```
<経> ; <緯> ; <組織> [ ; <追加> ]
```

| | |
|---|---|
| 糸 | `A3` 糸 A が 3 本、`B4:2` 2 本 1 組で 4 本、`(B A)*4` くり返し |
| 範囲 | <code>&#124; … &#124;</code> 両端まで、<code>&#124; … ?</code> 片端、`? … ?` 断片、`… ~` 反復単位 |
| 組織 | `1/1` 平織、`2/2` 綾、`2/2(3)` ずらし 3、`B2/2` 斜子、末尾の `'` 表裏の反転、`D:` 意匠図 |
| 追加 | `sv` 耳、`we` 経糸の端、`sp` 束ばらし、`rw`・`rf` 折り返し、`pl` 網代の角度、`d` 打ち込み本数 |

例：`| (A4 B4)*2 A4 | ; B18 ~ ; 1/1`

## 制約

- 動作を確かめたのは Chromium 系のブラウザだけ。
- WIF は、他の織物ソフトで開けるかをまだ確かめていない。
- 寸法の選択肢は目安。投稿規定に合わせること。

## 引用

> Sato, R. 2026. *WeaveScribe*, v0.92 beta. https://weavescribe.github.io/

版の番号を添えること。

## 誤りの連絡

[Issues](https://github.com/weavescribe/weavescribe.github.io/issues) または [researchmap](https://researchmap.jp/dbsmtkc) からお知らせください。

## AI の利用

プログラムの作成に、生成 AI の Claude（Anthropic）を用いた。企画、仕様の決定、公開の判断は作成者が行い、内容の責任を負う。アプリの中で AI は使わず、図は入力した内容から計算して描く。

## バージョン

- **0.92 beta** (2026-12-31) 描きかけの図をブラウザに残す。図の中の糸を押して選べる。入れ替えや消去をその場で戻せる。スマートフォンで図を見ながら直せる。
- **0.91 beta** (2026-12-30) このリポジトリでの最初の版。

## ライセンス

[MIT License](LICENSE) © 2026 Rikiya Sato. Figures made with WeaveScribe may be used freely.
