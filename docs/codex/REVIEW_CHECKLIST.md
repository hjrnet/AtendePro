# REVIEW_CHECKLIST

## Arquitetura backend
- [ ] Controller não expõe entidade JPA.
- [ ] Controller não acessa repository.
- [ ] Request/Response DTO usados.
- [ ] Command/Result usados na aplicação.
- [ ] UseCase/InputPort/OutputPort respeitados.
- [ ] Adapter usado para persistência.
- [ ] BigDecimal usado para dinheiro.

## Frontend
- [ ] Feature architecture respeitada.
- [ ] Componentes reutilizáveis usados.
- [ ] Mobile-first.
- [ ] Tela tem loading/empty/error state quando aplicável.

## Harness
- [ ] Escopo da task respeitado.
- [ ] Testes executados.
- [ ] Docker/local validado.
- [ ] Commit local criado se passou.
- [ ] Push não realizado.
