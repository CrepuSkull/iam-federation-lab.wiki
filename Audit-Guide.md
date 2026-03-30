# Audit-Guide — Les 6 scripts d'audit

> Tous les scripts d'audit sont en **lecture seule absolue**.  
> Ils ne modifient rien dans AD, Entra ID, Exchange ou Keycloak.  
> Chaque script requiert des droits de lecture minimaux documentés ci-dessous.

---

## Prérequis communs

```powershell
# Module Microsoft.Graph — requis pour D1, D2, D3, D4, D5
Install-Module Microsoft.Graph -Scope CurrentUser

# Module ExchangeOnlineManagement — requis pour D2 (analyse Exchange)
Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

### Vérifier la connexion avant le premier audit

```powershell
# Tester la connexion Graph avec le scope minimal
Connect-MgGraph -Scopes "User.Read.All" -NoWelcome
Get-MgUser -Top 1
Disconnect-MgGraph
```

---

## D1 — Audit-MFACoverage.ps1

**Objectif :** Cartographier qui peut se connecter avec un mot de passe seul.

**Rôle requis :** Security Reader ou Reports Reader

**Paramètres clés :**

| Paramètre | Défaut | Description |
|-----------|--------|-------------|
| `-Client` | `[CLIENT]` | Nom client pour le rapport |
| `-OutputPath` | `.\Reports` | Dossier de sortie |
| `-InactiveDays` | `90` | Seuil de jours pour compte inactif |
| `-ExportAll` | Non | Exporter aussi les comptes conformes |

**Exemple :**
```powershell
.\audit\Audit-MFACoverage.ps1 -Client "Banque XYZ" -OutputPath ".\Reports"

# Avec tous les comptes (conformes inclus)
.\audit\Audit-MFACoverage.ps1 -Client "Banque XYZ" -ExportAll
```

**Ce que mesure le score :**  
Pondération par force de méthode MFA : FIDO2/WHfB = 1.0, AuthenticatorApp = 0.8, SMS = 0.4, Aucune = 0.0.  
Un taux MFA de 80% avec méthodes majoritairement faibles ne donne pas 80/100.

**Niveaux de risque dans le CSV de sortie :**

| RiskLevel | Condition |
|-----------|-----------|
| CRITIQUE | Sans MFA ET exclu des politiques CA |
| ÉLEVÉ | Sans aucune méthode MFA enregistrée |
| MOYEN | SMS comme unique méthode |
| CONFORME | Méthode forte (FIDO2 ou AuthApp) |

---

## D2 — Audit-LegacyAuth.ps1

**Objectif :** Détecter les protocoles qui contournent le MFA.

**Pourquoi c'est critique :** Basic Auth SMTP/IMAP, NTLM et ROPC ne passent pas par le flux d'authentification moderne Entra ID. Un attaquant avec un mot de passe peut s'authentifier via SMTP AUTH même si l'utilisateur a le MFA activé.

**Rôle requis :** Security Reader + Reports Reader (+ View-Only Recipients Exchange pour l'analyse Exchange)

**Paramètres clés :**

| Paramètre | Défaut | Description |
|-----------|--------|-------------|
| `-DaysBack` | `30` | Période d'analyse des logs (max 90) |
| `-SkipExchange` | Non | Ignorer l'analyse Exchange |
| `-SkipSignInLogs` | Non | Ignorer les logs de connexion (si licence insuffisante) |

**Exemple :**
```powershell
.\audit\Audit-LegacyAuth.ps1 -Client "Banque XYZ"

# Sans analyse Exchange (droits insuffisants)
.\audit\Audit-LegacyAuth.ps1 -Client "Banque XYZ" -SkipExchange

# Analyse sur 90 jours
.\audit\Audit-LegacyAuth.ps1 -Client "Banque XYZ" -DaysBack 90
```

**4 périmètres analysés :**
1. Logs de connexion Entra ID — qui utilise quel protocole legacy
2. Politiques CA — couverture du blocage legacy (active vs Report-Only)
3. Configuration Exchange Online — état Basic Auth par boîte mail
4. Flux ROPC — applications utilisant le Password Grant

**Licence requise :** Entra ID P1 minimum pour les logs de connexion. Sans P1, utiliser `-SkipSignInLogs`.

---

## D6 — Audit-HybridSync.ps1

**Objectif :** Vérifier que la synchronisation AD ↔ Entra ID ne propage pas de risques.

**Rôle requis :** Domain Users (lecture AD) + Hybrid Identity Administrator (Reader) Entra ID

**Paramètres clés :**

| Paramètre | Défaut | Description |
|-----------|--------|-------------|
| `-DomainController` | Auto | DC cible pour les requêtes AD |
| `-EntraConnectServer` | Local | Serveur Entra Connect pour module ADSync |
| `-Tier0Groups` | Liste prédéfinie | Groupes à vérifier pour synchronisation interdite |
| `-SensitiveAttributes` | Liste prédéfinie | Attributs RH à vérifier dans le schéma de sync |

**Exemple :**
```powershell
# Exécution locale (sur le serveur Entra Connect)
.\audit\Audit-HybridSync.ps1 -Client "Banque XYZ"

