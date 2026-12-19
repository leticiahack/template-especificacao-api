# Template de Especificação de API

Template em Markdown para especificar **integrações via API**, tanto **REST** (consulta) quanto **eventos** (publicação em barramento), com um **exemplo fictício completo** preenchido.

A ideia é ter um documento que o negócio consiga ler e o time de desenvolvimento consiga implementar sem precisar de outra reunião: contexto, requisitos, regras, contrato técnico, erros e critérios de aceite no mesmo lugar.

> Todo o conteúdo do exemplo é **fictício**. A "Universidade Aurora", o "SGA" e o "App Aurora" não existem.

## 📁 Estrutura

```
.
├── template/
│   └── ESP-API.md                        # Template em branco, pronto para copiar
└── exemplo-consulta-notas/
    ├── ESP-API-Notas.md                  # Especificação preenchida (REST + evento)
    ├── openapi.yaml                      # Contrato OpenAPI 3.0 do endpoint
    └── evento-nota-publicada.schema.json # JSON Schema do evento
```

## 🧩 O que o template cobre

| Seção | Para quê |
|---|---|
| Contexto e objetivo | Por que a integração existe e quem ganha com ela |
| Escopo | O que entra e, principalmente, o que **não** entra |
| Atores e sistemas | Origem, destino e quem consome |
| Requisitos funcionais (RF) | O que a API precisa fazer, numerado e rastreável |
| Regras de negócio (RGN) | Condições, filtros e exceções |
| Requisitos não funcionais | Segurança, desempenho, disponibilidade, LGPD |
| Contrato REST | Endpoint, parâmetros, payload e códigos de retorno |
| Contrato de evento | Tópico, gatilho, payload e garantia de entrega |
| Fluxo | Diagrama de sequência em Mermaid (renderiza no GitHub) |
| Critérios de aceite | Cenários em Dado / Quando / Então para homologação |
| Pendências e histórico | Decisões em aberto e controle de versão |

## 🚀 Como usar

1. Copie `template/ESP-API.md` para a pasta do seu projeto.
2. Preencha na ordem: contexto, escopo, requisitos e regras. Só depois vá para o contrato técnico.
3. Mantenha os IDs (`RF01`, `RGN01`...) estáveis: são eles que ligam requisito, regra e critério de aceite.
4. Se a API for REST, descreva o contrato também em OpenAPI (veja `exemplo-consulta-notas/openapi.yaml`). Assim ele pode ser importado no Swagger, no Postman ou num gerador de código.

## 🔍 Por que REST **e** evento?

No exemplo, o app do aluno **consulta** as notas quando o aluno abre a tela (REST) e **é avisado** quando uma nota nova é publicada (evento). As duas formas se complementam: o evento evita que o app fique consultando o tempo todo, e o REST garante a fonte da verdade na hora da leitura.

## 📄 Licença

[MIT](LICENSE): use e adapte à vontade.
