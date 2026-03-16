# 作業計画: 求人距離マッチングAPI

**作成日**: 2026-01-03
**作成者**: Claude
**関連Issue/Feature**: job-distance-match API

---

## 1. 概要・目的

### 背景

距離リスト作成API完了後に、Difyワークフローから市区町村名で求人を検索できるAPIが必要。事前計算された距離リストを使用して、高速に求人情報を返却する。

### 目的

- 市区町村名を受け取り、指定距離内の求人リストを返却する
- Difyワークフローからの呼び出しに対応する
- 事前計算済みデータを活用して高速レスポンスを実現する

### 成果物

- `app/models/job_match.py` - リクエスト・レスポンスモデル
- `app/services/job_match_service.py` - ビジネスロジック
- `app/routers/job_match.py` - APIエンドポイント
- `app/repositories/firestore_repository.py` - メソッド追加
- `tests/test_job_match_service.py` - ユニットテスト
- `.baas/report/job-distance-match/report.md` - 作業報告

---

## 2. 実装方針・設計方針

### アーキテクチャ

```
Difyワークフロー
    ↓
POST /api/job/distance-match
    ↓
JobMatchService
    ├── get_distance_list_by_city() → Firestore job_distance_lists
    ├── get_job_details_batch() → Firestore job_listings
    └── format_response()
```

### 技術選定

| 技術/ライブラリ | 用途 | 選定理由 |
|----------------|------|---------|
| FastAPI | APIフレームワーク | 既存実装と統一 |
| Pydantic | データバリデーション | 既存実装と統一 |
| Firestore | データストア | 既存実装と統一 |
| asyncio | 非同期処理 | 求人詳細の並列取得 |

### データフロー

```
1. リクエスト受信
   ↓
2. バリデーション (city必須チェック)
   ↓
3. job_distance_lists から距離リスト取得
   - ドキュメントID: {city_name}
   - 取得フィールド: job_ids[], distance_km
   ↓
4. job_listings から求人詳細を一括取得
   - job_ids をループして個別取得
   - asyncio.gather() で並列化
   ↓
5. レスポンス整形
   - city, distance_km, total_count, jobs[]
```

### API 設計

#### エンドポイント

```
POST /api/job/distance-match
```

#### リクエスト

```json
{
  "city": "横浜市青葉区"
}
```

#### レスポンス（成功時）

```json
{
  "status": "success",
  "data": {
    "city": "横浜市青葉区",
    "distance_km": 15,
    "total_count": 5,
    "jobs": [
      {
        "hospital_id": "H001",
        "clinic_name": "○○歯科クリニック",
        "address": "神奈川県横浜市青葉区...",
        "nearest_station": "青葉台駅",
        "job_type": "歯科衛生士",
        "employment_type": "正社員"
      }
    ]
  }
}
```

#### レスポンス（エラー時）

```json
// 400 Bad Request
{
  "status": "error",
  "message": "cityパラメータが必須",
  "code": "MISSING_CITY"
}

// 404 Not Found
{
  "status": "error",
  "message": "指定された市区町村の位置情報が見つからない",
  "code": "CITY_NOT_FOUND"
}

// 401 Unauthorized
{
  "status": "error",
  "message": "Invalid API key",
  "code": "UNAUTHORIZED"
}
```

### 実装手順

#### フェーズ1: モデル定義（30分）

1. `app/models/job_match.py` を作成
   - `JobDistanceMatchRequest`: リクエストモデル
   - `JobItem`: 求人アイテムモデル
   - `JobDistanceMatchData`: レスポンスデータモデル
   - `JobDistanceMatchResponse`: レスポンス全体モデル
   - `ErrorResponse`: エラーレスポンスモデル

#### フェーズ2: リポジトリ拡張（30分）

2. `app/repositories/firestore_repository.py` にメソッド追加
   - `get_distance_list_by_city(city_name: str) -> Optional[dict]`
     - `job_distance_lists/{city_name}` から取得
   - `get_job_listing_by_id(hospital_id: str) -> Optional[dict]`
     - `job_listings/{hospital_id}` から取得
   - テスト用メソッド追加

#### フェーズ3: サービス実装（1時間）

3. `app/services/job_match_service.py` を作成
   - `JobMatchService` クラス
   - `get_jobs_by_city(city_name: str) -> dict` メソッド
     - 距離リスト取得
     - 求人詳細を並列取得（asyncio.gather）
     - レスポンス整形

#### フェーズ4: ルーター実装（30分）

4. `app/routers/job_match.py` を作成
   - POST `/api/job/distance-match` エンドポイント
   - リクエストバリデーション
   - エラーハンドリング（400, 404, 500）
   - 認証（`verify_api_key`）

5. `app/main.py` にルーター登録
   ```python
   from app.routers import job_match
   app.include_router(job_match.router)
   ```

