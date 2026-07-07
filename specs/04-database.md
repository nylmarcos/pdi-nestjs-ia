# Spec 04 - Database

## Objetivo

Configurar a infraestrutura de persistência da aplicação utilizando PostgreSQL e TypeORM.

Esta Spec deverá fornecer toda a infraestrutura necessária para os próximos módulos.

Nenhuma regra de negócio deverá ser implementada.

---

## Dependências

- Spec 01 - Project Setup
- Spec 02 - Project Architecture
- Spec 03 - Config Module

---

## Banco de dados

Utilizar PostgreSQL.

Toda configuração deve ser obtida através do ConfigModule.

Não utilizar configurações hardcoded.

---

## Docker

Adicionar PostgreSQL ao docker-compose.

Persistir dados utilizando volume.

Permitir execução do banco através do Docker Compose.

---

## TypeORM

Configurar:

- conexão
- DataSource
- entidades
- migrations
- seeds
- subscribers

Utilizar configuração assíncrona.

Não utilizar synchronize em ambientes produtivos.

---

## Migrations

Configurar geração automática de migrations.

Criar scripts para:

- gerar migration
- executar migration
- reverter migration

Nenhuma tabela deverá ser criada manualmente.

Toda alteração estrutural deverá ocorrer através de migrations.

---

## Seeds

Preparar estrutura para execução de seeds.

Criar diretório específico.

Criar exemplo de seed.

---

## Estrutura

Criar estrutura organizada para:

- entities
- migrations
- repositories
- seeds

Seguir a arquitetura definida anteriormente.

---

## Logging

Configurar logs do TypeORM.

Permitir habilitar/desabilitar logs por ambiente.

---

## Transações

Preparar infraestrutura para utilização de transações.

Documentar como utilizar.

---

## Repositories

Preparar estrutura para utilização de repositories customizados.

Não implementar regras de negócio.

---

## Health Check

Criar endpoint para validar conexão com banco.

O endpoint deverá informar:

- conexão ativa
- banco utilizado
- versão do banco

---

## Scripts

Adicionar scripts para:

- migration:create
- migration:generate
- migration:run
- migration:revert
- seed:run

---

## Documentação

Criar documentação contendo:

- arquitetura
- fluxo de conexão
- execução do Docker
- migrations
- seeds
- comandos disponíveis
- boas práticas

---

## Testes

Criar testes para validar:

- conexão com banco
- carregamento do DataSource
- execução das migrations

---

## Critérios de aceite

✓ PostgreSQL executando via Docker.

✓ TypeORM configurado.

✓ Configuração integrada ao ConfigModule.

✓ DataSource criado.

✓ Estrutura de migrations criada.

✓ Estrutura de seeds criada.

✓ Scripts funcionando.

✓ Endpoint de health check disponível.

✓ Documentação criada.

✓ Testes executando com sucesso.