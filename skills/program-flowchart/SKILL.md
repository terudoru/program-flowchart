---
name: "program-flowchart"
description: "Cなどのプログラムからフローチャート（START/STOP・処理箱・判定ひし形）を.dotで描くときに使う。Yes下/No右の統一、T字合流だけに矢印、途中の終了はその場所に端子、などの規則を含む。"
---

# プログラムのフローチャート作成（.dot出力）

プログラム（主にC言語の課題）からフローチャートを描き、**Graphvizの.dotファイル**として渡す。
参考図が添付されていれば、記号や文言の書き方をそれに合わせる。

## 優先順位

1. **ユーザーの指示と、授業資料「03.分岐」の決まりを第一にする。** ユーザーの指示には、その場の指示と、この下の「ユーザーの指示」の両方を含む。2つが食い違うときは、新しいほうのユーザーの指示に従い、食い違いを一言伝える。
2. 次に、添付された参考図の書き方。1と食い違う部分は、参考図ではなく1に従う。
3. 最後に、このスキルのそのほかの規則とテンプレート。

### ユーザーの指示
- ループの戻り線は、更新の箱の左の辺ではなく下の辺から出す。
- 関数呼び出しの箱の左右に縦線を入れない。
- 線が曲がって続くだけの途中（L字）に矢印を置かない。
- STOPの扱いはJIS X 0121に従う。端子は外部環境への出口を表すので、途中の `return` や異常終了も、その場所に端子を置いて終わらせる（資料の「最後は1つに」より優先）。
- 箱やひし形の中の文字は、授業資料のフローチャートの文体に合わせる（下の「箱の中の文体」）。

### 授業資料「03.分岐」の決まり（要点）
- 流れは上から下、左から右が基本。戻る線が本線に合流する点に矢印を付ける。
- 端子は丸みのある形、処理は四角、分岐はひし形。
- 分岐は上から入り、下と右へ出す。Yes/Noを必ず書く。
- 線を交差させない。分かれた流れは最後に1つにまとめる（途中で終わる流れは除く）。
- プログラムのとおりに描き、入力・処理・出力をすべて入れる。

## 描き方の規則（必ず守る）

### 記号と文言
- 端子：角丸の箱で `START` と `STOP`。途中で異常終了する場所には、別の端子 `STOP（異常終了）` を置く。
- 自作の関数があるプログラム：mainと関数を別々の.dotにする。始まりの端子は `START` と `関数名(引数名)` の2行（mainは `main()`）。`return` は `return 値` の箱を置き、その下を `END` の端子で終わらせる（異常終了ではない `return` を `STOP（異常終了）` にしない）。値を返さない関数は `END` だけ置く。
- mainだけのプログラム：`START` と `STOP` を使い、最後の `return 0` は書かない。
- 処理：同じ幅の長方形。関数の呼び出し（`c=comb(n,r)` など）も普通の長方形にし、左右に縦線を入れない。
- 判定：ひし形の中にコードの条件式を書く。`if (n%5)` のように比較がない式もそのまま書く（0以外がYes、0がNo）。
- 条件演算子（`x = 条件 ? a : b;`）は、if-elseと同じ形に開いて描く。
- 入力を促すprintfと、変数・配列の宣言は図に入れない。ただし参考図に入っていれば、それに合わせて入れる。初期値のある宣言（`int cnt=0;`）は `cnt=0` の箱にする。続けるかを聞く文（do文の「もう一度？」など）は、その文を箱に書く。
- for文は「初期化の箱 → 判定のひし形 → 本体 → 更新の箱 → 戻り」に分けて描く。

### 箱の中の文体（授業資料のフローチャートに合わせる）
コードの式か、短い体言止めで書く。「〜する」「〜です」、かぎかっこ、`;`、`printf` などの関数名や書式指定は書かない。

