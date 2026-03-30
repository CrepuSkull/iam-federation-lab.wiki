Welcome to the iam-federation-lab wiki!
# iam-federation-lab — Wiki

## Bienvenue

`iam-federation-lab` est le 5e repo de l'**IAM-Lab Framework** d'Arnaud Montcho.  
Il audite la couche d'authentification et de fédération des environnements hybrides AD + Entra ID.

---

## Navigation

| Page | Contenu |
|------|---------|
| **[Home](Home)** ← vous êtes ici | Architecture, positionnement dans l'écosystème, vue d'ensemble |
| **[Audit-Guide](Audit-Guide)** | Les 6 domaines d'audit — paramètres, livrables, exemples |
| **[Remediation-Guide](Remediation-Guide)** | Le flux CSV en 3 temps — validation, exécution, précautions |
| **[Regulatory-Coverage](Regulatory-Coverage)** | Mapping FINMA · CSSF · DORA · ISO 27001 par domaine |

---

## La question que ce repo résout

Les 4 repos précédents de l'IAM-Lab Framework répondent à **"qui a accès à quoi"** :

- `iam-foundation-lab` — photographier l'état des comptes et droits
- `IAM-Lab-Identity-Lifecycle` — automatiser le cycle de vie des identités
- `iam-governance-lab` — maintenir la conformité dans le temps
- `iam-evidence-sealer` — certifier les preuves d'audit

`iam-federation-lab` répond à une question différente : **"comment est-ce qu'on prouve qu'on est bien qui on dit être ?"**

Un compte peut avoir les bons droits (les 4 autres repos sont propres) et être compromettable parce que :
- Il n'a pas de MFA enregistré
- Son application de messagerie utilise encore Basic Auth — qui contourne le MFA
- Son compte admin de domaine est synchronisé dans Entra ID
- Une politique CA censée le protéger est en mode Report-Only depuis 6 mois
- Une application tierce a ses consentements pour accéder à ses mails

Ce sont deux couches distinctes de l'IAM. Ce repo couvre la seconde.

---

## Les 6 domaines en une phrase chacun

**D1 — MFA Coverage**  
Qui peut se connecter avec un mot de passe seul, sans second facteur ?

**D2 — Legacy Auth**  
Quels protocoles obsolètes contournent activement le MFA (SMTP AUTH, NTLM, Basic Auth, ROPC) ?

**D6 — Hybrid Sync**  
La synchronisation AD ↔ Entra ID propage-t-elle des risques du on-premise vers le cloud ?

**D5 — Federation & Guests**  
Qui a des portes d'entrée externes dans le tenant (guests, SAML, B2B) et ces accès sont-ils maîtrisés ?

**D3 — Conditional Access**  
Le cerveau décisionnel du contrôle d'accès est-il cohérent, sans lacune, et effectivement activé ?

**D4 — OAuth/OIDC Apps**  
Les applications enregistrées dans Entra ID ont-elles des permissions justifiées et des secrets valides ?

---

## Architecture de l'écosystème IAM-Lab Framework

```
┌────────────────────────────────────────────────────────────────────┐
│                     IAM-Lab Framework — v2                         │
│                                                                    │
│  iam-foundation-lab              IAM-Lab-Identity-Lifecycle        │
│  ┌─────────────────────┐        ┌──────────────────────────┐      │
│  │ Audit AD            │        │ Joiner / Mover / Leaver  │      │
│  │ Migration Entra ID  │        │ Audit orphelins          │      │
│  │ Fédération OIDC     │        │ Matrice RBAC             │      │
│  └──────────┬──────────┘        └─────────────┬────────────┘      │
│             └──────────────┬─────────────────┘                    │
│                            ▼                                       │
│                  iam-governance-lab                                │
│          ┌───────────────────────────────────┐                    │
│          │ Recertification · Désactivation   │                    │
│          │ Campagnes d'audit · Score          │                    │
│          └──────────────┬────────────────────┘                    │
│                         │                                          │
│          ┌──────────────┴────────────────────┐                    │
│          ▼                                    ▼                    │
│  iam-federation-lab                  iam-evidence-sealer           │
│  ┌────────────────────────┐         ┌──────────────────────┐      │
│  │ D1 MFA Coverage        │         │ SHA-256 · X.509       │      │
│  │ D2 Legacy Auth         │         │ RFC 3161 TSA          │      │
│  │ D3 Conditional Access  │         │ Manifeste JSON        │      │
│  │ D4 OAuth/OIDC Apps     │         │ (couche transversale) │      │
│  │ D5 Federation & Guests │         └──────────────────────┘      │
│  │ D6 Hybrid Sync         │                                        │
│  └────────────────────────┘                                        │
└────────────────────────────────────────────────────────────────────┘
```

`iam-federation-lab` et `iam-evidence-sealer` sont tous deux des couches transversales :
- `iam-federation-lab` audite **comment** les identités s'authentifient
- `iam-evidence-sealer` certifie **ce qui a été fait** lors des audits

---

## Positionnement dans une mission type

```
Phase 1 — Diagnostic Flash (5 à 7 jours)
  ├── iam-foundation-lab        : état du parc AD/Entra ID
  ├── iam-federation-lab D1+D2 : couverture MFA + protocoles legacy
  └── iam-evidence-sealer       : scellage L1 des rapports de diagnostic

Phase 2 — Conformité Opérationnelle
  ├── IAM-Lab-Identity-Lifecycle : correction des droits et du cycle de vie
  ├── iam-federation-lab D3+D6  : CA policies + synchronisation hybride
  └── iam-evidence-sealer        : scellage L2 des livrables de remédiation

Phase 3 — Gouvernance Continue
  ├── iam-governance-lab         : recertification et contrôle continu
  ├── iam-federation-lab D4+D5  : applications OAuth + fédération externe
  └── iam-evidence-sealer        : scellage L3 (RFC 3161) des rapports finaux
```

---

## Métriques du repo

| Métrique | Valeur |
|----------|--------|
| Scripts d'audit | 6 |
| Scripts de remédiation | 6 |
| Total lignes PowerShell | 8 037 |
| Domaines couverts | 6 |
| Référentiels réglementaires | 4 (FINMA · CSSF · DORA · ISO 27001) |
| Environnement cible | Hybride AD on-premise + Entra ID |

---

*Prochaine page : [Audit-Guide](Audit-Guide)*
