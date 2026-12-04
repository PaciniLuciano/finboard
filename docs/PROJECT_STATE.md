# Estado do projeto

> Reescrito ao fim de cada sessão. Curto: quem abrir o projeto entende em 1 minuto onde estamos.

**Atualizado em:** 2026-12-03, por Claude (migração para o padrão multi-IA)

## Onde estamos
App funcional (carteira, renda fixa, dividendos, radar, scoring, prêmio de risco, import/export).
Último commit de código: 11/06/2026 (correções de `selic_usada`, DY real de FII e duplicação da watchlist).

## Próximos passos (o Pacini define a ordem)
1. A definir pelo Pacini. Candidatos:
   - Ideias já aprovadas no documento "Ideias úteis" para o finboard, ainda não aplicadas aqui:
     teste de propriedade "mesma entrada, mesmo score" (Ideia 1); DESIGN.md + tokens iguais aos do dashboard_rede (Ideia 2);
     tirar o LLM do cálculo do score, se ainda houver (Ideia 3); verify v2 recarregando a página para ver se os dados ficaram salvos (Ideia 6).
   - Backlog técnico em `melhorias_recomendadas.md` (concorrência, cache, scanner do radar).

## Bloqueios e dúvidas abertas
- O projeto ainda não tem testes automáticos.
