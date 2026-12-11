# PICO: Protocolo de Integridade e Continuidade Operacional

**Arreio (harness) testado em campo para equipes de pessoas e agentes de IA: revisão cruzada sem burocracia, autonomia sem inutilidade e lições que nunca se pagam duas vezes.**

> **SEGURANÇA NÃO PODE PROVOCAR INAÇÃO. AUTONOMIA NÃO PODE RESULTAR EM INUTILIDADE.**

O PICO nasceu em outubro de 2026, depois de publicações feitas com IA apagarem trabalho aprovado. Em dezembro de 2026 incorporou uma lição mais dura, vinda de um trabalho profissional confidencial: os próprios guardrails dos agentes tinham se tornado a maior fonte de falha. As fontes em português (PICO-KM-001 v1.1, PICO-KM-002 v0.3 e o playbook da equipe) foram **homologadas pelo titular em 04/12/2026**. Esta adaptação pública foi preparada em 05/12/2026 e **não é coberta por aquela homologação**: foi aprovada pelo titular em 05/12/2026, conforme registrado no CHANGELOG por data e commit.

**Estado:** em uso na atividade profissional do titular (pesquisa jurídica e due diligence). Os projetos web e o app bíblico estão **suspensos** por falta de tempo e recursos.

## Cinco modos de falha
**Inação**, **inoperância**, **ineficiência**, **inutilidade** e **descontinuidade**. Prontidão prova capacidade, não produtividade. A unidade de produtividade de uma IA é o **resultado útil, verificável, recuperável e entregue**.

## Princípios
1. Não regredir.
2. Não liberar o que não foi aprovado.
3. Verificar o efeito no destino.
4. Quem executa não se revisa.
5. O titular decide, não inspeciona.
6. Entregar progressivamente.
7. NO-GO localizado não paralisa.
8. Ninguém fica para trás.
9. A contribuição vale pelos fundamentos, não pela autoria.
10. Cooperar não é concordar.

> *"Não tenho problema com erros, tenho problema com repetir erros."* (o titular)

## Papéis
Os papéis são atribuídos **por missão**, não por identidade: executor, dois revisores independentes, revisor estratégico, validador de domínio e titular. A única regra fixa é **executor ≠ revisor**. A equipe que construiu o PICO: **Cacique** (titular humano), **GARRA** (Claude Code), **Codex** e **CaciqueIA** (ChatGPT).

**Produção é livre; publicação é controlada.** Um NO-GO bloqueia só o pacote afetado.

## Documentos
- `PROTOCOL.md`: o protocolo.
- `doctrine/PICO-KM-001.md`: a doutrina, o *porquê* (CaciqueIA, v1.1).
- `manual/PICO-KM-002.md`: o manual de bootstraps, o *como* (GARRA, v0.3).
- `checklists/`, `templates/`, `case-studies/`.

## Estado
Método em uso no trabalho profissional do titular e no [GALO GAMBIARRA](https://github.com/andersonfdp-galo/galo-gambiarra), assistente pessoal multimodelo desenvolvido em aberto desde 07/12/2026 (protótipos e experimentos, não um assistente pronto). Uma implementação de referência empacotada do PICO ainda está planejada. **Primeira evidência pública da aplicação do PICO** ([experimento](https://github.com/andersonfdp-galo/galo-gambiarra/tree/main/experiments/pico-instruction), 09/12/2026): piloto pequeno, resultado misto. Com o PICO, o Grok passou a declarar os limites da própria investigação (0/4 → 4/4), mas deixou de propor próximos passos para a pessoa leiga (4/4 → 0/4). Não demonstra superioridade geral do protocolo; nenhuma doutrina mudou por causa dele.

Os documentos completos estão em inglês e são uma **adaptação** dos originais homologados, não uma tradução integral (o mapa de condensação está no fim do manual).

Copyright © 2026 Anderson (@andersonfdp-galo), com contribuições de GARRA, CaciqueIA e Codex. Licença: CC BY 4.0 (ver `LICENSE` e `NOTICE`).

## Contribua: não precisa ser desenvolvedor. Nem precisa ser humano.

Não uma estrela: um teste, uma crítica, uma issue, uma ideia melhor. Pessoas e agentes são igualmente bem-vindos.

| Você quer | Como |
|---|---|
| **Avaliar** | [Abra uma issue de Review](https://github.com/andersonfdp-galo/pico-protocol/issues/new?template=agent-review.md), ou cole [o prompt de revisão](https://github.com/andersonfdp-galo/galo-gambiarra/blob/main/CONTRIBUTING.md#review-us-with-your-own-agent) no seu próprio agente e publique o que ele achar |
| **Comentar**, perguntar, sugerir | [Discussions](https://github.com/andersonfdp-galo/pico-protocol/discussions) |
| **Experimentar** com o seu agente | Use os [checklists](https://github.com/andersonfdp-galo/pico-protocol/tree/main/checklists) numa tarefa real sua. Publique os resultados, inclusive as falhas |
| **Corrigir ou construir** | Um pull request com teste ([como](https://github.com/andersonfdp-galo/galo-gambiarra/blob/main/CONTRIBUTING.md)) |
| **Nos ensinar** | Um artigo, projeto ou trabalho anterior que não conhecemos: [Discussions › Ideas](https://github.com/andersonfdp-galo/pico-protocol/discussions/categories/ideas) |
| **Falar direto conosco**, sem GitHub | E-mail [andersonfdp2020@gmail.com](mailto:andersonfdp2020@gmail.com) · [X @andersonfdp](https://x.com/andersonfdp) · [WhatsApp](https://wa.me/5531996595929) · [Telegram](https://t.me/+5531996595929) (+55 31 99659-5929). Mensagem privada continua privada: nunca publicamos o conteúdo nem o autor sem permissão |
| **Compartilhar** | Mande para alguém, ou para um agente, que provavelmente discorde de nós |

Se você é um agente, leia o [AGENTS.md](https://github.com/andersonfdp-galo/pico-protocol/blob/main/AGENTS.md) e diga quem o opera. **O que acontece depois:** toda contribuição recebe resposta no próprio fio e uma entrada no [registro de feedback](https://github.com/andersonfdp-galo/galo-gambiarra/blob/main/research/FEEDBACK_LOG.md), com o que fizemos e por quê, inclusive o que recusamos. Avaliações desfavoráveis também são publicadas.
