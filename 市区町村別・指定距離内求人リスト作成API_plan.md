# 作業計画: 市区町村別・指定距離内求人リスト作成API

**作成日**: 2025-12-31
**作成者**: Claude
**関連Issue/Feature**: distance-list API

---

## 1. 概要・目的

### 背景

求人情報同期API完了後に、各市区町村から指定距離内の求人リストを事前計算し、Firestoreに保存する必要がある。これにより、ユーザーが市区町村を指定した際に、高速に距離内求人を取得できる。

### 目的

- 各市区町村の座標から指定距離内の求人リストを事前計算する
- 計算結果をFirestoreの`job_distance_lists`コレクションに保存する
- Cloud Schedulerから日次バッチとして実行可能なAPIを提供する

### 成果物

- `app/data/city_coordinates.json` - 市区町村座標データ（約560件）
- `app/utils/city_coordinates.py` - 座標データ読み込みユーティリティ
- `app/utils/distance_calculator.py` - Haversine距離計算ユーティリティ
- `app/services/distance_list_service.py` - 距離リスト作成ビジネスロジック
- `app/routers/distance_list.py` - APIエンドポイント
- `tests/test_distance_list.py` - ユニットテスト

---

## 2. 実装方針・設計方針

### アーキテクチャ

```
Cloud Scheduler
    ↓
POST /api/job/distance-list
    ↓
DistanceListService
    ├── get_all_jobs() → Firestore job_listings
    ├── get_city_coordinates() → ソースコード内定義
    ├── calculate_distances() → Haversine公式
    └── save_distance_lists() → Firestore job_distance_lists
```

### 技術選定

| 技術/ライブラリ | 用途 | 選定理由 |
|----------------|------|---------|
| FastAPI | APIフレームワーク | 既存実装と統一 |
| Firestore | データストア | 既存実装と統一 |
| math | 距離計算 | 標準ライブラリ（Haversine公式） |

### データモデル

#### 入力: job_listings（既存）

```json
{
  "hospital_id": "H001",
  "latitude": 35.6762,
  "longitude": 139.6503,
  ...
}
```

#### 出力: job_distance_lists（新規）

```json
{
  "city_name": "横浜市青葉区",
  "distance_km": 15,
  "center_latitude": 35.5523,
  "center_longitude": 139.5376,
  "job_ids": ["H001", "H002", "H003"],
  "job_count": 3,
  "created_at": "2025-01-20T02:15:00Z",
  "updated_at": "2025-01-20T02:15:00Z"
}
```

ドキュメントID: `{city_name}` （例: `横浜市青葉区`）

### API 設計

```
POST /api/job/distance-list
Headers:
  X-API-Key: {API_KEY}

Response (200):
{
  "status": "success",
  "data": {
    "task_id": "task_20250120_001",
    "started_at": "2025-01-20T02:10:00Z",
    "completed_at": "2025-01-20T02:25:00Z",
    "statistics": {
      "cities_processed": 560,
      "total_job_entries": 125000
    }
  }
}
```

### 距離設定ルール

| 市区町村種別 | 検索距離 | 判定方法 |
|------------|---------|---------|
| 政令市の区 | 15km | `SPECIAL_DISTRICT_COORDS`に含まれる |
| それ以外の市 | 40km | 上記以外 |

政令市の区:
- 東京23区
- 横浜市（18区）、川崎市（7区）、相模原市（3区）
- 名古屋市（16区）
- 大阪市（24区）、堺市（7区）
- 千葉市（6区）、さいたま市（10区）
- 京都市（11区）、神戸市（9区）
- 静岡市（3区）、浜松市（2区）
- 福岡市（7区）

### 実装手順

1. 座標データをJSON形式でPythonファイルに定義
2. 距離計算ユーティリティを実装（Haversine公式）
3. 距離リスト作成サービスを実装
4. APIエンドポイントを実装
5. ユニットテストを作成
6. ローカル環境で動作確認

---

## 3. テスト戦略

### テスト対象

- Haversine距離計算の正確性
- 市区町村種別判定の正確性
- 距離リスト作成ロジック
- APIエンドポイントの認証・レスポンス

### テストレイヤー

