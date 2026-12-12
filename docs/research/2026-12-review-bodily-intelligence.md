# ChatGPT（codex）ブランチ「身体知性と熟達」の点検と修正案

- 対象ブランチ：`codex/bodily-intelligence-expertise`（コミット 9d1624e、main の b0a1858 から分岐）
- 点検日：2026-12-12
- 点検者：Claude（このメモ自体も `researched` 相当。原典に当たった確認ではない）

凡例：✅ 複数の資料で確認／△ 二次資料のみ・一部確認／❓ 未確認

---

## 0. 概要

新規ファイルが42件で、既存ファイルの変更はない。

| 種別 | 件数 | ID |
|---|---|---|
| 人物 | 10 | benner, eleanor-gibson, ericsson, hatano, inagaki, ingold, latash, polanyi, ryle, schon |
| 著作 | 10 | deliberate-practice-1993, differentiation-enrichment, education-of-attention-essay, knowing-how-and-that, motor-abundance-2012, novice-to-expert, perceptual-learning-development, reflective-practitioner, tacit-dimension, two-courses-of-expertise |
| 概念 | 12 | adaptive-expertise, bodily-intelligence, deliberate-practice, education-of-attention, knowing-how, knowing-in-action, motor-abundance, motor-variability, perceptual-learning, reflection-in-action, routine-expertise, tacit-knowledge |
| 出来事 | 4 | expert-pt-2000, skill-focus-2002, sport-perception-2007, variability-learning-2014 |
| テーマ | 1 | expertise（order 25） |
| ルート | 5 | tacit-skill（100）, expert-perception（110）, professional-learning（130）, movement-solutions（120）, passing-on-skill（140） |

- 一時的な作業ツリーで検査し、`npm run validate`（234件）と `npm run build`（207ページ）が通ることを確認した。
- 今回 Claude が追加した「痛み」のページとは ID も order も重ならない。ChatGPT のブランチは既存ファイルを変更していないため、両方をマージしても衝突しない見込み。
- 全体として、熟達・暗黙知・知覚学習という主題の選び方はよく、CLAUDE.md の方針にもおおむね沿っている。
  - `bodily-intelligence` はサイト独自の用語だが、`philosophical` として扱われている。
  - 「運動のばらつき」は、利点を誇張しない書き方になっている。
- 直したいのは主に次の3点。
  - 人物間の関係（`relation` / `confidence`）が、史実より弱く書かれている箇所がある。
  - ルートの書式が既存のルートと揃っていない。
  - 本文が既存ページに比べて薄い。

---

## 1. 事実・書誌の修正案（優先度：高）

| ページ | 現状 | 修正案 | 根拠 |
|---|---|---|---|
| `events/sport-perception-2007` と `concepts/perceptual-learning` | Mann et al. 2007 のメタ分析の `type` が `primary` | `type: paper` に変更 | 論文は `paper` で記録するのがサイトの書式（CONTRIBUTING.md） |
| `people/ryle` | 主著『心の概念』（1949）が著作・出典にない | 出典に *The Concept of Mind*（1949）を追加 | ✅ |
| `people/ryle` の邦訳 | なし | 『心の概念』（みすず書房）を追加 | 訳者は ❓。坂本百大ほか訳とする資料と、別の訳者名を挙げる資料がある。書誌で確認してから入れる |
| `people/polanyi` | 人物ページに主著の情報が少ない | *Personal Knowledge*（1958）を出典に追加 | ✅。邦訳『個人的知識』（長尾史郎訳、ハーベスト社）は ❓ |
| `works/tacit-dimension` | 邦訳は高橋勇夫訳（ちくま学芸文庫、2003） | 現状のままでよい | ✅。旧訳（佐藤敬三訳、紀伊國屋書店、1980）を併記するなら ❓ を解消してから |
| `works/reflective-practitioner` | 柳沢昌一・三輪建二監訳（鳳書房、2007） | 現状のままでよい | ✅。抄訳『専門家の知恵』（佐藤学・秋田喜代美訳、ゆみる出版、2001）を併記してもよい（❓） |
| `works/two-courses-of-expertise` | 1984年版（北海道大学の紀要、HUSCAP 所収） | よく引かれる1986年版の書誌を追加 | Stevenson, Azuma & Hakuta (eds.) *Child Development and Education in Japan*, Freeman, 1986 所収 ✅ |
| `people/hatano`・`people/inagaki` | 生年（1935、1944）を記載 | 典拠を出典に記録するか、`lifespanLabel` で幅をもたせる | ❓（今回は確認できなかった） |
| `people/latash` | 生年1953 | 典拠を記録するか、`birth` を外して `lifespanLabel` に | ❓（ペンシルベニア州立大学のプロフィールに生年がない） |
| `people/ericsson` | `era: contemporary` | `late-c20` | 主著（1993年の論文）の時期に合わせる。cochrane（1909年生、主著1972年）が late-c20 であるのと同じ基準 |
| `people/ryle` | `era: late-c20` | `early-c20` | 『心の概念』（1949）は、同じ early-c20 のメルロ＝ポンティ『知覚の現象学』（1945）とほぼ同時期 |

