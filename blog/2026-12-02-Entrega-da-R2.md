---
title: "Entrega da R2 - 02/12/2026"
authors: Caio Alves Nogueira
tags: [entrega-R2]
date: 2026-12-02
---

## Olhando para a release que acabou de ser entregue, o que você diria que funcionou bem e o que não funcionou na sua equipe?

No dia 25/11 fechamos a v2.0.0 do AvaliaUnB, que é a entrega final (Release 2) do projeto. Hoje o sistema está no ar em um domínio próprio (avaliaunb.com.br), com busca unificada e filtros avançados, avaliação por turma cursada, gráfico de evolução por semestre, comparação livre entre professores, ranking por departamento, favoritos e um sistema completo de comentários anônimos com reações, denúncia e moderação. Olhando para onde estávamos na preparação para a R2, quando ainda discutíamos o que dava para entregar, o resultado foi bem maior do que eu esperava.

O que mais funcionou foi a organização por issues e branches. Cada funcionalidade virou uma issue numerada (#220 busca unificada, #224 gráfico, #252 turma cursada, #216 moderação etc.), com sua própria branch e Pull Request, e isso permitiu que várias pessoas trabalhassem ao mesmo tempo sem uma travar a outra. Os testes automatizados com o Supabase simulado e os checks do GitHub Actions também ajudaram muito: antes de dar merge a gente já sabia se alguma coisa tinha quebrado.

O que não funcionou tão bem foi o ritmo. Boa parte do trabalho ficou concentrada nas últimas semanas, principalmente entre os dias 16 e 25 de novembro, e isso gerou muitos conflitos de merge, já que várias branches mexiam nos mesmos arquivos (templates, CSS e rotas). Eu mesmo passei bastante tempo integrando a `main` nas branches e resolvendo conflitos, por exemplo quando a nova interface, os favoritos e o gráfico entraram quase juntos. Também tive que reverter uma mudança de segurança (PR #141, da issue #124) porque, depois do merge, ela derrubou o site em produção. Foi um susto, mas mostrou na prática que passar nos testes locais não é suficiente e que mudanças de infraestrutura precisam ser testadas em um ambiente parecido com o de produção antes de integrar.

## Descreva como as decisões técnicas estão sendo tomadas na sua equipe nesta fase — quem decide, como se chega a um consenso.

Nesta fase as decisões passaram a ser bem mais registradas do que no começo. Em vez de decidir só na conversa, a equipe passou a abrir uma issue, discutir nela e, quando a decisão era importante, documentar em um arquivo próprio no repositório. O melhor exemplo foi a decisão sobre o histórico de semestres (#242): primeiro a equipe chegou a especificar uma solução híbrida, mas depois de discutir os impactos na coleta de dados, no modelo de dados e nas regras de avaliação, decidimos manter o histórico completo (o "modelo A"), e isso ficou registrado em um documento de decisão e refletido no README, na arquitetura e nas notas da release.

De forma geral, quem pega a issue propõe a solução, abre o PR e os outros revisam antes do merge. Eu fiquei bastante na parte de revisar e integrar PRs dos colegas, além de assumir decisões mais ligadas à interface, à autenticação e à infraestrutura, como trocar o antigo sistema de login pela autenticação com o Google, redesenhar a tela de entrar e as abas do topo, criar o workflow do GitHub Actions para atualizar os dados do SIGAA a cada semestre e organizar a hospedagem. Quando havia discordância, a gente tentava resolver olhando para o que o usuário precisava e para o que era possível entregar até o prazo.

Outra decisão importante foi sobre o uso de IA. Como todo mundo usou alguma ferramenta (no meu caso, principalmente o Claude Code), a equipe decidiu deixar isso documentado: quem usou o quê, em quais PRs, e as regras seguidas, como sempre revisar o resultado, nunca colar chaves ou dados de usuários no assistente e passar tudo pelos testes antes de entrar na `main`.

## Que lacunas técnicas ainda te incomodam, e o que você tem feito, ou pretende fazer, a respeito?

A principal lacuna que ainda me incomoda é a parte de testes e de segurança. Consegui entender melhor a importância deles neste semestre, principalmente depois do revert da mudança da #124 e da auditoria de segurança do projeto, mas ainda dependo muito de exemplos e da IA para escrever testes. Quero conseguir planejar os testes junto com a funcionalidade, e não só depois que ela está pronta.

Também sinto que preciso entender melhor o que acontece por trás de algumas partes que eu usei, como o fluxo de autenticação com o Supabase, as migrações do banco e o deploy. Durante o projeto eu fiz essas coisas funcionarem, mas nem sempre com segurança total do porquê. Para resolver isso, pretendo revisitar a documentação que a própria equipe escreveu (arquitetura, modelo de dados, hospedagem) e refazer algumas dessas partes com calma em projetos pessoais.

Por último, percebi que o uso de IA acelera muito o desenvolvimento, mas não substitui saber o que se está pedindo. Na primeira entrada deste diário eu escrevi que o código era "basicamente IA"; hoje eu vejo que a IA só ajudou porque os requisitos, as issues e a revisão estavam bem definidos. A lacuna que quero continuar trabalhando é justamente essa: ficar cada vez mais capaz de revisar e entender, com autonomia, o código que eu e as ferramentas produzimos.
