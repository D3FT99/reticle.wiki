# Segurança do repositório

O repositório protege duas coisas: o código em `main` e a chave de assinatura em que todas as instalações do Reticle confiam como certificado raiz.

## Conjuntos de regras (rulesets)

**Protect main** (ramo principal):

- Todas as alterações passam por um pull request. Os pushes diretos estão bloqueados, incluindo os seus.
- A verificação `build` da CI tem de passar e o ramo tem de estar atualizado com `main`.
- Todas as conversas de revisão têm de estar resolvidas antes de integrar.
- Os pull requests só se integram por rebase.
- Forçar pushes e apagar o ramo está bloqueado.
- Ninguém pode contornar estas regras.

**Protect release tags** (`refs/tags/v*`):

- Só os administradores do repositório podem criar, mover ou apagar etiquetas `v*`.
- Assim, uma versão publicada não pode passar a apontar para outro código sem ninguém dar por isso.

Para alterar estas regras, vá a **Settings → Rules → Rulesets**.

## Ambiente de lançamento

O ambiente `release` guarda o `SIGNING_CERT_PFX` e o `SIGNING_CERT_PASSWORD`.

- Só as execuções a partir de etiquetas `v*` o podem usar.
- Cada execução espera pela aprovação de um revisor obrigatório (o dono do repositório).
- Não há segredos ao nível do repositório, por isso outros workflows e ramos não conseguem ler a chave.

Veja [[Processo de lançamento|Processo-de-lançamento]].

## GitHub Actions

| Definição | Valor |
|---|---|
| Actions permitidas | Só as do GitHub (`actions/*`) |
| Fixar por SHA | Obrigatório. As actions têm de ser referidas pelo SHA completo do commit. |
| Permissões por omissão do `GITHUB_TOKEN` | Só leitura. Os workflows pedem mais no bloco `permissions:`. |
| As Actions podem aprovar pull requests | Não |
| Workflows em pull requests de forks | Precisam de aprovação para todos os colaboradores externos |
| `actions/checkout` | `persist-credentials: false` |

O Dependabot (`.github/dependabot.yml`) abre todas as semanas pull requests agrupados que atualizam as actions fixadas e os pacotes NuGet.

## Segurança do código

| Funcionalidade | Estado |
|---|---|
| Alertas do Dependabot | Ligado |
| Atualizações de segurança do Dependabot | Ligado |
| Deteção de segredos (secret scanning) | Ligado |
| Proteção de push | Ligado. Os pushes com formatos de segredos conhecidos são bloqueados. |
| Reporte privado de vulnerabilidades | Ligado. Veja o `SECURITY.md`. |

## Wiki

Só os colaboradores do repositório podem editar a wiki (**Restrict editing to collaborators only**). As edições na wiki ficam publicadas de imediato, sem pull request nem revisão.

## A sua conta

As regras dos ramos não servem de nada se alguém tomar conta da conta dona do repositório. Confirme que a sua conta do GitHub usa autenticação de dois fatores, de preferência com uma passkey ou chave de segurança. Pode verificar em **Settings → Password and authentication**.
