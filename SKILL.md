---
name: exploratory-api-test-vader
description: Gera casos de teste exploratórios para APIs REST usando a heurística VADER a partir de arquivos Swagger/OpenAPI YAML ou JSON, com enriquecimento opcional por arquivos CSV ou Excel de regras de negócio, e produz também um checklist interativo em HTML para acompanhar a execução dos testes. Use quando o usuário pedir análise de documentação de API, cenários VADER, testes exploratórios REST, matriz de casos de teste em CSV UTF-8 separado por ponto e vírgula, checklist de execução, relatório de progresso dos testes, ou resumo de conflitos e lacunas baseado em OpenAPI e regras opcionais.
---

# Mapear testes exploratórios VADER

## Objetivo

Gerar casos de teste exploratórios para APIs REST utilizando a heurística VADER:

- V: Verbo HTTP
- A: Autenticação e autorização
- D: Dados
- E: Erros e exceções
- R: Respostas

Use somente endpoints, parâmetros, schemas, responses, mecanismos de segurança e regras de negócio presentes nos artefatos fornecidos. Não invente endpoints, parâmetros, perfis, permissões, regras ou comportamentos de negócio.

## Atributos de Entrada

Aceite estes parâmetros informados pelo usuário ou infira a partir do diretório de trabalho quando não houver ambiguidade:

| Atributo | Obrigatório | Valores aceitos | Finalidade |
| --- | --- | --- | --- |
| `openapi_file` | Sim | `.yaml`, `.yml`, `.json` | Arquivo Swagger/OpenAPI a ser analisado. |
| `business_rules_file` | Não | `.csv`, `.xlsx`, `.xls` | Arquivo complementar com regras, restrições, fluxos, autorização, cálculos, dependências ou comportamentos esperados. |
| `output_file` | Não | `.csv` | Caminho do CSV de saída. Padrão: `casos_teste_vader_<nome-api>.csv`. |
| `language` | Não | `pt-BR`, `en` | Idioma da saída. Padrão: idioma do usuário, normalmente `pt-BR`. |
| `minimum_per_endpoint` | Não | inteiro | Quantidade mínima de testes adicionais por endpoint para erros, exceções, bordas ou variações válidas. Padrão: `0`. |
| `csv_encoding` | Não | `UTF-8` | Encoding de saída. Sempre use `UTF-8`; UTF-8 com BOM é aceitável para compatibilidade com Excel. |
| `csv_delimiter` | Não | `;` | Separador do CSV. Sempre use ponto e vírgula (`;`). |
| `include_summary` | Não | booleano | Incluir resumo final na resposta. Padrão: `true`. |
| `include_conflicts` | Não | booleano | Reportar conflitos entre OpenAPI e regras de negócio. Padrão: `true`. |
| `include_unmapped_rules` | Não | booleano | Reportar regras que não puderam ser associadas claramente a endpoints. Padrão: `true`. |
| `generate_checklist` | Não | booleano | Gerar também um checklist interativo em HTML para acompanhar a execução dos testes. Padrão: `true`. |
| `checklist_file` | Não | `.html` | Caminho do checklist HTML de saída. Padrão: `checklist_vader_<nome-api>.html`. |

Se houver múltiplos arquivos OpenAPI e o usuário não especificar um, pergunte qual arquivo usar. Se existir exatamente um arquivo OpenAPI, utilize-o. Se houver múltiplos arquivos de regras de negócio e nenhum for especificado, use todos quando isso for seguro; pergunte quando houver ambiguidade.

## Fluxo de Trabalho

