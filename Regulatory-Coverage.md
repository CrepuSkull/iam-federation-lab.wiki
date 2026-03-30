# Regulatory-Coverage — Couverture réglementaire

> Ce document établit la correspondance entre les contrôles techniques du repo  
> et les exigences réglementaires FINMA, CSSF, DORA et ISO 27001.

---

## Synthèse par référentiel

### FINMA Circ. 2023/1 — Risques opérationnels et résilience (Suisse)

**Applicable à :** Banques et gestionnaires de fortune soumis à la FINMA.  
**Remplace :** FINMA Circ. 2008/21.

| Paragraphe | Thème | Domaine(s) couvrant | Contrôle technique |
|-----------|-------|--------------------|--------------------|
| §32 | Documentation des risques opérationnels | D3, D6 | Inventaire CA, rapport synchronisation |
| §38 | Traçabilité des opérations TI | D2, D5, D6 | Logs d'exécution horodatés, manifeste JSON |
| §42 | Authentification forte obligatoire | D1, D2, D3, D6 | MFA coverage, blocage legacy, politique CA, Seamless SSO |
| §51 | Conservation des preuves | Tous | Archivage CSV/JSON/LOG dans `Reports/` |

**Niveau de preuve recommandé pour missions FINMA :** L3 (SHA-256 + Signature CA + RFC 3161 via iam-evidence-sealer)

---

### CSSF Circ. 22/806 — Gestion des risques TIC (Luxembourg)

**Applicable à :** Établissements de crédit et entreprises d'investissement (CSSF).  
**Base :** Transposition EBA/GL/2019/04.

| Contrôle | Domaine | Couverture | Preuve produite |
|---------|---------|------------|-----------------|
| Ctrl 7 | Gestion des identités et accès — non-répudiation | D1, D2, D4, D5, D6 | CSV findings + rapport d'exécution scellé |
| Ctrl 8 | Journalisation et surveillance | D2, D3, D6 | Fichiers `.log` horodatés par RunId unique |
| Ctrl 12 | Traçabilité des remédiations | Tous | CSV Executed + SHA-256 + CSV Validated scellé |
| Ctrl 15 | Tests et audit | Tous | Mode `-DryRun` avec log de simulation |

**Niveau de preuve recommandé pour missions CSSF :** L2 minimum, L3 pour les livrables de clôture

---

### DORA — Digital Operational Resilience Act (UE 2022/2554)

**Applicable depuis :** 17 janvier 2025.  
**Périmètre :** Entités financières UE + prestataires TIC critiques.

| Article | Thème | Domaine(s) couvrant | Contrôle technique |
|---------|-------|--------------------|--------------------|
| Art. 9 §4(b) | Protection contre l'accès non autorisé et la manipulation | D1, D2 | MFA obligatoire, blocage legacy |
| Art. 9 §4(c) | Détection des activités anormales | D2, D3, D6 | Logs connexion, politiques CA avec condition risque, surveillance sync |
| Art. 9 (général) | Sécurité des systèmes TIC | D4, D5 | Permissions applicatives, fédération externe |
| Art. 12 | Gestion des prestataires tiers | D5 | Guests B2B, domaines fédérés, collaboration externe |
| Art. 15 | Tests de résilience numérique | Tous | Mode `-DryRun` documenté |

---

### ISO 27001:2022

**Applicabilité :** Référentiel international, applicable à toutes les organisations.

| Contrôle Annexe A | Thème | Domaine(s) couvrant |
|-------------------|-------|---------------------|
| A.5.15 | Contrôle d'accès | D3, D4 |
| A.5.16 | Gestion des identités | D5 — guests et fédération |
| A.5.17 | Informations d'authentification | D1, D2 |
| A.5.18 | Droits d'accès | D4 — permissions applicatives |
| A.8.2 | Droits d'accès privilégiés | D6 — Tier 0 et compte service sync |
| A.8.5 | Authentification sécurisée | D1, D2, D3 |
| A.8.16 | Surveillance des activités | D6 — journalisation synchronisation |
| A.8.17 | Synchronisation des horloges | D5 — certificats SAML, D4 — secrets |

---

## Matrice de couverture synthétique