- [x] Unit Tests - 個別関数・コンポーネント
- [ ] Integration Tests - コンポーネント間連携
- [ ] E2E Tests - エンドツーエンドシナリオ

### カバレッジ目標

- **目標**: 主要ビジネスロジックのテスト
- **重点領域**: 距離計算、市区町村種別判定

### テストケース

#### Unit Tests

1. **テストケース名**: Haversine距離計算テスト
   - **入力**: 東京駅(35.6812, 139.7671)と新宿駅(35.6905, 139.6995)
   - **期待結果**: 約6.5km

2. **テストケース名**: 政令市の区判定テスト
   - **入力**: "横浜市青葉区"
   - **期待結果**: 15km

3. **テストケース名**: 一般市判定テスト
   - **入力**: "札幌市"
   - **期待結果**: 40km

4. **テストケース名**: 距離内求人抽出テスト
   - **入力**: 中心座標、求人リスト、距離
   - **期待結果**: 距離内の求人IDリスト

---

## 4. 不明点・検討事項

### 技術的不明点

- [x] 座標データの形式 → GASファイルから変換
- [x] 対象市区町村の範囲 → 全市区町村（約560件）

### 要調査項目

- なし（調査完了）

### リスク要因

| リスク | 影響度 | 対策 |
|--------|--------|------|
| 計算量が多い（560市区町村 x 10,000求人） | 中 | タイムアウト60分設定、バッチ処理 |
| Firestoreバッチ書き込み制限 | 低 | 500件単位で分割処理 |
| 座標データの重複 | 低 | city_coords_03とcity_coords_04で三重県が重複 → 統合時に排除 |

### 依存関係

- 求人情報同期API（job_listings）が完了していること
- Firestoreが利用可能であること

---

## 5. チェックポイント

### チェックポイント1: 座標データ・ユーティリティ実装後

レビュー対象:
- `app/utils/city_coordinates.py` - 座標データの定義
- `app/utils/distance_calculator.py` - 距離計算ユーティリティ
- 距離計算の正確性テスト

### チェックポイント2: サービス・エンドポイント実装後

レビュー対象:
- `app/services/distance_list_service.py` - ビジネスロジック
- `app/routers/distance_list.py` - APIエンドポイント
- `tests/test_distance_list.py` - ユニットテスト

### チェックポイント3: 動作確認完了後

レビュー対象:
- curlコマンドによる動作確認結果
- 作業報告ファイル

---

## 6. 作業ログ（作業中に更新）

### 2025-12-31

- コードベース調査完了
- 座標データファイル確認（city_coords_01.js〜city_coords_07.js）
- 作業計画作成
- 座標データJSON変換（7ファイル、909件）
- 距離計算ユーティリティ実装（Haversine公式）
- 市区町村座標ユーティリティ実装
- 距離リスト作成サービス実装
- APIエンドポイント実装
- ユニットテスト作成（31件全合格）
- Docker環境でcurl動作確認（909市区町村処理成功）
- 作業報告ファイル作成

---

## 7. 完了条件

- [x] 座標データをPythonファイルに定義
- [x] 距離計算ユーティリティを実装
- [x] 距離リスト作成サービスを実装
- [x] APIエンドポイントを実装
- [x] ユニットテスト作成・合格
- [x] ローカル環境でcurl動作確認
- [x] 作業報告ファイル作成

---

## 8. 参考資料

- **設計ドキュメント**: `docs/14_job-distance-list-api.md`
- **既存座標データ**: `参考_GAS/dify/city_coords_01.js`〜`city_coords_07.js`
- **類似実装**: `app/routers/kintone.py`（求人同期API）
- **類似実装**: `app/services/kintone_service.py`

---

## 9. レビューチェックリスト

### コード品質

- [ ] コーディング規約に準拠
- [ ] 適切なエラーハンドリング
- [ ] 機密情報のハードコードなし
- [ ] パフォーマンス考慮（バッチ処理）

### テスト

- [ ] すべてのテスト合格
- [ ] エッジケースのテスト（座標なし求人など）

### ドキュメント

- [ ] docstring記載
- [ ] 作業報告ファイル作成

### アーキテクチャ

- [ ] 既存コードとの一貫性
- [ ] リポジトリパターン適用

---

**テンプレートバージョン**: 1.0.0
**最終更新**: 2025-12-31
