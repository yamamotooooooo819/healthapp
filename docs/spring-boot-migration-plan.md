# Spring Boot 移行設計書

> このドキュメントは **新セッションで Spring Boot 実装に着手するための単独完結の入力**です。
> 既存 Next.js + Supabase 実装からのリプレース計画。AI 分析機能は **将来フェーズ** として除外。

---

## 0. 新セッション開始時に Claude へ最初に渡す指示（テンプレ）

```
docs/spring-boot-migration-plan.md を読んで、その手順に従って Spring Boot プロジェクトを
healthapplication/backend-java/ 配下に作成してください。
DB 接続情報（ユーザー名/パスワード/DB 名/ホスト/ポート）は私が伝えるまで実行を待ってください。
スコープは「§3 初期スコープ」記載分のみ。AI 画像分析は実装しないでください。
```

新セッション開始時に **本ドキュメント + `supabase/migrations/001_initial_schema.sql` + 本ファイル §6 のスキーマ対応表** を読めば実装可能な状態にしている。

---

## 1. 着手前に確認が必要な項目（ユーザーから取得）

| 項目 | 例 | 備考 |
|---|---|---|
| DB ホスト | `localhost` | Docker の場合は `db` 等 |
| DB ポート | `5432` | デフォルト |
| DB 名 | `healthapp` | 新規作成想定 |
| DB ユーザー名 | （ユーザー指定） | **チャットには直接書かず** `application-local.yml` か環境変数で渡す |
| DB パスワード | （ユーザー指定） | 同上 |
| PostgreSQL の導入有無 | あり / なし | なしの場合は手順 §10 を参照 |
| JWT 署名鍵 | 任意の 256bit 以上のランダム文字列 | 初回起動時に生成可 |

接続情報は **`backend-java/src/main/resources/application-local.yml`**（.gitignore 対象）または環境変数 `DB_USERNAME` / `DB_PASSWORD` / `JWT_SECRET` で注入する。

---

## 2. 技術スタック

| 区分 | 採用 |
|---|---|
| 言語 | Java 21 (LTS) |
| フレームワーク | Spring Boot 3.5.x |
| ビルド | Maven |
| DB | PostgreSQL 16+ |
| マイグレーション | Flyway |
| ORM | Spring Data JPA (Hibernate) |
| 認証 | Spring Security + JWT (jjwt 0.12.x) |
| バリデーション | Jakarta Validation (Hibernate Validator) |
| パスワードハッシュ | BCrypt (Spring Security 標準) |
| Lombok | 使用（getter/setter 省略） |
| テスト | JUnit 5 / Spring Boot Test / Testcontainers (任意) |

**フロントエンドは初期スコープ外**（REST API のみ）。既存 Next.js フロントは残置し、後でこの API を呼ぶよう改修する選択肢を残す。

---

## 3. 初期スコープ

実装する機能：
1. **ユーザー登録**（email + password）
2. **ログイン**（JWT 発行）
3. **ログアウト**（クライアント側でトークン破棄、サーバーは stateless）
4. **食品検索**（`food_items` テーブル）
5. **食事記録の作成**（`meal_logs` + `meal_entries`）
6. **食事記録の削除**

**除外（将来フェーズ）：**
- AI 画像分析（`ai_analysis_logs` テーブルは作成のみ）
- 体重ログ（`weight_logs` テーブルは作成のみ）
- 食品全文検索（tsvector）— 初期は `ILIKE` で十分
- ダッシュボード集計ビュー — JPQL/集約クエリで都度算出
- プロフィール詳細編集 — 登録時の最小限のみ

---

## 4. プロジェクトレイアウト

