# Tsuzuri の解説

[English](GUIDE.md)

1 つの建物がドキュメントに入り、2 人に編集され、取り消されるまでを追い、続けてプロトコルの考え方を
説明します。この文書は [spec/protocol.md](spec/protocol.md) と [spec/schema.md](spec/schema.md) の
内容を言い換えた物で、新しい決まりは足しません。食い違って見える時は、その 2 つが正です。Tsuzuri が
何か、どんな時に使うかは [README.ja.md](README.ja.md) にあります。

## 1 つの建物を最初から最後まで

Tabane、Kasane、Tsuzuri の解説は、どれも同じ建物を追います。ここでは、建物がドキュメントに入り、
名前を変えられ、2 人の書き手に同時に編集され、その 1 人が自分の編集を取り消すまでを見ます。以下の
バッチ、その結果、状態は、規則の実装で適用して確かめました。メッセージはコンパクト形式で書いて
読み戻し、ブロックの名前は Tabane の実装でブロックを書いて確かめました。

### 建物と schema

元のデータが持っている建物は次の JSON です。

```json
{"type":"Feature","id":"b1","properties":{"name":"Building 1","height":12.5},"geometry":{"type":"Polygon","coordinates":[[[139.7671,35.6812],[139.7675,35.6812],[139.7675,35.6815],[139.7671,35.6815],[139.7671,35.6812]]]}}
```

