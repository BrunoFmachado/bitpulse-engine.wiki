# Regras de Negócio (RdN)
* **RdN1 - Propagação Reativa:** Ao interagir com o circuito, qualquer alteração de estado em uma entrada deve ser refletida imediatamente nas saídas, respeitando o comportamento lógico dos componentes.
* **RdN2 - Sincronismo de Clock:** Em atividades que envolvam memória, a alteração de estado só deve ocorrer na borda do pulso de clock global.
* **RdN3 - Tratamento de Estados Flutuantes:** O sistema deve impedir que o usuário deixe entradas desconectadas, sinalizando um erro visual para garantir que a simulação seja determinística.