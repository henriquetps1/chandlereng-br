# Redação e manutenção do catálogo

Use o [Humanizer de Siqi Chen](https://github.com/blader/humanizer/blob/main/SKILL.md) como referência editorial para o português brasileiro da TPS.

Escreva para quem precisa escolher, comprar ou manter um equipamento. Comece pela aplicação. Explique qual dado muda a escolha do modelo. Corte elogios genéricos, repetições e frases que soem como roteiro de venda.

Preserve o título da página inicial e a identificação da TPS como distribuidora autorizada. Confira modelos, unidades, valores, condições de ensaio e créditos com os originais. Mantenha os links diretos da Chandler.

Evite travessões, setas decorativas e emojis no texto, nos metadados, nos comentários e na documentação. Preserve hifens de modelos, URLs e operadores. Use nomes descritivos e comente apenas decisões que precisem de contexto.

Antes de entregar, releia os textos, compare as tabelas com a versão anterior e teste a busca e os filtros. Verifique a pontuação com git grep -nP '[\x{2013}\x{2014}]' -- '*.html' '*.css' '*.js' '*.md'.
