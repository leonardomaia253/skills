---
name: php
description: >-
  Boas práticas de PHP 8.2/8.3+: strict_types, readonly/enums, PSR-12/PSR-4,
  PDO seguro (emulate_prepares off), prevenção de XSS/CSRF/SQLi, análise
  estática (PHPStan/Psalm) e observabilidade. Use esta skill em projetos PHP.
---

# PHP Moderno (8.2+)

Diretrizes de engenharia para escrever código PHP seguro, estritamente tipado, testável e pronto para produção.

## 1. Tipagem, Imutabilidade e Análise Estática

- Declare `declare(strict_types=1);` na primeira linha de todo arquivo PHP.
- Use recursos modernos: `readonly class` para DTOs/Value Objects, `enum` tipados para estados finitos, union/intersection types e *constructor property promotion*.
- Siga **PSR-12** (estilo) e **PSR-4** (autoloading). Rode **PHPStan** (nível 8+) ou **Psalm** no CI para capturar bugs de tipo antes da execução.

## 2. Banco de Dados e Segurança (OWASP)

- Configure PDO corretamente — **desative** `ATTR_EMULATE_PREPARES` para que os *prepared statements* sejam reais no driver do banco:

```php
$pdo = new PDO($dsn, $user, $pass, [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES => false,
]);
```

- Senhas: use `password_hash($pwd, PASSWORD_ARGON2ID)` e `password_verify()`. Comparação de tokens/HMAC: use `hash_equals()` (tempo constante).
- Nunca use `unserialize()` em dados externos (risco de Object Injection) — use `json_decode(..., flags: JSON_THROW_ON_ERROR)`.
- Escape saídas HTML com `htmlspecialchars($val, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')`.

## 3. Produção, OPcache e Logs

- Habilite **OPcache** em produção (`opcache.validate_timestamps=0` em containers imutáveis).
- Desative `display_errors = Off` em produção e registre logs estruturados em JSON (Monolog) para `stderr`/`stdout`.

## Checklist de Validação

- [ ] `declare(strict_types=1);` e análise estática (PHPStan/Psalm) passam sem erros?
- [ ] `PDO::ATTR_EMULATE_PREPARES => false` e queries parametrizadas estão em uso?
- [ ] `unserialize()` e interpolação SQL/HTML estão ausentes?