---

## 2. 人物間の関係の修正案（優先度：高）

CLAUDE.md の方針1（関係の種類と確度を落とさない）に関わる。史実として確認できる直接の関係が、`conceptual_parallel` や `response_to` で弱く書かれている。

| ページ | 現状 | 修正案 | 理由 |
|---|---|---|---|
| `people/eleanor-gibson` → `gibson` | conceptual_parallel / medium | `direct_influence` / high（または `scientific_extension`）。note に共同研究を明記 | 2人は夫婦で、1955年に知覚学習の共著論文がある ✅ |
| `people/benner` → `dreyfus` | response_to / high | `direct_influence` / high | ベナーの段階モデルは、ドレイファスの技能習得モデルを看護に適用したもの ✅ |
| `people/ingold` → `gibson` | response_to / high | `direct_influence` / high | 「注意の教育」は J・J・ギブソン（1966）に由来する語で、インゴルドはそれを受け継いで展開した ✅ |
| `people/schon` → `dewey` | conceptual_parallel / medium | `direct_influence` / high | ショーンのハーバード大学の博士論文はデューイの探究の理論を扱った ✅（提出年は1954年と1955年の両説 △） |
| `people/ericsson` → `hatano` | conceptual_parallel / medium | `contrast` / medium | note 自体が「扱う問題が違う」と述べている。熟達の型（定型的／適応的）と、練習の量・質の議論を対比する関係として書くほうが正確 |
| `people/ryle` | `descartes` との関係なし | `descartes`：`criticism` / high を追加。概念 `mind-body-dualism` にもつなぐ | 『心の概念』の「機械の中の幽霊」「カテゴリー錯誤」は、デカルト的二元論への名指しの批判 ✅ |

補足：`ericsson` のページには、練習量が成績の個人差をどこまで説明するかをめぐる、のちのメタ分析も一文加えたい（Macnamara et al. 2014 など。書誌の細部は ❓）。熟慮的練習の重要性は認めつつ、「1万時間」の通俗的な理解とは区別できる。

---

## 3. ルートの書式（優先度：中）

- 5本のルートのほぼすべてのステップに `relation: conceptual_parallel` が付いている。人物から本人の概念へのステップ（例：`ryle` → `knowing-how`）にも付いている。
- 既存のルート（`health-normativity`、`body-schema` など）では、人物から本人の概念へのステップには `relation` を付けず、人物から人物への移行にだけ関係を書いている。
- 修正案：
  - 人物→本人の概念のステップの `relation` を削除する。
  - 人物間のステップは、上の2節の修正に合わせて `direct_influence` などへ変更する。
  - 人物から本人の概念への流れを示すことが重要な場合は、`note` に書く。

---

## 4. 本文の厚み（優先度：中）

