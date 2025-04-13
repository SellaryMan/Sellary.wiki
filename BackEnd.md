# ERD
```mermaid
erDiagram
   foo
```




# 패키지 구조 

// TODO: 임시용, 확정 후 수정 필요
```mermaid
classDiagram
    namespace com.example.app {
        class Application
        namespace controller {
            class UserController
            class ProductController
        }
        namespace service {
            class UserService
            class ProductService
        }
        namespace repository {
            class UserRepository
            class ProductRepository
        }
        namespace model {
            class User
            class Product
        }
        
        Application --> UserController
        Application --> ProductController
        UserController --> UserService
        ProductController --> ProductService
        UserService --> UserRepository
        ProductService --> ProductRepository
        UserRepository --> User
        ProductRepository --> Product
    }

```