
## 사용자 테이블 (User)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 사용자식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 권한 | role | ENUM | ADMIN(관리자), USER(사용자) | Y | USER |  |  |  |
| 제공기업명 | provider | VARCHAR(30) |  | Y |  |  |  |  |
| 제공기업번호 | provider_id | VARCHAR(50) |  | Y |  |  |  |  |
| 카테부 닉네임 | nickname_kakao | VARCHAR(20) |  |  |  |  |  |  |
| 익명 닉네임 | nickname_community | VARCHAR(20) |  | Y |  |  |  |  |
| 포인트 | point | INT |  | Y | 0 |  |  | UNSIGNED |
| 프로필 사진 | image_path | VARCHAR(255) |  | Y | /basic.png |  |  |  |
| 활성상태 | is_active | BOOLEAN |  | Y | true |  |  |  |
| 생성일자 | created_at | TIMESTAMP |  | Y |  |  |  |  |
| 수정일자 | updated_at | TIMESTAMP |  | Y | created_at |  |  |  |

### 내용

| 항목 | 설명 |
| --- | --- |
| id | 사용자를 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(`PK`)입니다. |
| role | 사용자의 권한을 나타냅니다. `ADMIN` 또는 `USER` 의 두 가지 값만 가질 수 있는 `ENUM` 타입입니다. 기본값은 `USER` 입니다. |
| provider | 어떤 플랫폼(OAuth 제공자)으로 로그인했는지를 나타냅니다(EX. kakao , google 등). 일반적으로 12자 ~ 20자 이내로 구성되어 최대 30자로 지정합니다. |
| provider_id | 해당 OAuth 제공자에서의 사용자 고유 ID입니다. 중복 없이 유일해야 하며, 일반적으로 20자 ~ 30자 이내로 구성되어 최대 50자로 지정합니다. |
| provider + provider_id | 조회 시 복합키로 사용되고 `UNIQUE` 해야한다. |
| nickname_kakao | 카카오 인증 후 사용하는 카테부 이름입니다. 로그인 후 첫 사용자 인증 이후 설정 가능하며 최대 20자까지 입력됩니다. |
| nickname_community | 커뮤니티 활동 시 사용하는 익명 닉네임입니다. 회원가입 시 랜덤으로 기본값이 제공되며 변경 가능합니다. 최대 20자까지 입력됩니다. |
| point | 사용자의 포인트입니다. 기본값은 0이며, 음수는 허용되지 않습니다. |
| image_path | 사용자 프로필 이미지 경로입니다. 기본값은 `"/basic.png"` 입니다. |
| is_active | 사용자의 활성 상태를 나타냅니다. 탈퇴 시 30일 유예기간이 제공되며 기본값은 `true`입니다. |
| created_at | 사용자 가입 시각입니다. `TIMESTAMP` 타입입니다. |
| updated_at | 마지막 수정 시각입니다. 기본값은 `created_at`과 같으며, 이후 수정 시 갱신됩니다. |

---

## OAuth 토큰 테이블 (OAuthToken)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OAuth식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 사용자식별자 | user_id | BIGINT |  | Y |  |  | Y | ON DELETE CASCADE |
| 제공기업명 | provider | VARCHAR(30) |  | Y |  |  |  |  |
| 접근 토큰 | access_token | TEXT |  | Y |  |  |  |  |
| 리프레쉬 토큰 | refresh_token | TEXT |  | Y |  |  |  |  |
| 생성일자 | created_at | TIMESTAMP |  | Y |  |  |  |  |
| 수정일자 | updated_at | TIMESTAMP |  | Y | created_at |  |  |  |

### 내용

| 항목 | 설명 |
| --- | --- |
| id | 각 토큰의 고유 식별자입니다. `BIGINT` 타입, 자동 증가, 기본 키(`PK`)입니다. |
| user_id | 어떤 사용자에게 발급된 토큰인지 나타내는 외래 키(`FK`)입니다. `user.id`를 참조하며 `ON DELETE CASCADE`가 적용됩니다. |
| provider | OAuth 제공자 이름입니다. 예: kakao. 최대 30자로 지정합니다 |
| access_token | API 요청 시 사용하는 접근 토큰입니다. |
| refresh_token | `access_token`이 만료되었을 때 새로 발급받기 위한 토큰입니다. |
| created_at | 토큰 생성 시각입니다. |
| updated_at | 토큰 수정 시각입니다. 생성 시 `created_at`과 같으며 이후 수정되면 갱신됩니다. |
| ~~expires_at~~ | ~~접근 토큰이 만료되는 시간입니다. 이 값을 기준으로 재발급 필요 여부를 판단합니다.~~ |