#### フェーズ5: テスト実装（1時間）

6. `tests/test_job_match_service.py` を作成
   - 正常系テスト（政令市の区、一般市）
   - 異常系テスト（city未指定、市区町村未登録）
   - エッジケーステスト（求人0件）

#### フェーズ6: 動作確認（1時間）

7. ローカル環境での動作確認
   - Firestore Emulatorの起動
   - テストデータの投入（距離リスト、求人詳細）
   - curlコマンドでの動作確認

#### フェーズ7: ドキュメント作成（30分）

8. 作業報告ファイル作成
   - `.baas/report/job-distance-match/report.md`

---

## 3. テスト戦略

### テスト対象

- リクエストバリデーション
- 距離リスト取得ロジック
- 求人詳細の並列取得
- レスポンス整形
- エラーハンドリング

### テストレイヤー

- [x] Unit Tests - サービスクラスのテスト
- [x] Integration Tests - APIエンドポイントのテスト
- [ ] E2E Tests - Difyからの実際の呼び出し（手動確認）

### カバレッジ目標

- **目標**: 主要ビジネスロジックとエラーハンドリングのテスト
- **重点領域**: データ取得、エラーハンドリング

### テストケース

#### Unit Tests

1. **正常系 - 政令市の区**
   - **入力**: `{"city": "横浜市青葉区"}`
   - **期待結果**: `distance_km=15`, jobs配列

2. **正常系 - 一般市**
   - **入力**: `{"city": "札幌市"}`
   - **期待結果**: `distance_km=40`, jobs配列

3. **異常系 - cityパラメータなし**
   - **入力**: `{}`
   - **期待結果**: 400 MISSING_CITY

4. **異常系 - 未登録市区町村**
   - **入力**: `{"city": "存在しない市"}`
   - **期待結果**: 404 CITY_NOT_FOUND

5. **エッジケース - 求人0件**
   - **入力**: `{"city": "求人がない市"}`
   - **期待結果**: `total_count=0`, `jobs=[]`

6. **エッジケース - 一部の求人が存在しない**
   - **説明**: job_idsに含まれる一部のIDがjob_listingsに存在しない
   - **期待結果**: 存在する求人のみ返す

---

## 4. 不明点・検討事項

### 技術的不明点

- [x] 距離リストのドキュメントID形式 → `city_name` をそのまま使用
- [x] 求人詳細の一括取得方法 → Firestoreでは個別取得、asyncio.gather()で並列化
- [x] 存在しない求人IDの処理 → スキップして続行

### 要調査項目

- なし（調査完了）

### リスク要因

| リスク | 影響度 | 対策 |
|--------|--------|------|
| Firestoreに事前データがない | 高 | 距離リスト作成APIを先に実行、テストデータを手動投入 |
| 求人詳細取得が遅い | 中 | asyncio.gather()で並列化、レスポンスタイムを計測 |
| 市区町村名の表記ゆれ | 低 | 完全一致で検索、将来的にはサジェスト機能を検討 |

### 依存関係

- 距離リスト作成API（`/api/job/distance-list`）が完了していること
- Firestoreに `job_distance_lists` と `job_listings` データが存在すること

---

## 5. チェックポイント

### チェックポイント1: 設計レビュー（実装前）

**レビュー対象**:
- モデル定義（`app/models/job_match.py`）
- リポジトリメソッド設計
- サービスクラス設計
- エラーハンドリング設計

**確認項目**:
- [ ] モデル定義が要件を満たしている
- [ ] リポジトリメソッドが適切に設計されている
- [ ] エラーハンドリングが網羅的
- [ ] 既存コードとの一貫性

**改善サイクル**: 3回実施

### チェックポイント2: 実装レビュー（実装後）

**レビュー対象**:
- 実装コード全体
- ユニットテスト
- エラーハンドリング
- ロギング

**確認項目**:
- [ ] コーディング規約に準拠
- [ ] すべてのテスト合格
- [ ] 適切なエラーハンドリング
- [ ] ロギングが適切
- [ ] パフォーマンス考慮

**改善サイクル**: 3回実施

### チェックポイント3: 動作確認レビュー（動作確認後）

**レビュー対象**:
- curlコマンドでの動作確認結果
- レスポンスタイムの計測結果
- 異常系のテスト結果
- 作業報告ファイル

**確認項目**:
- [ ] すべての正常系が動作
- [ ] すべての異常系が適切にエラー
- [ ] レスポンスタイムが許容範囲内
- [ ] 作業報告が完成

**改善サイクル**: 3回実施

---

## 6. 作業ログ（作業中に更新）

### 2026-01-03

- コードベース調査完了
- 既存実装（認証、リポジトリ、距離リスト作成API）確認
- 質問・確認事項ファイル作成
- 作業計画作成

