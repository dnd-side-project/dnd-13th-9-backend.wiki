- 최신 작성일 : 2025.09.14

``` mermaid
erDiagram
    users {
        bigint id PK
        datetime created_at
        varchar name
        varchar oauth_provider_id UK
        enum role
        datetime updated_at
    }

    checklist_category {
        bigint id PK
        varchar name
        int sort_order
        datetime created_at
        datetime updated_at
    }

    checklist_item {
        bigint id PK
        bigint category_id FK
        varchar question
        varchar description
        int sort_order
        datetime updated_at
        datetime created_at
    }

    user_required_item {
        bigint id PK
        datetime created_at
        datetime updated_at
        bigint item_id FK
        bigint user_id FK
    }

    plan {
        bigint id PK
        bigint user_id FK
        varchar name
        tinyint default_yn
        datetime created_at
        datetime updated_at
    }

    folder {
        bigint id PK
        bigint plan_id FK
        bigint user_id FK
        varchar name
        tinyint default_yn
        datetime created_at
        datetime updated_at
    }

    property {
        bigint id PK
        bigint folder_id FK
        varchar title
        enum feeling
        varchar memo
        varchar reference_url
        varchar address
        double latitude
        double longitude
        enum contract_type
        enum house_type
        int management_fee
        varchar move_in_info
        datetime created_at
        datetime updated_at
        int deposit_big
        int deposit_small
        varchar detail_address
        varchar required_check_memo
        int monthly_fee
    }

    property_image {
        bigint id PK
        bigint property_id FK
        varchar image_url
        int image_order
        datetime created_at
        datetime updated_at
    }

    property_category_memo {
        bigint id PK
        varchar memo
        bigint category_id FK
        bigint property_id FK
        datetime created_at
        datetime updated_at
    }

    property_required_check {
        bigint id PK
        bigint property_id FK
        datetime created_at
        datetime updated_at
        bigint item_id FK
        bigint checklist_id
    }

    place_memo {
        bigint id PK
        datetime created_at
        datetime updated_at
        varchar address
        varchar place_memo_description
        varchar latitude
        varchar longitude
        enum place_tag
        varchar place_memo_title
        bigint folder_id FK
        bigint user_id FK
    }

    place_memo_image {
        bigint id PK
        datetime created_at
        datetime updated_at
        varchar image_url
        bigint place_memo_id FK
    }

    refresh_token {
        bigint refresh_token_id PK
        datetime created_at
        datetime updated_at
        datetime expiry_date
        varchar token UK
        bigint user_id FK
    }

    %% Relationships
    users ||--o{ plan : "has"
    users ||--o{ folder : "has"
    users ||--o{ user_required_item : "has"
    users ||--o{ place_memo : "creates"
    users ||--|| refresh_token : "has"

    plan ||--o{ folder : "contains"

    folder ||--o{ property : "contains"
    folder ||--o{ place_memo : "contains"

    checklist_category ||--o{ checklist_item : "contains"
    checklist_category ||--o{ property_category_memo : "categorizes"

    checklist_item ||--o{ user_required_item : "required_by"
    checklist_item ||--o{ property_required_check : "checked_in"

    property ||--o{ property_image : "has"
    property ||--o{ property_category_memo : "has"
    property ||--o{ property_required_check : "has"

    place_memo ||--o{ place_memo_image : "has"
```