1. Localize e leia completamente o arquivo OpenAPI.
2. Detecte a versão do OpenAPI e extraia paths, métodos, parâmetros, headers, request bodies, responses, schemas, exemplos, security schemes, tags, operation IDs e componentes reutilizáveis.
3. Se `business_rules_file` for fornecido, leia todas as linhas e abas. Extraia regras mesmo quando os nomes das colunas variarem, incluindo equivalentes de ID da regra, funcionalidade, regra de negócio, prioridade, restrição, fluxo, validação, perfil, status, cálculo e dependência.
4. Relacione regras de negócio aos endpoints quando a regra mencionar endpoint, operação, recurso, tag, entidade, método, campo de request, campo de response ou capacidade funcional.
5. Identifique conflitos entre OpenAPI e regras de negócio, como campo obrigatório versus opcional, status codes incompatíveis, limites divergentes, enums conflitantes ou comportamento de autorização contraditório.
6. Conte endpoints disponíveis como chaves únicas de `paths` do OpenAPI, por exemplo `/vehicles` e `/work-orders/{workOrderId}`.
7. Para cada endpoint, aplique obrigatoriamente todas as letras da heurística VADER: V, A, D, E e R. Se uma letra não for plenamente aplicável por falta de informação no artefato, gere um teste de lacuna/risco relacionado àquela letra em vez de omitir a categoria.
8. Quando um endpoint tiver múltiplos métodos documentados, cubra os métodos dentro do conjunto de testes daquele endpoint sem alterar a regra de que todas as letras VADER devem aparecer por endpoint.
9. Use `minimum_per_endpoint` apenas para criar testes adicionais por endpoint, além do conjunto base VADER. Esses testes adicionais devem focar em erros, exceções, valores de borda, variações válidas, combinações de dados e regras de negócio de maior risco.
10. Salve a tabela final como CSV UTF-8 separado por ponto e vírgula (`;`) com as colunas exatas definidas abaixo.
11. Valide o CSV reabrindo o arquivo e verificando quantidade de linhas, cabeçalhos, separador, compatibilidade de encoding e distribuição por categoria VADER.
12. Se `generate_checklist` for `true` (padrão), gere o checklist interativo em HTML a partir dos mesmos casos de teste, seguindo o contrato descrito em "Contrato do Checklist Interativo".
13. Responda com um resumo curto, link para o CSV, link para o checklist HTML quando gerado, conflitos, regras não mapeadas, riscos e lacunas da documentação.

## Contrato do CSV

Crie um CSV com exatamente estas colunas, nesta ordem:

| Identificador | Categoria VADER | Endpoint | Método | Título | Descrição | Ação | Dados | Resultado Esperado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

Regras:

- Salve o CSV usando encoding UTF-8.
- Use ponto e vírgula (`;`) como separador.
- Use identificadores estáveis como `VADER-001`, `VADER-002`, etc.
- Use os endpoints exatamente como aparecem no OpenAPI, incluindo parâmetros de path como `/items/{itemId}`.
- Use o método HTTP documentado em cenários de método válido.
- Em cenários de método inválido, preencha `Método` com o método testado e deixe claro que ele não está documentado.
- Mantenha cada célula objetiva e acionável.
- Escape corretamente valores que contenham separador, aspas ou quebras de linha.
- Prefira UTF-8 com BOM quando a saída for consumida no Excel em Windows, mantendo o arquivo como UTF-8.

## Contrato do Checklist Interativo

Quando `generate_checklist` for `true` (padrão), gere um arquivo HTML autocontido que funciona como checklist de execução dos testes, usando `assets/checklist_template.html` como base. Nunca escreva esse HTML do zero — sempre parta do template.

1. Leia o conteúdo de `assets/checklist_template.html`.
2. Substitua os placeholders a seguir (todos aparecem no formato `{{NOME}}`):
   - `{{API_TITLE}}`: nome legível da API, ex.: `Oficina API`.
   - `{{API_SLUG}}`: nome da API em minúsculas, sem espaços, acentos ou caracteres especiais, usado apenas na chave de armazenamento local do navegador, ex.: `oficina`.
   - `{{TOTAL}}`: quantidade total de casos de teste gerados (o mesmo total usado no CSV).
   - `{{DATA_JSON}}`: objeto JavaScript que agrupa os casos de teste por endpoint, no formato:
     ```
     { "<endpoint>": [ { "id": "...", "cat": "...", "method": "...", "title": "...", "desc": "...", "action": "...", "dados": "...", "expected": "..." }, ... ], ... }
     ```
     Mapeie diretamente as colunas do CSV para os campos do objeto: `id` = Identificador, `cat` = Categoria VADER, `method` = Método, `title` = Título, `desc` = Descrição, `action` = Ação, `dados` = Dados, `expected` = Resultado Esperado. Agrupe os casos pela coluna Endpoint, usando o endpoint exatamente como aparece no OpenAPI (chave do objeto).
   - Escape corretamente aspas, barras e quebras de linha dentro dos valores para manter o JSON válido.
3. Salve o resultado em `checklist_file` (padrão: `checklist_vader_<nome-api>.html`).
4. O checklist é autocontido (HTML, CSS e JS em um único arquivo) e guarda o progresso de execução no `localStorage` do navegador da usuária — por isso cada API precisa de uma `{{API_SLUG}}` própria, para não misturar o progresso entre checklists de APIs diferentes.
5. Não altere a estrutura, os estilos ou a lógica do template além de preencher os placeholders. Se algum caso de teste tiver aspas duplas, barras ou acentuação, garanta que o JSON resultante continua válido.
6. O checklist inclui um campo "Obtido" (além do "Esperado" vindo do CSV) onde a pessoa executando o teste registra o que observou na prática. Esse campo começa vazio — não preencha com dados do CSV — e é salvo separadamente no `localStorage` sob a chave `vader_{{API_SLUG}}_results`.

