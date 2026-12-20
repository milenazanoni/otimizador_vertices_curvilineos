Otimizador de Vértices Curvilíneos
Plugin experimental para QGIS desenvolvido por
Milena Mendonça Pirola Zanoni.
Objetivo
Selecionar vértices ao longo de geometrias lineares,
buscando reduzir a complexidade da representação
e avaliar o afastamento geométrico em relação
à linha de referência.
Funcionamento
Recebe uma camada vetorial linear.
Distribui pontos candidatos ao longo das linhas.
Seleciona vértices por um procedimento recursivo.
Gera a linha simplificada.
Cria um buffer de tolerância.
Calcula indicadores de afastamento geométrico.
Entradas
Camada vetorial de linhas.
Espaçamento inicial dos pontos candidatos.
Tolerância geométrica experimental.
Saídas
Pontos candidatos.
Vértices selecionados.
Linha otimizada.
Buffer de tolerância.
Limitações
A ferramenta não garante a obtenção do número
mínimo absoluto de vértices.
O atendimento à tolerância deve ser verificado
nos resultados.
A ferramenta não comprova precisão posicional
nem conformidade cadastral perante o INCRA.
Autoria
Milena Mendonça Pirola Zanoni
