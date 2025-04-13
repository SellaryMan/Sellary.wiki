# ERD
```mermaid
erDiagram
    ingredient ||--o{ ingredient_shipped_product : "is used in"
    shipped_product ||--o{ ingredient_shipped_product : "consists of"

    shipped_product ||--o{ selling_product_shipped_product : "is used in"
    selling_product ||--o{ selling_product_shipped_product : "consists of"


    ingredient {
        long id PK
        string name
        long quantity
    }

    ingredient_shipped_product {
        long id PK
        long ingredient_id FK
        long shipped_product_id FK
    }

    shipped_product {
        long id PK
        string name
        long quantity
    }

    selling_product_shipped_product {
        long id PK
        long shipped_product_id FK
        long selling_product_id FK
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