```
healthapplication/
├── backend-java/                       # 新規作成
│   ├── pom.xml
│   ├── .gitignore                      # application-local.yml, target/, .idea/
│   ├── README.md
│   └── src/
│       ├── main/
│       │   ├── java/com/healthapp/
│       │   │   ├── HealthAppApplication.java
│       │   │   ├── config/
│       │   │   │   ├── SecurityConfig.java
│       │   │   │   ├── JwtAuthenticationFilter.java
│       │   │   │   └── CorsConfig.java
│       │   │   ├── auth/
│       │   │   │   ├── AuthController.java
│       │   │   │   ├── AuthService.java
│       │   │   │   ├── JwtService.java
│       │   │   │   └── dto/
│       │   │   │       ├── RegisterRequest.java
│       │   │   │       ├── LoginRequest.java
│       │   │   │       └── AuthResponse.java
│       │   │   ├── user/
│       │   │   │   ├── User.java                  # entity
│       │   │   │   ├── UserRepository.java
│       │   │   │   └── Profile.java               # entity
│       │   │   ├── food/
│       │   │   │   ├── FoodItem.java
│       │   │   │   ├── FoodRepository.java
│       │   │   │   ├── FoodController.java
│       │   │   │   ├── FoodService.java
│       │   │   │   └── dto/FoodItemDto.java
│       │   │   ├── meal/
│       │   │   │   ├── MealLog.java
│       │   │   │   ├── MealEntry.java
│       │   │   │   ├── MealLogRepository.java
│       │   │   │   ├── MealEntryRepository.java
│       │   │   │   ├── MealController.java
│       │   │   │   ├── MealService.java
│       │   │   │   ├── NutritionCalculator.java
│       │   │   │   └── dto/
│       │   │   │       ├── CreateMealRequest.java
│       │   │   │       └── MealEntryDto.java
│       │   │   └── common/
│       │   │       ├── GlobalExceptionHandler.java
│       │   │       └── error/ApiError.java
│       │   └── resources/
│       │       ├── application.yml             # 共通
│       │       ├── application-local.yml.sample # サンプル（DB 認証情報のひな型）
│       │       └── db/migration/
│       │           ├── V1__initial_schema.sql  # 既存 001 を Supabase 依存除去して移植
│       │           └── V2__seed_foods.sql      # 既存 003 を移植
│       └── test/java/com/healthapp/...
└── (既存の Next.js コード一式 — 当面は残置)
```

---

## 5. DB 設計（Supabase からの変更点）

Supabase 固有の以下を除去：
- `auth.users` テーブル → **`public.users`** を自前で持つ（`id UUID`, `email TEXT UNIQUE`, `password_hash TEXT`, `created_at TIMESTAMPTZ`）
- `auth.uid()` を使う RLS → **アプリケーション層で `user_id` フィルタを強制**（Spring Security の `Authentication` から取り出す）
- `handle_new_user()` トリガ → **Service 層で `User` と `Profile` を同時 INSERT**

Flyway マイグレーション `V1__initial_schema.sql` の概要：

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;  -- gen_random_uuid()

CREATE TABLE users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email         TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE profiles (
  id            UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  display_name  TEXT,
  -- 既存 profiles テーブルからフィットネス関連列をそのまま移植
  ...
);

-- food_items, meal_logs, meal_entries は既存スキーマをほぼそのまま
-- 違い：created_by/user_id の参照先を auth.users → public.users に変更
-- search_vector / トリガは初期スコープでは省略（後で追加）

