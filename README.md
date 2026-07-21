# VADER API Test Skill

Skill para o Claude que gera testes exploratórios de API a partir de qualquer especificação Swagger/OpenAPI (YAML ou JSON), aplicando a heurística **VADER** — e já entrega, junto com a matriz de testes, um **checklist interativo em HTML** para acompanhar a execução.

## Origem

Este projeto nasceu como um desafio da **Mentoria M2.0**, conduzida por **Júlio de Lima**. A skill original foi criada por colegas de mentoria com nome original de **exploratory-api-test-vader**. A partir dela, eu ([Pâmela T. Fagundes](https://github.com/pamelatf)) contribuí adicionando a parte do checklist interativo de execução.

- **Amanda Sousa Rodrigues** - https://www.linkedin.com/in/amanda-rodrigues-pt/
- **Gustavo Rocha Lima** - https://www.linkedin.com/in/gustavolimaqa/
- **Karina Salvagnane Filipe** - https://www.linkedin.com/in/kfilipe/
- **Paula Regina Negri** - www.linkedin.com/in/paulanegri1978
- **Vitor Reis F.** - https://www.linkedin.com/in/vitor-reis-77451a56/

## O que é a heurística VADER

Um mnemônico criado por Stuart Ashman (batizado em homenagem ao Darth Vader) para lembrar cinco pontos a investigar em qualquer endpoint de API:

| Letra | Significado | O que observar |
|---|---|---|
| **V** | Verbs | Os verbos HTTP fazem o que deveriam, e verbos não suportados são rejeitados |
| **A** | Authorization / Authentication | Quem pode acessar o quê, e o que acontece sem token ou com permissão insuficiente |
| **D** | Data | Tipos, formatos, limites e dados inesperados |
| **E** | Errors | Se os erros retornados são claros, consistentes e úteis |
| **R** | Responsiveness | Tempo de resposta e consistência, inclusive sob carga |

## O que a skill faz

1. Lê uma especificação Swagger/OpenAPI (YAML ou JSON), com enriquecimento opcional por regras de negócio em CSV/Excel.
2. Aplica os cinco pilares da VADER a cada endpoint documentado.
3. Gera uma matriz de casos de teste em CSV (UTF-8, separado por `;`).
4. Gera um **checklist interativo em HTML** a partir dos mesmos casos — com progresso salvo localmente no navegador, filtros (todos/concluídos/pendentes), agrupamento por endpoint e um campo de **Resultado Obtido** por caso, para registrar o que foi observado durante a execução.

## Como usar

O arquivo [`SKILL.md`](./SKILL.md) contém as instruções completas no formato de skill do Claude. Para usar:

1. Adicione `SKILL.md` e `checklist_template.html` (dentro de uma pasta `assets/`) às suas skills do Claude.
2. Forneça um arquivo Swagger/OpenAPI da API que deseja testar.
3. Peça para gerar os casos de teste exploratórios com a heurística VADER.
4. Receba a matriz em CSV e o checklist interativo prontos para uso.

## Créditos

- Heurística VADER: criada por Stuart Ashman.
- Skill original: Gustavo Rocha Lima, Karina Salvagnane Filipe, Amanda Sousa Rodrigues, Vitor Reis França e Paula Regina Negri, como desafio da Mentoria M2.0.
- Checklist interativo: Pâmela T. Fagundes.
- Mentoria: Júlio de Lima.