| コード | 箱の文字 | 決まり |
|---|---|---|
| `scanf("%d", &k);` | `k入力` | 変数名＋入力。間を空けない |
| `scanf("%d%d", &a, &b);` | `a,b入力` | 1回にまとめて読む変数はカンマで並べる |
| `printf("%d ", k);` | `k表示` | 変数名や式＋表示 |
| `printf("合計は%d\n", sum);` | `sum表示` か `合計はsum` | 値つきの文は、変数名＋表示か、`%d` を変数名に置き換えた短い文 |
| `puts("偶数です");` | `偶数` | 文字だけの出力は、出す言葉をそのまま書く。「です」、かぎかっこ、「表示」は付けない |
| `putchar('\n');` | `改行` | 改行だけの出力 |
| `total = total + k;` | `total=total+k` | 式はコードのまま。演算子の前後は空けない |
| `total += k;` `k++` | `total+=k` `k++` | 省略形も書き換えない（`k=k+1` に直さない） |
| `if (a[k] < min)` | `a[k]<min` | 条件式だけを書く。日本語や「？」にしない |

- 箱に収まらない文字は、幅を広げる前に、意味の切れ目で2行に分ける（`(a+b)*(c+d)` と `表示` など）。
- 日本語に直すのは入力・出力・改行だけ。代入や計算は「〜を計算」などと言い換えず、式で書く。
- 資料の繰返しの図は分岐をT/Fと書いているが、線の文字は「03.分岐」の決まりどおりYes/Noに統一する。

### 分岐の向き
- すべての判定で Yes は下、No は右から出す。例外は作らない（異常系の判定も同じ）。
- No の線は右へ出て下へ進み、左へ曲がって中央の本線に戻る。
- 分岐の形はコードに合わせて選ぶ（描き方は「分岐の型」）。
  - elseなしのif：Noの線には何も置かず、Yes側の箱の下で本線に戻す。
  - if-else：elseの処理は、Noの線の途中（右の列）に箱を置く。
  - else if：Noの先（右の列）に次のひし形を置く。内側の分岐を先に合流させてから、外側の本線に戻す。
  - switch：ひし形に式を書き、下へ伸ばした線からcaseごとに右へ分ける。線の上にcaseの値を書く（Yes/Noは書かない）。
- 分かれた流れは必ず合流させ、最後の端子は1つにする。途中の `return` や `exit` はその場所の端子で終わらせ、最後の端子まで線を引かない。
- 線は交差させない。
- ループの戻り線は、更新の箱（`i++` など）の**下の辺**から出し、左へ曲がって上へ進み、判定ひし形の**上の本線**へ入る（ひし形に直接入れない）。箱の左の辺からは出さない。
- ループを抜けるNoの線は、戻り線が左へ曲がる高さより下で本線に戻す（2本を重ねない）。
- 入れ子で線が重ならないよう、外側の構造の線ほど外の列を通す。
- STOPやENDの下端からは、縦線を出さない。

### 矢印（合流するT字にだけ付ける）
- **T字（本線が上から下へ通っている点に、横から線がぶつかる）→ 矢印を付ける。**
  例：ループの戻り線、if文で処理を飛ばした線、if-elseのelse側の線。
- **L字（その点のすぐ上に本線がなく、1本の線が曲がって続くだけ）→ 矢印を付けない。** 線と線の途中に矢印が浮いて見えるため。
  例：ループを抜ける線、片側がSTOPやENDで終わる判定の残り側の線、switchのあとに本線へ戻る線。
- switchで本線からcaseの箱へ入る線は、例外として箱の左の辺に矢印を付ける。
- 上から下への普通の線には矢印を付けない。
- switchのcase以外では、矢印の先端は図形ではなく、本線にぴったり接する位置に置く。

## 作り方

Graphvizの自動配置（dotレイアウト）ではこの規則どおりに線を通せないため、全ノードの座標を `pos="x,y!"` で固定した.dotを作り、`neato -n2` で描画する。
曲がり角や合流点は小さな `shape=point` のノードにし、そこにつながる辺は `headclip=false`/`tailclip=false` にする（矢印の先端が点の中心＝本線上に来る）。

