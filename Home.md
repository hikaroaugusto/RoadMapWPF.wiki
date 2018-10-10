Atividades Realizadas
Setembro de 2018
'---------------------------------'
Projeto Batimento Corretora vs SAC
Motivação

Processo de batimento das carteiras que estão na Corretora contra a relação de carteiras que estão no SAC é bastante complexo e dispensioso
Todo o procedimento é feito manualmente o que abre margem para erros humanos, ainda mais considerando que sazonalmente recebemos um volume muito alto de carteiras
A automatização iria enxugar o processo e a atividade iria focar realmente na análise de casos extraordinários
'---------------------------------'
Projeto Batimento Corretora vs SAC
Requisitos mapeados:
Programa deve importar diversos arquivos, compor chaves que identifiquem as operações unicamente e fazer o batimento entre Corretora e SAC, apontando as operações que aparecem em um e não em outro e vice-versa.
É importante que, depois que executado, os arquivos resultantes tenham indicações das operações batidas com sucesso e as que não foram, e indicação do possível erro que ocorreu
Tratar peculiaridades possíveis indicando-as.
Em caso de postergações, mapear as operações que foram postergadas, no dia em que forem liquidadas, consultar o arquivo inicial em que constam as operações e incorporar no SAC, bem como pegar os valores atuais das operações com a liquidação.
Em caso de investimentos que possuem impostos, incorporar o valor de imposto para ser cravada a diferença com a Corretora.
Tratar casos mais extraordinários, como o lançamento de prêmios.
Gerar automaticamente o arquivo de Update, bem como o de atualização do mtcaixa em dias de postergação.
'---------------------------------'
Projeto Batimento Corretora vs SAC
Dificuldades encontradas:
Levantamento de requisitos bastante nebuloso, tanto pela inexperiência com o processo e mercado de capitais em geral, quanto da extração de partes importantes do processo pelos pares.
Mais necessidades sendo levantadas durante o desenvolvimento do projeto, o que provocou diversos reajustes que não necessariamente eram simples. 
Mudança de estruturas bases, como de qual relatório eram retiradas informações.
Desenvolvimento de muitas partes que exigiam novo layout pedido para o arquivo da Corretora, que ainda não foi viabilizado.

'---------------------------------'
Projeto Batimento Corretora vs SAC
Checklist do que já foi feito:

Importação de diversos arquivos, composição de chaves que identificam as operações unicamente e batimento entre Corretora e SAC, apontando o que tem na Cetip e não no SAC.
Em caso de postergações, mapeamos as operações que foram postergadas. No dia em que forem liquidadas, consultamos o arquivo inicial em que constam as operações e incorporamos no SAC, bem como pegamos os valores atuais das operações com a liquidação.
Geração automática do arquivo de Update, bem como o de atualização do mtcaixa em dias de postergação.

'---------------------------------'
Ajuste Batimento Cetip vs SAC
Motivação

Verificamos que o Update gerado estava discontando os ajustes necessários na soma dos valores de todas as operações por cliente, e não apenas em uma única operação.
Isso fazia com que o analista que rodava a macro, depois de fazer toda a análise sobre os resultados, ainda tivesse que conferir o update, abrir as operações do cliente e calcular sobre a operação mais conveniente o ajuste.
Pessoal do Guild foi notificado, mas não estavam encontrando o causador e/ou não tinham disponibilidade.
No final, algo que era para ser automático, requeria muito tempo. Ainda mais quando havia batimento de muitas carteiras no dia. Automatização fake vs verdadeira 

'---------------------------------'
Ajuste Batimento Cetip vs SAC

O que foi feito:

Através da análise do projeto, foi identificado um erro de lógica que, propositalmente, pegava o valor somado de todas as operações.
Foi modificada a consulta SQL, e agora é descontada a diferença na operação mais relevante, sempre obedecendo a ordem de preferência: Juros > Amortização > Correção Monetária.

Ganhos:
Relatório de Update é feito automaticamente, sem necessidade de qualquer ajuste manual.
Economia de tempo proporcional ao número de carteiras sendo liquidadas, mas facilmente ultrapassa 30 minutos de economia.

