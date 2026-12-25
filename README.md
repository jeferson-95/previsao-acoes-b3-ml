# Previsão de ações da B3 com Machine Learning

**Versão de teste.** Projeto de estudo sobre uma pergunta: indicadores de preço e volume ajudam a prever se uma ação estará mais alta daqui a 5 pregões?

> Pesquisa. Não é recomendação de investimento nem promessa de retorno.

## O que o notebook faz
[previsao_acoes_ml.ipynb](previsao_acoes_ml.ipynb), em etapas:

1. Baixa cotações diárias do Yahoo Finance.
2. Cria 55 variáveis (tendência, retornos, volatilidade, candle e volume).
3. Separa treino e teste em ordem de tempo, com intervalo de segurança.
4. Compara classificadores e regressões, escolhidos só por validação dentro do treino.
5. Simula as decisões sem operações sobrepostas e compara com comprar e segurar.

## Resultado (PETR4, teste de 12/12/2025 a 01/12/2026, sem custos)

| | Classificador | Regressão | Comprar e segurar |
|---|---|---|---|
| Retorno | −6,5% | −9,3% | +31,0% |
| Operações | 33 | 38 | 48 janelas |
| Pior queda | −35,8% | −39,1% | −28,9% |

O classificador escolhido (Regressão Logística) acertou 48,1% das direções, contra 54,4% de quem sempre chuta a mesma resposta. **Neste período não há evidência de que os modelos prevejam melhor que o acaso.** São 239 dias de teste, mas só 48 janelas independentes.

## Como rodar
```bash
pip install -r requirements.txt
jupyter notebook previsao_acoes_ml.ipynb   # ou abra no VS Code
```
Os números podem mudar um pouco se o Yahoo revisar o histórico.
