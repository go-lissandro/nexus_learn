# ADR 0001 — Biblioteca de JWT: PyJWT

**Status:** aceito · **Data:** 2026-12-31

## Contexto

A autenticação usa JWT assinado com HS256 (chave simétrica). Até então a
biblioteca era o `python-jose`, que está praticamente sem manutenção e
puxa a dependência `ecdsa`. O `pip-audit` apontou advisories **sem
correção publicada** nas duas (`python-jose` e `ecdsa`), travando o passo
de segurança do CI.

## Decisão

Adotar o **PyJWT** no lugar do `python-jose`.

## Justificativa

- É mantido ativamente e é a biblioteca usada na documentação oficial do
  FastAPI, então é a que a maioria dos times já conhece.
- Não arrasta o `ecdsa`; depois da troca o `pip-audit` fica sem nenhuma
  vulnerabilidade.
- A API cobre com folga o que o projeto usa (HS256): `jwt.encode`,
  `jwt.decode` e as exceções em `jwt.PyJWTError`.

## Alternativas consideradas

- **python-jose:** descartado pela falta de manutenção e pelos advisories
  sem correção.
- **joserfc / Authlib:** mais completos (JWE, JWK, OAuth/SSO). Seriam a
  escolha se o projeto precisasse de OAuth (login com Google, SSO) ou de
  recursos do JOSE além do JWT simples. Não é o caso aqui.

## Consequências

- O PyJWT avisa quando a `SECRET_KEY` tem menos de 32 bytes; em produção a
  chave deve ter 32+ bytes.
- Se um dia for preciso OAuth/SSO, reavaliar o Authlib.
