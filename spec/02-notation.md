# 02 記號

## 原則

作者和 AI 都只寫**語意巨集**，不寫字形：

- 寫 `\inner{u}{v}`，不寫 `\langle u, v \rangle`。
- 寫 `A\tp`，不寫 `A^{\top}`。

渲染器因此知道每個符號代表什麼，可以：

- 一處修改，全套跟著改；
- 每個符號都能 hover，顯示它的定義在哪一章；
- 告訴讀者其他書怎麼寫同一個東西。

現況：線代書的 `latex/macros.tex` 混用兩種巨集。`\inner` 是語意型；`\tp`、`\sA`、`\T` 是表現型。遷移對照表見下方「記號登錄表」與 06。

## 記號登錄表（standard-math-symbols，2026-12-16 起）

全套的記號約定搬到獨立的 repo `standard-math-symbols`（本機 `~/w/standard-math-symbols`，尚未推上 GitHub），不再寫在這份 spec 裡：

- `registry/*.yaml`：每個記號一條，id 沿用本節的 `sym:` 格式（加上領域前綴，例如 `sym:num.N`、`sym:set.empty`），附決策日期、不採用的寫法與理由。
- `PRINCIPLES.md`：選記號的原則 P1–P12 與巨集命名規則 N1–N5。N5（2026-12-17）：書稿已經在用、意思相同的巨集沿用原名（`\nN`、`\ind`、`\conj`）；同名不同義的以登錄表為準。
- `tools/sms.py build` 產生 `sms.sty`（LaTeX）、`sms.typ`（Typst）與樣張；`lint` 擋登錄表禁用的原始寫法。
- `tools/survey.py` 統計三個書稿 repo 的巨集用量，產生遷移對照表 `generated/migration.md`（06「書稿巨集的待辦」）。

第一層（F1–F3 的邏輯、集合、函數、數系，加上微分記號 d、∂）80 條，全部已定。第二層（2026-12-17 開始）先收 21 條：線代 17 條（`sym:la.*`）、分析 2 條、拓樸 2 條。其中粗體規則的 `\cvec`、`\elem`、`\O` 是已定的，其餘照書稿現行寫法提案，待作者確認；下表標「第二層，提案」的就是這些。這份 spec 只保留 atlas 自己的部分：章名用的 `registry/notation.yaml`（下一節）、作用域規則，以及還沒搬進登錄表的第二層約定。

## 記號表 schema（`registry/notation.yaml`）

atlas 自己的小表，給 `tools/notation.py` 把章名渲染成 Unicode 用；巨集名稱必須和 standard-math-symbols 的登錄表一致（N5 之後，數系巨集兩邊都是 `\nN`、`\nR`⋯）。2026-10-10 建立，目前只收章名用到的記號（數系巨集，以及 Lᵖ、ℓᵖ、C(K)、C₀(X)、H¹₀、Aₙ 六個新巨集，2026-10-10 確認，status: confirmed）。另加一個 `unicode` 欄：純文字輸出（章名、hover、Mermaid）用的字形。

```yaml
- id: sym:inner
  macro: \inner{#1}{#2}
  render: \langle #1, #2 \rangle
  meaning: 內積
  convention: 對第一個變數線性      # 待拍板，見下表
  defined_at: def-inner-product  # 陳述 ID（與書稿 label 同一套）
  scope: global                      # 或冊／章 ID 列表
  forbid: ['\langle']                # 原始字形 lint
  outside_variants: ['(u|v)（物理與部分分析書）', 'u·v']
```

## 作用域與 import

- 一章的作用域 ＝ 自己定義的記號 ＋ 所有 s 祖先定義的記號 ＋ 本章登記的就地定義（spec/01 規則 8）。b 的來源章不在內：借用的意思是不必讀那一章，它的記號自然也不能進入作用域；被借用陳述的語彙必須已經在這個作用域裡（spec/01 規則 1）。
- 每冊開頭由 build 自動產生「本冊沿用的記號」表。
- 同一字形在重疊作用域裡有兩種語意時，build 報錯，除非記號表明文宣告這個重載和各自的作用域。例如 $(a,b)$ 可以是開區間、有序對或 gcd。

## 約定的現況

兩本書稿各自的記號表是 `linear-algebra/authoring/NOTATION.md` 與 `foundations/authoring/NOTATION.md`（F1–F3；`analysis/authoring/NOTATION.md` 是拆 repo 前的舊版）。原本列在這裡的約定已搬進登錄表，下表只記去向；一旦拍板，之後要改就必須走 04 的「約定變更治理」流程。