```
                      D1    D2    D3    D4    D5    D6
                     MFA  Legacy  CA  OAuth  Feder  Sync
                    ─────────────────────────────────────
FINMA §42 (MFA)      ✅    ✅    ✅    ─     ─     ✅
FINMA §38 (trace)    ✅    ✅    ✅   ✅    ✅    ✅
FINMA §32 (docs)     ─     ─    ✅    ─     ─     ✅
CSSF Ctrl 7          ✅    ✅    ─    ✅    ✅    ✅
CSSF Ctrl 8          ─     ✅   ✅    ─     ─     ✅
DORA Art. 9 §4(b)    ✅    ✅    ─     ─     ─     ─
DORA Art. 9 §4(c)    ─     ✅   ✅    ─     ─     ✅
DORA Art. 9          ─     ─     ─    ✅    ✅    ✅
DORA Art. 12         ─     ─     ─     ─    ✅    ─
ISO 27001 A.8.5      ✅    ✅   ✅    ─     ─     ─
ISO 27001 A.5.15     ─     ─    ✅   ✅    ─     ─
ISO 27001 A.5.16     ─     ─     ─     ─    ✅    ─
ISO 27001 A.8.16     ─     ─     ─     ─     ─    ✅
ISO 27001 A.8.17     ─     ─     ─    ✅    ✅    ─
```

---

## Questions types d'un auditeur FINMA/CSSF — Réponses avec ce repo

**Q : Pouvez-vous démontrer que tous vos accès distants nécessitent une authentification forte ?**

```powershell
.\audit\Audit-MFACoverage.ps1 -Client "[NomClient]"
# → Rapport JSON avec taux MFA exact et mapping FINMA §42
.\audit\Audit-ConditionalAccess.ps1 -Client "[NomClient]"
# → Inventaire des politiques CA avec couverture "All apps"
```

**Q : Comment détectez-vous et bloquez-vous les protocoles d'authentification obsolètes ?**

```powershell
.\audit\Audit-LegacyAuth.ps1 -Client "[NomClient]"
# → Liste des connexions SMTP/NTLM/IMAP actives
# → État des politiques CA de blocage legacy
# → Rapport avec mapping DORA Art. 9 §4(b)
```

**Q : Vos rapports d'audit sont-ils inaltérables depuis leur production ?**

```powershell
# Depuis iam-evidence-sealer/
.\Invoke-SecureAudit.ps1 -ScriptPath "...\Audit-MFACoverage.ps1" -Sign -Timestamp
.\Verify-SealedReport.ps1 -ReportPath "...\Audit-MFACoverage_2026-03-29.csv"
# → ✅ INTÉGRITÉ CONFIRMÉE
```

**Q : Comment gérez-vous les accès tiers (prestataires, guests) ?**

```powershell
.\audit\Audit-FederationTrusts.ps1 -Client "[NomClient]"
# → Inventaire guests B2B avec état et dernière connexion
# → Certificats SAML et dates d'expiration
# → Politique de collaboration externe (DORA Art. 12)
```

**Q : Les applications ont-elles des permissions minimales justifiées ?**

```powershell
.\audit\Audit-OAuthApplications.ps1 -Client "[NomClient]"
# → Liste des applications avec permissions Application *.All
# → Consentements utilisateurs non-admin
# → Secrets expirés ou expirant
```

---

## Bloc "Méthodologie" pour les rapports de mission

Copier-coller dans la section Méthodologie d'un rapport de conformité :

```markdown
## Méthodologie d'audit IAM/Authentification

Les contrôles d'authentification et de fédération ont été réalisés via l'IAM-Lab Framework
(github.com/CrepuSkull/iam-federation-lab), module iam-federation-lab v1.0.

6 domaines ont été audités en lecture seule :
- D1 MFA Coverage — couverture et force des méthodes d'authentification
- D2 Legacy Auth — détection des protocoles contournant le MFA
- D3 Conditional Access — cohérence et couverture des politiques CA
- D4 OAuth/OIDC Apps — permissions applicatives et gestion des secrets
- D5 Federation & Guests — accès externes et fédération
- D6 Hybrid Sync — synchronisation AD ↔ Entra ID

Chaque rapport produit est accompagné d'un score /100, d'un mapping réglementaire
(FINMA/CSSF/DORA/ISO 27001) et d'un manifeste JSON de traçabilité.

Les livrables sont scellés via iam-evidence-sealer (SHA-256 + Signature X.509
+ Horodatage RFC 3161) — vérifiables de façon indépendante par l'auditeur.

Commande de vérification : .\Verify-SealedReport.ps1 -ReportPath <rapport.csv>
```

---

*Retour à : [Home](Home) | [Audit-Guide](Audit-Guide) | [Remediation-Guide](Remediation-Guide)*