- 新規ページの本文は短い1節のみのものが多い。既存ページは、人物なら「身体について何を考えたか／なぜ重要なのか／現代との接続」の3節、概念なら「歴史／哲学での意味／科学での意味／注意点」の4節で構成されている。
- 優先して加筆したいページ：
  - `polanyi`、`ryle`、`schon`：身体論の系譜の要になる人物。
  - `ericsson`：理学療法・スポーツの実務家に誤解されやすい「1万時間」論の扱い。
  - `motor-abundance` と `latash`：ベルンシュタインの自由度問題（既存ページ）との接続。

---

## 5. 未確認事項（❓）

- 波多野誼余夫・稲垣佳世子・ラタッシュの生年
- ライル『心の概念』の邦訳者
- ポランニー『暗黙知の次元』旧訳（佐藤敬三訳、1980）の書誌
- ショーン『専門家の知恵』（2001）の書誌
- López-Fernández et al.（2025）の「18研究中12研究」という記述（`motor-variability` 関連）

---

## 6. 推奨する進め方

1. `codex/bodily-intelligence-expertise` を main にマージする前に、1節と2節の修正を同じブランチ（または追いかけのコミット）で当てる。
2. ルートの書式（3節）は、まとめて機械的に直せる。
3. 本文の加筆（4節）は別作業として、ページごとに `researched` のまま進める。

マージと修正の適用は、オーナーの判断を待ってから行う。

---

## 7. 適用結果（2026-12-12 追記）

`codex/bodily-intelligence-expertise` を `claude/brave-bohr-is3s5v` にマージし、1〜3節の修正を当てた。codex ブランチそのものは変更していない。

**適用したもの**

- Mann et al. 2007 の `type` を `paper` に（sport-perception-2007、perceptual-learning、ルート expert-perception）。
- ライル：`era` を early-c20 に。*The Concept of Mind*（1949）を出典に追加。邦訳『心の概念』（みすず書房）は訳者・刊行年を「要確認」として記載。デカルトへの `criticism` / high と概念 `mind-body-dualism` を追加。
- ポランニー：*Personal Knowledge*（1958）と邦訳『個人的知識』（長尾史郎訳、ハーベスト社、1985、NDL で確認）を追加。
- 「熟達化の二つの道筋」：1986年版（Stevenson, Azuma & Hakuta 編）を追加。所収頁は要確認。
- 波多野誼余夫：生没年 1935–2006 を Wellcome Collection の典拠レコードで確認し出典に追加。
- 稲垣佳世子・ラタッシュ：`lifespanLabel` に「生年（要確認）」を表示。並べ替え用に `birth` は残した。
- エリクソン：`era` を late-c20 に。波多野との関係を `contrast` / medium に。Macnamara, Hambrick & Oswald（2014）を出典に追加し、本文に「1万時間」との違いを1節加筆（全体12%、スポーツ18%、エリート間1%）。
- 関係の修正：エレノア・ギブソン→ギブソン、ベナー→ドレイファス、インゴルド→ギブソン、ショーン→デューイを `direct_influence` / high に。ショーンの博士論文の典拠（infed.org）を追加。
- ルート5本：概念・本人の著作へのステップから `relation` を削除。人物間のステップを上記に合わせて変更（ショーンはポランニーを参照しているため tacit-skill では `direct_influence`）。
- López-Fernández et al.（2025）：抄録で「18研究を検討し、初期変動性が学習・適応能力を予測する強い証拠はない（関係そのものは否定しない）」と確認。未確認だった「18研究中12研究」の記述を抄録に沿って書き換え、書誌に巻・頁（565, 301–311）を追加。

**残っているもの**

- 4節（本文の厚み）は未着手。
- ❓：稲垣・ラタッシュの生年、『心の概念』の訳者、1986年版の所収頁、ショーン博士論文の提出年（1954／1955）、『暗黙知の次元』旧訳と『専門家の知恵』の書誌。
