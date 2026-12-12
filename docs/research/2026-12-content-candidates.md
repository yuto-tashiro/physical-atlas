# 追加コンテンツ候補 リサーチメモ

作成：2026-12-12　／　対象：Body Atlas（`src/content/**`）　／　状態：未コミットの作業メモ

このメモは、追加候補ごとに「確認できた事実」「確認できていない点」「証拠の状況」「既存ページとの関係」を整理したものです。
ここに書いた内容は、ページ化する前に必ず原典・書誌で照合してください。

## 凡例

| 記号 | 意味 |
|---|---|
| ✅ | 書誌データベース（NDL・CiNii・PubMed）、出版社、公的機関、査読論文の書誌で確認 |
| △ | 二次資料でのみ確認、または細部（頁・版・訳者など）が未確認 |
| ❓ | 未確認、または資料間で食い違いがある。ページ化の前に人手で確認が必要 |

- 新規ページは `reviewStatus: researched` を想定。❓が本文の核心に残るものは `draft` にする。`reviewed` は付けない。
- `relatedPeople` は CONTRIBUTING.md の慣行どおり、後代の人物（影響を受けた側）のページに書く。
- 直接の影響関係が史料で確認できないものは `conceptual_parallel` + `confidence: medium` とし、`note` に理由を書く。

---

## 1. 先に直したい既存ページ（リサーチ中に見つかった問題）

### 1-1. 内受容：「心拍知覚課題による個人差の測定」を堅実な知見としている

- 該当箇所
  - `concepts/interoception.md` の `evidenceNote`（「…心拍知覚課題などによる個人差の測定は比較的堅実な知見」）
  - `topics/emotion.md` 26行目（「比較的堅実：…心拍知覚課題による個人差の測定。」）
- 問題：シャンドリーの心拍カウント課題は、成績が実際の心拍数や「自分の心拍についての知識・信念」に左右されることが示され、
  内受容の精度の測定法としての妥当性が強く疑われている。✅
  - Zamariola et al. (2018) *Biological Psychology*：572人のデータで、スコアが心拍数そのものと構造的に結びついていることを指摘。✅
  - Desmedt らの一連の研究：課題が心拍の知覚以外のものを測っている可能性を指摘。✅
  - 2023年のコメンタリーは「30年分の、妥当性に疑問を投げかける証拠」と表現している。✅
- 修正案：「内受容の神経経路（迷走神経・脊髄視床路・島皮質）は比較的堅実。一方、個人差の測定法、とくに心拍カウント課題の妥当性は論争中」。
  - CLAUDE.md の方針（比較的堅実なのは「内受容感覚の神経基盤」）とも合う。`evidenceStatus: established` は神経経路について維持してよい。

### 1-2. 内部環境（`events/milieu-interieur.md`）：初出年と翻訳書誌

- summary は「『実験医学序説』（1865）で…概念を提示した」としているが、ベルナールは1850年代からこの語を用いており、
  「内部環境の固定性」としての定式化は晩年（1878年前後）の講義録である。1865年の『序説』は概念の初出ではない。△
  （初出を1854年とする資料と1850年代後半とする資料があり、❓）
- 修正案：`yearLabel: 1850年代–1878` を加え、summary を「1850年代から用い、『実験医学序説』でも論じ、晩年に内部環境の固定性として定式化」に。
- 翻訳の出典に刊行年がない。三浦岱栄訳は岩波書店1938年刊が CiNii で確認できる ✅。
  創元社版（1948）、創元文庫版（上下、1952）、東京創元社新版（1961）もある ✅。岩波文庫として出たかは NDL の記録上ほぼ確実だが △。
- 関連：キャノンが「ホメオスタシス」を造語したのは1926年、主著『からだの知恵』は1932年。△

### 1-3. トラウマと身体：ポリヴェーガル理論の扱い

- 現状、サイト内にポリヴェーガル理論への言及はない（`grep` で確認）。
- ただし『身体はトラウマを記録する』はポージェスの理論に依拠する部分があるとされる（△、原典で該当章を確認）。
  トラウマ関連ページに「ポリヴェーガル理論は論争中」と一文添える価値がある。
  - Grossman (2023) *Biological Psychology* 180:108589 は、理論の5つの基本前提がいずれも支持できないか、極めて考えにくいと論じた。✅
  - 2026年には Grossman らによる "Why The Polyvagal Theory Is Untenable"（*Clinical Neuropsychiatry*）も出ている。✅
  - ポージェス側も反論を発表している ✅（論文の書誌は❓）。
- `evidenceStatus` を付けるなら `contested`。

---

## 2. 新規候補（クラスタ別）

優先度の目安：★★★＝ご専門と直結し、サイトの空白が大きく、確認済み事項が多い。★★＝価値は高いが確認事項が残る。★＝後回し可。

### A. 運動制御・運動学習 ── 「ベルンシュタイン以後」 ★★★

現状、`fields: movement-science` の人物はベルンシュタイン1人だけ。一方で、既存ページ（`bernstein`、`degrees-of-freedom`、`gibson`、`affordance`、`coordination-and-regulation`）は
ニューウェル、ケルソー、テーレン、制約主導アプローチにすでに言及しているので、ページを作れば即座に網の目に組み込める。

#### A1. 出来事 `hkb-model-1985`「両手協調の相転移（HKBモデル）」

- ✅ Haken, Kelso & Bunz, "A theoretical model of phase transitions in human hand movements", *Biological Cybernetics* 51: 347–356 (1985), DOI 10.1007/BF00336922
- ✅ 左右の指を逆位相で動かしていても、周波数を上げると臨界点を超えたところで同位相に切り替わる。この切り替わりを、指どうしの「相対位相」という集団変数のダイナミクスとして定式化した。多安定性と相転移を示す自己組織化の例とされる。
- ✅ 1986年に Schöner, Haken & Kelso が確率的な拡張版を発表（*Biol Cybern* 53）。
- 案：`kind: discovery`、`era: late-c20`、`concepts: [degrees-of-freedom]`、関連概念として新設の `coordination-dynamics`（協調ダイナミクス）
- 証拠状況（概念ページ側）：両手協調の現象としては `established`、運動協調一般の理論としては `developing`

