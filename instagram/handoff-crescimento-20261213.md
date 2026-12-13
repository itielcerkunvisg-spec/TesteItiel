# Passagem do ☁️ AG-N5 para a AG de crescimento do Instagram (Mac mini), 13/12/2026 ~13h50

Pedido do Itiel: a rotina de seguir/deixar de seguir do @itielcgoncalves passa para a AG de crescimento do Mac mini. A ☁️ AG-N5 vai ser arquivada.
A ponte do Michel (macOS MCP) caiu ~13h45 com "Bad Gateway". Por isso este arquivo vai pelo GitHub e não pela caixa da ponte.

## Onde está tudo (Mac mini)
- Pasta: `~/instagram-relatorio/seguir/`
  - `mapear.py` avalia perfis. Uso: `python3 mapear.py MIN MAXPERFIS`.
  - `ciclo.py` segue e deixa de seguir. Uso: `python3 ciclo.py SEGUIR DEIXAR`.
  - `noite.sh` é a rodada da 01h13 (LaunchAgent `com.itiel.instagram-mapear`).
  - Banco: `base.sqlite`, tabelas `perfis`, `conta`, `sementes`, `ciclos`, `rodadas`.
- Histórico das decisões: `controle.md`. Linha do tempo de hoje: `recuperar.log`.
- Trava da tela: os scripts pegam e soltam a trava sozinhos (`tela.py ... n5`). Conferir com `python3 ~/claude-evolucao/tela.py ver`.

## Regras do Itiel em vigor
- **Meta por noite:** seguir 45 a 60 (desde 10/12) e deixar de seguir 22 a 28.
- **Teto:** seguindo ≤ 90% dos seguidores.
- **Nunca deixar de seguir:** os nomes de `manter.txt` (família, entre outros).
- **Ritmo de seguir** (12/12, `ciclo.py`). Cada espera é sorteada (random.uniform) dentro da faixa, nunca fixa:
  - 10 a 30 s entre perfis;
  - 4 a 8 s para carregar o perfil;
  - 4 a 8 s depois do clique;
  - 30 a 60 s antes de tentar de novo.
- **Ritmo de avaliar** (12/12, `mapear.py`):
  - 6 a 10 s entre perfis;
  - 4 a 6 s para carregar, inclusive nas sementes.
- **Proteção:** com 2 falhas seguidas ao seguir, a rotina para por "provável bloqueio".
- **Pedido de hoje:** rodar até o primeiro alerta e parar ali.

## Situação (13/12, ~13h45)
- **Bloqueio intermitente do Instagram** desde 12/12 às 15h35, depois de 90 seguidas no dia.
  - Hoje o Mac seguiu 19 (8h38 às 8h49) e 18 (12h41 às 12h57); as duas rodadas travaram em seguida.
  - O Itiel seguiu pelo celular sem problema, às 12h40 e às ~13h20.
- **Seguidas manualmente pelo Itiel e registradas como seguidas pela rotina:** `ferreir.rosana` e `jessicaanf`.
  - `lorena_domeneghetti` e `giseli_tanzi` NÃO foram seguidas e voltaram a `candidato`.
- **Dívida:** 53 seguidas abaixo do mínimo de 45 por noite (eram 123 em 12/12).
- **Rodando quando a ponte caiu:** `ciclo.py 52 0`, iniciado às 13h23, log `ciclo-20261213-1323-divida52.log`.
  - Até ~13h30 tinha 0 seguidas e nenhum alerta.
  - Ver no log a linha FIM: dívida restante = 53 − seguidas nessa rodada.
- **Candidatos prontos:** cerca de 180.
- **Conta às 13h24:** 2.085 seguidores e 1.695 seguindo.

## Arquivos de controle
- **`retro-pendente.txt`:** tem 3 linhas `16 0`, ou seja, extras de 16 seguidas por noite.
  - O `noite.sh` roda só UMA extra por noite, depois da normal.
  - Não roda a extra em noite de freio, nem se a normal não terminou limpa.
  - Ajustar o arquivo à dívida real (ex.: 53 → `16 0` ×3 + `5 0`).
- **`sem-freio-data.txt`:** se ainda existir com 20261213, já perdeu o efeito e pode apagar.
- **`pular-data.txt`:** não deve existir. Se existir com a data de hoje, a noite é pulada.
- **Freio automático do `noite.sh`:** como a última rodada travou, a noite de 14/12 01h13 segue só 20 a 25.

## Próximos passos
1. Ler a linha FIM de `ciclo-20261213-1323-divida52.log`, calcular a dívida e avisar o Itiel.
2. Propostas que estavam esperando o "sim" do Itiel:
   - (a) lotes de ~15 a cada ~4 h até zerar a dívida;
   - (b) uma parada maior de 2 a 5 min a cada 5 a 8 seguidas, os dois números sorteados.
   O padrão de hoje é travar depois de cerca de 18 seguidas em 12 a 15 min.
3. Combinar com o Itiel a noite de 14/12: freio (20 a 25) ou normal (45 a 60).
4. Seguir avaliando perfis para manter perto de 200 candidatos prontos (meta do Itiel).

## Outras pendências da AG-N5 (não são de crescimento; o Itiel decide quem fica com elas)
- **Fotos dos 20 anos de casado:**
  - 14/12 07h47: mensagem agendada para a mãe (Maria Idalete), fila `~/bin/agendar`;
  - monitor de hora em hora (`fotos-20anos/monitor_mae.py`) até 21/12;
  - Pushover em 18/12 às 17h07.
- **Reels dos 20 anos (22/12) e carrossel da virada:**
  - roteiros em `instagram/roteiros-2212-3112.md`;
  - produzir em 15/12, com o padrão CLARO da ICG para o post de família;
  - cobrar o "pode publicar" em 19/12 e 20/12 (`cobrar_pode_publicar_2212.sh`).
- **Publicações:** só com o "pode publicar" do Itiel.
