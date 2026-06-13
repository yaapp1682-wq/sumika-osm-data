# SCHEMA

`東京近郊すみか` OSM 由来データベースのテーブル・列定義です。
座標は WGS84（経度=lon/lng、緯度=lat）。

---

## rail_osm_extract.sqlite

OSM の鉄道 `route` リレーションを起点に抽出した生データ。

### routes
路線リレーション（train/subway/light_rail/monorail/tram）。
列は元 OSM リレーションのタグをそのまま展開しているため可変です
（`:` は `_` に置換）。代表的な列: `id`, `name`, `route`, `ref`, `operator`,
`network`, `colour` など。

### route_members
リレーションの構成メンバー（順序付き）。

| 列 | 型 | 内容 |
| --- | --- | --- |
| `relation_id` | INTEGER | 親リレーション(routes.id) |
| `member_type` | TEXT | `node` / `way` / `relation` |
| `ref` | INTEGER | メンバーの OSM ID |
| `role` | TEXT | OSM role（`stop`, `platform`, 空 等） |
| `idx` | INTEGER | リレーション内の並び順 |

### stations
停車場ノード（stop_position/station 等）。

| 列 | 型 | 内容 |
| --- | --- | --- |
| `node_id` | INTEGER | OSM ノード ID（主キー） |
| `lat` | REAL | 緯度 |
| `lon` | REAL | 経度 |
| `tags_json` | TEXT | OSM タグの JSON（name, railway, operator 等） |

### rail_ways
線路 way（形状付き）。

| 列 | 型 | 内容 |
| --- | --- | --- |
| `way_id` | INTEGER | OSM way ID（主キー） |
| `railway` | TEXT | `rail`, `subway` 等 |
| `name` | TEXT | 名称（あれば） |
| `geometry_json` | TEXT | 形状座標 `[[lon,lat],...]` の JSON |

---

## pois_osm_extract.sqlite

### pois
生活施設の地点。

| 列 | 型 | 内容 |
| --- | --- | --- |
| `src` | TEXT | `n`=node 由来 / `w`=way 由来（重心） |
| `osm_id` | INTEGER | OSM ID |
| `category` | TEXT | カテゴリ（下表） |
| `name` | TEXT | 名称（あれば） |
| `lat` | REAL | 緯度 |
| `lon` | REAL | 経度 |

**category 一覧**

| 値 | 内容 | 元タグの例 |
| --- | --- | --- |
| `conv` | コンビニ | shop=convenience |
| `super` | スーパー | shop=supermarket |
| `mall` | モール/百貨店 | shop=mall, department_store |
| `rest` | 飲食 | amenity=restaurant, fast_food |
| `cafe` | カフェ | amenity=cafe |
| `bank` | 銀行 | amenity=bank |
| `lib` | 図書館 | amenity=library |
| `hosp` | 病院 | amenity=hospital |
| `clinic` | クリニック | amenity=clinic/doctors |
| `kinder` | 保育園/幼稚園 | amenity=kindergarten |
| `school` | 学校 | amenity=school |
| `park` | 公園 | leisure=park |
| `playground` | 遊び場 | leisure=playground |
| `fun` | 映画館/ゲーセン/ボウリング/カラオケ | amenity/leisure 各種 |
| `police` | 警察 | amenity=police |
| `fire` | 消防 | amenity=fire_station |

> インデックス: `idx_pois_cat (category)`

---

## rail_graph.sqlite

rail 抽出を入力に構築した派生グラフ。アプリ同梱の `rail.bin` /
`rail_travel.bin` の生成元。

### stations
駅マスタ（名寄せ後）。

| 列 | 型 | 内容 |
| --- | --- | --- |
| `station_id` | INTEGER | 駅 ID（主キー） |
| `station_name` | TEXT | 駅名 |
| `line_name` | TEXT | 代表路線名 |
| `pref_code` | TEXT | 都県コード（2 桁） |
| `lat` | REAL | 緯度 |
| `lng` | REAL | 経度 |
| `passengers` | INTEGER | 乗降客数の目安（取得できた場合） |

### station_travel
駅間の所要時間（乗換 2 回・120 分以内）。

| 列 | 型 | 内容 |
| --- | --- | --- |
| `from_id` | INTEGER | 出発駅(stations.station_id) |
| `to_id` | INTEGER | 到着駅 |
| `travel_min` | INTEGER | 推計所要時間（分） |
| `transfer_n` | INTEGER | 乗換回数 |

> 主キー `(from_id, to_id)`。

### cho_stations
町丁→最寄駅（徒歩圏）。

| 列 | 型 | 内容 |
| --- | --- | --- |
| `cho_code` | TEXT | 町丁コード |
| `station_id` | INTEGER | 駅 ID |
| `walk_min` | INTEGER | 徒歩分 |

> 主キー `(cho_code, station_id)`。

### station_lines
駅が属する路線（複数行）。

| 列 | 型 | 内容 |
| --- | --- | --- |
| `station_id` | INTEGER | 駅 ID |
| `line_key` | TEXT | 路線キー |

### build_meta
ビルドのメタ情報（`key` / `value`）。