#### A2. 人物 `thelen`「エスター・テーレン」（1941–2004）

- ✅ 生没年（1941年5月20日〜2004年12月29日）
- △ Thelen & Fisher (1982) ほか：新生児の「歩行反射」が消えるのは神経成熟のためではなく、脚の重さの増加など複数の系の相互作用による、と示した一連の実験（脚に重りをつける等）。原典で要確認。
- △ Thelen & Smith (1994) *A Dynamic Systems Approach to the Development of Cognition and Action*（MIT Press）。
  ※ Smith & Thelen 編 (1993) *A Dynamic Systems Approach to Development: Applications* は別の本。混同に注意。
- 関係案：`bernstein` → `scientific_extension` / `medium`、`gibson` → `direct_influence` / `medium`（❓：影響の明示箇所を原典で確認）

#### A3. 概念 `constraints-led-approach`「制約（ニューウェルの制約モデル）と制約主導アプローチ」

- ✅ Newell, K. M. (1986) "Constraints on the development of coordination." Wade & Whiting (eds.) *Motor Development in Children: Aspects of Coordination and Control*, Martinus Nijhoff.（頁数は❓）
- ✅ 運動パターンは「個体（生体）」「環境」「課題」の3種の制約の相互作用から立ち現れる、とする枠組み。
- 既存の `degrees-of-freedom` は Newell 1986 を出典に挙げているので、そこから参照できる。
- `evidenceStatus: developing`（指導法としての制約主導アプローチは、介入研究が蓄積途上）
- 人物ページ `newell` は生年が❓のため保留。概念ページの本文で扱う。

#### A4. 概念 `motor-program-schema`「一般化運動プログラムとスキーマ理論」

- ✅ Schmidt, R. A. (1975) "A schema theory of discrete motor skill learning", *Psychological Review* 82(4): 225–260, DOI 10.1037/h0076770
- ✅ アダムスの閉ループ理論への応答。個別の動きではなく「一般化運動プログラム」とパラメータの関係（スキーマ）を学ぶ、とした。「練習の多様性仮説」が最もよく検証された予測。
- 位置づけ：1980年代の「運動プログラム説 対 ダイナミカルシステムズ／生態学的アプローチ」論争の一方の極。A1〜A3 と `contrast` の関係で並べると論争の構図が見える。
- `evidenceStatus: developing`（練習の多様性の効果は部分的に支持、理論全体には強い批判もある）

#### A5. 概念 `attentional-focus`「注意の焦点（外的焦点の優位）」 ★★★（論争中の典型例）

- ✅ 出発点：Wulf, Höß & Prinz (1998) *Journal of Motor Behavior* 30(2): 169–179。スキー・シミュレーター課題で、足（内的焦点）より装置の車輪（外的焦点）に注意を向けた群の学習・保持が良かった。
- ✅ Chua, Jimenez-Diaz, Lewthwaite, Kim & Wulf (2021) *Psychological Bulletin*：表題どおり外的焦点の優位を支持する系統的レビュー・メタ分析。
  出版バイアスや異質性をどう評価したかの細部は、検索要約では 2024 年論文の記述と混ざって見えたため❓（原文で確認）。
- ✅ McKay et al. (2024) "Reporting bias, not external focus", *Psychological Bulletin* 150(11): 1347–1362, DOI 10.1037/bul0000451：
  頑健ベイズ・メタ分析で出版バイアスを補正すると、パフォーマンス・保持・転移などすべての指標で効果は無視できる大きさになった。
- `evidenceStatus: contested`
- 意義：指導現場で「定説」として広まった言語教示の知見が、メタ科学によって揺らいでいる例。再現性危機（`replication-crisis`）と並べて読める。
  OPTIMAL理論（ウルフとルースウェイト。2016年とされるが書誌は❓）に触れる場合は、同じく検証途上として書く。

#### A6. 出来事 `iriki-tool-use-1996`「道具を取り込む身体図式（入來ら 1996）」 ★★★

- ✅ Iriki, Tanaka & Iwamura (1996) "Coding of modified body schema during tool use by macaque postcentral neurones", *NeuroReport* 7(14): 2325–2330, DOI 10.1097/00001756-199610020-00010, PMID 8951846
- ✅ 熊手で餌を取るよう訓練したマカクの中心後回尾側部で、体性感覚と視覚の両方に応じるニューロンを記録。道具使用の後、視覚受容野が熊手の先や届く範囲まで広がった。
- 関係：`body-schema`（概念）、`body-schema-1911`（ヘッドとホームズ）、`tool`（トピック）、`body-tool`（ルート）、`merleau-ponty`（盲人の杖の議論と `conceptual_parallel`）
- 注意：マカクの単一ニューロン研究。ヒトの「道具の身体化」研究への外挿は `developing` として書く。東アジア発の身体研究として、日本の研究者の仕事を正面から扱える点も大きい。

#### A7. 出来事 `penfield-homunculus-1937`「ペンフィールドのホムンクルス」とその改訂

- ✅ Penfield & Boldrey (1937) *Brain* 60: 389–443。100人超の患者の電気刺激所見に基づく。△
- △ 図を描いたのはマギル大学の医学イラストレーター、ホーテンス・カントリー。1937年論文には名前がなく、1950年のモノグラフ序文で謝辞が記された。
- △ 図は模式図であり、実際の皮質マッピングの通りに描けば人型にはならない、との分析がある（Preul ら 2019）。
- ✅ Gordon et al. (2023) "A somato-cognitive action network alternates with effector regions in motor cortex", *Nature* 617: 351–359, DOI 10.1038/s41586-023-05964-2：
  一次運動野は足・手・口の領域と、それらの間に挟まる「体性認知行為ネットワーク（SCAN）」が交互に並ぶ構造をもつ、と提案。
- 注意：SCAN は少人数の高精度 fMRI（成人7人＋マカク・乳幼児データ）に基づく。`developing` として書く。

#### A8. 出来事 `hm-procedural-memory`「H.M. と手続き記憶」 ★