-- ai_analysis_logs, weight_logs はテーブルだけ用意（将来用）
```

**RLS は使わない**。代わりにアプリ層で常に `WHERE user_id = :authenticatedUserId` を付けることを徹底（Service 層の責務）。

---

## 6. API エンドポイント対応表

| 既存 Next.js | 新 Spring Boot | メソッド | 認証 |
|---|---|---|---|
| `POST /api/auth/...` (Supabase Auth) | `POST /api/auth/register` | POST | 不要 |
| 同上 | `POST /api/auth/login` | POST | 不要 |
| `POST /api/auth/logout` | （クライアント側でトークン破棄） | — | — |
| `GET /api/foods/search?q=&limit=` | `GET /api/foods/search?q=&limit=` | GET | 必要 |
| `POST /api/meals` | `POST /api/meals` | POST | 必要 |
| `DELETE /api/meals/{id}` | `DELETE /api/meals/{id}` | DELETE | 必要 |

リクエスト/レスポンス JSON のフィールド名は **既存 Next.js 実装に合わせる**（`food_item_id`, `quantity_g`, `meal_type`, `logged_date`, `notes`）。snake_case を Jackson の `@JsonProperty` または `spring.jackson.property-naming-strategy=SNAKE_CASE` で対応。

### 6.1 各エンドポイント仕様

**`POST /api/auth/register`**
- Request: `{ "email": "...", "password": "..." }`（password 8 文字以上）
- Response 201: `{ "token": "...", "user": { "id": "...", "email": "..." } }`
- Response 409: email 重複

**`POST /api/auth/login`**
- Request: `{ "email": "...", "password": "..." }`
- Response 200: `{ "token": "...", "user": { "id": "...", "email": "..." } }`
- Response 401: 認証失敗

**`GET /api/foods/search?q=keyword&limit=20`**
- `q` 2 文字未満は空配列を返す（既存仕様）
- `limit` デフォルト 20、上限 100
- Response 200: `{ "foods": [ { "id": "...", "name": "...", "calories_per_100g": ..., ... } ] }`
- 検索ロジック：`name`, `name_en`, `brand`, `category` に対して `ILIKE %q%` の OR

**`POST /api/meals`**
- Request:
  ```json
  {
    "food_item_id": "uuid",
    "quantity_g": 150,
    "meal_type": "breakfast",
    "logged_date": "2026-05-11",
    "notes": null
  }
  ```
- バリデーション（既存と同じ）：
  - `food_item_id` 必須・UUID
  - `quantity_g` 0 < x ≤ 5000
  - `meal_type` ∈ {breakfast, lunch, dinner, snack}
  - `logged_date` 省略時はサーバーのローカル今日（既定 Asia/Tokyo）
- 動作：
  1. `food_items` から栄養素取得
  2. `meal_logs` に upsert（unique key: `user_id + logged_date + meal_type`）
  3. `quantity_g / 100 * per_100g` で栄養計算
  4. `meal_entries` に INSERT
- Response 201: `{ "entry": { ... } }`

**`DELETE /api/meals/{id}`**
- 認証ユーザーが所有する entry のみ削除可
- Response 200: `{ "ok": true }`
- Response 404: 該当なし or 他人の entry

---

## 7. 認証フロー

1. `register` / `login` で JWT を発行（HS256, exp 24h, claims: `sub=userId`, `email`）
2. クライアントは `Authorization: Bearer <token>` で全保護エンドポイントを呼ぶ
3. `JwtAuthenticationFilter` がトークンを検証し、`SecurityContextHolder` に `Authentication` をセット（principal は `userId` の文字列）
4. Controller では `@AuthenticationPrincipal String userId` で取り出して Service に渡す
5. Service 層は **必ず** `userId` をクエリ条件に含める

エンドポイントごとの保護方針は `SecurityConfig` で：
```
.requestMatchers("/api/auth/**").permitAll()
.requestMatchers("/api/**").authenticated()
.anyRequest().denyAll()
```

CSRF は stateless API なので無効。CORS は `http://localhost:3000`（既存 Next.js dev）を許可。

---

## 8. pom.xml の依存（要点）

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>3.5.x</version>
</parent>
<properties>
  <java.version>21</java.version>
</properties>
<dependencies>
  spring-boot-starter-web
  spring-boot-starter-data-jpa
  spring-boot-starter-security
  spring-boot-starter-validation
  org.postgresql:postgresql
  org.flywaydb:flyway-core
  org.flywaydb:flyway-database-postgresql
  io.jsonwebtoken:jjwt-api:0.12.x  (+ jjwt-impl, jjwt-jackson)
  org.projectlombok:lombok (optional)
  spring-boot-starter-test (test)