| 項目 | 決定 | 登錄表 |
|---|---|---|
| ℕ 是否含 0 | 含 0（2026-10-09）。正整數寫 \( \mathbb{Z}_{>0} \) | `sym:num.N`、`sym:num.Zpos` |
| 子集合 | `\subseteq`／`\subsetneq`，禁用裸 `\subset` | `sym:set.subseteq`、`sym:set.subsetneq` |
| 空集合 | `\emptyset`（2026-12-17，照 foundations；禁用 `\varnothing`） | `sym:set.empty` |
| 序 | 數用 ≤；一般偏序用 ≼（`\preceq`，2026-12-17，照 foundations） | `sym:order.le`、`sym:order.partial` |
| 代入 | \( \varphi[t/x] \)（2026-12-17，照 foundations） | `sym:logic.subst` |
| 有界量詞 | \( \forall x \in A \; \varphi \)，不加逗號（2026-12-17，照 foundations） | `sym:logic.forall` |
| 補集 | 有全集時寫 \( X \setminus A \)；需要單元運算時用 `\compl{A}`（自造的 C 形字形，2026-12-16） | `sym:set.difference`、`sym:set.complement` |
| 等價類 | \( [x] \)；\( \bar{x} \) 留給共軛與閉包 | `sym:rel.class` |
| 絕對值、範數 | 固定大小的 \( \lvert x \rvert \)、\( \lVert v \rVert \)（2026-12-17 定案），需要時手動放大 | `sym:num.abs`、`sym:la.norm`（已定） |
| 閉包 | \( \overline{A} \)，巨集 `\clos{A}`（2026-12-17 定案；書稿的 `\closure` 和 unicode-math 撞名） | `sym:top.closure`（已定） |
| 微分記號 | d、∂ 都直體（`\dd`、`\pd`，2026-12-16）；偏導數分式寫 `\pderiv{f}{x}` | `sym:calc.*` |
| 內積 | `\inner{u}{v}`，**對第一個變數線性**（照線代書） | `sym:la.inner`（第二層，提案） |
| 轉置與共軛轉置 | 轉置維持線代書的後綴 `\tp`（2026-12-17 定案，不改成 `\transpose{A}`）；`^{*}` 留給伴隨（`\adjoint{}`），對偶映射寫 `T'`（`\dualmapof{}`） | `sym:la.transpose`（已定）、`sym:la.adjoint`、`sym:la.dual-map`（第二層，提案） |
| 線性映射空間 | 線代用 \( \mathcal{L}(V,W) \)，寫語意巨集 `\Lin{V}{W}`（2026-12-17 定案，取代 `\cL(V,W)`）；模論用 \( \operatorname{Hom} \)，宣告為同一概念的兩個記號 | `sym:la.linmaps`（已定） |
| 對偶空間 | \( V^{*} \)（`\dual{V}`），FA 沿用 | `sym:la.dual-space`（第二層，提案） |
| 粗體向量 | 依型別決定（2026-10-09），見下方「粗體規則」 | `sym:la.cvec`、`sym:la.elem`、`sym:la.zero-matrix`（第二層，已定） |
| 積分 | \( \int f \, \dd\mu \) | 第二層，待建 |

### 粗體規則（2026-10-09 定案）

字形跟著 A 軸走（A 的定義見 03），讓讀者從字形就看出現在是在座標裡計算，還是在抽象結構裡推理：

| 物件 | A 軸 | 字形 | 例 |
|---|---|---|---|
| 座標向量、矩陣 | A1 | 粗體 | $\mathbf{x} \in \mathbb{F}^n$、$\mathbf{A} \in \mathbb{F}^{m \times n}$ |
| 抽象向量空間的元素 | A2 | 不加粗 | $v \in V$、$f \in L^2$ |
| 映射、算子、空間 | — | 不加粗（線代書現行規則不變） | $T$、$V$ |

判斷準則（2026-10-10 補）：**只有當物件是在座標裡看待、且維度有限而固定的 𝔽ⁿ 或 𝔽^{m×n} 的元素時，才加粗；其餘一律不加粗。** 依此：

