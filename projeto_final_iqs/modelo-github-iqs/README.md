# Nome do Projeto

> Uma frase descrevendo o que o projeto faz e para quem.

![CI](https://github.com/fk-ig/SEU_REPO/actions/workflows/ci.yml/badge.svg)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=SEU_PROJECT_KEY&metric=alert_status)](https://sonarcloud.io/dashboard?id=SEU_PROJECT_KEY)

## Sobre

Descreva o problema, o público-alvo e o escopo do projeto final.

## Tecnologias

- Java 17 + Spring Boot
- Spring Data JPA + PostgreSQL
- JUnit 5, Mockito, Testcontainers
- JaCoCo (cobertura) e SonarQube (qualidade)
- GitHub Actions (CI/CD) e GitHub Projects (gestão ágil)

## Como executar

```bash
git clone https://github.com/fk-ig/SEU_REPO.git
cd SEU_REPO
mvn clean verify          # compila, testa e gera cobertura
mvn spring-boot:run       # sobe a aplicação
```

Relatório de cobertura: `target/site/jacoco/index.html`
Análise de qualidade: `mvn clean verify sonar:sonar`

## Estrutura de pastas

```
src/
├── main/java/com/example/projeto/
│   ├── domain/
│   │   ├── model/
│   │   ├── repository/      # ex.: ProdutoRepository
│   │   └── service/         # ex.: ProdutoService
│   └── interfaces/rest/     # ex.: ProdutoController
└── test/java/com/example/projeto/
    ├── domain/service/      # testes unitários (Mockito)
    └── interfaces/rest/     # testes de integração (Testcontainers)
```

> Atenção: `interface` é palavra reservada em Java e **não pode** ser nome de pacote.
> Use `interfaces`, `api` ou `web`.

## Fluxo de trabalho

1. Toda tarefa nasce como **issue** (modelo "User Story") no GitHub Projects.
2. Board: `Backlog → To Do → In Progress → Done`.
3. Crie uma branch a partir da `main`: `feature/us-001-busca-produtos`.
4. Commits semânticos: `feat: ...`, `fix: ...`, `test: ...`, `docs: ...`, `refactor: ...`.
5. Abra um **Pull Request** vinculado à issue (`Closes #1`) com a label da sprint (ex.: `sprint-1`).
6. O pipeline de CI precisa passar antes do merge.

## Priorização (MoSCoW)

| Prioridade | Funcionalidades |
|---|---|
| Must have | |
| Should have | |
| Could have | |
| Won't have | |

## Critérios de Aceitação (Definition of Done)

- [ ] Código revisado por pelo menos 1 colega
- [ ] Cobertura de testes > 80% (JaCoCo)
- [ ] Passa no SonarQube sem bugs críticos
- [ ] Documentação Swagger atualizada
- [ ] Pipeline de CI verde

## Pirâmide de testes

70% unitários (Mockito) · 20% integração (Testcontainers) · 10% E2E.
Princípios FIRST: Fast, Isolated, Repeatable, Self-validating, Timely.

## Configuração de secrets (Settings → Secrets and variables → Actions)

| Secret | Descrição |
|---|---|
| `SONAR_TOKEN` | Token gerado no SonarQube |
| `SONAR_HOST_URL` | URL do servidor SonarQube |
| `HEROKU_API_KEY` / `HEROKU_APP_NAME` | Apenas se usar o deploy opcional |

## Equipe

| Nome | Papel | GitHub |
|---|---|---|
| Seu nome | Desenvolvedor | [@fk-ig](https://github.com/fk-ig) |

## Licença

MIT
