# ERD
```mermaid
erDiagram
    suppplier ||--o{ supplier_shipped_product : "is supply"
    shipped_product ||--o{ supplier_shipped_product : "is supplied by"

    company ||--o{ company_shipped_product: "is use"
    shipped_product ||--o{ company_shipped_product: "is used in"

    shipped_product ||--o{ shipped_product_exp : "is used in"
    shipped_product ||--o{ shipped_product_cost : "is used in"
    shipped_product ||--o{ shipped_product_tag : "is used in"
    shipped_product ||--o{ selling_shipped_product : "is used in"

    selling_product ||--o{ selling_shipped_product : "consists of"

    suppplier {
        long id PK "not null"
        string name "not null"
    }

    supplier_shipped_product {
        long id PK
        long supplier_id FK
        long shipped_product_id FK
    }

    company {
        long id PK "not null"
        string name "not null"
    }

    company_shipped_product {
        long id PK
        long company_id FK
        long shipped_product_id FK
    }

    shipped_product_exp {
        long id PK "not null"
        long shipped_product_id FK "not null"
        TimeStamp exp_date "nullable"
        long quantity "not null"
        TimeStamp manufacture_date "nullable"
        long low_stock_threshold_day "nullable"
        long no_shipping_threshold_day "nullable"
    }

    shipped_product_cost {
        long id PK "not null"
        long shipped_product_id FK "not null"
        double unit_purchase_price "nullable"
        double box_purchase_price "nullable"
        double pallet_purchase_price "nullable"
      
        double unit_selling_price "nullable"
        double box_selling_price "nullable"
        double pallet_selling_price "nullable"
    }

    shipped_product_tag {
        long id PK "not null"
        long shipped_product_id FK "not null"
        string tag "not null"
    }

    shipped_product {
        long id PK "not null"
        string name "not null"
        String type "not null"
        String code "not null"
        String barcode "nullable"
        String[] keyword "nullable"
     }

    selling_shipped_product {
        long id PK
        long shipped_product_id FK
        long selling_product_id FK
        integer shipped_product_quantity
    }

    selling_product {
        long id PK
        string name
        long quantity
    }
```

# 패키지 구조
```mermaid
flowchart TB
    %% 외부 액터
    UI([Web Client])
    EVENT([Event System])
    DB[(Database)]
    EXT([External Service])
    
    %% 포트
    subgraph Ports["Ports"]
        direction TB
        subgraph InboundPorts["Inbound Ports (Primary)"]
            direction LR
            CREATE["CreateProductUseCase"]
            GET["GetProductQuery"]
            UPDATE["UpdateProductUseCase"]
            DELETE["DeleteProductUseCase"]
        end
        
        subgraph OutboundPorts["Outbound Ports (Secondary)"]
            direction LR
            LOAD["LoadProductPort"]
            SAVE["SaveProductPort"]
            DEL["DeleteProductPort"]
        end
    end
    
    %% 어댑터
    subgraph InboundAdapters["Inbound Adapters"]
        CONTROLLER["ProductController"]
        LISTENER["ProductEventListener"]
    end
    
    subgraph OutboundAdapters["Outbound Adapters"]
        PERSIST["ProductPersistenceAdapter"]
        EXTERNAL["ExternalServiceAdapter"]
    end
    
    %% 도메인
    subgraph Domain["Domain"]
        PRODUCT["Product\n(Entity)"]
        PRODUCT_ID["ProductId\n(Value Object)"]
        PRICE["Price\n(Value Object)"]
        CATEGORY["Category\n(Value Object)"]
        SERVICE["ProductService\n(Domain Service)"]
    end
    
    %% 관계
    UI --> CONTROLLER
    CONTROLLER --> InboundPorts
    EVENT --> LISTENER
    LISTENER --> InboundPorts
    
    InboundPorts --> SERVICE
    SERVICE --> Domain
    SERVICE --> OutboundPorts
    
    OutboundPorts --> OutboundAdapters
    PERSIST --> DB
    EXTERNAL --> EXT
    
    %% 스타일
    classDef domain fill:#bbf,stroke:#333,stroke-width:2px;
    classDef inPort fill:#bfb,stroke:#333,stroke-width:2px;
    classDef outPort fill:#fbf,stroke:#333,stroke-width:2px;
    classDef inAdapter fill:#fbb,stroke:#333,stroke-width:2px;
    classDef outAdapter fill:#bff,stroke:#333,stroke-width:2px;
    classDef external fill:#ddd,stroke:#333,stroke-width:1px,stroke-dasharray: 5 5;
    
    class Domain,PRODUCT,PRODUCT_ID,PRICE,CATEGORY,SERVICE domain;
    class InboundPorts,CREATE,GET,UPDATE,DELETE inPort;
    class OutboundPorts,LOAD,SAVE,DEL outPort;
    class InboundAdapters,CONTROLLER,LISTENER inAdapter;
    class OutboundAdapters,PERSIST,EXTERNAL outAdapter;
    class UI,EVENT,DB,EXT external;
```

# Java Code 컨벤션

## 예외 케이스

| Exception | Usage Case | Example |
|-----------|------------|---------|
| EntityNotFound | DB에 해당 엔티티가 없는 경우 | 사용자 ID로 조회했으나 해당 사용자가 존재하지 않음 |
| IllegalArgument | 잘못된 입력 (id/code 중복, null 검사 실패 등) | 필수 파라미터가 null로 전달됨 |
| EmptyResultDataAccessException | DB 업데이트 시, 변경된 값이 없는 경우 | 이미 삭제된 레코드를 업데이트하려고 시도 |