---

## 주문 테이블 (Order)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 주문 식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 사용자 식별자 | user_id | BIGINT |  | Y |  |  | Y | SET NULL(Soft delete) |
| 제품 식별자 | product_id | BIGINT |  | Y |  |  | Y | SET NULL(Soft delete) |
| 제품 가격 | price | INT |  | Y |  |  |  | UNSIGNED |
| 구매 수량 | count | INT |  | Y |  |  |  | UNSIGNED |
| 주문일시 | ordered_at | TIMESTAMP |  | Y |  |  |  |  |

### 내용

| 컬럼명 | 내용 |
| --- | --- |
| id | 주문 정보를 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(`PK`)입니다. |
| user_id | 주문한 사용자 ID입니다. 외래 키(`FK`)로 `user.id`를 참조하며, 사용자 삭제 시 `SET NULL`로 설정됩니다. |
| product_id | 주문된 상품의 ID입니다. 외래 키(`FK`)로 `product.id`를 참조하며, 상품 삭제 시 `SET NULL`로 설정됩니다. |
| price | 주문 당시의 상품 가격입니다. |
| count | 주문 수량입니다. 음수는 허용되지 않습니다. |
| ordered_at | 주문한 시간입니다. `TIMESTAMP` 타입입니다. |

## 서비스 상품 테이블 (ServiceProduct)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 상품 식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 상품 분류 | tag | ENUM | MOUSE(마우스)<br>NOTEBOOK(노트북) 등 | Y |  |  |  |  |
| 상품명 | name | VARCHAR(30) |  | Y |  |  |  |  |
| 상품 설명 | description | TEXT |  | Y |  |  |  |  |
| 상품 가격 | point | INT |  | Y |  |  |  | UNSIGNED |
| 수량 | count | INT |  | Y |  |  |  | UNSIGNED |
| 특가상태 | is_discounted | BOOLEAN |  | Y | False |  |  |  |
| 상품이미지 | image_path | VARCHAR(255) |  | Y |  |  |  |  |

### 내용

| 항목 | 내용 |
| --- | --- |
| id | 서비스 상품을 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(`PK`)입니다. |
| tag | 상품 분류입니다. `ENUM` 타입으로 `MOUSE`, `NOTEBOOK` 등의 값이 있습니다. |
| name | 상품명입니다. 최대 30자까지 입력 가능합니다. |
| description | 상품에 대한 상세 설명입니다. |
| point | 상품 가격입니다. 포인트 단위이며 음수는 허용되지 않습니다. |
| count | 현재 판매 가능한 수량입니다. |
| is_discounted | 상품이 현재 특가 상태인지 여부를 나타냅니다. 기본값은 `false`입니다. |
| image_path | 상품 이미지 경로입니다. |

---

## 서비스 특가 상품 테이블 (ServiceDiscountProduct)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 서비스 특가 상품 식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 서비스 상품 식별자 | service_product_id | BIGINT |  | Y |  |  | Y | ON DELETE CASCADE |
| 특가 종류 | type | ENUM | BASIC<br>SPECIAL | Y | BASIC |  |  | 일반 특가일 경우<br>: BASIC<br>깜짝 특가일 경우<br>: SPECIAL |
| 할인가 | price | INT |  | Y |  |  |  | UNSIGNED |
| 할인율 | rate | DECIMAL |  | Y |  |  |  |  |
| 특가 수량 | count | INT |  | Y |  |  |  |  |
| 시작기간 | started_at | TIMESTAMP |  | Y |  |  |  |  |
| 만료기간 | expires_at | TIMESTAMP |  | Y |  |  |  |  |

### 내용

| 항목 | 내용 |
| --- | --- |
| id | 서비스 특가 상품을 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(`PK`)입니다. |
| service_product_id | 어떤 상품이 특가 대상인지 나타내는 외래 키(`FK`)입니다. `service_product.id` 참조, `ON DELETE CASCADE`. |
| type | 특가 종류입니다. `ENUM`으로 특가 정책에 따라 데이터가 저장됩니다. |
| price | 할인 적용된 가격입니다. `상품 가격 - 상품 가격 x 할인율`의 값으로 저장됩니다. |
| rate | 할인율입니다. `DECIMAL(2,1)` 형식이며 `0.1~1.0` 범위를 갖습니다. |
| count | 특가로 제공되는 수량입니다. |
| started_at | 특가 시작 시각입니다. |
| expires_at | 특가 종료 시각입니다. |

