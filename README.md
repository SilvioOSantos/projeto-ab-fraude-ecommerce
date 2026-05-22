# 🛡️ Detecção de Fraude em E-commerce: Simulação de Teste A/B (Champion vs. Challenger)

Este projeto implementa e avalia um sistema de detecção de fraudes em transações de cartão de crédito utilizando dados reais de e-commerce. A metodologia foi estruturada através de um **Teste A/B simulado**, comparando o motor de regras atual da empresa contra um modelo de Inteligência Artificial de alta performance.

## 🎯 Contexto de Negócio

Em grandes e-commerces, o desafio do time de riscos é duplo: barrar transações fraudulentas (evitando o prejuízo financeiro direto e o *chargeback*) sem bloquear clientes legítimos por engano (falsos positivos). 

Para medir a eficiência de uma nova solução antes de adotá-la integralmente, dividimos o tráfego da plataforma em duas frentes:
1. **Grupo A - Champion (90% do tráfego):** Controlado pelo motor de regras fixas tradicional.
2. **Grupo B - Challenger (10% do tráfego):** Avaliado pelo novo modelo preditivo baseado em Machine Learning.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

* **Linguagem:** Python 3.12
* **Ambiente:** VS Code & Jupyter Notebooks
* **Ingestão de Dados:** Kaggle API (Dataset: `kartik2112/fraud-detection`)
* **Manipulação e Análise:** Pandas e Numpy
* **Machine Learning:** LightGBM (Light Gradient Boosting Machine)
* **Validação:** Scikit-Learn (`train_test_split`)

---

## 📊 Arquitetura dos Motores de Decisão

### 1. O Motor Champion (Regras de Negócio)
Uma lógica heurística baseada no comportamento histórico de fraude do e-commerce. O sistema disparava um bloqueio automático se:
* A transação pertencesse a categorias críticas (`shopping_net` ou `entertainment`).
* **E** o valor do pedido fosse estritamente superior a R$ 500,00.

### 2. O Motor Challenger (Inteligência Artificial)
Um classificador **LightGBM** treinado para analisar os padrões ocultos e as correlações entre as seguintes variáveis:
* Valor da transação (`amt`)
* Geolocalização do cliente (`lat`, `long`) e do estabelecimento (`merch_lat`, `merch_long`)
* População da cidade do comprador (`city_pop`)
* Timestamp da transação (`unix_time`)

Devido ao desbalanceamento extremo do dataset (apenas **0.82%** das transações eram fraudes reais), o modelo foi calibrado utilizando pesos de classe balanceados (`class_weight='balanced'`).

---

## 🏆 Resultados do Teste A/B (Impacto Financeiro)

Após a simulação rodar sob uma amostra controlada de **200.000 transações**, os motores apresentaram os seguintes resultados financeiros:

| Métrica | Grupo A: Champion (Regras - 90% Tráfego) | Grupo B: Challenger (IA - 10% Tráfego) |
| :--- | :--- | :--- |
| **Tentativas de Fraude Voltadas ao Grupo** | R$ 760.344,72 | R$ 77.542,59 |
| **Prejuízo Evitado (Bloqueado)** | R$ 327.045,32 (**43.0%**) | R$ 77.453,52 (**99.9%**) |
| **Prejuízo Real (Fraude que passou)** | R$ 433.299,40 | R$ 89,07 |

### 📈 Conclusão do Experimento
O modelo **Challenger (IA)** superou o sistema tradicional em **56.9% de eficiência na captura de risco**, mitigando quase que a totalidade do prejuízo direcionado ao seu fluxo. 

**Recomendação Técnica:** O experimento atingiu significância e sucesso financeiro. A recomendação de negócio é efetuar o *rollout* (virada de chave) de 100% do tráfego do e-commerce para o modelo de Machine Learning.

---

## 📂 Como Executar o Projeto

1. Clone o repositório.
2. Certifique-se de ter configurado suas credenciais da API do Kaggle (`KAGGLE_USERNAME` e `KAGGLE_KEY`).
3. Instale as dependências necessárias:
   ```bash
   pip install pandas numpy lightgbm scikit-learn kaggle