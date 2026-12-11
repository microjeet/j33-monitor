# j33-monitor

Monitor de disponibilidade do J33. Roda no GitHub Actions (fora da VPS) a cada 5 minutos,
testa `https://biblia.doxapro.com.br/api/j33/health` e avisa no Telegram quando o app cai e quando volta.

Nada secreto neste repositório: o token do bot e o chat ficam em *Settings → Secrets and variables → Actions*
(`TELEGRAM_TOKEN` e `TELEGRAM_CHAT_ID`).

Teste do alarme: aba *Actions → Monitor J33 → Run workflow* com um endereço errado no campo `url`.