- ✅ コーキン『ぼくは物覚えが悪い――健忘症患者H・Mの生涯』早川書房、2014（原題 *Permanent Present Tense*）。訳者名は❓
- ❓ ミルナー（1962）の鏡映描写課題：新しい出来事を覚えられないのに、運動技能は日を追って上達した、という報告。原典の書誌を要確認。
- 意義：「身体が覚える」（既存の `habit`）に神経心理学の裏づけを与える。確認事項が多いので後回し。

#### A 用ルート案 `after-bernstein`「ベルンシュタイン以後――自由度から制約へ」

`bernstein` → `degrees-of-freedom` → `hkb-model-1985` → `thelen` → `constraints-led-approach` →（対比）`motor-program-schema` →（論争）`attentional-focus` → `skill-acquisition`

---

### B. 痛みの科学 ★★★

現状、痛みを主題とするページはない。理学療法・スポーツ医学の実務と最も接続する領域で、「痛み＝組織損傷の信号」という素朴なモデルからの転換を通史として描ける。

#### B1. 出来事 `gate-control-1965`「ゲートコントロール理論」

- ✅ Melzack & Wall, "Pain mechanisms: a new theory", *Science* 150(3699): 971–979 (1965-11-19), DOI 10.1126/science.150.3699.971
- ✅ 脊髄後角に、太い線維と細い線維の入力の釣り合いで痛みの伝達を調節する「ゲート」がある、と提案。
- △ 提案された神経回路の細部はその後支持されなかった（Mendell 2014 の回顧）。しかし「痛みは中枢で調節される」という枠組みを確立し、心理的要因の正当な位置を開いた。
- 関係：`descartes`（特異性説の象徴としてデカルトの図が引かれる）と `criticism`。人物ページ `melzack` を作るなら生没年は❓

#### B2. 概念 `pain-neuromatrix`「ニューロマトリックス」

- ✅ Melzack (1999) "From the gate to the neuromatrix", *Pain* Suppl 6: S121–S126
- ✅ 脳内に広く分布する「身体–自己ニューロマトリックス」が痛みの経験の出力パターンを生成する、という構想。幻肢痛を重要な根拠とする。
- `evidenceStatus: developing`（発見的な枠組みとして影響力は大きいが、全体を直接検証するのは難しい）
- 関係：`body-image`、`body-schema`、`interoception`

#### B3. 出来事 `iasp-pain-definition-2020`「痛みの定義の改訂（IASP 2020）」 ★★★

- ✅ Raja SN et al. (2020) *Pain* 161(9): 1976–1982, DOI 10.1097/j.pain.0000000000001939。1979年以来初の改訂。
- ✅ 定義：「実際の組織損傷もしくは組織損傷が起こりうる状態に付随する、あるいはそれに似た、感覚かつ情動の不快な体験」（訳語は日本疼痛学会版で要照合）
- ✅ 6つの注記：痛みは個人的経験で生物・心理・社会的要因の影響を受ける／痛みと侵害受容は別物／痛みの概念は人生経験を通じて学ばれる／本人の訴えは尊重されるべき／通常は適応的だが機能や幸福を損なうことがある／言葉で表せないことは痛みがないことを意味しない
- ✅ 日本疼痛学会理事会が2020年7月16日付で日本語訳を承認・公開。
- 関係：`lived-body`、`interoception`、ルート `measuring-health`（「主観的経験をどう扱うか」の論点）

#### B4. 出来事 `mirror-box-1996`「鏡の箱と幻肢」

- ✅ Ramachandran & Rogers-Ramachandran (1996) "Synaesthesia in phantom limbs induced with mirrors", *Proc R Soc B* 263(1369): 377–386, DOI 10.1098/rspb.1996.0058
- 治療法としての証拠：系統的レビューの結論は割れている（2016年のレビューは「証拠不十分」、2011年のレビューは「低い質の証拠」、2021年のメタ分析は統合効果が大きいが異質性も大きい）。△
- `evidenceStatus`（関連概念で付けるなら）：`contested`
- 人物ページ `ramachandran` を作る場合、生年と邦訳『脳のなかの幽霊』の書誌は❓

#### B5. 概念 `pain-neuroscience-education`「痛みの神経科学教育（PNE）」

- △ 2024〜2025年のメタ分析群：慢性腰痛に対して短期的な効果が報告されているが、運動療法など他の介入と組み合わせたときに主に効果が出る。
- `evidenceStatus: developing`。「説明だけで痛みが消える」という主張は支持されない、と明記する。

#### B 用トピック案 `pain`「身体はなぜ痛むのか」

問い：「痛みは組織損傷の信号か、それとも脳がつくる経験か」。デカルト → ゲートコントロール → ニューロマトリックス → IASP 2020 → PNE の順に、確立した知見と論争中の主張を分けて書く。

---

### C. 健康の定義・ストレス・ウェルビーイング ★★★

既存の `health-normativity`・`measuring-health` ルート、`healthism`・`biological-normativity` 概念と直結する。
ヘルスケア・ウェルビーイング事業の思想的な土台を通史として示せる領域。

#### C1. 出来事 `who-health-definition-1946`「WHO憲章の健康の定義」

- ❓ 憲章の採択（1946年7月）と発効（1948年4月）の日付は WHO の一次資料で確認する。
- ✅ 1998年、WHO 執行理事会が決議 EB101.R2 で、定義に「dynamic（動的）」と「spiritual（霊的）」を加える案を総会に勧告。
- ✅ 1999年の第52回総会では採択されず、定義の文言は現在まで変わっていない（日本公衆衛生雑誌2004年の論考は「否決」と記述）。
- ✅ 2022年にもアラブ首長国連邦が「spiritual」の再導入を提案している。
- 関係：`canguilhem`（正常と病理）、`healthism`

#### C2. 出来事 `engel-biopsychosocial-1977`「生物心理社会モデルの提唱」 ★★★

- ✅ Engel, "The need for a new medical model: a challenge for biomedicine", *Science* 196(4286): 129–136 (1977-04-08)
- ✅ 批判：Ghaemi (2010) *The Rise and Fall of the Biopsychosocial Model*（Johns Hopkins UP）は「科学的モデルでも哲学的に一貫したモデルでもない」と批判。
  一方、書評には「臨床・教育の枠組みとしては機能する」という評価もある。
