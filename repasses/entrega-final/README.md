# Entrega final · roteiro para o grupo

1. **Pergunta.** O espectro ajuda a reconhecer dano quando a intensidade da vibração se parece com a de uma hélice saudável? A seção 6 testa essa hipótese em janelas de 1 s do piezo.
2. **Teste.** São 12 registros SP3/C1 e 720 janelas. Cada rodada reserva quatro registros inteiros para teste, um saudável e um de cada grupo de falha. Comparamos A (sete características temporais), B (oito espectrais) e C (as quinze) com a mesma regressão logística e padronização ajustada apenas no treino.
3. **Resultado principal.** B acertou 553 janelas e superou A nas três rodadas. Em F2 e F3, passou de 244 acertos de A para 356, entre 360 janelas. Em F1, onde a intensidade costuma aumentar, A acertou mais que B (121 contra 94). Combinar os domínios em C trouxe nove detecções adicionais de dano e 16 falsos alarmes a mais que B.
4. **Escolha e limite.** Entre os conjuntos principais, escolheríamos B. Prever dano em todas as janelas já daria 75% de acurácia, mas B reconhece 103 das 180 saudáveis. Na análise exploratória, B com três características chegou a 82,9%. São os mesmos registros que orientaram essa seleção, e a tensão da bateria varia entre as condições. O próximo teste precisa de registros novos com tensões comparáveis.

## Como aplicar e conferir

- **Colab.** A versão atual da seção 6 está no [segundo repasse](../secao6-classificacao/). Ele traz as células e as instruções para atualizar a seção uma única vez. A seção 6.1 mostra exemplos por janela e a divisão por registro. A 6.2 compara os modelos e os erros por registro, a 6.3 testa os conjuntos reduzidos e a 6.4 conclui.
- **Overleaf.** Use [o fonte da segunda versão](../../relatorio/conference_101719_v2.tex) como documento principal. Essa versão inclui as contribuições dos integrantes após as referências. Mantenha as figuras da primeira etapa na pasta `figuras/` e adicione as quatro imagens `final_*.png` deste repasse. A figura `final_matrizes_reduzidas.png` é a saída gráfica da seção 6.3 do notebook.
- **Conferência.** O PDF local tem seis páginas. Na tabela principal, B deve ter acurácia de 0,768 e F1-score de 0,843. As linhas de sua matriz de confusão devem ser 103 e 77 (saudável) e 90 e 450 (danificada).

### Onde conferir cada exigência do enunciado

| Item | Evidência no notebook |
|---|---|
| 3.1 · Dados e preparação | Seção 1. Seleção SP3/C1, tabela de registros e rótulos, verificação do piezo e janelas com ID de origem. |
| 3.2 · Tempo | Seção 2. Sinais comparáveis, sete medidas, tabelas e distribuições, interpretação da média e da relação entre RMS e potência. |
| 3.3 · Frequência | Seção 3. FFT, normalização, picos, quatro bandas, centroide e entropia, gráficos, resolução e aliasing. |
| 3.4 · Comparação | Seção 4. Janelas com RMS semelhante, relação do pico com a tensão da bateria e redundância das características. |
| 3.5 · Classificação | Seções 4 e 6. Tabela por janela, registros de cada teste, mesma regressão logística para A/B/C, três matrizes, quatro métricas, interpretação dos erros por grupo e por registro. |
| 3.6 · Pergunta adicional | Seção 5. Diferenças de intensidade e distribuição espectral entre os eixos da IMU. |