---

## 7. 完了条件

- [ ] モデル定義完了（`app/models/job_match.py`）
- [ ] リポジトリメソッド追加完了
- [ ] サービスクラス実装完了
- [ ] ルーター実装完了
- [ ] ユニットテスト作成・合格
- [ ] ローカル環境でcurl動作確認（正常系・異常系）
- [ ] 作業報告ファイル作成
- [ ] すべてのチェックポイント完了（各3回の改善サイクル）

---

## 8. 参考資料

- **設計ドキュメント**: `docs/11_job-distance-match-api.md`
- **類似実装**: `app/routers/distance_list.py`（距離リスト作成API）
- **類似実装**: `app/routers/conversation_log.py`（他のDify連携API）
- **既存モデル**: `app/models/kintone.py`（JobListing）
- **既存サービス**: `app/services/distance_list_service.py`

---

## 9. レビューチェックリスト

### コード品質

- [ ] コーディング規約に準拠（snake_case、型ヒント）
- [ ] 適切なエラーハンドリング（400, 401, 404, 500）
- [ ] 機密情報のハードコードなし
- [ ] パフォーマンス考慮（並列処理）
- [ ] ロギングが適切（info, error）

### テスト

- [ ] すべてのテスト合格
- [ ] 正常系のテスト（政令市の区、一般市）
- [ ] 異常系のテスト（バリデーションエラー、未登録市区町村）
- [ ] エッジケースのテスト（求人0件、存在しないjob_id）

### ドキュメント

- [ ] docstring記載（すべての関数・クラス）
- [ ] 作業報告ファイル作成
- [ ] README更新（必要に応じて）

### アーキテクチャ

- [ ] 既存コードとの一貫性
- [ ] リポジトリパターン適用
- [ ] サービス層とルーター層の責務分離
- [ ] モデル定義の適切性

---

## 10. 実装詳細

### 10.1 モデル定義

```python
# app/models/job_match.py

from typing import List, Optional
from pydantic import BaseModel, Field

class JobDistanceMatchRequest(BaseModel):
    """求人距離マッチングリクエスト"""
    city: str = Field(..., description="市区町村名", min_length=1)

class JobItem(BaseModel):
    """求人アイテム"""
    hospital_id: str
    clinic_name: Optional[str] = None
    address: Optional[str] = None
    nearest_station: Optional[str] = None
    job_type: Optional[str] = None
    employment_type: Optional[str] = None

class JobDistanceMatchData(BaseModel):
    """求人距離マッチングレスポンスデータ"""
    city: str
    distance_km: int
    total_count: int
    jobs: List[JobItem]

class JobDistanceMatchResponse(BaseModel):
    """求人距離マッチングレスポンス"""
    status: str
    data: Optional[JobDistanceMatchData] = None

class ErrorResponse(BaseModel):
    """エラーレスポンス"""
    status: str = "error"
    message: str
    code: str
```

### 10.2 リポジトリメソッド

```python
# app/repositories/firestore_repository.py に追加

def _get_distance_list_by_city_sync(self, city_name: str) -> Optional[dict]:
    """市区町村名から距離リストを取得（同期版）"""
    doc_ref = self.db.collection("job_distance_lists").document(city_name)
    doc = doc_ref.get()
    if doc.exists:
        logger.info(f"Found distance list for city: {city_name}")
        return doc.to_dict()
    return None

async def get_distance_list_by_city(self, city_name: str) -> Optional[dict]:
    """市区町村名から距離リストを取得"""
    try:
        return await asyncio.to_thread(
            self._get_distance_list_by_city_sync, city_name
        )
    except Exception as e:
        logger.error(f"Failed to get distance list for city {city_name}: {e}")
        return None

def _get_job_listing_by_id_sync(self, hospital_id: str) -> Optional[dict]:
    """求人IDから求人詳細を取得（同期版）"""
    doc_ref = self.db.collection("job_listings").document(hospital_id)
    doc = doc_ref.get()
    if doc.exists:
        data = doc.to_dict()
        data["hospital_id"] = doc.id
        return data
    return None

async def get_job_listing_by_id(self, hospital_id: str) -> Optional[dict]:
    """求人IDから求人詳細を取得"""
    try:
        return await asyncio.to_thread(
            self._get_job_listing_by_id_sync, hospital_id
        )
    except Exception as e:
        logger.error(f"Failed to get job listing {hospital_id}: {e}")
        return None
```

### 10.3 サービスクラス

