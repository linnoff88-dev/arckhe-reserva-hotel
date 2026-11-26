ï»¿# reserva-hotel

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![Reserva Hotel](guia/assets/banner.jpg)](https://inematds.github.io/reserva-hotel/guia/)

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/reserva-hotel/guia/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=HqaWLOahAag

Sistema de reservas para **uma pousada ou hotel pequeno**, em Python 3 com biblioteca padrêÂ£o e SQLite: inventêÂ¡rio por noite (tipos de quarto e quartos numerados), tarifas por temporada com pacote de baixa e desconto de reserva direta, cotaêÂ§êÂ£o/reserva/cancelamento pela conversa (chat web e WhatsApp pela Evolution API), lembrete com prêÂ©-check-in, check-in/check-out/no-show pela equipe, lista de espera, mensagem pêÂ³s-estadia com consentimento, calendêÂ¡rios iCal para bloquear datas na Booking/Airbnb e importar o calendêÂ¡rio delas por arquivo, origem de cada reserva, equipe pelo Telegram, cadastros, backup, LGPD e exportaêÂ§êÂ£o mensal para o Painel de RecuperaêÂ§êÂ£o do **Raio-X de Margem** (pacote `hotel`).

**Estado (19/10/2026): sistema implementado, v0.9.0.** `python3 -m pytest -q tests/` ê¢â â **98 passed**; contrato recongelado (`a2729b84a50387a9`) depois de corrigir o teste de reimportaêÂ§êÂ£o iCal que contradizia a regra de UID da especificaêÂ§êÂ£o; verificaêÂ§êÂ£o independente **INDEPENDENTE OK** (pousada nunca vista + `docker build` e healthcheck reais). Servidor local, SQLite, autenticaêÂ§êÂ£o, inventêÂ¡rio, tarifas, reservas, conversa, lembretes, prêÂ©-check-in, lista de espera, pêÂ³s-estadia, cadastros, LGPD, Raio-X HTTP/CLI, backup/restauraêÂ§êÂ£o, iCal por arquivo, Evolution, Telegram, chat web, pêÂ¡gina da equipe e Docker implementados. Depende do dono: credenciais reais da Evolution/WhatsApp e do Telegram, deploy na VPS, dados reais da pousada e operaêÂ§êÂ£o humana de `/` e `/equipe`. HistêÂ³rico das falhas em `FALHAS.md`.

## O que o sistema faz (v1)

- **InventêÂ¡rio por noite:** check-in inclusivo, check-out exclusivo; unidades por tipo (ou nêÂº de quartos cadastrados); estadia mêÂ­nima por perêÂ­odo; fechamentos; bloqueio de quarto; **sem overbooking** (pedidos concorrentes para a êÂºltima unidade: um 201, os outros 409).
- **Tarifas:** tarifa base por tipo, temporadas (alta/baixa/feriado) com preêÂ§o por noite, pessoa extra, pacote de baixa (ex.: 3 noites pagam 2), desconto de canal prêÂ³prio (direta/balcêÂ£o), sinal como polêÂ­tica escrita; centavos com arredondamento meio para cima.
- **Conversa** (chat web e WhatsApp): consultar disponibilidade e preêÂ§o, reservar, ver e cancelar a prêÂ³pria reserva conforme a polêÂ­tica, FAQ, atendente humano pelo Telegram, "PARAR".
- **Ciclo da estadia:** lembrete com prêÂ©-check-in, check-in/check-out/no-show pela equipe, pêÂ³s-estadia convidando a reservar direto (sêÂ³ com consentimento), lista de espera.
- **OTAs:** exportaêÂ§êÂ£o iCal por tipo e por quarto; importaêÂ§êÂ£o do `.ics` baixado da OTA (vira reserva de origem `booking`/`airbnb`); nenhuma busca de URL externa.
- **Equipe:** pêÂ¡gina `/equipe` com token; Telegram com `/chegadas`, `/ocupacao`, `/fila`, `/responder`, `/encerrar` e avisos de reserva nova/cancelada.
- **Raio-X:** `GET /api/raiox?mes=` e CLI `raiox --acompanhamento` com os ids do pacote `hotel`; backup/restauraêÂ§êÂ£o; Docker.

O que fica de fora do v1 estêÂ¡ na seêÂ§êÂ£o 14 da especificaêÂ§êÂ£o.

## Como foi construêÂ­do (mêÂ©todo, para refazer ou adaptar)

O sistema foi construêÂ­do assim: contrato e testes congelados, execuêÂ§êÂ£o longa por um agente pela assinatura e verificaêÂ§êÂ£o independente. Para sêÂ³ rodar, basta Python 3.10+ (veja "Executar" e "Deploy na VPS"); os passos abaixo servem para refazer ou adaptar o sistema com outro contrato.

### PrêÂ©-requisitos

- Linux/macOS com `git`, `python3` ê¢â°Â¥ 3.10 e `pytest` (`pip install pytest`; êÂ© ferramenta de desenvolvimento, a aplicaêÂ§êÂ£o nêÂ£o depende dela).
- Um agente pela **assinatura**: Codex CLI (`codex`) ou Claude Code (`claude`). Nenhuma API êÂ© chamada.
- Para a verificaêÂ§êÂ£o independente final: `docker`.
- MêÂ©todo e ferramentas de execuêÂ§êÂ£o longa: clone de `~/projetos/execucao-longa` (`tools/loop-longrun.sh`, `docs/PLANO-EXECUCAO-LONGA.md`). Se nêÂ£o tiver, a rota `/goal` interativa (abaixo) nêÂ£o precisa dele.

### 1. Responder as decisêÂµes e congelar o contrato

```sh
cd reserva-hotel
# leia docs/DECISOES-ABERTAS.md; "ok em tudo" = nada a mudar
python3 -m pytest -q --collect-only | tail -n 1     # 98 tests collected
bash longrun/2026-10-05-reservas-v1/congelar.sh     # grava hash-congelado.txt e faz 1 commit
```

Se mudar algo marcado ê¢Å¡Â  nas decisêÂµes, edite `docs/ESPECIFICACAO.md` e os testes **antes** de congelar. Depois de congelado, contrato e testes sêÂ£o protegidos: o agente nêÂ£o os altera; se um teste contradizer a spec, ele registra em `failures.md` e para (portêÂ£o humano).

### 2a. Loop headless (Codex `gpt-6-astra`)

```sh
~/projetos/execucao-longa/tools/loop-longrun.sh longrun/2026-10-05-reservas-v1
```

ConfiguraêÂ§êÂ£o em `longrun/2026-10-05-reservas-v1/loop.env` (teste rêÂ¡pido/final, arquivos protegidos, 20 ciclos êâ 30 min, 8 GB, parada apêÂ³s 3 ciclos sem avanêÂ§o, `CODEX_ARGS` liberando socket local no sandbox). O loop faz `flock`, `timeout`, `MemoryMax`, reverte ciclo que mexer em arquivo protegido, commita checkpoint por ciclo e para sozinho quando o teste final passa.

### 2b. `/goal` no Codex TUI

```sh
codex -c sandbox_workspace_write.network_access=true
```

Cole o conteêÂºdo de `longrun/2026-10-05-reservas-v1/prompt-goal-codex.md`. Acompanhe com `/goals`; pause/retome com `/goal pause|resume`.

### 2c. `/goal` no Claude Code

Abra uma sessêÂ£o nova na pasta do projeto e siga `longrun/2026-10-05-reservas-v1/prompt-goal-claude.md` (a condiêÂ§êÂ£o do `/goal` + o mesmo bloco do Codex como primeira mensagem).

### 3. Acompanhar

```sh
tail -n 20 longrun/2026-10-05-reservas-v1/loop.log        # headless
cat longrun/2026-10-05-reservas-v1/state.md               # Funciona / Falta / Como retomar
tail -n 5 longrun/2026-10-05-reservas-v1/progress.md
python3 -m pytest -q tests/ | tail -n 3
```

Pronto = `python3 -m pytest -q tests/` ê¢â â **98 passed** e `bash longrun/2026-10-05-reservas-v1/verificar-limites.sh` ê¢â â **LIMITES OK** (hash do contrato intacto, nêÂº de testes igual, sêÂ³ arquivos do escopo, sem dependêÂªncia externa, sem URL externa, sem chave, sem `0.0.0.0` no cêÂ³digo).

### 4. VerificaêÂ§êÂ£o independente (nêÂ­vel 4, humano)

```sh
python3 longrun/2026-10-05-reservas-v1/verificar-independente.py   # INDEPENDENTE OK
```

Procura valores do fixture copiados no cêÂ³digo, sobe uma pousada nunca vista (outros tipos, preêÂ§os, temporada, polêÂ­ticas, relêÂ³gio) e confere regras que sêÂ³ passam se a lêÂ³gica for geral; depois faz `docker build` e testa o healthcheck do container. Abra `/` e `/equipe` no navegador.

## Executar

```sh
mkdir -p dados && cp exemplos/pousada.json dados/pousada.json   # troque TROQUE-ESTE-TOKEN e TROQUE-ESTE-SEGREDO
./reserva serve --porta 8080 --dados dados
```

O chat do hêÂ³spede fica em `/`, a pêÂ¡gina da equipe em `/equipe` (header `X-Token`). `RESERVA_AGORA` fixa o relêÂ³gio sêÂ³ para testes. Compose, proxy HTTPS, webhooks da Evolution e do Telegram, calendêÂ¡rios iCal nas OTAs e backup diêÂ¡rio estêÂ£o em "Deploy na VPS", abaixo.

## Arquivos

- `docs/ESPECIFICACAO.md` ê¢â¬â contrato (20 seêÂ§êÂµes, tabela de rotas, regras com fronteiras, fora do v1).
- `docs/DECISOES-ABERTAS.md` ê¢â¬â decisêÂµes com proposta padrêÂ£o; perguntas para o dono.
- `docs/MAPA-RAIO-X.md` ê¢â¬â cada vazamento do pacote `hotel` ê¢â â peêÂ§a do v1 ou motivo de ficar fora.
- `tests/` ê¢â¬â 98 testes caixa-preta (`conftest.py` sobe o CLI, relêÂ³gio fixo, servidor falso de Evolution/Telegram). Fixture em `tests/fixtures/pousada.json`; cêÂ³pia em `exemplos/`.
- `longrun/2026-10-05-reservas-v1/` ê¢â¬â goal (nêÂ­vel 3+), plan, state, loop.env, prompts, `congelar.sh`, `verificar-limites.sh`, `verificar-independente.py`.
- `FALHAS.md` ê¢â¬â uma linha por falha (data, o que quebrou, menor correêÂ§êÂ£o, prompt | infra).

## Deploy na VPS

Dockerfile, compose e exemplo de ambiente disponêÂ­veis; o `docker build` e o healthcheck jêÂ¡ passaram na verificaêÂ§êÂ£o independente. O deploy na VPS, com as suas credenciais, êÂ© do operador.

1. Copie `.env.exemplo` para `.env`, configure os segredos e a pousada no volume de dados. Suba com `docker compose up -d --build`. O serviêÂ§o deve publicar somente a porta local `127.0.0.1:8080`, com volume persistente em `/dados`.
2. Configure um proxy reverso com HTTPS no domêÂ­nio da pousada, encaminhando para essa porta local. Confira `/api/saude` pelo proxy.
3. Para WhatsApp, preencha `EVOLUTION_URL`, `EVOLUTION_API_KEY`, `EVOLUTION_INSTANCIA` e `WEBHOOK_SEGREDO`. Configure na Evolution o evento `MESSAGES_UPSERT`, com destino no domêÂ­nio HTTPS seguido de `/webhook/evolution/<segredo>`.
4. Para a equipe, preencha `TELEGRAM_API_URL`, `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID` e `TELEGRAM_SEGREDO`. Registre pelo mêÂ©todo `setWebhook` o endereêÂ§o HTTPS terminado em `/webhook/telegram`, com `secret_token` igual a `TELEGRAM_SEGREDO`. IntegraêÂ§êÂµes vazias ficam desativadas.
5. Cadastre na Booking/Airbnb o endereêÂ§o do domêÂ­nio seguido de `/ical/<segredo>/tipo/<tipo>.ics` ou `/ical/<segredo>/quarto/<quarto>.ics`. Para importar, baixe o arquivo `.ics` da OTA e envie pela pêÂ¡gina da equipe. O sistema nêÂ£o busca calendêÂ¡rios por URL.
6. Agende backup diêÂ¡rio no cron com `./reserva backup --dados DIR --saida ARQ` (dentro do container: `docker compose exec -T reserva ./reserva backup --dados /dados --saida /dados/backup-diario.db`). Guarde cêÂ³pias fora da VPS e valide uma restauraêÂ§êÂ£o com o servidor parado usando `./reserva restaurar --dados DIR --entrada ARQ` antes de operar com dados reais.

---

Projeto  - ARCKHÉe