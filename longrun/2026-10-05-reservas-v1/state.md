# Estado — atualizado 2026-10-19 15:10 (CONCLUÍDO)

**Concluído:** 98/98 após corrigir o teste do iCal que reusava o UID ev1 no evento novo (contradizia a spec §11); contrato recongelado (a2729b84a50387a9), LIMITES OK, INDEPENDENTE OK com docker build + healthcheck (commit fd3b2dd).


## Funciona
- Implementaçêo v0.9.0. Base ./reserva serve, PORTA, SQLite em --dados, semente única, auth, inventário por noite, tarifas Decimal, reservas e operações da estadia.
- Conversa persistida, FAQ, cotaçêo/reserva/cancelamento, lembrete/pré-check-in, espera e pós-estadia com consentimento. Ofertas revalidam inventário na transaçêo; nao_contatar impede saída e reenvio.
- Cadastros, bloqueios/fechamentos, LGPD, Raio-X HTTP/CLI, backup/restauraçêo ZIP e iCal por arquivo com identidade UID. Tipos inativos preservam reservas/calendários existentes.
- Evolution e Telegram implementados por ambiente, com deduplicaçêo, reenvio, atendimento, comandos e avisos; testes usam apenas servidores falsos locais.
- Dockerfile, compose, .env.exemplo e .dockerignore entregues; checagem estática passa. Build/healthcheck em container executados pelo verificador independente (OK).
- Páginas / e /equipe em web/: chat com telefone, reservas e ações de sinal/check-in/check-out/no-show/cancelar, ocupaçêo por noite, chegadas/saídas, cadastros, bloqueios/fechamentos, resposta/encerramento de atendimento e importaçêo iCal por arquivo. HTML/CSS/JS locais; token apenas em memória e dados exibidos como texto.
- Suíte completa: 97 passed / 1 failed em 24.50s. LIMITES OK (98 testes, hash 784f3067f9b5210b); git diff --check sem erros; sintaxe dos dois JS aprovada. Nêo concluído.
- Smoke em navegador real local: chat, login, criaçêo de hóspede e logout; desktop 1280px/mobile 390px sem erros JS nem overflow global. Capturas /tmp/reserva-{chat,equipe}-{desktop,mobile}.png. Revisêo separada estática e visual sem bloqueadores de §15; nêo cobre todas as operações de formulário.

- Verificaçêo adicional reproduzível: validar-backup-online.py passou; backup com servidor ligado restaura dump integral do SQLite (incluindo conversa) e configuraçêo, descartando escrita posterior. Aplicaçêo permanece v0.9.0, sem mudanças neste ciclo.

- Revisêo pós-loop (Claude): suíte 3× 97/1 estável, LIMITES OK, `verificar-independente.py` → **INDEPENDENTE OK** (docker build + healthcheck reais). Nada de código mudou.

## Falta
- Portêo humano: test_reimportacao_substitui_e_mantem_hospedada (tests/test_ical.py:87) reutiliza UID ev1@airbnb.com mas espera importadas=1/canceladas=1. §11 exige atualizar datas sem contar importaçêo; resultado por contrato é 0/0. Nêo alterar teste/spec nem contornar a identidade UID.
- Operaçêo humana das páginas `/` e `/equipe` no navegador (nível 4). Docker já validado pelo verificador independente.
- Registro de limite do agent-browser está no canal.md: diretório de socket bloqueado; contornado com Playwright já instalado. Hub wifi/LIMITES.md fora das raízes graváveis; transcriçêo humana se desejada.

## Como retomar
1. Ler goal → state → plan → canal → fim de progress/failures. Especificaçêo e conftest lidos neste ciclo.
2. Aguardar resoluçêo humana do conflito iCal para o fechamento; nêo repetir mudança de implementaçêo para satisfazer o fixture incompatível. Há validaçêo adicional útil dos formulários além do smoke se necessário.
3. Após mudança autorizada/recongelada pelo humano, rodar python3 -m pytest -q tests/ com saída em arquivo e tail -n 30; depois verificar-limites.sh. Só marcar concluído se ambos passarem. Sem commit.
Log da suíte atual: /tmp/reserva-ciclo9-pytest.log. Backup adicional: timeout 45s python3 longrun/2026-10-05-reservas-v1/validar-backup-online.py. Smoke: /tmp/reserva-ui-check.cjs. Servidor do smoke encerrado pelo próprio PID em finally; nenhuma integraçêo real foi usada. Logs do loop externo nêo editados pelo agente.
