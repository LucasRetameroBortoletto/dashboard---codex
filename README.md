# Dashboard de Vendas da Hamburgueria

Aplicação web estática para análise exploratória de dados de vendas, desenvolvida como parte da disciplina de Fundamentos de IA e Análise de Dados. O projeto utiliza exclusivamente HTML, CSS e JavaScript puro no navegador, sem dependência de backend, banco de dados ou ferramentas de compilação.

A proposta da atividade foi concebida para desenvolvimento assistido pelo **Codex** utilizando o modelo **GPT-6 Luna**, a partir das especificações e restrições definidas no arquivo `AGENTS.md`. Atualmente, o projeto encontra-se em ambiente local de desenvolvimento (ainda não publicado em serviço de hospedagem).

---

## Sumário

1. [Estrutura do Projeto](#estrutura-do-projeto)
2. [Tecnologias e Dependências](#tecnologias-e-dependências)
3. [Execução Local](#execução-local)
4. [Funcionalidades](#funcionalidades)
5. [Dicionário de Dados e Validação](#dicionário-de-dados-e-validação)
6. [Fórmulas dos Indicadores e Agregações](#fórmulas-dos-indicadores-e-agregações)
7. [Valores de Referência para Auditoria](#valores-de-referência-para-auditoria)
8. [Importação e Exportação de CSV](#importação-e-exportação-de-csv)
9. [Arquitetura Visual e Personalização](#arquitetura-visual-e-personalização)
10. [Guia para Futura Publicação no Render](#guia-para-futura-publicação-no-render)

---

## Estrutura do Projeto

```text
.
├── AGENTS.md                 # Diretrizes técnicas, analíticas e pedagógicas do projeto
├── README.md                 # Documentação técnica e funcional
├── vendas_hamburgueria.csv   # Base de dados original da atividade (preservada sem alterações)
└── public/
    ├── index.html            # Estrutura semântica da página e carregamento de bibliotecas
    ├── styles.css            # Variáveis de tema, layout responsivo e estilos de componentes
    └── script.js             # Validação, filtragem, cálculos estatísticos, gráficos e tabela
```

---

## Tecnologias e Dependências

- **Linguagens:** HTML5, CSS3 e JavaScript (ES2020+), sem frameworks ou transpiladores.
- **Chart.js (`4.4.7`):** renderização dos gráficos de linhas e barras via CDN (`jsdelivr`).
- **Papa Parse (`5.4.1`):** leitura local e geração de arquivos CSV no navegador via CDN (`jsdelivr`).
- **Google Fonts:** carregamento das famílias tipográficas `Plus Jakarta Sans` e `DM Sans`, com fontes nativas do sistema configuradas como alternativa automática (*fallback*).

**Requisito de rede:** como o Chart.js e o Papa Parse são carregados por CDN com versões fixadas em `public/index.html`, é necessário acesso à internet ao abrir a página para exibir os gráficos e utilizar as funções de importação e exportação de CSV. Sem conexão, os indicadores numéricos, o mapa de calor em HTML e a tabela da base inicial permanecem funcionais com fontes do sistema, e o painel exibe um aviso informando a indisponibilidade das bibliotecas externas.

---

## Execução Local

1. Localize o arquivo `public/index.html` no diretório do projeto.
2. Abra o arquivo diretamente em qualquer navegador moderno (duplo clique ou arrastando-o para uma janela aberta).

Para permitir a execução direta pelo protocolo `file://` sem erros de política de mesma origem (CORS), uma cópia integral das linhas de `vendas_hamburgueria.csv` está incorporada na constante `INITIAL_DATA` dentro de `public/script.js`. O arquivo `vendas_hamburgueria.csv` na raiz é mantido intacto como fonte de referência e para testes de reimportação.

---

## Funcionalidades

- **Filtros combinados:** seleção por intervalo de datas (inicial e final), categoria de produto, canal de venda, forma de pagamento e busca textual livre.
- **Atalhos rápidos acumulativos:** botões de alternância para recortes frequentes (`Só fim de semana`, `Turno da noite` e `Apenas Delivery`), combináveis entre si e com os seletores principais.
- **Filtro cruzado nos gráficos (*cross-filtering*):** clique direto nas barras dos gráficos de categoria e canal de venda para aplicar ou remover o filtro correspondente. A mesma operação está disponível via teclado nos seletores do topo.
- **Restauração de estado:** o botão `Limpar filtros` redefine simultaneamente datas, seletores, campo de pesquisa e atalhos rápidos para o conjunto completo da base ativa.
- **Inspeção de fórmulas (`Ver cálculos`):** exibe ou oculta, dentro de cada cartão de indicador, a expressão matemática preenchida com os números exatos da seleção atual.
- **Leitura rápida:** síntese descritiva gerada automaticamente a partir das linhas filtradas (categoria de maior faturamento e respectiva participação percentual, canal mais frequente, forma de pagamento mais frequente e tempo médio de espera), indicando empates quando existentes e sem inferir relações de causa e efeito.
- **Tabela interativa:** ordenação crescente e decrescente em todas as colunas, paginação de 25 registros por página, contagem total de linhas filtradas e mensagem específica quando nenhum registro atende aos critérios.

---

## Dicionário de Dados e Validação

A base inicial `vendas_hamburgueria.csv` contém **1.367 registros** referentes a vendas simuladas de uma hamburgueria para fins didáticos, distribuídos entre julho e setembro de 2026.

| Coluna | Tipo esperado | Obrigatoriedade na importação | Uso no painel |
| :--- | :--- | :--- | :--- |
| `id_venda` | Texto / Identificador | Obrigatória | Contagem de vendas distintas e identificação na tabela. |
| `data` | Data (`AAAA-MM-DD` ou `DD/MM/AAAA`) | Obrigatória | Filtro de período, ordenação e série histórica mensal. |
| `categoria` | Texto categórico | Obrigatória (no cabeçalho) | Filtro, gráfico comparativo e resumo descritivo. |
| `quantidade` | Inteiro positivo (`> 0`) | Obrigatória | Soma de unidades vendidas e cálculo do faturamento da linha. |
| `preco_unitario` | Decimal não negativo (`>= 0`) | Obrigatória | Exibição na tabela e cálculo do faturamento da linha. |
| `produto` | Texto categórico | Opcional | Ranking dos dez principais produtos, busca textual e tabela. |
| `canal` | Texto categórico | Opcional | Filtro, gráfico comparativo (Balcão / Delivery) e atalho rápido. |
| `dia_semana` | Texto categórico | Opcional | Eixo vertical do mapa de calor e atalho de fim de semana. |
| `periodo` | Texto categórico | Opcional | Eixo horizontal do mapa de calor e atalho de turno da noite. |
| `forma_pagamento` | Texto categórico | Opcional | Filtro seletor, resumo descritivo e detalhamento na tabela. |
| `tempo_espera_min` | Número não negativo (`>= 0`) ou vazio | Opcional | Indicador de espera média e gráfico operacional por avaliação. |
| `avaliacao` | Inteiro de `1` a `5` ou vazio | Opcional | Indicador de avaliação média e agrupamento do gráfico operacional. |

### Regras de Qualidade e Tratamento de Dados

1. **Descarte de registros inválidos:** linhas sem `id_venda`, com `data` inválida/inexistente no calendário, com `quantidade` não inteira ou menor/igual a zero, ou com `preco_unitario` negativo/não numérico são descartadas na leitura. O total de linhas válidas, o total descartado e a contagem por motivo são exibidos na nota de validação abaixo dos filtros.
2. **Distinção entre zero e valor ausente:**
   - `preco_unitario = 0` é aceito como valor numérico válido (item bonificado/gratuito) e resulta em faturamento zero na linha.
   - `tempo_espera_min = 0` é tratado como tempo válido igual a zero minutos; células em branco são contabilizadas como ausentes e excluídas do denominador da média.
   - `avaliacao` aceita apenas inteiros entre `1` e `5`. Na base inicial, existem 136 registros sem nota atribuída; esses registros não são convertidos em zero e não entram no cálculo da avaliação média.
3. **Campos categóricos vazios:** valores em branco em `categoria`, `canal`, `produto`, `dia_semana`, `periodo` ou `forma_pagamento` não descartam a linha e são agrupados sob o rótulo `Não informado`.
4. **Preservação de granularidade (duplicatas):** nenhuma linha válida é removida automaticamente por repetição de `id_venda`. Caso um CSV contenha múltiplos itens sob o mesmo `id_venda`, o faturamento e as unidades somam todas as linhas, enquanto o indicador de quantidade de vendas contabiliza identificadores únicos.
5. **Ausência de coluna geográfica:** a base não possui informação de região; por decisão metodológica, a comparação entre grupos operacionais utiliza a coluna `canal` sem atribuir inferências geográficas.

---

## Fórmulas dos Indicadores e Agregações

Todos os cálculos são recalculados dinamicamente sobre o subconjunto de registros que atendem aos filtros ativos:

- **Faturamento da linha:** `quantidade * preco_unitario`
- **Faturamento total:** soma do faturamento de todas as linhas filtradas.
- **Quantidade de vendas:** contagem de valores distintos de `id_venda` nas linhas filtradas.
- **Unidades vendidas:** soma da coluna `quantidade` nas linhas filtradas.
- **Ticket médio:** `faturamento_total / quantidade_de_vendas` (quando `quantidade_de_vendas = 0`, retorna `R$ 0,00`).
- **Tempo médio de espera:** soma dos valores válidos de `tempo_espera_min` dividida pela quantidade de linhas com tempo válido informado. Quando não há tempos válidos na seleção, exibe `—`.
- **Avaliação média:** soma das notas inteiras válidas (`1` a `5`) dividida pela quantidade de avaliações válidas na seleção. Quando não há notas válidas, exibe `—`.

### Regras das Visualizações Gráficas

- **Faturamento mensal (linha):** soma o faturamento por mês (`AAAA-MM`) preenchendo eventuais meses intermediários sem movimento com `0` para preservar a continuidade temporal.
- **Por categoria e Por canal (barras horizontais):** soma o faturamento agrupado pelo respectivo campo, ordenado de forma decrescente.
- **Movimento por dia e período (mapa de calor em tabela HTML):** cruza `dia_semana` e `periodo`, exibindo o faturamento somado ou a contagem de `id_venda` distintos conforme a métrica selecionada. Combinações sem nenhum registro exibem `—`, diferenciando ausência de registros de valor zero.
- **Campeões do cardápio (barras horizontais):** lista os dez produtos de maior faturamento acumulado ou de maior soma de unidades vendidas, conforme o seletor ativo.
- **Espera por avaliação (barras horizontais):** calcula a média de `tempo_espera_min` separadamente para cada nota de `1` a `5` e para o grupo `Sem nota` (registros sem avaliação válida, mas com tempo de espera válido).

---

## Valores de Referência para Auditoria

Com a base padrão carregada e todos os filtros limpos, o painel deve apresentar exatamente os seguintes resultados:

| Métrica / Recorte | Resultado esperado | Detalhamento da base |
| :--- | :--- | :--- |
| Linhas válidas | `1.367` | De 1.367 linhas totais (0 descartadas) |
| Faturamento total | `R$ 36.506,00` | Soma integral das 1.367 linhas |
| Quantidade de vendas | `1.367` | 1.367 identificadores únicos |
| Unidades vendidas | `2.060` | Soma das quantidades |
| Ticket médio | `R$ 26,71` | `36506 / 1367 = 26,70519...` |
| Tempo médio de espera | `29,50 min` | `40.329` minutos em `1.367` registros válidos |
| Avaliação média | `3,93 / 5` | `4.836` pontos em `1.231` avaliações válidas (`136` ausentes) |
| Faturamento em jul/2026 | `R$ 10.788,90` | Série mensal |
| Faturamento em ago/2026 | `R$ 12.072,00` | Série mensal |
| Faturamento em set/2026 | `R$ 13.645,10` | Série mensal |
| Faturamento por categoria | Lanche: `R$ 23.944,30` | Bebida: `R$ 5.522,50`; Acompanhamento: `R$ 3.963,40`; Sobremesa: `R$ 3.075,80` |
| Faturamento por canal | Delivery: `R$ 20.213,90` | Balcão: `R$ 16.292,10` |

---

## Importação e Exportação de CSV

### Importação

1. Clique em `Importar CSV` e selecione um arquivo `.csv` local. O processamento ocorre integralmente na memória do navegador; nenhum arquivo é transmitido pela rede.
2. O arquivo deve conter cabeçalho com ao menos as cinco colunas obrigatórias: `id_venda`, `data`, `categoria`, `quantidade` e `preco_unitario`.
3. Caso alguma coluna obrigatória esteja ausente, a importação é recusada com mensagem explicativa e a base anterior permanece ativa.
4. São aceitas datas nos formatos `AAAA-MM-DD` e `DD/MM/AAAA`, e números decimais separados por ponto ou vírgula (com ou sem prefixo monetário `R$`).
5. Para restaurar a base padrão da atividade, recarregue a página no navegador ou importe novamente o arquivo `vendas_hamburgueria.csv`.

### Exportação

1. Clique em `Exportar dados` para baixar o arquivo `vendas_filtradas.csv`.
2. O arquivo exportado contempla **todas as linhas que atendem aos filtros e à pesquisa ativa** (e não apenas as 25 linhas visíveis na página atual da tabela).
3. A saída preserva todas as colunas originais importadas e acrescenta a coluna `faturamento_linha` formatada com vírgula decimal.
4. O arquivo utiliza codificação UTF-8 com BOM (`\uFEFF`) e delimitador ponto e vírgula (`;`) para abertura direta com acentuação e colunas corretas em editores de planilha configurados para o padrão brasileiro.

---

## Arquitetura Visual e Personalização

A camada visual está centralizada nas variáveis CSS declaradas no seletor `:root` de `public/styles.css` (superfícies claras `--canvas` e `--paper`, cor primária `--brand`, secundária `--amber`, apoio `--sage` e cores tipográficas `--ink` e `--muted`).

Em `public/script.js`, as funções `themeColor()` e `themeRgba()` leem esses valores via `getComputedStyle` no momento de renderizar os gráficos do Chart.js e a escala do mapa de calor. Dessa forma, para alterar a paleta do projeto inteiro de maneira consistente, basta editar as variáveis no início de `public/styles.css`.

O layout adapta-se automaticamente para telas de computador, tablets (`max-width: 900px`) e celulares (`max-width: 560px`), respeitando também a preferência de redução de movimento do sistema operacional (`prefers-reduced-motion: reduce`).

---

## Guia para Futura Publicação no Render

O projeto ainda não foi publicado. Quando desejar disponibilizá-lo online gratuitamente como site estático no Render, siga o procedimento abaixo:

1. Envie o repositório completo para o GitHub.
2. Acesse o painel do Render, clique em **New** e selecione **Static Site**.
3. Conecte o repositório do GitHub e selecione a branch principal do projeto.
4. Preencha os campos de configuração:
   - **Root Directory:** deixe em branco.
   - **Build Command:** deixe em branco (ou informe `echo "Static site"` caso o painel solicite preenchimento).
   - **Publish Directory:** `public`
5. Finalize em **Create Static Site**. O Render servirá automaticamente `public/index.html` como página inicial via HTTPS, mantendo toda a execução estática no navegador do usuário.