- 概念ページ `biopsychosocial-model` を作るなら `evidenceStatus: philosophical`（実証命題ではなく枠組み）
- 理学療法では、痛みやリハビリの枠組みとして広く用いられる一方、「何でも心理社会的要因に帰す」誤用への批判もある、という両面を書くと実務的。

#### C3. 概念 `salutogenesis`「健康生成論と首尾一貫感覚（SOC）」

- ✅ アントノフスキーの2大著作：*Health, Stress and Coping*（1979）と *Unraveling the Mystery of Health*（1987）
- ✅ 邦訳：『健康の謎を解く――ストレス対処と健康保持のメカニズム』山崎喜比古・吉井清子監訳、有信堂高文社、2001年4月
- 「なぜ病気になるか（疾病生成）」ではなく「なぜ健康でいられるか」を問う視点の転換。SOC は把握可能感・処理可能感・有意味感の3要素。
- `evidenceStatus: developing`（SOC 尺度は広く使われるが、因果的主張は限定的）
- 人物ページ `antonovsky` の生没年は❓

#### C4. 出来事 `ottawa-charter-1986`「オタワ憲章（ヘルスプロモーション）」

- ✅ 第1回ヘルスプロモーション国際会議（オタワ、1986年11月17〜21日）、憲章は11月21日付。
- ✅ 5つの活動領域：健康的な公共政策づくり／支援的環境の創出／個人技術の開発／地域活動の強化／保健サービスの方向転換

#### C5. 出来事 `icf-2001`「国際生活機能分類（ICF）」 ★★★

- ✅ 2001年5月、第54回世界保健総会の決議 WHA54.21 で、国際障害分類（ICIDH、1980）の改訂版として採択。
- ✅ 日本語版「国際生活機能分類――国際障害分類改訂版」は厚生労働省が2002年8月に公表。書籍版の出版社（中央法規出版）は❓
- 意義：障害を個人の欠損ではなく、心身機能・活動・参加と環境因子の相互作用として捉える。リハビリテーション職の共通言語。
- ❓ 障害の社会モデル（UPIAS 1976、オリバー 1983）との関係は別途確認してから書く。

#### C6. 出来事 `positive-health-2011`「健康の再定義の提案（ヒューバーら 2011）」

- ✅ Huber et al., "How should we define health?", *BMJ* 343: d4163 (2011-07-26)
- ✅ 慢性疾患が増えた時代に「完全な良好状態」という WHO の定義は合わない、として、社会的・身体的・感情的な課題に直面したときの「適応し、自己管理する能力」へと重心を移すことを提案。
- ✅ 「ポジティヴ・ヘルス」という用語と6つの次元は、2016年の *BMJ Open* の後続研究で提示されたもの（2011年論文ではない）。混同に注意。

#### C7. 出来事 `morris-bus-1953`「ロンドンバス研究（モリスら 1953）」

- ✅ Morris, Heady, Raffle, Roberts & Parks, "Coronary heart-disease and physical activity of work", *Lancet* 1953; 262: 1053–1057, 1111–1120
- ✅ 2階建てバスの車掌（終日階段を上り下りする）は運転手より冠動脈疾患が少なく、発症しても軽症で生存しやすかった。身体活動疫学の出発点とされる。
- ❓ 後年、採用時点で車掌と運転手の体格（制服のサイズ）に差があったという指摘がある。原典で確認できれば、交絡の問題として併記する。

#### C8. 概念 `homeostasis`「ホメオスタシス」と人物 `cannon`

- △ キャノンは1926年に homeostasis の語をつくり、1932年の *The Wisdom of the Body* で体系化。
- ✅ 邦訳：『からだの知恵――この不思議なはたらき』講談社学術文庫、1981年12月。訳者名は❓（NDL の記録は「ほか」表記）
- 関係：`william-james`（ジェームズ＝ランゲ説への批判、`criticism`）は既存ページ `what-is-an-emotion` がすでに言及。`milieu-interieur`（ベルナール）からの `direct_influence`。

#### C9. 出来事 `selye-gas-1936`「汎適応症候群（セリエ 1936）」

- ✅ Selye, "A syndrome produced by diverse nocuous agents", *Nature* 138: 32 (1936-07-04), DOI 10.1038/138032a0。警告反応期・抵抗期・疲憊期の3相。
- ✅ 1936年の短報には「ストレス」という語は出てこない（後年のモノグラフで用いる）。
- ✅ 重要な注意：セリエはたばこ産業から多額の研究資金を受け、その研究は喫煙と疾患の因果を争う訴訟で産業側に利用された
  （Petticrew & Lee 2011, *American Journal of Public Health* 101(3): 411–418）。
- ✅ スポーツ科学への波及：トレーニングのピリオダイゼーション理論はセリエのストレス理論を柱としてきたが、Kiely (2018) *Sports Medicine* 48(4): 753–764 は、
  それが古いストレス科学に依拠したまま更新されていないと批判。アスレティックトレーナーの実務に直結する論点。

#### C10. 概念 `allostasis`「アロスタシスとアロスタティック負荷」

- ✅ Sterling & Eyer (1988) "Allostasis: a new paradigm to explain arousal pathology", Fisher & Reason (eds.) *Handbook of Life Stress, Cognition and Health*, Wiley, pp. 629–649
- ✅ McEwen (1998) "Protective and damaging effects of stress mediators", *NEJM* 338(3): 171–179：慢性的なストレス応答の「代償」としてのアロスタティック負荷。
- `evidenceStatus: developing`（アロスタティック負荷指標の作り方が研究ごとに異なる）
- 関係：`interoception`、`active-inference`、`lisa-feldman-barrett`（予測的調節としての身体予算）

#### C 用ルート案

1. `defining-health`「健康をどう定義してきたか」：`who-health-definition-1946` → `canguilhem` → `engel-biopsychosocial-1977` → `salutogenesis` → `ottawa-charter-1986` → `icf-2001` → `positive-health-2011` → `healthism`
2. `stress-lineage`「内部環境からアロスタシスへ」：`milieu-interieur` → `homeostasis` → `selye-gas-1936` → `allostasis` → `interoception` / `active-inference`（注記ノードでピリオダイゼーション批判に触れる）

---

### D. 既存ページで言及済み・未作成の人物 ★★

既存ページから名前が出ているのにリンク先がない人物。作ると逆リンクが自動生成され、網の目が一気に密になる。