1. プログラムを読み、上から順に要素を並べる。
2. 下のテンプレートの「配置」部分を書き換えて実行し、`flowchart.dot` を作る。
3. `neato -n2 -Tpdf flowchart.dot -o flowchart.pdf` で描画する（Noto Sans CJK JPがPDFに埋め込まれる）。
4. `pdftoppm -png -r 110 -singlefile flowchart.pdf check` で画像にして目視する。矢印は高解像度（-r 300 と -x/-y/-W/-H）で切り出し、先端が本線に接しているか確かめる。
5. `flowchart.dot` を渡す。描画したPDFも添える。SVGを頼まれたら `-Tsvg` で出し、先頭のXML宣言・DOCTYPE・コメントを取り除いて `<svg` から始める（残すとビューアによっては真っ白になる）。

### テンプレート（.dotを出力するPython）

```python
X, LX, R1X, R2X = 150.0, 14.0, 280.0, 316.0     # 本線 / 戻り線 / 分岐の列 / 外側の分岐の列
BW, BH, DW, DH, TW, GAP = 201.6, 28.8, 172.8, 54.0, 115.2, 21.6
el, pts, txt, edges, cur, cnt = {}, {}, [], [], [10.0], [0]

def add(name, kind, label, gap=GAP, w=None, x=X):    # kind: box / dia / term、x: 列の中心
    h = DH if kind == "dia" else BH + 14.4 * label.count("\n")   # 2行にするときは "\n" を入れる
    w = w or {"box": BW, "dia": DW, "term": TW}[kind]
    top = cur[0] + gap
    el[name] = dict(x=x, kind=kind, label=label, cy=top + h/2, top=top, bot=top + h, w=w, h=h)
    cur[0] = top + h

def pt(x, y):
    cnt[0] += 1; n = f"p{cnt[0]}"; pts[n] = (x, y); return n

def at(y): cur[0] = y
def edge(a, b, arrow=False): edges.append((a, b, arrow))

def yes_no(name):                               # Yes=下, No=右
    d = el[name]
    txt.append((d["x"] + 15, d["bot"] + 9, "Yes"))
    txt.append((d["x"] + d["w"]/2 + 13, d["cy"] - 9, "No"))

def entry(above):                               # ループ判定の上の本線に戻り線の入口を作る
    return pt(X, el[above]["bot"] + 18)

def right_to(name, colx, yj):                   # No: 右→下。(合流点, 曲がり角) を返す
    d = el[name]
    a, b, j = pt(colx, d["cy"]), pt(colx, yj), pt(X, yj)
    edge(name, a); edge(a, b)
    return j, b

def loop_back(name, ent):                       # 戻り: 下→左→上→右、入口へ矢印（T字）
    y = el[name]["bot"] + 18
    d, a, c = pt(X, y), pt(LX, y), pt(LX, pts[ent][1])
    edge(name, d); edge(d, a); edge(a, c); edge(c, ent, True)
    at(y)                                       # 次の合流点は cur[0] + 18 に置く

def no_to(name, colx):                          # No: 右の列へ出して下へ曲がる角を返す
    a = pt(colx, el[name]["cy"]); edge(name, a); return a

def merge(left, right, colx, y, x=X):           # 右の列を左の列へ合流（T字: 矢印）。合流点を返す
    b, j = pt(colx, y), pt(x, y)
    edge(right, b); edge(left, j); edge(b, j, True); at(y); return j

def switch(name, cases, cx, jx, default=None):  # cases: [(値, 箱名, 文言)]、default: (箱名, 文言)
    at(el[name]["bot"]); prev, rp = name, None
    for v, n, label in cases:
        add(n, "box", label, x=cx); y = el[n]["cy"]
        p, q = pt(X, y), pt(jx, y)
        edge(prev, p); edge(p, n, True); edge(n, q)
        if rp: edge(rp, q)
        txt.append((X + 14, y - 9, v)); prev, rp = p, q
    if default:
        add(default[0], "box", default[1]); edge(prev, default[0]); prev = default[0]
    y = cur[0] + 18
    b, m, c, j = pt(X, y), pt(jx, y), pt(jx, y + 18), pt(X, y + 18)
    edge(prev, b); edge(b, m, True); edge(rp, m)     # 一致なしの線が右の合流線にぶつかる（T字）
    edge(m, c); edge(c, j); at(y + 18); return j     # 本線へ戻る（L字: 矢印なし）

# ---- 配置（例：入力チェック + for文 + if文）----
add("start", "term", "START", gap=0)
add("inN", "box", "N入力"); edge("start", "inN")
add("c0", "dia", "N<1"); edge("inN", "c0"); yes_no("c0")
add("err", "box", "Nが小さい"); edge("c0", "err")
add("stop1", "term", "STOP（異常終了）", w=129.6); edge("err", "stop1")
y = cur[0] + 18; j, b = right_to("c0", R1X, y); edge(b, j)                  # L字: 矢印なし
at(y); add("i0", "box", "i=0", gap=16); edge(j, "i0")

add("c1", "dia", "i<N", gap=36); e1 = entry("i0"); edge("i0", e1); edge(e1, "c1"); yes_no("c1")
add("c2", "dia", "a[i]<min"); edge("c1", "c2"); yes_no("c2")
add("upd", "box", "min=a[i]"); edge("c2", "upd")
y = el["upd"]["bot"] + 18; j, b = right_to("c2", R1X, y); edge("upd", j); edge(b, j, True)  # T字: 矢印
at(y); add("inc", "box", "i++", gap=16); edge(j, "inc"); loop_back("inc", e1)
y = cur[0] + 18; j, b = right_to("c1", R2X, y); edge(b, j)        # L字: 矢印なし
at(y); add("out", "box", "min表示", gap=16); edge(j, "out")
add("stop", "term", "STOP"); edge("out", "stop")

# ---- .dot 出力（Graphvizはyが上向きなので変換）----
H = el["stop"]["bot"] + 10
P = lambda x, y: f'pos="{x:.2f},{H - y:.2f}!"'
esc = lambda s: s.replace('"', '\\"').replace("\n", "\\n")
o = ['digraph flowchart {',
     '  layout=neato; splines=false; outputorder=edgesfirst; bgcolor=white;',
     '  node [fontname="Noto Sans CJK JP", fontsize=12, fixedsize=true, style=filled, fillcolor=white];',
     '  edge [arrowhead=none, arrowsize=1.0];', '']
for n, d in el.items():
    shape = {"box": "box", "term": "box", "dia": "diamond"}[d["kind"]]
    style = ', style="rounded,filled"' if d["kind"] == "term" else ""
    o.append(f'  {n} [shape={shape}{style}, label="{esc(d["label"])}", '
             f'width={d["w"]/72:.3f}, height={d["h"]/72:.3f}, {P(d["x"], d["cy"])}];')
o.append('')
for n, (x, y) in pts.items():
    o.append(f'  {n} [shape=point, width=0.01, height=0.01, label="", {P(x, y)}];')
for i, (x, y, t) in enumerate(txt):
    o.append(f'  t{i} [shape=plaintext, style="", label="{t}", fontsize=11, width=0.3, height=0.2, {P(x, y)}];')
o.append('')
for a, b, arrow in edges:
    attrs = []
    if a in pts: attrs.append("tailclip=false")
    if b in pts: attrs.append("headclip=false")
    if arrow: attrs.append("arrowhead=normal")
    o.append(f'  {a} -> {b}' + (f' [{", ".join(attrs)}]' if attrs else '') + ';')
o.append('}')
open("flowchart.dot", "w", encoding="utf-8").write("\n".join(o) + "\n")
```