---

## 게시판 테이블 (Post)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 게시글 식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 사용자 식별자 | user_id | BIGINT |  | Y |  |  | Y | ON DELETE CASCADE |
| 분류 | type | ENUM | FREE(자유)<br>DESKSETUP(데스크셋업) | Y |  |  |  |  |
| 제목 | title | VARCHAR(26) |  | Y |  |  |  |  |
| 본문 | content | TEXT |  | Y |  |  |  |  |
| 댓글수 | comment_count | INT |  | Y | 0 |  |  | UNSIGNED |
| 좋아요수 | like_count | INT |  | Y | 0 |  |  | UNSIGNED |
| 조회수 | view_count | INT |  | Y | 0 |  |  | UNSIGNED |
| 작성시간 | created_at | TIMESTAMP |  | Y |  |  |  |  |
| 수정시간 | updated_at | TIMESTAMP |  | Y | created_at |  |  |  |

### 내용

| 항목 | 내용 |
| --- | --- |
| id | 서비스 특가 상품을 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(`PK`)입니다. |
| user_id | 어떤 사용자가 게시글을 작성했는지 연결하는 외래 키(`FK`)입니다. `user.id`를 참조하며, 사용자 정보가 삭제될 경우 `ON DELETE CASCADE`로 설정합니다. |
| type | 게시글 종류를 나타냅니다. 타입은 `ENUM` 으로 설정하고 `DOMAIN` 으로 `“FREE(자유)”`, `“RECOMMEND(추천)”` 중 하나로 지정됩니다. 해당 데이터는 사용자가 지정할 수 없으며 게시글 생성 시 자동으로 반영됩니다. |
| title | 게시글 제목을 나타냅니다. 최대 길이를 26자로 지정합니다. |
| content | 게시글 내용을 나타냅니다. 타입은 `TEXT`로 지정합니다. |
| comment_count | 게시글 댓글수를 나타냅니다. 기본값은 0으로 지정합니다. |
| like_count | 게시글 좋아요수를 나타냅니다. 기본값은 0으로 지정합니다. |
| view_count | 게시글 조회수를 나타냅니다. 기본값은 0으로 지정합니다. |
| created_at | 게시글 작성일자를 나타냅니다. 서버 시간을 반영하기 위해 `TIMESTAMP` 타입을 사용합니다. |
| updated_at | 게시글 수정일자를 나타냅니다. 기본값은 `created_at`으로 지정하고 자동 수정 일자 반영을 위해 `TIMESTAMP` 타입을 사용합니다. |

### 이미지 테이블 (Image)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 이미지 식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 사용자 식별자 | user_id | BIGINT |  | Y |  |  | Y | image_type이 AI일 경우 <br>- SET NULL(Soft delete) <br>image_type이 ORIGINAL 또는 FREE일 경우<br>- ON DELETE CASCADE |
| 게시글 식별자 | post_id | BIGINT |  |  |  |  | Y | image_type이 AI일 경우 <br>- SET NULL(Soft delete) <br>image_type이 ORIGINAL 또는 FREE일 경우<br>- ON DELETE CASCADE |
| 이미지 종류 | type | ENUM | ORIGINAL(원본)<br>AI(AI가 생성한 이미지)<br>FREE(자유 게시판 이미지) | Y |  |  |  |  |
| 게시글 종류 | post_type | ENUM | DESKSETUP(데스크셋업)<br>FREE(자유)<br>NONE(해당없음) | Y |  |  |  |  |
| 이미지 경로 | image_path | VARCHAR(255) |  | Y |  |  |  |  |
| 이미지 생성일자 | created_at | TIMESTAMP |  |  | NULL |  |  |  |

### 내용

| 항목 | 내용 |
| --- | --- |
| id | 이미지를 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(`PK`)입니다. |
| user_id | 이미지 소유 사용자 ID입니다. `user.id`를 참조하며 `image_type`에 따라 삭제 정책이 다릅니다. |
| post_id | 이미지가 포함된 게시글 ID입니다. `post.id`를 참조하며 `image_type`에 따라 삭제 정책이 다릅니다. |
| type | 이미지의 유형입니다. `ORIGINAL`, `AI`, `FREE` 값을 가지는 `ENUM`입니다. |
| post_type | 이미지가 포함된 게시글 유형입니다. `DESKSETUP`, `FREE`, `NONE` 중 하나입니다. |
| image_path | 이미지 저장 경로입니다. |
| created_at | 이미지 생성 시간입니다. AI 이미지의 경우에만 입력됩니다. |

