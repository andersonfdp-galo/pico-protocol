# PICO: Protocolo de Integridade e Continuidade Operacional

**Protocolo testado em campo para publicar trabalho em produção com vários agentes de IA sem perder o que já foi aprovado.**

O PICO nasceu de dois incidentes reais em que publicações feitas com agentes de IA apagaram ou regrediram trabalho aprovado. Ele define quem constrói, quem verifica, quem autoriza e qual evidência é exigida antes que algo chegue à produção.

> **"Não quero retrocesso quando trabalhamos para progredir."** (titular dos projetos)
>
> **"O titular não é o inspetor da armadura."** Construtores e verificadores garantem que ela esteja íntegra antes de permitir a passagem.

## As três lições
1. **Não regredir** o que já foi aprovado.
2. **Não publicar** o que não está no pacote aprovado.
3. **Não considerar removido** o que continua acessível no ar.

## Regras centrais
1. **Bloqueado por padrão.** Ausência de evidência é NO-GO.
2. **Ninguém se autocertifica.** Quem executa não se revisa.
3. **O titular decide; não verifica.** Agentes e mecanismos conferem hash, diff e leitura de volta.
4. **A autorização não compensa falha técnica.** Gate reprovado ou revisores divergentes = NO-GO.
5. **O rigor acompanha a reversibilidade, não o tamanho da mudança** (níveis R1 a R3).
6. **Ler de volta no destino real**, conferindo que o aprovado está no ar **e** que o removido não responde mais.

Detalhes em [`PROTOCOL.md`](PROTOCOL.md) (em inglês) e nos modelos da pasta `templates/`.

Licença: CC BY 4.0.