### 分岐の型（配置部分の書き方）

右の列に箱を置くときは、列の間隔を230以上あける。`C2X, C3X = X + 230, X + 460` とする。

```python
# if-else: if (score >= 60) 合格 else 不合格
add("c", "dia", "score>=60"); edge("inS", "c"); yes_no("c")
add("a", "box", "合格"); edge("c", "a")
k = no_to("c", C2X); at(el["c"]["bot"])
add("b", "box", "不合格", x=C2X); edge(k, "b")
j = merge("a", "b", C2X, cur[0] + 18)
add("next", "box", "score表示", gap=16); edge(j, "next")
```

```python
# else if: if (t < 0) 氷 else if (t < 100) 水 else 水蒸気
add("c1", "dia", "t<0"); edge("inT", "c1"); yes_no("c1")
k = no_to("c1", C2X); at(el["c1"]["cy"])
add("c2", "dia", "t<100", gap=36, x=C2X); edge(k, "c2"); yes_no("c2"); y = el["c2"]["bot"]
at(y); add("a", "box", "氷"); edge("c1", "a")               # 3つの箱は同じ高さにそろえる
at(y); add("b", "box", "水", x=C2X); edge("c2", "b")
k = no_to("c2", C3X)
at(y); add("d", "box", "水蒸気", x=C3X); edge(k, "d")
j2 = merge("b", "d", C3X, cur[0] + 18, x=C2X)                       # 内側を先に合流
j = merge("a", j2, C2X, cur[0] + 18)                                # 次に外側
add("stop", "term", "STOP", gap=16); edge(j, "stop")
```

