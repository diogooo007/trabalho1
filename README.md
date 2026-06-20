🧩 Modos do Copiloto (Ask, Edit, Plan, Agent e Study)
dio/eu IA Incitar

O Copiloto oferece diferentes modos de interação para você escolher como quer trabalhar: desde tirar dúvidas sem mexer no código , até editar trechos específicos , planejar mudanças maiores ou delegar tarefas mais complexas com um modo mais exclusivo. A ideia é simples: você seleciona o modo que melhor combina com seu objetivo no momento e ganha velocidade com mais controle.

❓ Pergunte
O modo Ask é para fazer perguntas e entender coisas, sem alterar seu código . Você pode perguntar sobre um arquivo específico, um erro, uma função, um stack trace ou até conceitos gerais.

O Copiloto lê o contexto do projeto (arquivos abertos, seleção, etc.) e responde como um “mentor técnico” , explicando o que está acontecendo e por quê. Ele não modifica nada — só analisa e explica.

📄 Sugestão: prompts/prompt-ask.md

✏️ Editar
O modo Edit serve para alterar o código existente . Você seleciona um trecho (ou um arquivo inteiro), descrevendo o que deseja mudar, e o Copiloto aplica o modificado diretamente.

Ideal para:

refatorações
Grupo de lógica
melhoria de desempenho
mudança de estilo
conversão de
adicionar registros
tratar erros
Aqui o foco é: “pegue isso que já existe e transforme” .

📄 Prompt: prompts/prompt-edit.md

🧭 Plano
Quando você pede algo mais complexo, o Copiloto pode entrar em um modo de planejamento , onde ele pensa e descreve os passos antes de sair da codificação .

Ele:

divida o problema em etapas
explica o que vai fazer
só depois executa
Isso é muito útil para grandes mudanças , novos recursos ou quando você quer validar a abordagem antes de mexer no código.

📄 Sugestão: prompts/prompt-plan.md

🤖 Agente
O Agente é o modo mais “autônomo”. Ele pode navegar pelo projeto , criar arquivos , modificar múltiplos pontos e manter o contexto entre passos , como se fosse um dev júnior trabalhando com você.

Você dá um objetivo (ex.: “implementar login com JWT”) e ele decide o que precisa ser feito em vários arquivos para chegar lá.

📄 Prompt: prompts/prompt-agent.md

📚 Estudar
O modo Study é focado em aprendizagem ativa , não só em chegar à resposta ou ao código final.

Em vez de simplesmente explicar ou executar, ele:

ensina e guia o
Destaca conceitos e trade-offs
faz perguntas reflexivas
Avançar em progressão gradual de dificuldade
Funciona quase como um tutor particular .

📄 Sugestão: prompts/prompt-study.md

🧠 Resumo mental rápido
Pergunte → entender
Planejar → planejar antes de agir
Editar → mudar código
Agente → executar grandes tarefas sozinho
Estudo → compreensão ativa
