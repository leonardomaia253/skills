---
name: python
description: >-
  Boas práticas de Python backend (3.11+): type hints estritos (mypy/pyright),
  FastAPI/asyncio sem bloqueio de event loop, Pydantic v2, Ruff, logging
  estruturado e gerenciamento de recursos. Use esta skill em projetos Python.
---

# Python Moderno (Backend 3.11+)

Padrões de engenharia para APIs e serviços Python tipados, concorrentes e seguros.

## 1. Tipagem, Qualidade e Dependências

- Use **Type Hints** em todas as funções (`list[str]`, `dict[str, Any]`, `X | None`) e valide no CI com **mypy** ou **pyright**.
- Padronize lint + formatação com **Ruff** (`ruff check`, `ruff format`) e use lockfiles reproduzíveis (`uv.lock` ou `poetry.lock`).
- Nunca use argumentos padrão mutáveis (`def add(x, items=None):`) nem `except:` genérico (`bare except`).

## 2. Asyncio / FastAPI sem Bloqueio do Event Loop

- Em rotas `async def`, **nunca** use bibliotecas síncronas bloqueantes (`requests`, `time.sleep`, drivers síncronos de banco). Use `httpx.AsyncClient`, `asyncio.sleep` e drivers assíncronos (`asyncpg`, `SQLAlchemy[asyncio]`).
- Se precisar chamar uma função síncrona inevitável dentro de `async def`, envie para threadpool (`await asyncio.to_thread(fn)`).
- Valide entrada/saída na fronteira com **Pydantic v2** (`model_validate`) e reutilize um único `httpx.AsyncClient` no lifespan da aplicação (connection pooling).

```python
# Correto: reutilizando pool HTTP via lifespan e timeout explícito
async with httpx.AsyncClient(timeout=httpx.Timeout(5.0)) as client:
    response = await client.get(url)
    response.raise_for_status()
```

## 3. Segurança e Recursos

- Use sempre `with` / `async with` para arquivos, locks e sessões de banco.
- Nunca use `pickle.loads()`, `yaml.load()` (use `yaml.safe_load()`), `eval()`, `exec()` ou `subprocess(..., shell=True)` com entrada não confiável.
- Use `secrets.compare_digest()` para comparar tokens e hashes.

## Checklist de Validação

- [ ] `ruff check` e `mypy`/`pyright` passam sem erros?
- [ ] Nenhuma chamada bloqueante (`requests`, `time.sleep`) roda dentro de `async def`?
- [ ] `yaml.safe_load`, `subprocess` sem `shell=True` e `with` estão respeitados?
