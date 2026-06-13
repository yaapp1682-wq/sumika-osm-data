# sumika-osm-data

**東京近郊すみか**（iOS）が利用する、OpenStreetMap 由来の
鉄道・POI データベース（`rail_osm_extract.sqlite` / `pois_osm_extract.sqlite` /
`rail_graph.sqlite`）の公開リポジトリです。

このデータベースは [OpenStreetMap](https://www.openstreetmap.org/) のデータを
加工して作成した派生データベースであり、[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
に基づき公開しています。

> © OpenStreetMap contributors
>
> Contains information from OpenStreetMap, which is made available
> under the Open Database License (ODbL).

- ライセンス全文: [LICENSE](./LICENSE)
- スキーマ詳細: [SCHEMA.md](./SCHEMA.md)
- アプリの[プライバシーポリシー](./PRIVACY.md)・[サポート](./SUPPORT.md)

## データのダウンロード

DB ファイル本体はサイズの都合上 git 管理せず、**[Releases](../../releases) から
ダウンロード**してください（GitHub の 1 ファイル 100 MB 制限への配慮、
roadviewer-data と同方式）。

| ファイル | 内容 |
| --- | --- |
| `rail_osm_extract.sqlite` | 関東広域の鉄道路線・駅・線路形状 |
| `pois_osm_extract.sqlite` | 関東広域の生活施設（コンビニ・スーパー・病院・公園・学校 等） |
| `rail_graph.sqlite` | 上記 rail から構築した駅間グラフ（所要時間・最寄駅） |

**対象範囲**: 関東広域（経度 138.40–141.20 / 緯度 34.70–36.60）。
収録圏に加え、乗り入れ先まで含むよう広めの bbox で抽出しています。

**元データ**: 日本全土の OpenStreetMap スナップショット（`osm_master.sqlite`）を
加工しています。各リリースに元データの取得時期を記載します。

## データの内容

OpenStreetMap の鉄道・施設データ（関東広域）を、本アプリ向けに抽出・整形した
SQLite データベースです。各テーブル・各列の定義は [SCHEMA.md](./SCHEMA.md) を
参照してください。

### rail_osm_extract.sqlite
`route` リレーション（train/subway/light_rail/monorail/tram）を起点に、
路線・構成メンバー・停車場ノード・線路 way を抽出したものです。

### pois_osm_extract.sqlite
`amenity` / `shop` / `leisure` タグから、生活施設を 16 カテゴリに分類した
地点データです。

### rail_graph.sqlite
rail 抽出を入力に、駅マスタ・駅間所要時間（乗換 2 回・120 分以内）・
町丁→最寄駅 を構築した派生グラフです。アプリ同梱の `rail.bin` /
`rail_travel.bin` はこの DB から生成しています。

## 加工内容の概要

1. **鉄道網の抽出** — 数億行の nodes 全スキャンを避け、`route` リレーション →
   メンバー参照のみで路線・線路・駅を辿って抽出
2. **POI の分類** — `amenity`/`shop`/`leisure` タグを 16 カテゴリ
   （conv/super/mall/rest/cafe/bank/lib/hosp/clinic/kinder/school/park/
   playground/fun/police/fire）へマッピング
3. **駅間グラフ構築** — 線路形状から駅間距離を推計し、乗換コストを加えて
   駅間の最短所要時間を算出。町丁代表点から徒歩圏の最寄駅を対応付け

## データの限界

- **元データは OpenStreetMap** です。入力漏れ・誤り（駅名の欠落、表記ゆれ、
  線形の誤差等）はそのまま反映されます
- 所要時間は線路形状からの推計であり、実際のダイヤ・列車種別・待ち時間は
  考慮していません。目安としてご利用ください
- カテゴリ分類はタグに依存し、網羅的・正確とは限りません
- ナビゲーション・正式な経路案内など、正確性が要求される用途には適しません

## ライセンス

このデータベースは [Open Database License (ODbL) 1.0](./LICENSE) で提供します。

- 出典: © OpenStreetMap contributors（<https://www.openstreetmap.org/copyright>）
- データベースの内容（Contents）は [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1-0/)
- 本データベースを利用・再配布する場合は ODbL の条件（出典表示・
  同ライセンスでの共有）に従ってください