| ID案 | 人物 | 確認できた書誌・事実 | 関係案（後代側に書く） |
|---|---|---|---|
| `mauss` | マルセル・モース（1872–1950）△ | ✅『社会学と人類学』弘文堂、全2巻（1973–1976、CiNii）。訳者は既存ページの「有地亨ほか」を❓のまま維持 ／ ✅『贈与論 他二篇』森山工訳、岩波文庫、2014 | `bourdieu` 側に `mauss` を `direct_influence` / `high`（ハビトゥス概念の継承。△原典の該当箇所を確認） |
| `claude-bernard` | クロード・ベルナール（1813–1878）△ | 1-2 を参照 | `cannon` 側に `direct_influence` / `high` |
| `kurt-goldstein` | クルト・ゴルトシュタイン（生没年❓） | ✅『生体の機能――心理学と生理学の間』村上仁・黒丸正四郎訳、みすず書房、1957。改版1970、新装版1983 ✅ ／ 英訳 *The Organism*（1939）✅ ／ 原著刊行年1934は❓ | `merleau-ponty` 側（シュナイダー症例の利用）、`canguilhem` 側に `direct_influence` / `high`（△該当箇所を確認） |
| `viktor-von-weizsacker` | ヴィクトーア・フォン・ヴァイツゼッカー（1886–1957）✅ | ✅『ゲシュタルトクライス――知覚と運動の人間学』木村敏・濱中淑彦訳、みすず書房、1975。新装版2022 ✅ ／ 原著は1940年刊が通説だが1939年とする文献もある❓ | `kimura-bin` 側に `direct_influence` / `high`（木村は訳者であり、「あいだ」論の源泉）✅ |
| `watsuji-tetsuro` | 和辻哲郎（生没年❓） | ✅『風土――人間学的考察』1935、『人間の学としての倫理学』1934 ／ 出版社（岩波書店）は△ | 和辻側に `heidegger` を `criticism` / `high`（時間性の偏重への批判と空間性・風土性の強調）✅ |
| `dogen` | 道元（生没年❓、通説は1200–1253） | △「身心脱落」は如浄の語録や漢訳大蔵経に見えず、「心塵脱落」との関係が議論されている ／ ✅ 体験の時期をめぐる「面授時脱落」と「叱咤時脱落」の区別（杉尾玄有） | `yuasa-yasuo` 側に `reinterpretation` / `medium`。本文に「諸説あり」を明記 |
| `benner` | パトリシア・ベナー（生年❓） | ✅ ドレイファスの技能習得モデルを看護に応用（初心者→新人→一人前→中堅→達人）／ 邦訳『ベナー看護論――初心者から達人へ』医学書院（訳者・版は❓） | ベナー側に `dreyfus` を `direct_influence` / `high`（△） |
| `f-m-alexander` | F. M. アレクサンダー（生没年❓） | ✅ ATEAM 試験（Little et al., *BMJ* 2008; 337: a884）：慢性・再発性腰痛579人、イングランドの64診療所。24回のレッスンは1年後も障害スコアを改善、6回のレッスン＋運動は24回の約72％の効果、マッサージの効果は1年で消失 | 方法の `evidenceStatus`：`developing`（大規模 RCT は腰痛で1本） |
| `feldenkrais` | モーシェ・フェルデンクライス（生没年❓） | ✅ Hillier & Worley (2015)：20件の RCT、高齢者のバランス改善に有利なメタ分析結果だが異質性が大きく質は低〜中 ／ ✅ 2024年に豪州政府の自然療法レビューで評価対象になっている（結論は未取得❓） | `evidenceStatus`：`developing` |
| `alva-noe` | アルヴァ・ノエ（生年❓） | ✅『知覚のなかの行為』春秋社、2010年10月（門脇俊介訳。監訳者などの表記は❓）／ 原著刊行年は2004年と2005年で資料が割れる❓ | `merleau-ponty`・`gibson` を `direct_influence` / `medium`、`varela` を `conceptual_parallel` / `medium` |

> 注：2008年の *BMJ* 試験の名称は **ATEAM**。頸部痛を対象にした別の試験（ATLAS）と混同しないこと（ATLAS の書誌は❓）。

---

### E. 地域の系譜 ★★

`region: south-asia` の人物が0人、`islamicate` が1人（イブン・スィーナー）。CLAUDE.md の「東洋・日本の身体論を対等な系譜として」の方針に沿う。

#### E1. 著作 `yoga-sutra`「ヨーガ・スートラ（パータンジャラ・ヨーガ・シャーストラ）」

- ✅ 成立年代：マースは2006年に紀元後325〜425年ごろとし、2023年には400年前後に絞り込んだ。根拠はヴァスバンドゥとの論争関係、注釈史、写本のコロフォンなど。
- ✅ マースは、スートラと注釈（バーシャ）は本来ひとつの著作で、パタンジャリという編者兼著者によるとする。ただし注釈をヴィヤーサらに帰する従来説もあり、異論は残る。
- △ 坐法（アーサナ）への言及はごくわずかで、近代のポーズ中心のヨガとは大きく異なる（II.46「坐法は安定して快適なもの」の訳文は❓）。
- ❓ 邦訳：佐保田鶴治『解説 ヨーガ・スートラ』（平河出版社）など、要確認。
- 案：`region: south-asia`、`era: ancient`

#### E2. 出来事または概念「近代ポーズ・ヨガの成立」

- ✅ Singleton (2010) *Yoga Body: The Origins of Modern Posture Practice*, Oxford University Press。世界に広まったポーズ中心のヨガは、ハタ・ヨーガの伝統からの大きな断絶であり、20世紀の体操・身体文化と混ざり合って生まれた、と論じる。
- ✅ 邦訳は大隅書店から2014年に刊行（SOAS の登録情報）。邦題と訳者は❓
- 意義：E1 と並べると、「伝統の身体技法」がどう近代に再編されたかを示せる。`regimen`、`movement` トピックと接続。

#### E3. 人物 `ibn-al-nafis`「イブン・アン＝ナフィース」

