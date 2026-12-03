# Sinistros em rodovias federais brasileiras em 2025

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaiquedd/Analise-de-Dados/blob/main/analise_sinistros_prf_ibge_2025.ipynb)

O notebook investiga como a comparação entre as cinco regiões brasileiras muda quando o total de sinistros registrados pela Polícia Rodoviária Federal (PRF) é relacionado à população estimada pelo IBGE. A unidade da análise estatística é o município.

## Executar no Colab

1. Abra o notebook pelo botão acima e conecte a sessão.
2. Escolha **Ambiente de execução → Executar tudo**. A primeira célula instala as bibliotecas ausentes. O notebook baixa e valida os arquivos oficiais na pasta `dados/`.
3. Se o download falhar, use os links abaixo. Crie a pasta `dados` no painel **Arquivos**, envie os dois arquivos com os nomes originais e execute novamente a célula de download. A PRF também pode ser lida como `dados/datatran2025.csv`.

Para executar localmente, abra [o notebook](analise_sinistros_prf_ibge_2025.ipynb) no Jupyter com Python 3.11 ou superior, use o diretório do projeto como pasta de trabalho e execute todas as células.

## Bases públicas

| Base | Arquivo e referência |
| --- | --- |
| PRF | [`datatran2025.zip`](https://drive.google.com/file/d/1-G3MdmHBt6CprDwcW99xxC4BZ2DU5ryR/view), acidentes de 2025 agrupados por ocorrência. [Catálogo](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf) |
| IBGE | [`POP2025_20260828.xls`](https://ftp.ibge.gov.br/Estimativas_de_Populacao/Estimativas_2025/POP2025_20260828.xls), revisão de 28/08/2026 das estimativas municipais com referência em 1º de julho de 2025. [Diretório de arquivos](https://ftp.ibge.gov.br/Estimativas_de_Populacao/Estimativas_2025/) |

O notebook registra o SHA-256 de cada arquivo usado. Os arquivos brutos são obtidos das fontes acima.

## O que o notebook produz

- Auditoria da limpeza, da normalização dos nomes municipais e da junção por UF e nome normalizado para recuperar o código do IBGE.
- Totais, taxas por 100 mil habitantes e cinco gráficos com recortes regionais e municipais.
- Correlação de Spearman e regressão de contagem com a população como exposição.
- Interpretação dos resultados e discussão da cobertura dos registros e dos limites da população residente como referência para sinistros rodoviários.