```python
# app/services/job_match_service.py

import logging
import asyncio
from typing import Dict, List, Optional

from app.repositories.firestore_repository import get_firestore_repository

logger = logging.getLogger(__name__)

class JobMatchService:
    """求人距離マッチングサービス"""

    def __init__(self):
        self.repository = get_firestore_repository()

    async def get_jobs_by_city(self, city_name: str) -> Dict:
        """
        市区町村名から距離内の求人リストを取得する

        Args:
            city_name: 市区町村名

        Returns:
            {
                "city": str,
                "distance_km": int,
                "total_count": int,
                "jobs": List[Dict]
            }

        Raises:
            ValueError: 市区町村が見つからない場合
        """
        # 1. 距離リストを取得
        distance_list = await self.repository.get_distance_list_by_city(city_name)
        if not distance_list:
            raise ValueError(f"市区町村が見つかりません: {city_name}")

        # 2. 求人詳細を並列取得
        job_ids = distance_list.get("job_ids", [])
        job_details = await self._fetch_job_details(job_ids)

        # 3. レスポンス整形
        return {
            "city": city_name,
            "distance_km": distance_list.get("distance_km", 0),
            "total_count": len(job_details),
            "jobs": job_details,
        }

    async def _fetch_job_details(self, job_ids: List[str]) -> List[Dict]:
        """
        求人IDリストから求人詳細を並列取得する

        Args:
            job_ids: 求人IDのリスト

        Returns:
            求人詳細のリスト
        """
        if not job_ids:
            return []

        # 並列取得
        tasks = [
            self.repository.get_job_listing_by_id(job_id) for job_id in job_ids
        ]
        results = await asyncio.gather(*tasks, return_exceptions=True)

        # 取得成功した求人のみフィルタリング
        job_details = []
        for i, result in enumerate(results):
            if isinstance(result, dict):
                job_details.append(self._extract_job_fields(result))
            elif isinstance(result, Exception):
                logger.warning(f"Failed to fetch job {job_ids[i]}: {result}")
            elif result is None:
                logger.debug(f"Job not found: {job_ids[i]}")

        return job_details

    def _extract_job_fields(self, job_data: Dict) -> Dict:
        """
        求人データから必要なフィールドのみ抽出する

        Args:
            job_data: 求人データ（全フィールド）

        Returns:
            必要なフィールドのみの辞書
        """
        return {
            "hospital_id": job_data.get("hospital_id"),
            "clinic_name": job_data.get("clinic_name"),
            "address": job_data.get("address"),
            "nearest_station": job_data.get("nearest_station"),
            "job_type": job_data.get("job_type"),
            "employment_type": job_data.get("employment_type"),
        }

# シングルトンインスタンス
_job_match_service = None

def get_job_match_service() -> JobMatchService:
    """JobMatchServiceのシングルトンを取得"""
    global _job_match_service
    if _job_match_service is None:
        _job_match_service = JobMatchService()
    return _job_match_service
```

### 10.4 ルーター

```python
# app/routers/job_match.py

import logging
from fastapi import APIRouter, Depends, HTTPException

from app.dependencies import verify_api_key
from app.models.job_match import (
    JobDistanceMatchRequest,
    JobDistanceMatchResponse,
    JobDistanceMatchData,
    ErrorResponse,
)
from app.services.job_match_service import (
    get_job_match_service,
    JobMatchService,
)

logger = logging.getLogger(__name__)
router = APIRouter(tags=["job"])

@router.post(
    "/api/job/distance-match",
    response_model=JobDistanceMatchResponse,
    responses={
        400: {"model": ErrorResponse},
        401: {"model": ErrorResponse},
        404: {"model": ErrorResponse},
        500: {"model": ErrorResponse},
    },
)
async def match_jobs_by_distance(
    request: JobDistanceMatchRequest,
    service: JobMatchService = Depends(get_job_match_service),
    authorized: bool = Depends(verify_api_key),
):
    """求人距離マッチングAPI

    市区町村名から指定距離内の求人をフィルタリングして返却する。
    Difyワークフローから呼び出される。

    距離設定:
    - 政令市の区（東京23区、横浜市○○区など）: 15km
    - それ以外の市: 40km
    """
    try:
        # ビジネスロジック実行
        result = await service.get_jobs_by_city(request.city)

        return JobDistanceMatchResponse(
            status="success",
            data=JobDistanceMatchData(**result),
        )

    except ValueError as e:
        # 市区町村が見つからない
        logger.warning(f"City not found: {request.city}")
        raise HTTPException(
            status_code=404,
            detail={
                "status": "error",
                "message": "指定された市区町村の位置情報が見つからない",
                "code": "CITY_NOT_FOUND",
            },
        )

    except Exception as e:
        # その他のエラー
        logger.error(f"Failed to match jobs by distance: {e}", exc_info=True)
        raise HTTPException(
            status_code=500,
            detail={
                "status": "error",
                "message": "求人検索に失敗しました",
                "code": "INTERNAL_ERROR",
            },
        )
```

---

**テンプレートバージョン**: 1.0.0
**最終更新**: 2026-01-03