- ✅ 『イブン・スィーナー「医学典範」解剖学注解』で肺循環を記述し、ガレノスの「心室中隔の孔」説を退けた。
- ✅ 1924年、エジプト人医師タターウィーがフライブルク大学の博士論文のためにベルリンの写本を調べて再発見し、医学史家マイアーホーフが意義を認めた。
- ❓ 生年は1210年説と1213年説、注解の執筆年は1242年ごろ説と1268年ごろ説がある。本文に「諸説あり」と明記する。
- 関係案：`avicenna` を `response_to` / `high`、`galen` を `criticism` / `high`、`harvey` は `conceptual_parallel` / `low`（ハーヴィーが彼を知っていた証拠はない、と `note` に書く）

#### E4. 日本の稽古・体操の近代（ルート案 `japan-body-practice`）

| ID案 | 人物 | 確認できた事実 | 未確認 |
|---|---|---|---|
| `kano-jigoro` | 嘉納治五郎（1860–1938） | ✅ 1882年（明治15年）に講道館柔道を創始。同年、下谷・永昌寺の書院を借りて嘉納塾を開き、これが講道館の前身とされる（両者を区別して書く）／ ✅ 1922年（大正11年）に「精力善用」「自他共栄」を掲げる ／ ✅ 国民全体の体力向上に強い関心をもった文部官僚でもあった | 講道館文化会の設立と1922年の標語発表の関係 |
| `noguchi-michizo` | 野口三千三（1914–1998） | ✅『原初生命体としての人間』三笠書房、1972 ／ 岩波書店「同時代ライブラリー」版、1996 | 岩波現代文庫版（2003）の有無 |
| `takeuchi-toshiharu` | 竹内敏晴（1925–2009） | ✅『ことばが劈かれるとき』ちくま文庫、1988（もとは思想の科学社刊）／ 幼時に耳を病み、ことばを取り戻していく経験が出発点 ／ ✅『「からだ」と「ことば」のレッスン』講談社 | 思想の科学社版の刊行年（1975年か）／ 野口体操からの影響（`direct_influence` にできるか） |

- ルートの流れ案：`zeami` → `kaibara-ekiken` → `kano-jigoro` → `noguchi-michizo` → `takeuchi-toshiharu` → `yuasa-yasuo` → `ichikawa-hiroshi`
- ❓ 荘子「庖丁解牛」（養生主篇）も熟達論の起点として有力。訳書の書誌（金谷治訳注、岩波文庫など）を確認してから着手。

---

### F. 現象学・社会理論の補完 ★★

| ID案 | 人物・著作 | 確認できた事実 | 未確認 | 関係案 |
|---|---|---|---|---|
| `michael-polanyi` | マイケル・ポランニー『暗黙知の次元』 | ✅ 高橋勇夫訳、ちくま学芸文庫、2003年12月（ISBN 978-4-480-08816-1） | 佐藤敬三訳（紀伊國屋書店、1980）、原著刊行年（1966）、生没年 | `merleau-ponty` と `conceptual_parallel` / `medium`（直接の影響は未確認、と `note` に）。`dreyfus` 側に `polanyi` を書けるかは原典で確認 |
| `drew-leder` | ドルー・レーダー *The Absent Body* | ✅ University of Chicago Press、1990年6月、229頁。健康なときに身体が経験から「消える」こと、痛みや病気で身体が「異物として現れる」ことを論じる | 邦訳は見つからない。生年 | `merleau-ponty` を `direct_influence` / `high`（△）。`canguilhem`（「器官の沈黙」）と `conceptual_parallel` / `medium` |
| `iris-marion-young` | アイリス・M・ヤング「女の子みたいに投げる」 | ✅ 1980年 *Human Studies* 誌に発表、1990年（インディアナ大学出版）と2005年（オックスフォード大学出版）の論集に収録。ボーヴォワールとメルロ＝ポンティに依拠し、女性の運動の「ためらい」を社会的に形成された身体性として分析 | 邦訳は見つからない。生没年 | `merleau-ponty` を `criticism` / `high`（男性中心の身体論への批判的拡張） |

- 次の段階の候補（未調査）：ハヴィ・カレル（病いの現象学）、トマス・フックス（身体性と精神医学）、エヴァン・トンプソン *Mind in Life*（2007）

---

### G. 論争中の知見の更新（既存ページの補強）

| 対象 | 追記案 | 確認 |
|---|---|---|
| `concepts/interoception.md`、`topics/emotion.md` | 1-1 のとおり | ✅ |
| `concepts/trauma-embodiment.md` | 1-3 のポリヴェーガル理論の注記 | ✅（ポージェス反論の書誌は❓） |
| `concepts/sense-of-agency.md` | 準備電位（リベットら 1983）の古典的解釈に対し、Schurger, Sitt & Dehaene (2012, *PNAS* 109(42)) は、準備電位を自発的な神経ゆらぎの蓄積として説明する蓄積器モデルを提案。「意識より先に脳が決めている」という読みは論争中。新規出来事 `readiness-potential-1983` として独立させてもよい | Schurger 2012 ✅ ／ Libet 1983 の書誌（*Brain* 106: 623–642）は❓ |
| `events/mirror-neurons.md` | Hickok 2014 はすでに出典にある。邦訳は見つからなかった | ✅ |
| 運動学習系の各ページ | A5（外的焦点の再分析）、A7（ホムンクルスの改訂）を反映 | ✅ |

---

## 3. 着手順の提案

**第1波（確認済み事項が多く、ご専門と直結するもの）**

1. 既存ページの修正：1-1（内受容）、1-2（内部環境）
2. 運動科学：`attentional-focus`、`iriki-tool-use-1996`、`hkb-model-1985`、`constraints-led-approach`
3. 痛み：`gate-control-1965`、`iasp-pain-definition-2020`
4. 健康：`engel-biopsychosocial-1977`、`icf-2001`、`positive-health-2011`

**第2波**：人物（`viktor-von-weizsacker`、`kurt-goldstein`、`watsuji-tetsuro`、`mauss`、`claude-bernard`、`cannon`）と、ルート `after-bernstein`・`defining-health`・`stress-lineage`、トピック `pain`

**第3波**：地域（`yoga-sutra`、`ibn-al-nafis`、`kano-jigoro`、`noguchi-michizo`、`takeuchi-toshiharu`、`dogen`）。未確認事項が多いので `draft` から始める。

