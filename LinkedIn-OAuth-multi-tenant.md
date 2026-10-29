# LinkedIn OAuth multi-tenant (Fase B)

**Issue:** [ControleOnline/app-community#1199](https://github.com/ControleOnline/app-community/issues/1199) (épico [app-community#1182](https://github.com/ControleOnline/app-community/issues/1182))  
**Módulo:** `api-platform-integration`  
**Spike:** [app-community#1184](https://github.com/ControleOnline/app-community/issues/1184)

## Objetivo

Permitir que cada cliente (People/empresa) conecte a própria conta LinkedIn via OAuth oficial, com tokens isolados por tenant, status consultável e disconnect.

## Caminho oficial (decisão de produto)

- **V1:** OAuth + post no perfil pessoal (`w_member_social`) — esta página cobre a **conexão** (Fase B).
- **Fase C:** post no perfil pessoal via API + tool MCP.
- **Fase D:** Community Management API para páginas de empresa (após aprovação LinkedIn).
- **Mensagens / DMs e edição ampla de perfil:** fora de V1 (sem API pública oficial).

## Endpoints

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| POST | `/integrations/linkedin/authorization-page` | `ROLE_HUMAN` | Retorna `authorization_url` + `state` |
| GET/POST | `/integrations/linkedin/status` | `ROLE_HUMAN` | Status da conexão (sem segredos) |
| POST | `/integrations/linkedin/disconnect` | `ROLE_HUMAN` | Remove tokens armazenados do provider |
| GET | `/oauth/linkedin/return` | público | Callback OAuth; redireciona para `return_url` com flags |

### Body / parâmetros típicos (authorization-page)

- `provider_id` / `company_id` — empresa dona da conexão
- `return_url` — para onde voltar após o callback
- `app_domain` — domínio do tenant (também aceito via header `app-domain`)

### Query no return

- sucesso: `linkedin_connected=1`
- falha: `linkedin_error=…` e opcionalmente `linkedin_message=…`

## Config keys

### App (credenciais do app LinkedIn Developer)

| Key | Uso |
|-----|-----|
| `linkedin_client_id` | Client ID do app |
| `linkedin_client_secret` | Client secret do app |

Já provisionadas para people/1 (CONTROLE ONLINE) em produção/staging.

### Por provider (People / empresa)

| Key | Uso |
|-----|-----|
| `linkedin-access-token` | Access token do membro |
| `linkedin-refresh-token` | Refresh token (quando fornecido) |
| `linkedin-member-id` | OpenID `sub` |
| `linkedin-member-name` | Nome de exibição |
| `linkedin-expires-at` | Unix timestamp de expiração |
| `linkedin-scopes` | Scopes concedidos |

## Scopes (V1)

```
openid profile email w_member_social
```

## Isolamento multi-tenant

1. O `state` OAuth é **HMAC-assinado** e embute `provider_id`, `app_domain`, `redirect_uri`, `return_url`, `issued_at` (TTL ~15 min).
2. No callback, o domínio do state seleciona o banco via `DatabaseSwitchService` **antes** de persistir tokens.
3. Tokens ficam no `ConfigService` **escopados ao People** do provider — sem compartilhar entre tenants.
4. Endpoints autenticados só operam em provider que o usuário autenticado pode acessar (`canAccessCompany` / self).

## Código canônico

| Peça | Caminho |
|------|---------|
| HTTP client | `src/Service/Client/LinkedInClient.php` |
| Orquestração OAuth | `src/Service/LinkedInService.php` |
| Controller | `src/Controller/LinkedIn/OAuthController.php` |
| Testes | `tests/Service/LinkedInClientTest.php`, `tests/Service/LinkedInServiceTest.php` |

## Redirect URI (LinkedIn Developer Portal)

Cadastre exatamente:

```
https://{api-host}/oauth/linkedin/return
```

Exemplos: `https://api.controleonline.com/oauth/linkedin/return`.

## Testes locais

```sh
php -d error_reporting=1 vendor/bin/phpunit --fail-on-notice \
  tests/Service/LinkedInClientTest.php \
  tests/Service/LinkedInServiceTest.php
```

OAuth live depende do app LinkedIn com redirect URI e das keys `linkedin_client_id` / `linkedin_client_secret` no tenant.

## Fora de escopo desta página

- Publicação de posts (Fase C)
- Páginas de empresa / Community Management (Fase D)
- UI completa no Manager (pode consumir só a API nesta fase)
- Caminho não-oficial (browser/sessão) — rejeitado para multi-tenant

## Referências

- [Spike LinkedIn OAuth](https://github.com/ControleOnline/app-community/issues/1184)
- [Épico integração LinkedIn](https://github.com/ControleOnline/app-community/issues/1182)
- [Microsoft Learn — Getting access](https://learn.microsoft.com/en-us/linkedin/shared/authentication/getting-access)
- [Community Management overview](https://learn.microsoft.com/en-us/linkedin/marketing/community-management/community-management-overview)
