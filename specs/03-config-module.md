# Spec 03 - Config Module

## Objetivo

Centralizar toda a configuração da aplicação utilizando o ConfigModule do NestJS.

A aplicação não deve acessar diretamente `process.env`.

Toda configuração deverá ser abstraída por meio de módulos de configuração tipados.

---

## Dependências

- Spec 01 - Project Setup
- Spec 02 - Project Architecture

---

## Requisitos

Configurar o ConfigModule como global.

Criar uma pasta exclusiva para configurações.

Cada domínio de configuração deve possuir seu próprio arquivo.

Exemplos:

- app
- database
- jwt
- redis
- rabbitmq
- mail
- storage

Utilizar `registerAs()` para todas as configurações.

Criar interfaces/tipos para facilitar o autocomplete.

Validar todas as variáveis obrigatórias durante a inicialização da aplicação.

Caso alguma variável obrigatória esteja ausente, a aplicação deverá falhar durante o bootstrap.

Não utilizar valores fixos (hardcoded).

---

## Variáveis obrigatórias

Aplicação

- APP_NAME
- APP_PORT
- APP_ENV

Banco

- DB_HOST
- DB_PORT
- DB_DATABASE
- DB_USERNAME
- DB_PASSWORD

JWT

- JWT_SECRET
- JWT_EXPIRES_IN

---

## Arquivos

Criar:

- .env.example
- .env.development
- .env.test

Documentar todas as variáveis.

---

## Estrutura esperada

Criar uma estrutura organizada para os módulos de configuração.

Cada configuração deve possuir responsabilidade única.

---

## Boas práticas

Toda configuração deve ser obtida através do ConfigService.

Não acessar variáveis de ambiente diretamente.

Evitar duplicação de chaves.

Permitir tipagem forte.

---

## Documentação

Criar documentação contendo:

- objetivo
- estrutura
- como adicionar novas configurações
- como validar novas variáveis

---

## Testes

Criar testes que garantam:

- carregamento das configurações
- validação das variáveis obrigatórias
- falha quando configuração obrigatória estiver ausente

---

## Critérios de aceite

✓ ConfigModule configurado globalmente.

✓ Todas as configurações separadas por domínio.

✓ Validação funcionando.

✓ Nenhum acesso direto a process.env.

✓ Documentação criada.

✓ Testes executando com sucesso.