---

## 4. 人手での確認が必要な項目（❓一覧）

**書誌・邦訳**
- キャノン『からだの知恵』（講談社学術文庫1981）の訳者名
- ICF 日本語版の書籍の出版社と刊行年
- コーキン『ぼくは物覚えが悪い』の訳者名
- 『ヨガ・ボディ』邦訳の正式な書名と訳者
- 佐保田鶴治『解説 ヨーガ・スートラ』の書誌
- 『暗黙知の次元』佐藤敬三訳の書誌、原著の刊行年
- 『ことばが劈かれるとき』思想の科学社版の刊行年
- 『原初生命体としての人間』岩波現代文庫版の有無
- ノエ『知覚のなかの行為』の訳者・監訳者の表記と原著の刊行年
- ベナー看護論の訳者と版
- 『社会学と人類学』の訳者（既存ページの「有地亨ほか」）
- ゴルトシュタイン原著の刊行年（1934）、『ゲシュタルトクライス』原著の刊行年（1939か1940か）
- Newell 1986 の頁数、Libet et al. 1983 の書誌

**生没年**
- ニューウェル、ケルソー、シュミット、メルザック、ウォール、ラマチャンドラン、アントノフスキー、ゴルトシュタイン、和辻哲郎、ベナー、アレクサンダー、フェルデンクライス、ノエ、ポランニー、レーダー、ヤング

**事実関係**
- WHO 憲章の採択・発効日
- モリスのバス研究への「制服サイズ」の指摘
- テーレンの歩行反射研究の内容
- ペンフィールドの図とカントリーの関与
- 道元「身心脱落／心塵脱落」の学説状況
- 嘉納治五郎と講道館文化会
- 竹内敏晴と野口体操の関係
- 『身体はトラウマを記録する』がポリヴェーガル理論に依拠する箇所
- ポージェス側の反論の書誌
- 豪州政府レビュー（2024）のフェルデンクライスに関する結論

---

## 5. 出典

**1. 既存ページの修正**
- Zamariola et al. 2018（PDF）：https://sites.uclouvain.be/FOOD4GUT/wp-content/uploads/2018/10/Zamariola-et-al.-Biological-Psychology.-2018..pdf
- 心拍カウント課題をめぐる2023年のコメンタリー：https://journals.sagepub.com/doi/10.1177/17470218231172725
- 『実験医学序説』三浦岱栄訳（CiNii、1938）：https://cir.nii.ac.jp/crid/1130000797895586304?lang=en
- 同（NDL、創元社版ほか）：https://ndlsearch.ndl.go.jp/en/books/R100000002-I000000894703
- Internal environment（Wikipedia）：https://www.wikipedia.org/wiki/Internal_milieu
- Claude Bernard（EBSCO）：https://ebsco.com/research-starters/history/claude-bernard
- Claude Bernard（Universalis）：https://www.universalis.fr/encyclopedie/claude-bernard/4-le-milieu-interieur/
- 6 scientists who shaped physiology（2025）：https://www.physiology.org/publications/news/the-physiologist-magazine/2025/september/6-scientists-who-shaped-physiology?SSO=Y
- Grossman 2023（PubMed）：https://pubmed.ncbi.nlm.nih.gov/37230290/
- MJA InSight+（2026年3月）：https://insightplus.mja.com.au/2026/9/polyvagal-theory-debunked-in-comprehensive-new-study

**A. 運動制御・運動学習**
- HKB：https://www.doi.org/10.1007/BF00336922 ／ https://en.wikipedia.org/wiki/Haken-Kelso-Bunz_model
- Thelen：https://en.wikipedia.org/wiki/Esther_Thelen ／ https://us.humankinetics.com/blogs/excerpt/dynamic-systems-model-has-much-to-offer-researchers-interested-in-understanding-developmental-change
- Newell 1986：https://scilit.com/publications/9d34b071469b94dd4e637d3faf833c88 ／ https://www.unige.ch/fapse/PSY/persons/mounoud/files/PM_Wade_Whiting_1986.pdf ／ https://wiki.ubc.ca/Course:KIN366/ConceptLibrary/Newell's_Model_of_Constraints
- Schmidt 1975：https://ouhsc.edu/bserdac/dthompso/web/mtrlrng/schmidt.htm ／ https://www.scilit.net/publications/379aa99054bfb56681a08b7d1ad3a4e3
- Wulf 1998（引用）：https://us.humankinetics.com/blogs/excerpt/the-benefits-of-an-external-focus
- Chua et al. 2021：https://www.apa.org/pubs/journals/features/bul-bul0000335.pdf
- McKay et al. 2024：https://pubmed.ncbi.nlm.nih.gov/39480294/ ／ https://experts.mcmaster.ca/display/publication3486012
- 注意の焦点メタ分析の分布構造（2026年）：https://pmc.ncbi.nlm.nih.gov/articles/PMC13655098
- Iriki et al. 1996：https://pubmed.ncbi.nlm.nih.gov/8951846/
- ホムンクルスの由来：https://neurosciencenews.com/homunculus-origin-15302/ ／ https://pmc.ncbi.nlm.nih.gov/articles/PMC5841206 ／ https://aeon.co/essays/the-iconic-brain-map-thats-changing-neurosurgery-and-gaming
- Gordon et al. 2023：https://pubmed.ncbi.nlm.nih.gov/37076628/ ／ https://www.nih.gov/news-events/nih-research-matters/new-insights-into-brains-motor-cortex
- コーキン邦訳（NDL）：https://ndlsearch.ndl.go.jp/books/R100000002-I025904310

**B. 痛み**
- Melzack & Wall 1965：https://pubmed.ncbi.nlm.nih.gov/5320816/
- Mendell 2014（回顧）：https://pmc.ncbi.nlm.nih.gov/articles/PMC4009371/
- The story of pain（BPS）：https://www.bps.org.uk/psychologist/story-pain
- Melzack 1999：https://repositorioinstitucional.ceu.es/bitstream/10637/2431/1/articulo.pdf
- IASP 2020：https://pmc.ncbi.nlm.nih.gov/articles/PMC7680716 ／ 日本疼痛学会：https://jspc.gr.jp/pdf/iasp.pdf
- Ramachandran 1996：https://pubmed.ncbi.nlm.nih.gov/8637922/
- 鏡療法のレビュー：https://pubmed.ncbi.nlm.nih.gov/27256539/ ／ https://pubmed.ncbi.nlm.nih.gov/21326041/
- PNE メタ分析（2025）：https://pmc.ncbi.nlm.nih.gov/articles/PMC12734988