```python
# switch: すべてのcaseがbreakで終わる場合。defaultに処理がなければ default= を省く
add("s", "dia", "menu"); edge("inM", "s")
j = switch("s", [("1", "k1", "登録"), ("2", "k2", "検索")],
           cx=C2X, jx=C2X + BW/2 + 36, default=("k9", "番号が違う"))
add("stop", "term", "STOP", gap=16); edge(j, "stop")
```

- `case 1: case 2:` のように処理を共有するときは、箱を1つにして値を `1, 2` と書く。
- 処理のあとにbreakがないcaseは、右へ出さずに箱の下から次のcaseの箱へ線をつなぐ（`switch` 関数は使わず個別に書く）。
- 右の列に箱がある分岐を外側のNoの線やループを抜ける線が囲むときは、その線の列を一番右の箱より外に置く。

配置のポイント：
- 合流点を作ったら `at(y)` で次の要素の位置を合わせ、次の要素は `gap=16`。
- T字にするときは「上の箱 → 合流点」の辺も引く（`edge("upd", j)`）。L字のときは引かない。
- `loop_back` のあとの合流点は `y = cur[0] + 18` で決める（戻り線より下になる）。
- ループ判定は `gap=36` にして、上に戻り線の入口（`entry`）を置く。

## 確認チェックリスト
- [ ] 「優先順位」のユーザーの指示と授業資料の決まりを、すべて守っている
- [ ] すべての判定で Yes が下、No が右から出ている（switchはcaseの値が書いてある）
- [ ] if-else・else ifのNo側の処理が右の列にあり、内側から順に合流している
- [ ] 途中のreturn・異常終了がその場所の端子で終わっていて、そこから線が出ていない
- [ ] 矢印はT字の合流点とswitchのcaseの箱の入口にだけあり、L字の曲がり角と上から下への線にはない
- [ ] 線が交差していない
- [ ] switchのcase以外では、矢印の先端が本線に接していて、図形を指していない
- [ ] 戻り線は更新の箱の下の辺から出て、判定の上の本線に入っている
- [ ] 関数呼び出しの箱の左右に縦線がない
- [ ] 線同士が重なっていない
- [ ] 箱の文字が「箱の中の文体」の表どおり（`k入力`、`k表示`、式は空白なし、かぎかっこ・「です」なし）
- [ ] 渡すのは.dot（＋描画したPDF）