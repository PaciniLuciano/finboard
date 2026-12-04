# AGENTS.md — Finboard

Instruções para qualquer IA (Claude Code, Codex, Gemini) neste repositório. Arquivo único de instruções desde 03/12/2026:
o `CLAUDE.md` e o `.gemini/settings.json` apontam para cá. Estado e próximos passos: `docs/PROJECT_STATE.md`.

> **Repositório público.** Nunca versionar dados da carteira, banco (`*.db`), `.env`, chaves de API ou valores pessoais.

## O projeto

- **O que faz:** painel pessoal de investimentos (ações, FIIs, renda fixa, dividendos, radar e scoring).
- **Stack:** FastAPI + SQLite (backend) e HTML/JS estático (`frontend/`).
- **Documentação da lógica (leia antes de mexer):** `FINBOARD.md` — arquitetura, banco, fontes de preço, scoring, endpoints.
- **Melhorias recomendadas (backlog):** `melhorias_recomendadas.md`.

## Como rodar (Python 3.12 com uv)

```powershell
uv sync                                        # monta o ambiente
uv run python -m uvicorn backend.main:app --reload   # http://localhost:8000  (docs: /docs)
uv run ruff check .                            # lint (regras no pyproject.toml)
```
Dependência nova: `uv add <pacote>` e a mesma linha no `requirements.txt`.
Use só comandos que existem neste repositório. Nunca invente scripts nem flags.

## Regras do projeto

- O `ssl_patch` precisa ser importado antes do `yfinance` em `backend/main.py` (por isso o E402 liberado no ruff).
- O score tem que ser determinístico: mesma entrada, mesmo score.

---

## Protocolo multi-IA (igual em todos os projetos)

### Início de sessão
1. Leia este arquivo e `docs/PROJECT_STATE.md`.
2. Antes de mexer em qualquer coisa, diga em até 3 linhas: onde estamos e qual é o próximo passo.
3. Rode `git status -sb`. Se houver mudança não salva de outra sessão, pergunte antes de continuar.

### Direção do projeto
- Só o Pacini muda a direção. Mudança de rumo, nova dependência importante ou novo escopo:
  registre como **PROPOSTA** em `docs/DECISIONS_LOG.md` e espere o OK.
- Respeite `docs/ANTI_GOALS.md`. Não sugira de novo o que já está lá.
- Uma IA por vez em cada branch. A passagem de uma IA para outra é um commit.

### Durante o trabalho
- Tarefa grande: antes de codar, faça até 3 perguntas e mostre um plano com os arquivos
  que vai alterar e como vamos saber que ficou pronto. Espere o OK. Trabalhe numa branch, nunca na main.
- Antes de corrigir um bug, reproduza-o e mostre a reprodução.
- Não reformate nem altere arquivos fora da tarefa. Preserve mudanças não commitadas do Pacini.
- Se mudar uma função usada em outros lugares, atualize quem a chama e os testes juntos.
- Para bibliotecas pouco usadas, confira a versão instalada e a documentação oficial antes de codar.

### Verificação
- Nunca diga "pronto" sem mostrar a saída real dos testes ou um print do app rodando.
- Se um teste falhar, tente corrigir no máximo 3 vezes; depois pare e explique em linguagem simples.
- É proibido editar, pular ou enfraquecer um teste para fazê-lo passar, e também adicionar sleep ou retry.
- O relatório separa três listas: passou, falhou e NÃO TESTADO.

### Fim de sessão (fechamento padrão)
1. Atualize `docs/PROJECT_STATE.md` (onde estamos, próximos passos).
2. Registre decisões em `docs/DECISIONS_LOG.md` e erros que viraram regra em `docs/LEARNINGS.md`.
3. Entregue em português simples: arquivos alterados; comandos de verificação rodados e o resultado
   de cada um; o que não foi testado e por quê; pendências ou riscos; o comando exato para rodar
   no notebook corporativo.
4. Faça commit. Nada fica só na memória do chat.

### Comunicação
- Português simples. O Pacini não é programador: explique o "o quê" e o "por quê", não só o "como".
- Comentários de código em português.