**C. 健康・ストレス**
- WHO 1998年の改正案：https://apps.who.int/gb/ebwha/pdf_files/EB101/pdfangl/eb1017.pdf ／ https://apps.who.int/gb/ebwha/pdf_files/WHA52/ew24.pdf ／ https://www.jsph.jp/docs/magazine/2004/10/51-10-884.pdf ／ https://apps.who.int/gb/ebwha/pdf_files/EB150/B150_CONF5-en.pdf
- Engel 1977：https://pubmed.ncbi.nlm.nih.gov/847460/
- Ghaemi 2010：https://www.press.jhu.edu/books/title/9688/rise-and-fall-biopsychosocial-model ／ 書評：https://psychiatrictimes.com/view/rise-and-fall-biopsychosocial-model
- アントノフスキー邦訳：https://shopping.bookoff.co.jp/new/0012591829 ／ https://ndlsearch.ndl.go.jp/en/books/R100000002-I029531203
- オタワ憲章：https://www.canada.ca/en/public-health/services/health-promotion/population-health/ottawa-charter-health-promotion-international-conference-on-health-promotion.html ／ https://www.who.int/teams/health-promotion/enhanced-wellbeing/first-global-conference/emblem
- ICF（厚生労働省）：https://www.mhlw.go.jp/houdou/2002/08/h0805-1.html
- Huber 2011：https://www.bmj.com/content/343/bmj.d4163.full
- Morris 1953：https://pubmed.ncbi.nlm.nih.gov/13110075/ ／ https://academic.oup.com/ije/article/30/5/1184/724212
- キャノン邦訳：https://www.kodansha.co.jp/book/products/0000149938 ／ https://ndlsearch.ndl.go.jp/en/books/R100000002-I000001536310
- Selye 1936：https://www.nature.com/articles/138032a0
- Petticrew & Lee 2011：https://pmc.ncbi.nlm.nih.gov/articles/PMC3036703
- Kiely 2018：https://pmc.ncbi.nlm.nih.gov/articles/PMC5856877
- McEwen 1998：https://pubmed.ncbi.nlm.nih.gov/9428819/
- Sterling & Eyer 1988（引用書誌）：https://www.cambridge.org/core/journals/development-and-psychopathology/article/allostatic-load/54A26CB8425C04C9A066F0CB017E5E04

**D. 人物**
- 『社会学と人類学』（CiNii）：https://ci.nii.ac.jp/ncid/BN01790221
- 『生体の機能』1957（NDL）：https://ndlsearch.ndl.go.jp/en/books/R100000002-I000000973209 ／ 新装版1983：https://ndlsearch.ndl.go.jp/en/books/R100000001-I25110410720
- 『ゲシュタルトクライス』1975（青山学院大学 OPAC）：https://opac.agulin.aoyama.ac.jp/iwjs0011opc/catdbl.do?pkey=BB00732594&hidden_return_link=true&locale=ja ／ 新装版：https://www.msz.co.jp/book/detail/09583/
- 和辻とハイデガー：https://eprints.lib.hokudai.ac.jp/repo/huscap/all/32071/47(2)_P188-202.pdf
- 道元の身心脱落：https://kumadai.repo.nii.ac.jp/record/28070/files/KKK062_001-010.pdf ／ https://www.patheos.com/blogs/wildfoxzen/?p=3521
- ベナー：https://www.kango-roo.com/learning/9552/ ／ https://ndlsearch.ndl.go.jp/en/books/R100000002-I026762917
- ATEAM 試験：https://pmc.ncbi.nlm.nih.gov/articles/PMC3272681
- フェルデンクライス：https://pmc.ncbi.nlm.nih.gov/articles/PMC4408630 ／ https://www.health.gov.au/sites/default/files/2025-03/natural-therapies-review-2024-feldenkrais-evidence-evaluation.pdf
- ノエ：https://www.kinokuniya.co.jp/f/dsg-02-9780262640633 ／ https://alvanoe.com/books/action-in-perception

**E. 地域**
- マースの年代論：https://www.sahapedia.org/patanjalayogasastra-alias-yogasutra-and-yogabhasya ／ https://en.wikipedia.org/wiki/Yoga_Sutras_of_Patanjali
- Singleton 2010：https://eprints.soas.ac.uk/24651 ／ https://www.wikipedia.org/wiki/Yoga_Body
- イブン・アン＝ナフィース：https://pmc.ncbi.nlm.nih.gov/articles/PMC6077055 ／ https://hekint.org/2017/12/20/ibn-al-nafis-pulmonary-circulation/ ／ https://encyclopedia.com/science/encyclopedias-almanacs-transcripts-and-maps/ibn-nafis-and-pulmonary-circulation
- 嘉納治五郎：https://serai.jp/hobby/175522 ／ https://budo-world.taiiku.tsukuba.ac.jp/?p=1172
- 野口三千三：https://ndlsearch.ndl.go.jp/en/books/R100000002-I000001134542 ／ https://booklog.jp/item/1/4002602575
- 竹内敏晴：https://chikumashobo.co.jp/product/9784480021786/ ／ https://www.kodansha.co.jp/titles/1000007029

**F. 現象学・社会理論**
- 『暗黙知の次元』（ちくま学芸文庫）：https://www.chikumashobo.co.jp/product/9784480088161/
- *The Absent Body*：https://press.uchicago.edu/ucp/books/book/chicago/A/bo3622735.html
- "Throwing Like a Girl"：https://en.wikipedia.org/wiki/Throwing_Like_a_Girl ／ https://ci.nii.ac.jp/ncid/BA12777085

**G. 論争中の知見**
- Schurger et al. 2012：https://digitalcommons.chapman.edu/psychology_articles/175
- Schurger & Roskies ほか：https://pmc.ncbi.nlm.nih.gov/articles/PMC8192467
