# LOCAL_RUNBOOK

## Banco
```bash
docker compose up -d --build
docker compose ps
```

## Backend
Quando existir backend:
```bash
cd backend
mvn test
mvn spring-boot:run
```

## Frontend
Quando existir web:
```bash
cd web
pnpm install
pnpm lint
pnpm build
pnpm dev
```

## Validação
- PostgreSQL healthy;
- backend porta 8080;
- web porta 3000;
- testes passando.
