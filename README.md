# Detector de fraudes do Banco Elas

Modelo de classificação para identificar transações fraudulentas antes que o dinheiro saia da conta da cliente. Projeto 3 da trilha de Dados e IA do bootcamp Elas Tech (PagBank e SoulCode), desenvolvido pela Equipe 8.

## Contexto

O Banco Elas precisa barrar transações suspeitas no momento em que são realizadas. A base de dados reúne 1.298 transações simuladas entre maio e outubro de 2026, das quais cerca de 4% são fraudes. Cada equipe recebeu uma base com um tipo de golpe diferente, e o objetivo foi descobrir o padrão do golpe, treinar um modelo capaz de reconhecê-lo e disponibilizá-lo por meio de uma função de previsão.

Os dados são sintéticos, gerados para fins didáticos, e não correspondem a clientes ou contas reais.

## Principais resultados

- **Padrão principal:** esvaziamento da poupança. Todas as 35 transferências de contas poupança que levaram mais de 80% do saldo são fraudes.
- **Padrão secundário:** contas correntes com 9 ou mais operações em 24 horas, com cerca de metade das transações fraudulentas.
- Os dois padrões explicam 47 das 51 fraudes da base limpa.
- **Modelo escolhido:** Random Forest, com recall de 0,825 e precisão de 1,000 na validação cruzada estratificada (5 divisões).
- A variável criada na investigação, `prop_saldo` (valor dividido pelo saldo anterior), elevou o recall da Árvore de Decisão de 0,645 para 0,824.

| Modelo | Precisão | Recall |
|---|---|---|
| Modelo de referência (classe mais frequente) | 0,000 | 0,000 |
| Árvore de Decisão (profundidade 4) | 0,916 | 0,824 |
| **Random Forest** | **1,000** | **0,825** |
| Random Forest com pesos balanceados | 1,000 | 0,705 |
| Regressão Logística com padronização | 0,829 | 0,685 |

Resultados de validação cruzada estratificada com 5 divisões. O modelo de referência foi avaliado no conjunto de teste.

## Metodologia

O notebook segue as cinco etapas propostas no projeto.

1. **Limpeza dos dados.** Diagnóstico e tratamento de cinco problemas: linhas duplicadas, grafia inconsistente em `tipo_transacao`, valores ausentes indevidos, idades impossíveis e valores negativos. Os campos de destino vazios em saques e depósitos foram mantidos e codificados como "não se aplica", pois não são erros. Cada tratamento é uma função, e todas são reunidas em `limpar(df)`.
2. **Investigação do padrão do golpe.** Formulação de 11 hipóteses, análise exploratória, comparação de taxas de fraude por grupo, criação da variável `prop_saldo` e teste de Mann-Whitney para confirmar o achado principal.
3. **Primeiro modelo.** Árvore de Decisão comparada a um modelo de referência. As regras aprendidas pela árvore reproduzem os dois padrões identificados na investigação.
4. **Comparação e validação.** Validação cruzada entre Árvore de Decisão e Random Forest, teste da contribuição da `prop_saldo` e escolha do modelo com base no custo de cada tipo de erro.
5. **Disponibilização.** O modelo final é salvo com `joblib`, e a função `prever` aplica as mesmas transformações do treino a uma nova transação.

Os desafios bônus incluem a análise do limiar de decisão e a comparação com outros modelos.

## Função de previsão

A função `prever` recebe uma transação em formato de dicionário e retorna a probabilidade de fraude e uma decisão em três níveis, definidos pela análise de limiares:

| Probabilidade | Decisão |
|---|---|
| A partir de 0,5 | Bloquear a transação |
| Entre 0,3 e 0,5 | Pedir confirmação adicional à cliente |
| Abaixo de 0,3 | Liberar a transação |

Na validação, reduzir o limiar de 0,5 para 0,3 identificou 2 fraudes a mais com 4 alarmes falsos. O nível intermediário permite aumentar a detecção sem bloquear clientes honestas.

## Estrutura do repositório

```
.
├── README.md
└── ml/
    ├── banco_elas_equipe_8.ipynb   # notebook completo
    ├── transacoes_equipe_10.csv    # base de dados da equipe
    ├── modelo_fraude.joblib        # modelo treinado (Random Forest)
    ├── colunas.joblib              # colunas usadas no treino, na ordem esperada pelo modelo
    └── requirements.txt            # dependências
```

## Como executar

1. Abra o notebook no Google Colab pelo botão no topo desta página ou no Jupyter.
2. Execute todas as células em ordem. No Colab: *Ambiente de execução > Reiniciar e executar tudo*.

A base de dados é carregada diretamente deste repositório, sem necessidade de upload. Para execução local, instale as dependências com:

```bash
pip install -r ml/requirements.txt
```

## Tecnologias

Python, pandas, NumPy, Matplotlib, seaborn, SciPy, scikit-learn e joblib.

## Limitações

- A base é simulada, e os padrões são mais nítidos do que seriam em dados reais.
- Há apenas 51 fraudes na base limpa, e 4 delas não seguem um padrão identificável.
- Em produção, o modelo precisaria ser monitorado, já que os golpes mudam com o tempo.

## Equipe 8

Eduarda, Ester, Janine, Mariana e Rebeca Nascimento.
