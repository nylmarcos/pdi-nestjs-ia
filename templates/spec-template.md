# Spec {{NUMERO}} - {{NOME_DA_SPEC}}

## Objetivo

Descreva claramente qual problema esta Spec resolve.

Explique o resultado esperado ao final da implementação.

Não explique como implementar. Apenas o objetivo da funcionalidade.

---

## Contexto

Descreva o contexto da funcionalidade.

Explique por que ela é necessária.

Caso exista alguma regra de negócio importante, descreva aqui.

---

## Dependências

Liste todas as Specs que devem estar concluídas antes desta.

Exemplo:

- Spec 01 - Project Setup
- Spec 02 - Project Architecture

Caso não possua dependências, informar:

Nenhuma.

---

## Escopo

Descreva exatamente o que deve ser implementado.

Liste todas as funcionalidades obrigatórias.

Caso existam funcionalidades opcionais, identificá-las claramente.

Exemplo:

Obrigatório

- Item A
- Item B
- Item C

Opcional

- Item D

---

## Fora do Escopo

Liste explicitamente o que NÃO deve ser implementado nesta Spec.

Exemplo:

- Autenticação
- Autorização
- Regras de negócio
- Integrações externas

---

## Requisitos Funcionais

Liste todos os requisitos funcionais.

Exemplo:

RF01

O sistema deverá...

RF02

O sistema deverá...

RF03

O sistema deverá...

---

## Requisitos Não Funcionais

Liste requisitos relacionados à arquitetura.

Exemplo:

RNF01

Deverá seguir todas as Skills.

RNF02

Deverá seguir todos os Patterns.

RNF03

Código deverá ser tipado.

RNF04

Não utilizar valores hardcoded.

RNF05

Deverá possuir cobertura mínima de testes.

---

## Estrutura Esperada

Descreva quais arquivos, diretórios ou módulos deverão existir após a implementação.

Não descreva código.

Exemplo:

src/

modules/

common/

config/

...

---

## Arquivos Esperados

Liste os principais arquivos que deverão ser criados.

Exemplo:

- app.module.ts
- database.module.ts
- database.service.ts

---

## Configurações

Caso existam configurações obrigatórias, descreva aqui.

Exemplo:

Variáveis de ambiente

Scripts

Docker

Aliases

ESLint

Prettier

---

## Banco de Dados

Caso utilize banco de dados, informar:

- entidades
- migrations
- índices
- constraints
- relacionamentos

Caso não utilize:

Não se aplica.

---

## API

Caso exista API.

Descrever endpoints.

Métodos HTTP.

Responses esperados.

Não escrever código.

---

## Segurança

Descrever requisitos de segurança.

Exemplo:

- autenticação
- autorização
- validação
- sanitização
- rate limit

Caso não se aplique:

Não se aplica.

---

## Logs

Descrever requisitos de logging.

Exemplo:

- logs de erro
- logs de auditoria
- correlation id

---

## Tratamento de Erros

Descrever como erros deverão ser tratados.

Não escrever implementação.

Exemplo:

- exceções de negócio
- validações
- erros internos

---

## Performance

Descrever requisitos de performance.

Exemplo:

- paginação
- cache
- lazy loading

Caso não se aplique:

Não se aplica.

---

## Documentação

Toda Spec deverá atualizar a documentação.

Descrever:

- objetivo
- arquitetura
- exemplos
- decisões importantes
- boas práticas

---

## Testes

Descrever quais testes deverão existir.

Exemplo:

- unitários
- integração
- e2e

Cobertura mínima esperada.

---

## Critérios de Aceite

Liste critérios objetivos.

Exemplo:

- Projeto compila.
- Todos os testes passam.
- Lint sem erros.
- Documentação criada.
- Swagger atualizado.
- Docker funcionando.
- Cobertura mínima atingida.

---

## Referências

Links úteis.

Documentação oficial.

RFCs.

ADR.

Caso não exista:

Não se aplica.

---

## Observações

Informações adicionais para auxiliar a implementação.

Não incluir decisões arquiteturais que pertençam às Skills ou aos Patterns.

---

# Checklist da Implementação

Após concluir esta Spec, verificar:

- [ ] Projeto compila.
- [ ] Lint executado.
- [ ] Testes executados.
- [ ] Docker funcionando.
- [ ] README atualizado.
- [ ] CHANGELOG atualizado.
- [ ] Swagger atualizado.
- [ ] Documentação criada.
- [ ] Nenhum TODO pendente.
- [ ] Nenhum código comentado.
- [ ] Nenhum console.log deixado no projeto.
- [ ] Nenhum warning de compilação.
- [ ] Implementação aderente às Skills.
- [ ] Implementação aderente aos Patterns.
- [ ] Critérios de aceite atendidos.

---

# Resultado Esperado

Ao finalizar esta Spec, a implementação deverá estar completamente funcional, documentada, testada e pronta para servir de base para as próximas Specs.