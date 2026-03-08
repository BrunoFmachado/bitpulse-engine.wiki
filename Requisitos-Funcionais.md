# Requisitos Funcionais (RF)

| ID | Classificação | Descrição (Foco no Sistema) | Ref. |
| :--- | :--- | :--- | :--- |
| **RF1** | Funcional | O sistema deve processar a saída lógica de portas básicas em tempo real. | RdN1 / HdU1 |
| **RF2** | Funcional | O sistema deve decompor números decimais para o formato binário IEEE 754. | HdU2 |
| **RF3** | Não Funcional | A latência visual da simulação não deve ultrapassar 30ms. | RdN1 |

---
## Critérios de Aceitação (Gherkin)

### RF1 - Processamento de Porta AND
**Cenário:** Validar porta com todas entradas em nível alto
  **Dado** que o sistema possui uma porta AND com duas entradas
  **Quando** o usuário define a Entrada A como "1" e a Entrada B como "1"
  **Então** o sistema deve atualizar a saída para "1".

### RF2 - Conversão IEEE 754
**Cenário:** Converter decimal simples
  **Dado** que o usuário insere o valor "0.5"
  **Quando** acionar a conversão
  **Então** o sistema deve exibir o sinal "0", expoente "01111110" e mantissa "000...".