製品は、自分のレコードを schema で記述します ([schema.md](spec/schema.md))。次の schema は
[schema.md の 4 章](spec/schema.md#4-an-example) の例と同じ形で、列は
[Tabane の解説][tabane-guide] が建物の行に使う物と同じです。

```json
{
  "name": "example.buildings",
  "version": "1.0",
  "coordinateSystem": "OGC:CRS84",
  "kinds": {
    "settings": { "parents": [] },
    "layer": {
      "parents": ["$root"],
      "fields": { "name": { "type": "string" } }
    },
    "figure": {
      "parents": ["layer"],
      "bulk": true,
      "fields": {
        "geometry": { "type": "object", "merge": "shape", "points": "coordinates" },
        "fid": { "type": "string" }
      },
      "prefixes": { "p.": {} },
      "columns": {
        "geometry": {
          "type": "shape",
          "field": "geometry",
          "name": "type",
          "closedDepth": { "Polygon": 1, "MultiPolygon": 1 }
        },
        "fid": { "type": "value", "field": "fid" },
        "properties": { "type": "struct", "prefix": "p." }
      }
    }
  }
}
```

- `geometry` は 1 点ずつマージし (`shape`)、点はキー `coordinates` の下に持ちます。規則は `type` を
  解釈しません。値と一緒に書かれるキーの 1 つです
- 元のデータの id `b1` は、レコードの id の形ではありません
  ([3.2 節](spec/protocol.md#32-record-ids))。そこで、フィールド `fid` の値として残し、レコードには
  別の id を付けます
- 建物の属性は、接頭辞 `p.` の付いたフィールドにします (`p.name` と `p.height`)
- `columns` は、figure の行の列に名前を付けます ([schema.md の 1.5 節](spec/schema.md#15-blocks))。
  `closedDepth` は、`Polygon` の輪がレコードでは開いていて、行では閉じている事を表します。この建物の
  点は、レコードでは 4 つ、行では元のデータと同じ 5 つです
- `coordinateSystem` は x と y の座標系の名前です。規則はこれを読みません

新しいドキュメントの固定のレコードは、サーバーが最初のバッチで作ります。id は書き手 0 の物です
([3.1 節](spec/protocol.md#31-writer-ids))。この例では、settings の `0000000000000-0` と、`Buildings`
という名前の layer の `0000000000000-1` です。このバッチのシリアル番号は 1 になります。続けて、
クライアントの書き手の A (`1AAAAAAAAAAAA`) と B (`1BBBBBBBBBBBB`) がドキュメントを開きます。書き手の id は
Crockford の base 32 で 13 文字で、クライアントが自分で作ります。

### 接続する

A のレプリカは、最初に `hello` を送ります ([11.2 節](spec/protocol.md#112-hello))。`seen` は持っている
シリアル番号で、まだ何も持っていないレプリカは 0 です。

```json
{
  "type": "hello",
  "protocol": "tsuzuri/1.0",
  "document": "6f1c2a3e-0000-4000-8000-000000000001",
  "writer": "1AAAAAAAAAAAA",
  "seen": 0,
  "schema": { "name": "example.buildings", "version": "1.0" },
  "capabilities": ["blocks", "presence"],
  "credential": "a token of the operator"
}
```

シーケンサーは `welcome` で答えます ([11.3 節](spec/protocol.md#113-welcome))。中身は、ドキュメントの
シリアル番号、シーケンサーの capability と上限です。その後、シリアル番号 0 より後のバッチを `batches` で
送ります ([12 章](spec/protocol.md#12-catching-up))。

```json
{
  "type": "welcome",
  "protocol": "tsuzuri/1.0",
  "serial": 1,
  "snapshot": null,
  "capabilities": ["blocks", "presence", "versions"],
  "limits": { "batchBytes": 1048576, "recordBytes": 65536, "records": 0, "presenceBytes": 0 },
  "durable": true,
  "readOnly": false
}
```

schema の名前かメジャーバージョンが違うレプリカは、接続を閉じられます。1 つの schema の
マイナーバージョンだけが違うレプリカは、一緒に編集できます。capability の `blocks` は、シーケンサーが
ブロックのストアを持っている事を表します。そのため A は、建物をブロックとして取り込めます。

### 建物を取り込む

取り込みでは、レコードに、書き手の連続した番号の id を元のデータの順に付けます
([18 章](spec/protocol.md#18-imports))。建物は最初のレコードなので、id は書き手、`-`、base 32 の番号 1 を
つなげた `1AAAAAAAAAAAA-1` です。A は、id をほかから受け取る必要がなく、オフラインでも作れます。
ブロックの行が持つのは建物の値だけで、Tabane の解説が書く行と同じ値です。行の id は、取り込みの
どのブロックでも最初の行が持つ中立の id `FZZZZZZZZZZZZ-1` です
([付録 A](spec/protocol.md#appendix-a-blocks-in-the-tabane-format))。

```json
{
  "id": "FZZZZZZZZZZZZ-1",
  "values": {
    "geometry": {
      "name": "Polygon",
      "depth": 2,
      "points": [[
        [139.7671, 35.6812],
        [139.7675, 35.6812],
        [139.7675, 35.6815],
        [139.7671, 35.6815],
        [139.7671, 35.6812]
      ]]
    },
    "fid": "b1",
    "properties": { "name": "Building 1", "height": 12.5 }
  }
}
```

A は、この行のブロックを書きます。取り込みのブロックの親と stem はいつも同じで、親はなし、stem は `V`
です ([13.2 節](spec/protocol.md#132-blocks))。そのため、同じ値はどこで書いても同じブロックになります。
ブロックの名前は内容の SHA-256 で、ここでは
`3e4e0c692c0671bc785902d574c160d3f0f062c8cf2dca0feac87ad2dcfb48b9` です。A は、メッセージの流れとは
別に、このファイルをブロックのストアに置きます ([13.2 節](spec/protocol.md#132-blocks))。HTTP なら、例えば
`PUT /documents/6f1c2a3e-0000-4000-8000-000000000001/blocks/3e4e0c692c0671bc785902d574c160d3f0f062c8cf2dca0feac87ad2dcfb48b9`
です。

取り込みは、レコードの親の下でのキーを 1 つ作ります。ここでは `V` です。その親の最初の `attach` は、
このキーに 0 の接尾辞 `11` を付けたキーを持ちます
([5.2 節](spec/protocol.md#52-places-and-the-order-of-children))。A は、目的が `import` のバッチを 1 つ
送ります。バッチは、1 つのブロックの中で 1 つの親に入る連続した行ごとに、`attach` を 1 つ持ちます。
この例では 1 つだけで、レコードを親 `0000000000000-1` の下の、キー `V11` の後に置きます
([7.2 節](spec/protocol.md#72-blocks))。

```json
{
  "type": "batch",
  "writer": "1AAAAAAAAAAAA",
  "batchNumber": 1,
  "seen": 1,
  "purpose": "import",
  "operations": [
    {
      "type": "attach",
      "block": "3e4e0c692c0671bc785902d574c160d3f0f062c8cf2dca0feac87ad2dcfb48b9",
      "kind": "figure",
      "writer": "1AAAAAAAAAAAA",
      "first": 1,
      "count": 1,
      "parent": "0000000000000-1",
      "key": "V11"
    }
  ]
}
```

行の値を除く全部が、`attach` のメンバーだけで決まります。行の id (`writer` の `first` 番から `count` 個)
も、置き場所もです。`attach` の名前は、最初のレコードの id の `1AAAAAAAAAAAA-1` です。この `attach` は、
ブロックの行 0 から始まります。1 つのブロックの行は、親の違う多くの `attach` で分け合えます。ほかの行から
始まる `attach` は、メンバー `row` で行を示します。A のレプリカは、表示している状態にこのバッチを
すぐに適用し、それから送ります。シーケンサーは、ドキュメントがブロックを持っている事を確かめてバッチを
受け取り、シリアル番号 2 を付けて保存し、A に `accepted` で答えます
([11.4 節](spec/protocol.md#114-messages))。

```json
{ "type": "accepted", "writer": "1AAAAAAAAAAAA", "batchNumber": 1, "serial": 2 }
```

接続の上では、メッセージはコンパクト形式で流れます
([11.8 節](spec/protocol.md#118-the-compact-form))。メンバーの名前は番号になり、id は書き手の表の番号を
使って表します。上のバッチは、次の形で送られます。

```json
{
  "0": "batch", "10": 0, "11": 1, "12": 1, "13": "import",
  "14": [{
    "0": "attach", "6": [1, 1], "7": "V11", "10": 0, "16": "figure",
    "20": "3e4e0c692c0671bc785902d574c160d3f0f062c8cf2dca0feac87ad2dcfb48b9",
    "21": 1, "22": 1
  }],
  "28": ["1AAAAAAAAAAAA", "0000000000000"]
}
```

`28` (`writers`) は、送り手の表に A と書き手 0 を、0 番と 1 番として足します。そのため `[1, 1]` は
`0000000000000-1` で、`attach` の書き手 (`10`) は A です。

B は、このバッチを `batches` で受け取り、ブロックを名前で取得して、`attach` を適用します。同じ名前は
いつも同じ内容を表すので、B は取得したブロックをずっと持っていてかまいません。行 0 は、
`0000000000000-1` の下のレコード `1AAAAAAAAAAAA-1` になります。キーは、`V11` に行 0 の接尾辞を付けた
`V1111` です。フィールドは列から作り、輪は最後の点を落とします。これで、どのレプリカも次のレコードを
持ちます ([8.11 節](spec/protocol.md#811-the-summary-of-a-state))。

```json
{
  "id": "1AAAAAAAAAAAA-1",
  "kind": "figure",
  "place": { "parent": "0000000000000-1", "key": "V1111" },
  "live": true,
  "fields": {
    "fid": "b1",
    "geometry": {
      "type": "Polygon",
      "coordinates": [[
        [139.7671, 35.6812],
        [139.7675, 35.6812],
        [139.7675, 35.6815],
        [139.7671, 35.6815]
      ]]
    },
    "p.height": 12.5,
    "p.name": "Building 1"
  },
  "created": [2, "1AAAAAAAAAAAA", 1],
  "block": "1AAAAAAAAAAAA-1",
  "shapes": {
    "geometry": {
      "root": "list",
      "elements": [
        { "id": "1AAAAAAAAAAAA-0-0", "in": null },
        { "id": "1AAAAAAAAAAAA-0-1", "in": "1AAAAAAAAAAAA-0-0", "point": [139.7671, 35.6812] },
        { "id": "1AAAAAAAAAAAA-0-2", "in": "1AAAAAAAAAAAA-0-0", "point": [139.7675, 35.6812] },
        { "id": "1AAAAAAAAAAAA-0-3", "in": "1AAAAAAAAAAAA-0-0", "point": [139.7675, 35.6815] },
        { "id": "1AAAAAAAAAAAA-0-4", "in": "1AAAAAAAAAAAA-0-0", "point": [139.7671, 35.6815] }
      ]
    }
  }
}
```

書き込みは、revision と同じ `[serial, writer, batchNumber]` で表します。このレコードを作ったのは
シリアル番号 2 の `attach` で、`block` がその `attach` の名前です。図形の輪と点は、それぞれが要素
(element) で、要素の id を持ちます。id は、書き手、バッチ、図形をたどった順の番号からできています
([3.3 節](spec/protocol.md#33-element-ids))。`attach` の行の要素では、書き手は `attach` の書き手、
バッチは 0 です。これらの id は保存しません。どのレプリカも、同じ順に同じ id を付けるからです。

手で建物を描く書き手は、代わりに、レコードのフィールドを持つ `create` を書きます
([7.1 節](spec/protocol.md#71-records))。要素の id はそのバッチの物になり (`1AAAAAAAAAAAA-1-0` など)、
レコードはどの `attach` の行でもありません。

```json
{
  "type": "create",
  "id": "1AAAAAAAAAAAA-1",
  "kind": "figure",
  "place": { "parent": "0000000000000-1", "key": "V1111" },
  "fields": {
    "geometry": {
      "type": "Polygon",
      "coordinates": [[
        [139.7671, 35.6812],
        [139.7675, 35.6812],
        [139.7675, 35.6815],
        [139.7671, 35.6815]
      ]]
    },
    "fid": "b1",
    "p.name": "Building 1",
    "p.height": 12.5
  }
}
```

### 名前を変える

A は、新しい名前を `set` で書きます。A の 2 番目のバッチはシリアル番号 3 になり、B は、シーケンサーが
足したメンバーと一緒に `batches` で受け取ります
([6.2 節](spec/protocol.md#62-a-batch-with-its-serial))。

```json
{
  "type": "batches",
  "batches": [
    {
      "serial": 3,
      "writer": "1AAAAAAAAAAAA",
      "batchNumber": 2,
      "seen": 2,
      "purpose": "edit",
      "operations": [
        { "type": "set", "id": "1AAAAAAAAAAAA-1", "field": "p.name", "value": "Town Hall" }
      ],
      "acceptedAt": 1761400060000,
      "user": { "id": "a@example.com", "verified": true }
    }
  ]
}
```

どのレプリカもバッチを規則で適用して同じ結果を得るので、シーケンサーは結果を送りません
([8.10 節](spec/protocol.md#810-results))。テストベクトルでは、結果を
`{"serial": 3, "operations": [{"status": "applied"}]}` と書きます。ブロックの行は変わりません。新しい値と
その revision はレコードが持ち、ブロックは決して変わりません。

### 2 人が同時に編集する

A も B も、シリアル番号 3 まで適用しています。A は高さを 15 にします。B は高さを 14 にし、輪の 3 番目の
点を動かします。

```json
{
  "type": "batch",
  "writer": "1AAAAAAAAAAAA",
  "batchNumber": 3,
  "seen": 3,
  "purpose": "edit",
  "operations": [
    { "type": "set", "id": "1AAAAAAAAAAAA-1", "field": "p.height", "value": 15 }
  ]
}
```

```json
{
  "type": "batch",
  "writer": "1BBBBBBBBBBBB",
  "batchNumber": 1,
  "seen": 3,
  "purpose": "edit",
  "operations": [
    { "type": "set", "id": "1AAAAAAAAAAAA-1", "field": "p.height", "value": 14 },
    {
      "type": "vertexMove",
      "id": "1AAAAAAAAAAAA-1",
      "field": "geometry",
      "element": "1AAAAAAAAAAAA-0-3",
      "at": [139.7676, 35.6816]
    }
  ]
}
```

B のバッチが先にシーケンサーに届いてシリアル番号 4 になり、A のバッチは 5 になります。それぞれの
レプリカの表示は、次のように変わります。

- どちらにもシリアル番号が付く前は、A は 15、B は 14 を表示します。どちらも、自分のバッチを先に適用して
  いるからです ([9 章](spec/protocol.md#9-applying-ahead))
- シリアル番号 4 が A に届くと、A はそれを確定した状態に適用します。確定した状態の高さは 14 になり、その
  上に自分の待っているバッチをもう一度適用します。A のバッチのシリアル番号は後になるので、表示は 15 の
  ままです
- シリアル番号 5 が B に届くと、B の表示も 15 になります
- B が動かした点は、どちらにも表示されます。高さと点は別の対象で、別の対象への書き込みは全部残ります

決めるのはシリアル番号だけです ([8.3 節](spec/protocol.md#83-writes-of-one-target))。2 人ともシリアル
番号 3 を見ていましたが、`seen` も時計も結果に影響しません。2 つのバッチの操作はどれも `applied` で、
ほかの書き手に上書きされた事は、A にも B にも結果からは分かりません。

### 取り消す

A は、最後のステップ (高さを 15 にした編集) を取り消します。取り消しは、ステップが書いた対象ごとに、
書く前の値を書き戻す、別のバッチです ([10 章](spec/protocol.md#10-undo))。

```json
{
  "type": "batch",
  "writer": "1AAAAAAAAAAAA",
  "batchNumber": 4,
  "seen": 5,
  "purpose": "undo",
  "operations": [
    { "type": "set", "id": "1AAAAAAAAAAAA-1", "field": "p.height", "value": 14 }
  ]
}
```

書く値は 12.5 ではなく 14 です。ステップの前の値は、ステップの `accepted` が届いた時に、確定した状態から
取ります。B のバッチのシリアル番号は、その 1 つ前でした ([10.1 節](spec/protocol.md#101-steps))。取り消しは、
ステップが書いていない物に触れないので、名前と B が動かした点はそのまま残ります。このバッチの
シリアル番号は 6 です。

### どのレプリカも持つ状態

シリアル番号 6 の後、どのレプリカのレコードも、フィールドと revision は次のとおりです。ほかのメンバーは、
動いた点を除いて `attach` の後と同じです。

```json
{
  "fields": {
    "fid": "b1",
    "geometry": {
      "type": "Polygon",
      "coordinates": [[
        [139.7671, 35.6812],
        [139.7675, 35.6812],
        [139.7676, 35.6816],
        [139.7671, 35.6815]
      ]]
    },
    "p.height": 14,
    "p.name": "Town Hall"
  },
  "writes": {
    "p.height": [6, "1AAAAAAAAAAAA", 4],
    "p.name": [3, "1AAAAAAAAAAAA", 2]
  }
}
```

動いた点は、要素の中に自分の revision `"revision": [4, "1BBBBBBBBBBBB", 1]` を持ちます。状態の
ダイジェストは、状態の要約の正準のバイト列の SHA-256 なので、2 つのレプリカは、ダイジェスト 1 つで状態を
比べられます。このレコードは、まだ取り込みのブロックの行として書けます。その行は値だけを持ち、要素の id と
動いた点の revision は入りません ([schema.md の 1.5 節](spec/schema.md#15-blocks))。スナップショットの行は、
それらも持ちます。

## 考え方

### レコード、フィールド、schema

ドキュメントは、レコードの集まりです。レコードは、id、種類 (kind)、名前の付いたフィールドを持ち、
ほとんどの種類では、置き場所も持ちます。置き場所は、親と、子の中での順を決めるキーです
([5 章](spec/protocol.md#5-records))。schema は、種類と、それぞれの種類を置ける親を決めます。
フィールドごとに、型、マージのしかた (`register`、`max`、`shape`、`text`)、サーバーだけが書くかどうかも
決めます ([schema.md の 1 章](spec/schema.md#1-the-form))。schema にない種類やフィールドも、ほかと同じように
保持して同期するので、古いレプリカが、新しいレプリカの書いた物を落とす事はありません
([schema.md の 1.3 節](spec/schema.md#13-what-the-schema-does-not-name))。

`shape` のフィールドは 1 点ずつマージします。どの点も、根より下のどのリストも、それぞれが要素です
([5.4 節](spec/protocol.md#54-shapes))。schema の `axes` は、点が z と m のどちらを持ち、それぞれが何を
基準にした値かを示す、値のキーの名前です ([schema.md の 1.6 節](spec/schema.md#16-axes))。規則は、点が
それに合うかを確かめますが、名前の意味は読みません。`text` のフィールドは 1 文字ずつマージします
([5.6 節](spec/protocol.md#56-texts))。

### バッチとシリアル番号

バッチは、書き手が送る単位です。書き手の id、バッチの番号、見ていたシリアル番号、目的 (`edit`、`undo`、
`redo`、`import` など)、操作を持ちます ([6.1 節](spec/protocol.md#61-a-batch-as-its-writer-sends-it))。
シーケンサーは、ドキュメントの次のシリアル番号を付け、誰がいつ書いたかを足します
([6.2 節](spec/protocol.md#62-a-batch-with-its-serial))。バッチの操作は、書かれた順に適用します。条件の
付いていない操作の検査が通らないと、バッチ全体を飛ばします。そのため、2 つのレコードを消して 1 つに
まとめるバッチが、まとめたレコードを作らずに 2 つを消してしまう事はありません
([8.5 節](spec/protocol.md#85-checks))。

### 後のシリアル番号が残る

1 つの対象への 2 つの書き込みでは、誰が書いたか、何を見ていたかに関わらず、シリアル番号が後の方が
残ります ([8.3 節](spec/protocol.md#83-writes-of-one-target))。対象は、フィールド、レコードの置き場所、削除の印
(tombstone)、ブロックの状態、図形の 1 つの要素、テキストの 1 文字のどれかです。そのため、1 つの図形の
違う点を動かした 2 人の編集は、どちらも残ります。書き込みが黙って消える事はなく、操作には必ず結果が
付きます。結果は、`applied`、`unchanged`、削除の印の中に値を残した `tombstoned`、理由の付いた
飛ばしです ([8.10 節](spec/protocol.md#810-results))。消えているレコードの移動は `notLive` で飛ばし、
フィールド全体の書き込みでなくなった要素への書き込みは `missing` になります。

### 先に適用して表示する

レプリカは 2 つの状態を持ちます ([9 章](spec/protocol.md#9-applying-ahead))。確定した状態は、バッチを
シリアル番号の順に適用した物です。表示する状態は、その上に、自分の待っているバッチを適用した物です。
ほかの書き手のバッチが届くと、レプリカは、それを確定した状態に適用し、変わったレコードのうち、待っている
バッチも書いている物だけを作り直します。そのため、書き手の編集はすぐに表示されます。
バッチが拒否された時と、ほかの書き手の編集のためにバッチの全体か一部の操作が飛ばされた時は、表示から
消えます。点を動かした図形の全体が、その間に書き直された時などです。

### 取り消し

取り消しは、書き手の最後のステップだけを、そのステップが変えた物だけについて戻します
([10 章](spec/protocol.md#10-undo))。取り消しも 1 つのバッチで、
[10.2 節](spec/protocol.md#102-the-operations-of-an-undo) の操作で書きます。前の値の `set`、ステップが作った
物の `delete`、ステップが消した物の `restore` です。`restore` は、取り消す削除のバッチを示す条件
`{"revision": {"writer": w, "batchNumber": n}}` を持ち、削除の印の revision がまだその削除の時だけ
効きます ([8.4 節](spec/protocol.md#84-conditions))。ステップの前の値は、製品が決めた量までメモリーに
持ちます ([10.3 節](spec/protocol.md#103-previous-values))。

### スナップショットとブロック

スナップショットは、あるシリアル番号でのドキュメントの状態です。レプリカは、最新のスナップショットと、
その後のバッチからドキュメントを開きます ([13.1 節](spec/protocol.md#131-snapshots))。スナップショットは、
変更のあった行を自分のブロックに持ち、取り込みのほかの行は、名前で示して取り込みのブロックから読ませる
事ができます ([13.1 節](spec/protocol.md#shared-rows))。ブロックは、内容の SHA-256 で名付けた行の
ファイルで、メッセージの流れとは別に、ブロックのストアに置きます
([13.2 節](spec/protocol.md#132-blocks))。取り込みは、行を大きさだけで区切ってブロックに書き、1 つの
ブロックの中で 1 つの親に入る連続した行ごとに `attach` を持つバッチを 1 つ送ります。取り込みを取り消す
時は、それぞれを `detach` します ([18 章](spec/protocol.md#18-imports))。取り込みのブロックは行の値だけを
持ち、id と置き場所は `attach` が決めます。そのため、多くの `attach` が 1 つのブロックの行を分け合え、
同じ行を何度でも `attach` できます ([7.2 節](spec/protocol.md#72-blocks))。

### 版

ドキュメントの版は、シリアル番号に付けた印で、製品がドキュメントの外に持ちます
([14 章](spec/protocol.md#14-versions))。版に戻す時は、サーバーが `replace` のバッチを 1 つ書き、版の
スナップショットの状態に戻します ([8.9 節](spec/protocol.md#89-replace))。その前に書かれて後から適用される
バッチは、ほかのバッチと同じように、戻した後のドキュメントに適用します。

### オフライン

規則は時計を読まず、書き手に要る id は、どれもシーケンサーなしで作れます
([17 章](spec/protocol.md#17-offline))。レプリカは、待っているバッチを端末に保存し、接続した時に送り直します。
バッチはその時にシリアル番号をもらい、その間にほかの書き手が書いた物より後になるので、書いた値が残ります。
全体が飛ばされたバッチや、断られて送り直せないバッチも捨てず、書き手のために残します。

### 拡張

拡張は、一部の製品だけに要る物を足します ([22 章](spec/protocol.md#22-extensions))。拡張は自分の文書を
持ち、このプロトコルのどの節に何を足すかを書きます。足せる物は、検査の付いた操作、バッチの前の状態より多くを読む規則、バッチと schema のメンバー、
コンパクト形式の番号、capability です。レプリカが拡張を使うのは、シーケンサーが `welcome` でその capability を
示した時だけです。示さない時は、このプロトコルの操作だけで書きます。

## テストベクトルの中の建物

建物の場面には、それぞれテストベクトルがあります。

- `block-attach-order`: ブロックの行の id とキー
- `block-rows-of-two-parents`: 1 つのブロックの行を分け合う 2 つの `attach`
- `block-shape-rows`: 行の要素の id と、その中で動かした点
- `block-rows.json` の `import-polygon`: レコードとして読む行と、行として書くレコード。輪は行の中で閉じます
- `seen-later-stays`: 1 つのフィールドへの 2 つの書き込み
- `shape-different-points`: 何人かの書き手が動かす、1 つの図形の点
- `undo-set-after-other`: ほかの書き手の後の書き込みを上書きする取り消し
- `offline-later-stays`: オフラインで書いたバッチ

## 各章の内容

プロトコルの [spec/protocol.md](spec/protocol.md) と、schema の [spec/schema.md](spec/schema.md) の
内容を、順に挙げます。どちらも英語です。

- [1 章](spec/protocol.md#1-overview): プロトコルがする事と、範囲の外に置く事
- [2 章](spec/protocol.md#2-terms): 用語
- [3 章](spec/protocol.md#3-identifiers): 書き手、レコード、要素、文字、バッチ、ドキュメントの id
- [4 章](spec/protocol.md#4-values): Tabane の値を使う事と、参照 (reference)
- [5 章](spec/protocol.md#5-records): レコード、置き場所とキー、入れ物、図形、revision、テキスト
- [6 章](spec/protocol.md#6-batches): バッチのメンバーとダイジェスト、シーケンサーが足す物
- [7 章](spec/protocol.md#7-operations): レコード、ブロック、図形、ドキュメント、テキスト、多くのレコードの
  操作。メンバーと対象も書いてあります
- [8 章](spec/protocol.md#8-the-rules): バッチの適用のしかた。順序、1 つの操作、1 つの対象への書き込み、
  条件、検査、削除と復元、ブロック、図形、`replace`、結果、状態の要約、テキスト、多くのレコード
- [9 章](spec/protocol.md#9-applying-ahead): 確定した状態と、表示する状態
- [10 章](spec/protocol.md#10-undo): ステップ、取り消しの操作、ステップの前の値
- [11 章](spec/protocol.md#11-connection): 通信路、`hello`、`welcome`、ほかのメッセージ、バッチの受け取り、
  拒否、上限、コンパクト形式
- [12 章](spec/protocol.md#12-catching-up): `catchUp` と `reset`
- [13 章](spec/protocol.md#13-snapshots-and-blocks): スナップショット、ブロック、ブロックのストアと、HTTP での例
- [14 章](spec/protocol.md#14-versions): 版の見方と戻し方、ドキュメントの複製
- [15 章](spec/protocol.md#15-the-log): シーケンサーが保存する物と、ダイジェストの連鎖
- [16 章](spec/protocol.md#16-presence): presence。名前の付いた値を渡すだけで、ログには書きません
- [17 章](spec/protocol.md#17-offline): 端末のストア、送り直し、書き手のために残す物
- [18 章](spec/protocol.md#18-imports): 取り込みをブロックと `attach` のバッチ 1 つにする手順
- [19 章](spec/protocol.md#19-requirements-and-capabilities): シーケンサーの要件と capability、小さい
  レコードの検査
- [20 章](spec/protocol.md#20-versions-of-the-protocol): 版の置き場所と、メジャー、マイナー、パッチで
  変えてよい物
- [21 章](spec/protocol.md#21-conformance): 実装が通す物
- [22 章](spec/protocol.md#22-extensions): 拡張が足せる物
- [付録 A](spec/protocol.md#appendix-a-blocks-in-the-tabane-format): プロトコルが Tabane のブロックから読む物
- [付録 B](spec/protocol.md#appendix-b-the-order-of-the-checks): 操作ごとの検査の順。どの実装も同じ理由を
  返すために決めています
- [schema.md の 1 章](spec/schema.md#1-the-form): schema、種類、フィールド、schema にない物、schema の版、
  ブロックの列、軸
- [schema.md の 2 章](spec/schema.md#2-merges): マージのしかた
- [schema.md の 3 章](spec/schema.md#3-what-the-rules-read): 規則が schema から読む物
- [schema.md の 4 章](spec/schema.md#4-an-example): 例。テストベクトルが使います

[tabane-guide]: https://github.com/sakuzu/tabane/blob/main/GUIDE.ja.md#1-つの建物が値からファイルになるまで