</dependencies>
```

---

## 9. application.yml 構成

`application.yml`（共通・コミット可）：
```yaml
spring:
  profiles:
    active: local
  jpa:
    hibernate:
      ddl-auto: validate
    open-in-view: false
    properties:
      hibernate.jdbc.time_zone: Asia/Tokyo
  flyway:
    enabled: true
    locations: classpath:db/migration
  jackson:
    property-naming-strategy: SNAKE_CASE
app:
  jwt:
    issuer: healthapp
    expiration-hours: 24
server:
  port: 8080
```

`application-local.yml`（**.gitignore**・ユーザーが手で作成）：
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/healthapp
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
app:
  jwt:
    secret: ${JWT_SECRET}
```

`application-local.yml.sample` をコミットしてひな型を提示。

---

## 10. PostgreSQL ローカル準備（未導入の場合）

Windows ローカル：
1. `winget install PostgreSQL.PostgreSQL.16` または公式インストーラ
2. インストール後 `psql -U postgres` で接続確認
3. アプリ用 DB / ユーザー作成：
   ```sql
   CREATE USER healthapp WITH PASSWORD '<任意>';
   CREATE DATABASE healthapp OWNER healthapp;
   GRANT ALL PRIVILEGES ON DATABASE healthapp TO healthapp;
   ```

Docker で立てる場合：
```bash
docker run -d --name healthapp-db -p 5432:5432 \
  -e POSTGRES_DB=healthapp \
  -e POSTGRES_USER=healthapp \
  -e POSTGRES_PASSWORD=<任意> \
  postgres:16
```

---

## 11. 実装順序（新セッションでの推奨手順）

1. `backend-java/` ディレクトリ作成 + Maven プロジェクト雛形（`pom.xml`, `HealthAppApplication.java`）
2. `.gitignore` と `application.yml` / `application-local.yml.sample`
3. Flyway `V1__initial_schema.sql` 作成（§5 の通り、Supabase 依存除去）
4. JPA エンティティ（User, Profile, FoodItem, MealLog, MealEntry）
5. Repository インターフェース
6. Security 設定 + JWT フィルタ + JwtService
7. AuthController / AuthService（register, login）
8. FoodController / FoodService（search）
9. MealController / MealService + NutritionCalculator
10. GlobalExceptionHandler
11. 動作確認用 curl コマンドを README に記載
12. （任意）Testcontainers で integration test 1 本だけ

各ステップで動作確認しながら積み上げる。最初から完成形を一発で書こうとしない。

---

## 12. 移行で「やらないこと」リスト（重要）

混乱回避のため明示：
- Supabase Storage 連携（AI 画像保存）の移植 → 不要
- Supabase Realtime → 不要
- Supabase Edge Functions → 不要
- RLS ポリシー → アプリ層チェックに置換
- `daily_nutrition_totals` / `daily_summary` VIEW → 初期は SQL 集約クエリで都度
- 食品全文検索（tsvector + GIN）→ 初期は ILIKE
- Next.js フロントエンドの書き換え → 別タスク

---

## 13. 完了の定義（初期マイルストーン）

- [ ] `mvn spring-boot:run` で起動
- [ ] `POST /api/auth/register` → 201
- [ ] `POST /api/auth/login` → JWT 取得
- [ ] `GET /api/foods/search?q=鶏` → 結果あり（seed データ前提）
- [ ] `POST /api/meals` → 201
- [ ] `DELETE /api/meals/{id}` → 200
- [ ] 他ユーザーの meal entry を消そうとして 404
- [ ] 未認証で `/api/foods/search` を叩いて 401

---

## 14. 将来フェーズ（AI 等）

別ドキュメント化予定。本ドキュメントでは触れない方針。
ただし `ai_analysis_logs` テーブルだけは V1 マイグレーションで作っておく（後追い ALTER を避けるため）。