# Exécution distante via PSRemoting
.\audit\Audit-HybridSync.ps1 -Client "Banque XYZ" -EntraConnectServer "SRV-SYNC01"
```

**6 périmètres analysés :**
1. Comptes Tier 0 / Domain Admins synchronisés dans Entra ID — ne devrait jamais arriver
2. Permissions du compte de service Entra Connect — souvent over-privileged
3. Mode de synchronisation (PHS/PTA/Fédération) et santé de la sync
4. Attributs sensibles RH synchronisés inutilement vers le cloud
5. Seamless SSO — âge du mot de passe AZUREADSSOACC$ (renouveler tous les 30 jours)
6. Erreurs de synchronisation actives et objets en conflit

**Note importante :** Si le module ADSync n'est pas disponible, le script documente les vérifications ignorées dans le JSON plutôt que de planter.

---

## D5 — Audit-FederationTrusts.ps1

**Objectif :** Cartographier toutes les portes d'entrée externes dans le tenant.

**Rôle requis :** Security Reader

**Paramètres clés :**

| Paramètre | Défaut | Description |
|-----------|--------|-------------|
| `-GuestInactiveDays` | `90` | Seuil inactivité guests |
| `-KeycloakUrl` | Vide | URL API Keycloak (active le périmètre 5) |
| `-KeycloakToken` | Vide | Bearer token Keycloak |

**Exemple :**
```powershell
# Audit standard
.\audit\Audit-FederationTrusts.ps1 -Client "Banque XYZ"

# Avec analyse Keycloak
.\audit\Audit-FederationTrusts.ps1 -Client "Banque XYZ" `
    -KeycloakUrl "https://keycloak.corp.com" `
    -KeycloakToken "eyJhbGci..."
```

**5 périmètres analysés :**
1. Guests Entra B2B — inactifs, jamais connectés, invitations en attente
2. Domaines fédérés SAML — certificats de signature, dates d'expiration
3. Politiques de collaboration externe — qui peut inviter des guests
4. Politiques CA pour les guests — souvent absentes (les guests contournent le MFA)
5. Keycloak — clients publics, redirection wildcard, brute force, SSL (si configuré)

**Point d'attention :** Un certificat SAML expiré bloque immédiatement TOUS les utilisateurs du domaine fédéré. Surveiller ce point avec vigilance.

---

## D3 — Audit-ConditionalAccess.ps1

**Objectif :** Évaluer la cohérence et la couverture des politiques d'accès conditionnel.

**Rôle requis :** Security Reader

**Paramètres clés :**

| Paramètre | Défaut | Description |
|-----------|--------|-------------|
| `-ExcludedBreakglassAccounts` | Vide | UPN des comptes breakglass à ne pas signaler |

**Exemple :**
```powershell
.\audit\Audit-ConditionalAccess.ps1 -Client "Banque XYZ"

# Avec comptes breakglass documentés
.\audit\Audit-ConditionalAccess.ps1 -Client "Banque XYZ" `
    -ExcludedBreakglassAccounts @("bg1@corp.com", "bg2@corp.com")
```

**Deux fichiers CSV produits :**
- `Audit-ConditionalAccess_<date>.csv` — findings (risques)
- `Audit-ConditionalAccess_<date>_Inventory.csv` — inventaire complet de toutes les politiques

**6 dimensions analysées :**
1. Inventaire complet — état, contrôles, périmètre de chaque politique
2. Applications sans aucune politique CA active
3. Utilisateurs exclus de toutes les politiques "All users" (hors breakglass)
4. Politiques en mode Report-Only depuis plus de 30 jours
5. Conflits et redondances entre politiques
6. Conditions de risque Entra ID Protection non exploitées

**Bonus score :** +5 points si des politiques exploitent le risque de connexion, +5 si elles exploitent le risque utilisateur.

---

## D4 — Audit-OAuthApplications.ps1

**Objectif :** Inventorier les identités applicatives et leurs permissions.

**Rôle requis :** Cloud Application Administrator (Reader)

**Paramètres clés :**

| Paramètre | Défaut | Description |
|-----------|--------|-------------|
| `-SecretExpiryWarningDays` | `90` | Seuil d'alerte expiration secret |
| `-InactiveDays` | `90` | Seuil inactivité application |
| `-HighRiskPermissions` | Liste prédéfinie | Permissions Graph considérées à haut risque |
| `-ExportAll` | Non | Exporter toutes les apps, y compris conformes |

**Exemple :**
```powershell
.\audit\Audit-OAuthApplications.ps1 -Client "Banque XYZ"

# Alerte précoce sur les secrets (60 jours)
.\audit\Audit-OAuthApplications.ps1 -Client "Banque XYZ" -SecretExpiryWarningDays 60
```

**5 périmètres analysés :**
1. Permissions à haut risque — distinction `Application` (daemon) vs `Delegated`
2. Secrets et certificats expirés ou expirant dans le seuil défini
3. Consentements utilisateurs OAuth (non-admin) — vecteur OAuth Consent Phishing
4. Applications orphelines — actives sans connexion détectée
5. Flux à risque — flux implicite activé, redirectURI wildcard/HTTP

**Distinction clé :** Une permission de type `Application` (AppRole) agit sans utilisateur connecté — un seul token compromis donne accès à toutes les ressources du tenant. C'est structurellement plus dangereux qu'une permission `Delegated`.

---

## Format JSON commun à tous les domaines

Chaque script produit un fichier `.json` avec la même structure de base :

```json
{
  "_schema": "iam-federation-lab/audit-<domaine>/v1.0",
  "RunId": "A3F8C2D1",
  "Domain": "D1 — MFA Coverage",
  "Client": "Banque XYZ",
  "Date": "2026-03-29",
  "Score": 74,
  "ScoreLabel": "PARTIEL",
  "Statistics": { ... },
  "TopFindings": [ ... ],
  "RegulatoryMapping": {
    "FINMA_2023_1_S42": "PARTIEL",
    "CSSF_22806_Ctrl7": "NON_CONFORME",
    "DORA_Art9_S4b": "PARTIEL",
    "ISO27001_A85": "PARTIEL"
  },
  "NextStep": "Remediate-MFACoverage.ps1 -AuditReport '...' -DryRun"
}
```

Le champ `NextStep` contient directement la commande de remédiation à copier-coller.

---

*Page suivante : [Remediation-Guide](Remediation-Guide)*
