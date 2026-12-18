# MVP — Análise de Dados e Boas Práticas

Pós-graduação em Ciência de Dados — PUC-Rio.

Análise exploratória e pré-processamento dos preços de venda de gasolina comum e etanol hidratado coletados em postos revendedores do Brasil em 2025, a partir da Série Histórica de Preços de Combustíveis da ANP.

## Conteúdo do repositório

| Caminho | Descrição |
|---|---|
| `MVP_Precos_Combustiveis_ANP_2025.ipynb` | Notebook do MVP: código, resultados, decisões e conclusões |
| `dados/brutos/ca-2025-01.zip` | Preços de combustíveis automotivos, 1º semestre de 2025 (arquivo original da ANP, sem alteração) |
| `dados/brutos/ca-2025-02.zip` | Preços de combustíveis automotivos, 2º semestre de 2025 (arquivo original da ANP, sem alteração) |

## Como executar

1. Abra o notebook no Google Colab: [MVP_Precos_Combustiveis_ANP_2025.ipynb](https://colab.research.google.com/github/hiago-richard/MVP-Analise-de-Dados-e-Boas-Praticas/blob/main/MVP_Precos_Combustiveis_ANP_2025.ipynb).
2. Use **Ambiente de execução → Executar tudo**.

A seção 3 do notebook baixa os arquivos de `dados/brutos/` deste repositório quando eles não estão na pasta local e confere o SHA-256 de cada um antes da leitura. Não é preciso conta nem credencial para acessar os dados.

Para rodar localmente, clone o repositório e execute o notebook a partir da pasta raiz. Versões usadas no desenvolvimento: Python 3.13.5, pandas 2.2.3, numpy 2.1.3, matplotlib 3.10.0, seaborn 0.13.2 e scikit-learn 1.6.1. O Colab usa as versões do próprio ambiente, que o notebook registra na seção 3.

## Dados

- **Fonte:** Agência Nacional do Petróleo, Gás Natural e Biocombustíveis (ANP) — [Série Histórica de Preços de Combustíveis](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/serie-historica-de-precos-de-combustiveis), Levantamento de Preços de Combustíveis (LPC).
- **Obtenção:** 17/12/2026.

| Arquivo | Período | SHA-256 |
|---|---|---|
| `ca-2025-01.zip` | 01/01/2025 a 30/06/2025 | `674d69b09a1e6571e39b2fceedeed1d3b12d21e097bcec11d2d93ba7f7370a09` |
| `ca-2025-02.zip` | 01/07/2025 a 31/12/2025 | `73faa3197a3813baa8c057b13045ea4cd799c45e51957b5094be90558f95258a` |

- **Condições de uso:** a página do conjunto não informa licença específica; o portal gov.br publica seu conteúdo sob a licença Creative Commons Atribuição-SemDerivações 3.0 Não Adaptada (CC BY-ND 3.0). Os arquivos são redistribuídos sem alteração, com atribuição à ANP, e os recortes são feitos no notebook.

## Autor

Hiago Richard Santa Cruz Martins Barbosa
