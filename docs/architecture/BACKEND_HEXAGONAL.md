# Backend — Arquitetura Hexagonal

Estrutura por módulo:

```text
modules/<modulo>/
├── domain/model
├── domain/service
├── application/command
├── application/result
├── application/port/in
├── application/port/out
├── application/usecase
├── adapter/in/web/controller
├── adapter/in/web/request
├── adapter/in/web/response
├── adapter/in/web/mapper
├── adapter/out/persistence/entity
├── adapter/out/persistence/repository
├── adapter/out/persistence/adapter
└── adapter/out/persistence/mapper
```

Regra: entidades de persistência nunca são expostas no controller.
