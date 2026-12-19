# ESP-001 – API de Notas do Aluno

> **Exemplo fictício.** Instituição, sistemas e dados são inventados para fins de demonstração.

| Campo | Valor |
|---|---|
| **Código** | ESP-001 |
| **Versão** | 1.0 |
| **Status** | Aprovada |
| **Autor(a)** | Letícia Hack |
| **Sistema de origem** | SGA – Sistema de Gestão Acadêmica |
| **Sistema de destino** | App Aurora (aplicativo do aluno) |
| **Tipo de integração** | REST + Evento |

---

## 1. Contexto e objetivo

**AS IS:** na Universidade Aurora, o aluno só consegue ver as notas pelo portal web. Não há aviso quando uma nota é lançada, e o aluno entra várias vezes no portal para conferir.

**TO BE:** o App Aurora mostra as notas do período e envia uma notificação push assim que o professor publica uma nota.

**Benefícios esperados:** menos acessos ao portal só para conferir nota, menos chamados na secretaria e uma experiência melhor para o aluno.

## 2. Escopo

**Dentro do escopo**
- Consulta das notas do período letivo atual e dos anteriores
- Evento de publicação de nota para disparar a notificação

**Fora do escopo**
- Lançamento ou alteração de notas pelo app
- Revisão de nota e recursos acadêmicos
- Histórico escolar oficial (tem documento próprio)

## 3. Atores e sistemas

| Ator / Sistema | Papel |
|---|---|
| SGA | Provedor: fonte oficial das notas |
| Barramento de eventos | Distribui o evento de nota publicada |
| App Aurora | Consumidor: exibe as notas e envia a notificação |
| Aluno | Usuário final |

## 4. Requisitos funcionais

| ID | Descrição | Prioridade |
|---|---|---|
| RF01 | Listar as disciplinas do aluno no período informado, com as notas de cada avaliação | Alta |
| RF02 | Retornar a média parcial e a situação da disciplina (cursando, aprovado, reprovado) | Alta |
| RF03 | Publicar um evento no barramento sempre que uma nota for publicada para o aluno | Alta |
| RF04 | Quando o período não for informado, considerar o período letivo atual | Média |

## 5. Regras de negócio

| ID | Regra | RF relacionado |
|---|---|---|
| RGN01 | Só são retornadas notas com status **Publicada**. Notas em rascunho do professor não aparecem. | RF01, RF03 |
| RGN02 | A média parcial é a média ponderada das avaliações já publicadas, com duas casas decimais. | RF02 |
| RGN03 | A situação "Aprovado" ou "Reprovado" só é exibida depois do fechamento da disciplina. Antes disso, a situação é "Cursando". | RF02 |
| RGN04 | O aluno só pode consultar as próprias notas. O `alunoId` da URL precisa ser o mesmo do token. | RF01 |
| RGN05 | Se uma nota já publicada for alterada, um novo evento é publicado com `tipoAlteracao = "RETIFICACAO"`. | RF03 |

## 6. Requisitos não funcionais

| ID | Categoria | Requisito |
|---|---|---|
| RNF01 | Segurança | OAuth 2.0 com token JWT. O token traz o `alunoId` no campo `sub`. |
| RNF02 | Desempenho | Resposta em até 800 ms no percentil 95. |
| RNF03 | Disponibilidade | 99,5% no período letivo. |
| RNF04 | LGPD | Trafega dados acadêmicos de aluno identificado. Base legal: execução de contrato. Sem CPF no payload. |
| RNF05 | Evento | Entrega pelo menos uma vez. O consumidor deve tratar duplicidade pelo `eventoId`. |

## 7. Contrato REST

**Endpoint:** `GET /v1/alunos/{alunoId}/notas`

Contrato completo em [`openapi.yaml`](openapi.yaml).

**Parâmetros**

| Nome | Local | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `alunoId` | path | string | Sim | Identificador do aluno |
| `periodo` | query | string (`AAAA.S`) | Não | Período letivo. Padrão: o atual (RF04) |
| `Authorization` | header | string | Sim | `Bearer {token}` |

**Exemplo de resposta (200)**