| 物件 | 字形 | 理由 |
|---|---|---|
| 𝔽^ℕ 的元素 | 不加粗 | 無窮序列本質上是函數空間的元素（A2），與 analysis-book 及 FA 的 ℓᵖ 一致 |
| 商空間的元素 v + U | 不加粗 | 陪集是抽象物件；代表元保留自己的型別：在 𝔽ⁿ/U 裡寫 **x** + U 時 **x** 仍是粗體，整個陪集若另外命名，名字不加粗 |
| 零矩陣 | 粗體 **O**（`\O`，可帶下標 `\O_{m \times n}`） | 矩陣一律加粗；用 O 而不是 0，和零向量 **0** 從字形上分開（2026-10-10） |
| 1×1 零矩陣 | 粗體 **O**（`\O_1`，不寫 `(0)`） | 是矩陣就照矩陣寫，不因為只有一個元素而退回純量寫法；非零的 1×1 矩陣仍寫 `(a)`（2026-10-10） |
| 零向量 | 依所在空間 | 𝔽ⁿ 的零向量粗體，抽象空間 V 的零向量不加粗 |
| 區塊矩陣裡形狀像向量的零區塊 | 與零向量同 | 旁邊是純量或向量區塊時（例如 \(\begin{pmatrix} \lambda & \ast \\ \mathbf{0} & B \end{pmatrix}\)），寫 `\cvec{0}`、列寫 `\cvec{0}\tp`；旁邊都是矩陣區塊時寫 `\O` |
| 四元數單位 i, j, k | 不加粗 | ℍ 是代數的元素（A2），文獻慣例，與複數的 i 一致 |

實作上用兩個語意巨集區分（2026-10-10 定名）：`\cvec{x}` 是 𝔽ⁿ 的座標向量（粗體），`\elem{v}` 是抽象元素（不加粗）。不用 `\coord`：線代書已有雙參數的 `\coord{\v}{\sB}`（座標向量 [v]_𝓑），沿用不動；也不用 `\vec`，它是 LaTeX 內建的箭頭重音。`\0` 和 `\v` 一樣是歧義巨集，依所在空間拆成 `\cvec{0}`（𝔽ⁿ 的零向量，粗體）與 `\elem{0}`（抽象空間的零向量）；零矩陣寫 `\O`（粗體 O，原本就是矩陣巨集之一）；標準基 `\e_i` 是座標向量，維持粗體。改寫範圍是全書，逐章進行，每一處由 AI 依上下文判斷型別，附抽審清單，見 06 的書稿改寫。

兩本書都已經有一部分語意型巨集（`\inner`、`\nN`），只是巨集檔各自獨立。合併成全套共用的記號表，是 05 引擎需求的第一項。

## 英文用詞約定（2026-10-10）

書稿用英文，而英文沒有樂詞網那樣的官方標準，同一個概念的寫法變體更多。約定記在 `registry/usage.yaml`：每組選定一個寫法（use），其餘列為 avoid。

- **先統計，再提案**：`tools/usage_report.py` 掃兩本書稿的散文（去掉數學式、程式碼、label 與參照），統計每組變體各出現幾次，寫成 `generated/usage.md`。提案依頻率與一般慣例，status 為 proposed；作者確認後改成 confirmed，報告就會列出書稿裡每一處 avoid 寫法。
- **涵蓋的組**（16 組）：序列逗號（Oxford comma）、injective／one-to-one、surjective／onto（只禁形容詞用法）、bijection、image／range、kernel 與 null space（兩者並存：映射的核 vs 矩陣的零空間）、map／mapping／function、non- 字首要不要連字號、codomain 等連寫詞、finite-dimensional、positive definite、self-adjoint、well-defined（名詞前加連字號、述語分寫）、if and only if／iff、複數形、美式拼寫。
- **不做 lint、只寫規則的**：range 不當 image 的同義詞（range 多半是別的意思，無法機械判斷）；人名之間用 en dash（Cauchy–Schwarz，兩本書已一致）。
- **2026-10-10 全部確認**。non- 改為連寫（nonzero、nonnegative），和美式拼寫一致；後接專有名詞或大寫字時保留連字號（non-Euclidean）。書稿的遷移見 spec/06，陳述雜湊先正規化 avoid 寫法，不觸發重審（spec/04 圖 3）。
- lint 本身屬於引擎（spec/05 第 14 項）；atlas 這邊的報告是它的原型。

術語表 `registry/terms.yaml` 所有冊共用，以英文術語為正式名稱（書稿用英文，spec/00 原則 7）。中文譯名是選填欄位 `zh`，取自國家教育研究院「樂詞網」，目前凍結：`choose`、`missing` 的術語不擋任何進度，等主線冊寫完再補，用途是雙語詞彙表與 hover。譯名的例外（例如 eigenvalue 要不要用「特徵值」而非樂詞網的「固有值」）只影響 `zh`，與書稿無關。它由 `tools/seed_terms.py` 從兩本書定義中的粗體字與 `statements.yaml` 產生，可重跑，手填的譯名會保留。每個術語只有一個正式定義（`def`）；同一個詞的其他定義列在 `also`，待分流成就地定義、同形異義或遷移時合併的重複。
