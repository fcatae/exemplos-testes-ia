SYSTEMS ENGINEERING — Discovery Best Practices

Sobre este documento
Este documento consolida as principais boas práticas para a fase de discovery em projetos de Systems Engineering (SE). O objetivo é servir como referência rápida para engenheiros que conduzem elicitação de requisitos, análise de stakeholders e definição de escopo de sistemas.
O discovery é a fase mais crítica de qualquer projeto de SE. Erros cometidos aqui se multiplicam ao longo do ciclo de vida do sistema — e corrigir um requisito mal definido na fase de design pode custar 10x mais do que corrigi-lo durante o discovery.

1. Definição do Problema
Um bom problem statement é a âncora de todo o projeto. Ele deve ser preciso, delimitado e separado de qualquer proposta de solução.
Checklist do Problem Statement

O problema está descrito em termos de impacto observável, não de sintoma técnico.
Os afetados (pessoas, sistemas, processos) estão identificados.
O impacto é mensurável — existe uma métrica de sucesso definida.
O escopo está delimitado: o que está dentro e fora do problema.
Soluções propostas pelos stakeholders foram separadas do problema original.


💡 Se o cliente chega com uma solução pronta ("quero um sistema X"), faça a pergunta: "Que problema você está tentando resolver com isso?" Repita até chegar na necessidade real.


2. Análise de Stakeholders
Stakeholder analysis vai além de listar quem aprova o projeto. O objetivo é mapear interesses, influência e potenciais conflitos antes que eles apareçam como surpresas.
Categorias de Stakeholders

Primários: Usuários diretos do sistema em operação.
Secundários: Partes que influenciam requisitos sem operar o sistema (reguladores, financiadores).
Negativos: Partes que podem ser impactadas negativamente — frequentemente ignoradas.
Decisores: Partes com poder de veto ou aprovação formal.

Regras para uma boa análise

Mapear conflitos de interesse entre stakeholders explicitamente e por escrito.
Nunca assumir que todos os stakeholders têm os mesmos objetivos.
Identificar quem tem poder informal — influenciadores não aparecem no organograma.
Validar o mapeamento com ao menos duas fontes independentes.


💡 Conflitos entre stakeholders não resolvidos no discovery viram mudanças de escopo no meio do projeto. Documente e force resolução antecipada.


3. Elicitação de Requisitos
A elicitação não é uma entrevista livre. Requer técnicas estruturadas e uma distinção clara entre necessidades, requisitos e restrições.
Técnicas recomendadas

Entrevistas baseadas em ConOps — estruture perguntas em torno de cenários operacionais reais.
Workshops com MoSCoW — Must have / Should have / Could have / Won't have.
Análise de sistemas legados — entenda por que o sistema atual não resolve o problema.
Cenários de falha — pergunte o que precisa falhar para o sistema falhar sua missão.

Distinções fundamentais

Necessidade ≠ Requisito. Necessidade é o problema; requisito é o que o sistema deve fazer.
Requisito ≠ Solução. "Usar banco relacional" é solução, não requisito.
Requisito funcional ≠ Não-funcional. Elicite NFRs (desempenho, segurança) logo no início.


💡 Requisitos não-funcionais descobertos tarde são os mais caros de incorporar. Reserve tempo explícito para elicitá-los na primeira rodada de entrevistas.


4. ConOps — Concept of Operations
O ConOps é o artefato mais importante do discovery. Ele descreve como o sistema será operado do ponto de vista do usuário — sem entrar em soluções técnicas.
Elementos obrigatórios do ConOps

Contexto e missão do sistema — por que ele existe.
Modos de operação: normal, degradado e emergência.
Atores externos e suas interações com o sistema.
Restrições operacionais — ambiente, regulação, capacidade.
Cenários de uso end-to-end — fluxo completo da perspectiva do usuário.


💡 O ConOps deve ser escrito em linguagem de negócio, não técnica. Se um operador não consegue ler e validar, ele está errado.


5. Validação de Requisitos
Todo requisito deve passar por um critério de qualidade antes de entrar na baseline. Use o modelo SMART adaptado para SE.
CritérioPergunta-chaveSinal de problemaEspecíficoHá ambiguidade?Palavras como "adequado", "suficiente", "rápido" sem definição.MensurávelTem critério de aceite?Não é possível testar se foi atendido.RealizávelÉ viável nas restrições?Sem análise de viabilidade registrada.RastreávelTem origem conhecida?Não se sabe qual stakeholder gerou o requisito.VerificávelComo será testado?Não existe método de verificação definido.

💡 Mantenha um TBD Tracker — lista de requisitos "a definir", com dono e prazo. TBDs não rastreados são a principal causa de retrabalho nas fases seguintes.


6. Artefatos de Saída do Discovery
O discovery está concluído quando os seguintes artefatos estão produzidos, revisados e aprovados em SRR (System Requirements Review).
ArtefatoFinalidadeProblem StatementDefine o problema real, desacoplado de qualquer solução.Stakeholder RegisterMapa de influência, interesse e conflitos identificados.ConOpsVisão operacional do sistema em linguagem de negócio.Context DiagramDelimita as fronteiras e interfaces externas do sistema.StRSStakeholder Requirements Spec — necessidades validadas.SyRSSystem Requirements Spec — derivados do StRS, verificáveis.Assumptions LogPremissas documentadas com dono e status de validação.TBD TrackerControle de itens em aberto com prazo e responsável.

7. Armadilhas Comuns

Confundir solução com requisito desde o início do discovery.
Elicitar apenas de stakeholders acessíveis, ignorando os mais críticos.
Deixar premissas implícitas — o que não está escrito vai falhar.
Pular o ConOps por "falta de tempo" e ir direto para requisitos técnicos.
Fechar a baseline de requisitos com TBDs não rastreados.
Não realizar SRR formal — aprovação informal não gera compromisso.
Ignorar requisitos não-funcionais até fases avançadas do design.


💡 A maior armadilha é a falsa sensação de que o discovery está completo. Se há TBDs sem dono ou premissas sem validação, o discovery ainda não terminou.
