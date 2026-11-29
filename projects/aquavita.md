# AquaVita

O AquaVita é uma aplicação web que nossa equipe desenvolve no segundo desafio da residência em IA. O produtor informa sua localidade, se já planta morangos e, se for o caso, como cultiva — em campo, em vaso ou em estufa, por exemplo. Essas informações ficam apenas na sessão.

## Quando o produtor faz uma pergunta

O agente de cultivo busca trechos relevantes na base de manejo e consulta uma API de clima. Se alguém pergunta quando começar a plantar morangos em vaso, por exemplo, o agente combina as orientações de plantio com a previsão para a localidade informada.

## Quando o produtor envia uma foto

O agente de análise de imagem usa uma rede neural para classificar a folha como saudável, não saudável ou incerta. Se o resultado for incerto, o Gemini faz uma segunda avaliação. Se a dúvida persistir, a aplicação pede outra foto. Para uma folha classificada como saudável, o produtor recebe uma mensagem breve.

Quando a classificação indica uma alteração, um mapa de calor destaca as regiões que influenciaram a rede. O sistema descreve essas regiões em texto e envia a descrição ao agente de cultivo. Dessa vez, ele consulta a base de doenças e cruza os trechos recuperados com o clima recente. A resposta apresenta possíveis causas e explica o que sustenta cada hipótese. Por exemplo, dias de sol intenso podem dar contexto a sinais compatíveis com queimadura na folha.

## Minha contribuição

Desenvolvi o agente de cultivo e construí suas duas bases de conhecimento. Uma reúne referências sobre manejo do morango. A outra cobre doenças e alterações nas folhas. Para recuperar os trechos relevantes de cada base, implementei uma busca que compara embeddings por similaridade cosseno.

[Voltar aos projetos](../README.md#projetos-em-destaque)
