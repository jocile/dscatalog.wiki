
```mermaid
erDiagram
    USER ||--|{ ROLE : contains
    PRODUCT O|--|{ CATEGORY : contains
    USER {
      Long id PK
      String firstName
      String lastName
      String email
      String password
    }
    ROLE {
      String autority
      Long id PK
    }
    PRODUCT {
      Long id PK
      String name
      String description
      Double price
      String imgUrl
    }
    CATEGORY {
        Long id PK
        String name
    }
```

| Value (left) | Value (right) | Meaning                       |
| :----------: | :-----------: | ----------------------------- |
|     \|o      |      o\|      | Zero or one                   |
|     \|\|     |     \|\|      | Exactly one                   |
|      }o      |      o{       | Zero or more (no upper limit) |
|     }\|      |      \|{      | One or more (no upper limit)  |
