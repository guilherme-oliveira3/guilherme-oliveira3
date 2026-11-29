# Conta Comigo

No Hack Brasil 2026, nossa equipe desenvolveu um assistente financeiro para MEIs. O usuário pode fotografar um comprovante, gravar um áudio ou digitar uma despesa. O aplicativo prepara um rascunho para ele conferir antes de registrar a movimentação.

## Do comprovante ao chat

Implementei a extração dos dados com Gemini e a validação do rascunho com Zod. Os cálculos fiscais ficam em um módulo próprio, com regras testadas. No chat, integrei os valores calculados pelo sistema e as referências públicas que o usuário pode consultar para conferir a resposta.

[PR da ingestão](https://github.com/ArthurSenna25/conta-comigo/pull/10) · [PR do chat](https://github.com/ArthurSenna25/conta-comigo/pull/26)

[Voltar aos projetos](../README.md#projetos-em-destaque)
