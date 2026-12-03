# Projeto Integrador - Bússola Pública

## Objetivo

Construir um pipeline de Engenharia de Dados utilizando a API da Câmara dos Deputados para coletar, transformar, armazenar e enriquecer dados legislativos com Inteligência Artificial.

## Tecnologias

- Python
- Pandas
- PostgreSQL (Supabase)
- OpenAI
- n8n
- GitHub

## Arquitetura

API Câmara → Python → Pandas → PostgreSQL → IA → n8n

## Equipe

- João Vitor
- Karoline Angello
- Suellen Luz
## Etapas Concluídas

### ✅ Etapa 1 - Exploração da API

Foram analisados os principais endpoints da API da Câmara dos Deputados:

- Deputados
- Partidos
- Proposições
- Votações

Também foram identificados os campos relevantes para o projeto, a estrutura dos dados e possíveis análises de negócio.

---

### ✅ Etapa 2 - Extração

Implementado pipeline de extração utilizando Python e Requests com:

- Consumo da API
- Paginação automática
- Tratamento de erros
- Persistência dos dados brutos em JSON

Arquivos gerados:

- deputados.json
- partidos.json
- proposicoes.json
- votacoes.json

---

### ✅ Etapa 3 - Transformação

Realizadas validações e tratamento dos dados utilizando Pandas:

- Conversão de datas
- Verificação de valores nulos
- Verificação de duplicidades
- Filtragem temporal para validação do pipeline
- Seleção dos campos relevantes para análise

Arquivos gerados:

- deputados_tratados.csv
- partidos_tratados.csv
- proposicoes_tratadas.csv
- votacoes_tratadas.csv

---

## Modelo de Dados

### Tabelas Dimensão

#### Deputados

| Campo |
|---------|
| id |
| nome |
| siglaPartido |
| siglaUf |
| email |

#### Partidos

| Campo |
|---------|
| id |
| sigla |
| nome |

### Tabelas Fato

#### Proposições

| Campo |
|---------|
| id |
| siglaTipo |
| numero |
| ano |
| ementa |
| dataApresentacao |

#### Votações

| Campo |
|---------|
| id |
| dataHoraRegistro |
| descricao |
| aprovacao |

---

## Próximas Etapas

### ⏳ Etapa 4 - Banco de Dados

- Criação do ambiente PostgreSQL no Supabase
- Criação das tabelas
- Carga dos dados tratados

### ⏳ Etapa 5 - Inteligência Artificial

- Classificação temática de proposições
- Geração de resumos executivos automáticos

### ⏳ Etapa 6 - Automação

- Criação de workflow no n8n
- Atualização automática do pipeline
- Geração de alertas e relatórios

---
## Status

✅ Repositório criado
✅ Exploração
✅ Extração
✅ Transformação
⬜ Banco PostgreSQL
⬜ IA
⬜ Automação n8n


