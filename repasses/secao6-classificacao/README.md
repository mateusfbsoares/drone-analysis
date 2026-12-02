# Segundo repasse da seção 6 · Classificação de hélices saudáveis e danificadas no tempo e na frequência

## Aplicação no Colab

1. No Colab do grupo, localize o título da seção 6, logo após a resposta sobre os eixos da IMU. Substitua a seção 6 **inteira**, do título à última célula, pelas células de [colab_celulas.ipynb](colab_celulas.ipynb). Se o Colab terminar na seção 5, cole o pacote ao final.
2. Selecione *Ambiente de execução → Executar tudo*. A seção revisada usa os registros e as características produzidos pelas seções anteriores.
3. Confira a matriz do modelo B na comparação principal. Nas linhas saudável e danificada, as contagens esperadas são respectivamente **103 / 77** e **90 / 450**. Na comparação exploratória, B deve alcançar **82,9% de acurácia**.

## Como revisar

| Pergunta da entrega | Onde conferir |
|---|---|
| O que cada modelo recebe? | A abertura lista as sete características temporais de A, as oito espectrais de B e a união usada em C. |
| Como garantimos que o teste contém registros novos? | A seção 6.1 mostra três linhas da tabela por janela e os IDs de teste em cada rodada. A seção 6.2 ajusta o padronizador e o classificador juntos, dentro do treino. |
| Qual domínio distingue melhor as condições? Combinar ajudou? | A seção 6.2 apresenta o algoritmo, os parâmetros, as quatro métricas, as matrizes e a acurácia por rodada. O gráfico de erros mostra onde B ganhou acertos em F2/F3 e quanto C perdeu nas repetições saudáveis. |
| Vale reduzir as características? | A seção 6.3 testa a hipótese da seção 4.5 com as mesmas rodadas. |
| Qual conjunto escolher para um registro novo? | A conclusão (6.4) relaciona a escolha de B ou C aos erros observados e delimita o que os 12 registros permitem concluir. |

As quatro figuras da seção 6 usadas no [relatório final](../../relatorio/conference_101719_v2.pdf) estão no [repasse do Overleaf](../entrega-final/). A figura das matrizes dos conjuntos reduzidos corresponde à saída gráfica da seção 6.3.
