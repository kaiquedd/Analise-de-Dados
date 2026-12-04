# Sinistros em rodovias federais brasileiras em 2025

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaiquedd/Analise-de-Dados/blob/main/analise_sinistros_prf_ibge_2025.ipynb)

**Pergunta de pesquisa.** Como o ranking regional de sinistros registrados pela PRF em 2025 muda quando comparamos os totais e as taxas por 100 mil habitantes?

A comparação abrange as cinco regiões brasileiras. O notebook combina os registros da Polícia Rodoviária Federal (PRF) com as estimativas populacionais do IBGE e usa o município como unidade da análise estatística.

## Executar no Colab

1. Abra o notebook pelo botão acima e conecte a sessão.
2. Escolha **Ambiente de execução → Executar tudo**. A primeira célula instala as bibliotecas ausentes. O notebook baixa e valida os arquivos oficiais na pasta `dados/`.
3. Se o download falhar, use os links abaixo. Crie a pasta `dados` no painel **Arquivos**, envie os dois arquivos com os nomes originais e execute novamente a célula de download. A PRF também pode ser lida como `dados/datatran2025.csv`.

Para executar localmente, use Python 3.11 ou superior, instale as dependências com `pip install -r requirements.txt`, abra [o notebook](analise_sinistros_prf_ibge_2025.ipynb) no Jupyter com o diretório do projeto como pasta de trabalho e execute todas as células.

## Bases públicas

| Base | Arquivo e referência |
| --- | --- |
| PRF | [`datatran2025.zip`](https://drive.google.com/file/d/1-G3MdmHBt6CprDwcW99xxC4BZ2DU5ryR/view), acidentes de 2025 agrupados por ocorrência. [Catálogo](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf) |
| IBGE | [`POP2025_20260828.xls`](https://ftp.ibge.gov.br/Estimativas_de_Populacao/Estimativas_2025/POP2025_20260828.xls), revisão de 28/08/2026 das estimativas municipais com referência em 1º de julho de 2025. [Diretório de arquivos](https://ftp.ibge.gov.br/Estimativas_de_Populacao/Estimativas_2025/) |

O notebook registra o SHA-256 de cada arquivo usado e o compara com o valor de referência da versão analisada, emitindo um aviso se a fonte tiver sido atualizada. Os arquivos brutos são obtidos das fontes acima.

## O que o notebook produz

- Auditoria da limpeza, da normalização dos nomes municipais e da junção por UF e nome normalizado para recuperar o código do IBGE.
- Totais, taxas por 100 mil habitantes e cinco gráficos com recortes regionais e municipais.
- Correlação de Spearman e regressão de contagem com a população como exposição. Uma tabela compara as razões de taxas regionais com as estimadas pelo modelo municipal.
- Interpretação dos resultados e discussão da cobertura dos registros e dos limites da população residente como referência para sinistros rodoviários.

## Submissões previstas

- **CSBC 2027 — Manaus (AM).** Pretendemos submeter um artigo a uma trilha do Congresso da Sociedade Brasileira de Computação, usando o formato de artigos da SBC e seguindo a chamada da trilha escolhida. [Anúncio oficial da UFAM](https://www.ufam.edu.br/noticias/8128-ufam-lanca-oficialmente-o-47-congresso-da-sociedade-brasileira-de-computacao-csbc-2027-que-sera-realizado-em-manaus.html)
- **RBCA — Revista Brasileira de Computação Aplicada (UPF).** Pretendemos preparar uma versão para submissão posterior à revista. A escolha se deve ao foco da RBCA em aplicações da computação a problemas de outros domínios, como a análise de dados de mobilidade e segurança viária. [Apresentação da RBCA pela UPF](https://repositorio.upf.br/items/0621f6d6-847f-4378-ba4c-5f16735e5a4d)