## Regras de Quantidade

A quantidade base de testes deve ser derivada da quantidade de endpoints disponíveis:

- Calcule `endpoint_count` apenas a partir das chaves únicas de `paths` do OpenAPI.
- Para cada endpoint, gere obrigatoriamente pelo menos um teste para cada letra VADER: V, A, D, E e R.
- A quantidade base mínima é `endpoint_count * 5`.
- Não use quantidade de métodos HTTP, schemas, status codes, parâmetros, regras de negócio ou responses para calcular a quantidade base.
- `minimum_per_endpoint` não substitui a cobertura VADER. Ele define quantos testes adicionais devem ser criados por endpoint para erros, exceções, bordas ou variações válidas.
- A quantidade mínima total é `endpoint_count * (5 + minimum_per_endpoint)`.
- Testes adicionais acima desse mínimo são permitidos quando necessários para cobrir comportamento documentado de alto risco, regras de negócio explícitas ou cenários positivos, negativos e de borda relevantes.

## Regras de Geração VADER

Para cada endpoint, cubra todas as categorias:

- `V - Verbo HTTP`: valide métodos documentados e métodos não documentados relevantes, como GET, POST, PUT, PATCH ou DELETE.
- `A - Autenticação e Autorização`: valide ausência de token, token inválido, token expirado, escopos, perfis, permissões e endpoints públicos, usando somente segurança documentada e regras fornecidas.
- `D - Dados`: valide campos obrigatórios, tipos, formatos, enums, limites, nulos, strings vazias, arrays, parâmetros de path/query/header e request bodies.
- `E - Erros e Exceções`: valide payload malformado, entradas inválidas, recursos inexistentes, transições de estado inválidas, falhas de dependência e violações de regra de negócio.
- `R - Respostas`: valide status codes documentados, schemas de resposta, headers, content type, estrutura do payload e contrato de erro.

Gere cenários positivos, negativos e de borda quando os artefatos sustentarem essa variação. Priorize fluxos de maior risco e maior impacto ao negócio.

## Lacunas e Riscos de Documentação

Indique lacunas em vez de inventar comportamento. Exemplos comuns:

- Segurança herdada globalmente, mas `401` ou `403` não documentado no endpoint.
- Requisições inválidas que provavelmente exigem `400`, mas sem resposta `400` documentada.
- Métodos não suportados que provavelmente exigem `405`, mas sem resposta `405` documentada.
- Parâmetros de path, query ou header sem mínimo, máximo, padrão, enum ou formato.
- Dependências de negócio não definidas, como vínculo entre cliente e recurso.
- Schemas de resposta sem clareza sobre campos obrigatórios.
- Schema de erro documentado, mas não referenciado de forma consistente.

Quando o comportamento esperado não estiver documentado, descreva o resultado esperado como risco ou lacuna. Exemplo: "Rejeitar preferencialmente com 400. Lacuna: status 400 não documentado."

## Tratamento de Regras de Negócio

Use regras de negócio para enriquecer cenários que não aparecem apenas no contrato técnico, incluindo:

- Regras funcionais.
- Restrições de negócio.
- Fluxos operacionais.
- Critérios de validação.
- Limites e condições específicas.
- Regras de autorização.
- Regras de cálculo.
- Dependências entre recursos.
- Comportamentos esperados.

Se uma regra puder ser associada claramente a um endpoint, use seu conteúdo nos casos relevantes. Se não puder, não force a associação; liste-a como regra não mapeada na resposta final.

Se uma regra de negócio conflitar com o OpenAPI, liste o conflito separadamente com:

- Identificador da regra, quando existir.
- Endpoint ou schema afetado, quando identificável.
- Declaração do OpenAPI.
- Declaração da regra de negócio.
- Impacto no teste.

## Resposta Final

Mantenha a resposta final concisa e inclua:

- Link em Markdown para o CSV gerado.
- Link em Markdown para o checklist HTML gerado, quando `generate_checklist` for `true`.
- Quantidade de endpoints analisados, calculada a partir de paths únicos do OpenAPI.
- Quantidade de testes gerados por categoria VADER.
- Quantidade base mínima esperada e quantidade total gerada.
- Regras de negócio utilizadas, ou informe que nenhum arquivo de regras foi fornecido.
- Conflitos encontrados, se houver.
- Regras de negócio não mapeadas, se houver.
- Principais riscos e lacunas da documentação.

Não cole o CSV completo na conversa, exceto se o usuário pedir explicitamente.

## Exemplo de uso

```
/exploratory-api-test-vader --openapi_file="C:\Users\seuUsuario\OFICINA_API_DOC.yml"
```