---

### 게시글 좋아요 테이블 (Like)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 좋아요 식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 사용자 식별자 | user_id | BIGINT |  | Y |  |  | Y | ON DELETE CASCADE |
| 게시글 식별자 | post_id | BIGINT |  | Y |  |  | Y | ON DELETE CASCADE |
| 활성상태 | is_active | BOOLEAN |  | Y | True |  |  |  |
| 작성시간 | created_at | TIMESTAMP |  | Y |  |  |  |  |

| 항목 | 내용 |
| --- | --- |
| id | 게시글을 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(`PK`)입니다. |
| user_id | 좋아요를 누른 사용자 ID입니다. `user.id` 참조, `ON DELETE CASCADE`입니다. |
| post_id | 좋아요가 달린 게시글 ID입니다. `post.id` 참조, `ON DELETE CASCADE`입니다. |
| is_active | 좋아요 상태입니다. `True` 또는 `False`로 토글되며 재사용됩니다. |
| created_at | 좋아요가 생성된 시각입니다. |

---

### 게시글 댓글 테이블 (Comment)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 댓글 식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 사용자 식별자 | user_id | BIGINT |  | Y |  |  | Y | ON DELETE CASCADE |
| 게시글 식별자 | post_id | BIGINT |  | Y |  |  | Y | ON DELETE CASCADE |
| 본문 | content | TEXT |  | Y |  |  |  |  |
| 작성시간 | created_at | TIMESTAMP |  | Y |  |  |  |  |
| 수정시간 | updated_at | TIMESTAMP |  | Y | created_at |  |  |  |

### 내용

| 항목 | 내용 |
| --- | --- |
| id | 댓글을 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(`PK`)입니다. |
| user_id | 댓글 작성자 ID입니다. `user.id` 참조, `ON DELETE CASCADE`입니다. |
| post_id | 댓글이 작성된 게시글 ID입니다. `post.id` 참조, `ON DELETE CASCADE`입니다. |
| content | 댓글 본문입니다. |
| created_at | 댓글 작성 시각입니다. |
| updated_at | 댓글 수정 시각입니다. 생성 시 `created_at`과 동일하며 수정 시 자동 갱신됩니다. |

---

### 게시글 스크랩 테이블 (Bookmark)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 스크랩 식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 사용자 식별자 | user_id | BIGINT |  | Y |  |  | Y | ON DELETE CASCADE |
| 게시글 식별자 | post_id | BIGINT |  |  | NULL |  | Y | ON DELETE CASCADE |
| 상품 식별자 | service_product_id | BIGINT |  |  | NULL |  | Y | ON DELETE CASCADE | 
| 스크랩 종류 | type | ENUM | POST<br>PRODUCT | Y |  |  |  |  |
| 활성상태 | is_active | BOOLEAN |  | Y | True |  |  |  |
| 작성시간 | created_at | TIMESTAMP |  | Y |  |  |  |  |

| 항목 | 내용 |
| --- | --- |
| id | 게시글을 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(`PK`)입니다. |
| user_id | 스크랩을 한 사용자 ID입니다. `user.id` 참조, `ON DELETE CASCADE`입니다. |
| post_id | 스크랩된 게시글 ID입니다. `post.id` 참조, `ON DELETE CASCADE`입니다. |
| service_product_id | 스크랩된 서비스 상품입니다. service_product.id 참조, ON DELETE CASCADE입니다. |
| type | 스크랩의 유형입니다. POST, PRODUCT 값을 가지는 ENUM입니다. |
| is_active | 스크랩 상태입니다. `True` 또는 `False`로 토글되며 재사용됩니다. |
| created_at | 스크랩이 생성된 시각입니다. |

---

### 추천 상품 메인 카테고리 테이블 (ProductMainCategory)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 메인 카테고리 식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 카테고리명 | name | VARCHAR(30) |  | Y |  |  |  |  |

### 내용

| 항목 | 내용 |
| --- | --- |
| id | 추천 상품 메인 카테고리를 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(`PK`)입니다. |
| name | 추천 데스크 셋업 상품의 대분류 카테고리명입니다. |

