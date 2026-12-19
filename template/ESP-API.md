# ESP – [Nome da API]

| Campo | Valor |
|---|---|
| **Código** | ESP-XXX |
| **Versão** | 0.1 |
| **Status** | Rascunho · Em revisão · Aprovada |
| **Autor(a)** | |
| **Aprovador(a) / PO** | |
| **Sistema de origem** | |
| **Sistema(s) de destino** | |
| **Tipo de integração** | REST · Evento · REST + Evento |

---

## 1. Contexto e objetivo

> Qual problema esta integração resolve? Quem é beneficiado? O que acontece hoje (AS IS) e como deve ficar (TO BE)?

## 2. Escopo

**Dentro do escopo**
- 

**Fora do escopo**
- 

## 3. Atores e sistemas

| Ator / Sistema | Papel |
|---|---|
| | Provedor dos dados |
| | Consumidor |

## 4. Requisitos funcionais

| ID | Descrição | Prioridade |
|---|---|---|
| RF01 | | Alta · Média · Baixa |

## 5. Regras de negócio

| ID | Regra | RF relacionado |
|---|---|---|
| RGN01 | | RF01 |

## 6. Requisitos não funcionais

| ID | Categoria | Requisito |
|---|---|---|
| RNF01 | Segurança | Autenticação: |
| RNF02 | Desempenho | Tempo de resposta máximo: |
| RNF03 | Disponibilidade | |
| RNF04 | LGPD | Dados pessoais trafegados e base legal: |

## 7. Contrato REST

**Endpoint:** `GET /v1/recurso/{id}`

**Parâmetros**

| Nome | Local | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| | path · query · header | | Sim · Não | |

**Exemplo de resposta (200)**

```json
{
}
```

**Códigos de retorno**

| HTTP | Quando |
|---|---|
| 200 | Sucesso |
| 400 | Parâmetro inválido |
| 401 | Token ausente ou inválido |
| 403 | Sem permissão para o recurso |
| 404 | Recurso não encontrado |
| 500 | Erro interno |

## 8. Contrato de evento

| Campo | Valor |
|---|---|
| **Tópico** | |
| **Gatilho** | Em que momento o evento é publicado |
| **Garantia de entrega** | Pelo menos uma vez · Exatamente uma vez |
| **Chave de idempotência** | |

**Payload**

```json
{
}
```

## 9. Fluxo

```mermaid
sequenceDiagram
    participant C as Consumidor
    participant P as Provedor
    C->>P: Requisição
    P-->>C: Resposta
```

## 10. Critérios de aceite

| ID | Cenário | Dado | Quando | Então |
|---|---|---|---|---|
| CA01 | | | | |

## 11. Pendências

| # | Pendência | Responsável | Status |
|---|---|---|---|
| 1 | | | Aberta |

## 12. Histórico de versões

| Versão | Data | Autor(a) | Alteração |
|---|---|---|---|
| 0.1 | | | Versão inicial |