```json
{
  "alunoId": "A20251234",
  "periodo": "2026.2",
  "disciplinas": [
    {
      "codigo": "ESW204",
      "nome": "Arquitetura de Software",
      "situacao": "CURSANDO",
      "mediaParcial": 8.25,
      "avaliacoes": [
        { "nome": "Prova 1", "peso": 0.4, "nota": 7.5, "publicadaEm": "2026-09-20T14:00:00-03:00" },
        { "nome": "Trabalho", "peso": 0.6, "nota": 8.75, "publicadaEm": "2026-10-30T09:12:00-03:00" }
      ]
    }
  ]
}
```

**Códigos de retorno**

| HTTP | Quando |
|---|---|
| 200 | Sucesso (também quando não há notas: `disciplinas` vem vazio) |
| 400 | `periodo` fora do formato `AAAA.S` |
| 401 | Token ausente, expirado ou inválido |
| 403 | `alunoId` diferente do aluno do token (RGN04) |
| 404 | Aluno não encontrado |
| 500 | Erro interno |

## 8. Contrato de evento

| Campo | Valor |
|---|---|
| **Tópico** | `academico.nota.publicada.v1` |
| **Gatilho** | Professor publica uma nota (RF03) ou retifica uma nota já publicada (RGN05) |
| **Garantia de entrega** | Pelo menos uma vez |
| **Chave de idempotência** | `eventoId` |

Schema completo em [`evento-nota-publicada.schema.json`](evento-nota-publicada.schema.json).

**Payload**

```json
{
  "eventoId": "7f3c9a1e-2b4d-4e8a-9c11-5d2f0a6b8e43",
  "ocorridoEm": "2026-10-30T09:12:00-03:00",
  "tipoAlteracao": "PUBLICACAO",
  "alunoId": "A20251234",
  "periodo": "2026.2",
  "disciplina": { "codigo": "ESW204", "nome": "Arquitetura de Software" },
  "avaliacao": "Trabalho"
}
```

> O evento **não traz a nota**, só avisa que há uma nota nova. O app busca o valor pelo REST. Assim a nota não fica exposta no barramento e o REST continua sendo a fonte da verdade.

## 9. Fluxo

```mermaid
sequenceDiagram
    autonumber
    actor Prof as Professor
    participant SGA
    participant BUS as Barramento
    participant APP as App Aurora
    actor Aluno

    Prof->>SGA: Publica nota
    SGA->>BUS: academico.nota.publicada.v1
    BUS->>APP: Entrega evento
    APP->>APP: Descarta se eventoId já foi processado
    APP-->>Aluno: Push "Nova nota em Arquitetura de Software"
    Aluno->>APP: Abre a tela de notas
    APP->>SGA: GET /v1/alunos/{alunoId}/notas
    SGA-->>APP: 200 com as notas publicadas
    APP-->>Aluno: Exibe notas e média parcial
```

## 10. Critérios de aceite

| ID | Cenário | Dado | Quando | Então |
|---|---|---|---|---|
| CA01 | Consulta padrão | aluno com notas publicadas no período atual | consulta sem informar `periodo` | recebe 200 com as disciplinas do período atual |
| CA02 | Nota em rascunho | professor salvou a nota sem publicar | aluno consulta | a nota não aparece (RGN01) |
| CA03 | Média parcial | avaliações 7,5 (peso 0,4) e 8,75 (peso 0,6) | aluno consulta | `mediaParcial` = 8,25 (RGN02) |
| CA04 | Outro aluno | token do aluno A | consulta notas do aluno B | recebe 403 (RGN04) |
| CA05 | Publicação | aluno com o app instalado | professor publica nota | evento publicado e push recebido |
| CA06 | Retificação | nota já publicada | professor altera a nota | novo evento com `tipoAlteracao = "RETIFICACAO"` (RGN05) |
| CA07 | Duplicidade | evento entregue duas vezes | app recebe o mesmo `eventoId` | só uma notificação é enviada |

## 11. Pendências

| # | Pendência | Responsável | Status |
|---|---|---|---|
| 1 | Definir se o push na retificação usa o mesmo texto da publicação | PO | Resolvida: texto próprio ("Nota atualizada") |
| 2 | Avaliar cache no app para consulta sem internet | Time do app | Aberta |

## 12. Histórico de versões

| Versão | Data | Autor(a) | Alteração |
|---|---|---|---|
| 0.1 | 01/10/2026 | Letícia Hack | Versão inicial |
| 0.2 | 10/10/2026 | Letícia Hack | Inclusão do evento e da RGN05 após revisão da arquitetura |
| 1.0 | 20/10/2026 | Letícia Hack | Aprovada pelo PO |