---

### 추천 상품 서브 카테고리 테이블 (ProductSubCategory)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 서브 카테고리 식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 메인 카테고리 식별자 | main_category_id | BIGINT |  | Y |  |  | Y | SET NULL(Soft delete) |
| 카테고리명 | name | VARCHAR(30) |  | Y |  |  |  |  |

### 내용

| 항목 | 내용 |
| --- | --- |
| id | 추천 상품 서브 카테고리를 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(`PK`)입니다. |
| main_category_id | 상위 메인 카테고리 ID입니다. `ProductMainCategory.id`를 참조하며, `SET NULL`입니다. |
| name | 추천 데스크 셋업 상품의 소분류 카테고리명입니다. |

---

### 추천 데스크 셋업 상품

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 제품 식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 서브 카테고리 식별자 | sub_category_id | BIGINT |  | Y |  |  | Y | SET NULL(Soft delete) |
| 생성 이미지 식별자 | ai_image_id | BIGINT |  | Y |  |  | Y | SET NULL(Soft delete) |
| 상품명 | name | VARCHAR(50) |  | Y |  |  |  |  |
| 상품 가격 | price | INT |  | Y |  |  |  |  |
| 판매처 | product_place | VARCHAR(30) |  | Y |  |  |  |  |
| 구매링크 | product_url | VARCHAR(255) |  | Y |  |  |  |  |
| 상품 이미지 | product_image_url | VARCHAR(255) |  | Y |  |  |  |  |

### 내용

| 항목 | 내용 |
| --- | --- |
| id | 추천 데스크 셋업 상품을 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(`PK`)입니다. |
| sub_category_id | 서브 카테고리 ID입니다. `ProductSubCategory.id`를 참조하며 `SET NULL`입니다. |
| ai_image_id | 관련된 AI 이미지 ID입니다. `Image.id`를 참조하며 `SET NULL`입니다. |
| name | 추천 데스크 셋업 상품의 상품명입니다. |
| price | 추천 데스크 셋업 상품의 가격입니다. |
| purchase_place | 추천 데스크 셋업 상품의 판매처입니다.(Ex. 네이버, 쿠팡 등) |
| purchase_url | 추천 데스크 셋업 상품의 판매 사이트입니다. |
| image_url | 추천 데스크 셋업 상품의 이미지 경로입니다. |

---

### 알림 테이블 (Notification)

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 알림 식별자 | id | BIGINT |  | Y |  | Y |  | AUTO_INCREMENT |
| 수신 사용자 식별자 | receiver_user_id | BIGINT |  | Y |  |  | Y | ON DELETE CASCADE |
| 송신 사용자 식별자 | sender_user_id | BIGINT |  | Y |  |  | Y | ON DELETE CASCADE |
| 게시글 식별자 | post_id | BIGINT |  | Y |  |  | Y | ON DELETE CASCADE |
| 댓글 식별자 | comment_id | BIGINT |  |  | NULL |  | Y | ON DELETE CASCADE |
| 알림 유형 | type | ENUM | COMMENT(댓글)<br>RECOMMENT(대댓글)<br>LIKE(좋아요)<br>SCRAP(스크랩) | Y |  |  |  |  |
| 확인 상태 | is_read | BOOLEAN |  | Y | False |  |  |  |
| 생성일시 | created_at | TIMESTAMP |  | Y |  |  |  |  |

| 항목 | 내용 |
| --- | --- |
| id | 알림을 식별하는 고유 번호입니다. `BIGINT` 타입으로 자동 증가하며 기본 키(PK)입니다. |
| receiver_user_id | 알림을 받는 사용자 ID입니다. `user.id` 참조, `ON DELETE CASCADE`입니다. |
| sender_user_id | 알림을 발생시킨 사용자 ID입니다. `user.id` 참조, `ON DELETE CASCADE`입니다. |
| post_id | 알림이 발생한 게시글 ID입니다. `post.id` 참조, `ON DELETE CASCADE`입니다. |
| comment_id | 알림이 발생한 댓글 ID입니다. `comment.id` 참조, `ON DELETE CASCADE`입니다. (nullable) |
| type | 알림 유형입니다. `ENUM` 타입으로 `COMMENT`, `RECOMMENT`, `LIKE`, `SCRAP` 중 하나입니다. |
| is_read | 알림 읽음 여부입니다. 기본값은 `false`입니다. |
| created_at | 알림 생성 시각입니다. |

---
