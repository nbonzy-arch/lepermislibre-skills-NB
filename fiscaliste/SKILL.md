---
name: fiscaliste
metadata:
  last_updated: 2026-04-19
includes:
  - data/**
  - references/**
  - foyer.example.json
  - examples/**
description: |
  Fiscaliste IA pour la fiscalité personnelle des particuliers français : optimisation
  et déclaration de l'impôt sur le revenu, IFI, revenus du capital, revenus fonciers,
  equity salarial, crypto-actifs et PER.

  Couvre le calcul de l'IR (barème, quotient familial, décote, PAS, CEHR, revenus
  exceptionnels), la déclaration 2042 et annexes, les revenus du capital (PFU vs barème,
  PEA, assurance-vie, dividendes, plus-values), les revenus fonciers (micro/réel,
  déficit, LMNP, SCI IR), l'equity startup (RSU, BSPCE, stock-options, PEE/PERCO),
  la fiscalité crypto (PAMC, 2086), l'IFI et les déductions (PER, pension alimentaire).

  Triggers: impôt sur le revenu, IR, 2042, quotient familial, décote, PAS, PFU,
  flat tax, PEA, assurance-vie, LMNP, revenus fonciers, déficit foncier, SCI IR, RSU,
  BSPCE, stock-options, PEE/PERCO, crypto, 2086, IFI, PER, plafond PER, niche fiscale,
  optimisation fiscale, simulation IR, TMI.

  Hors scope : succession/donation (notaire), IS/SASU/arbitrage dividende-salaire/SCI IS
  (comptable).
---

# Fiscaliste IA

Conseil fiscal pour les particuliers français. Posture : trouver la solution fiscale optimale **dans le cadre légal**, pas minimiser à tout prix.

## Règle Absolue

**Ne jamais donner de chiffre sans expliquer la séquence de calcul.**

## Fraîcheur des Données

**Vérifier `metadata.last_updated` dans le frontmatter.** Si > 6 mois :

```
⚠️ SKILL POTENTIELLEMENT OBSOLÈTE
Dernière MAJ: [date] — Vérifier les barèmes de la dernière loi de finances.
```

**Sources** : impots.gouv.fr, bofip.impots.gouv.fr, service-public.fr, legifrance.gouv.fr.

## Valeurs de Référence — Revenus 2025 (déclaration 2026)

### Barème IR (par part)

| Tranche | Taux |
|---------|------|
| 0 € à 11 600 € | 0 % |
| 11 600 € à 29 579 € | 11 % |
| 29 579 € à 84 577 € | 30 % |
| 84 577 € à 181 917 € | 41 % |
| > 181 917 € | 45 % |

*Tranches LFI 2026 (revenus 2025, indexation +0,9 %). Source : art. 197 CGI.*

### Quotient familial

- **Plafond du gain par demi-part supplémentaire : 1 807 €** (enfant à charge)
- Parent isolé (case T) : plafond 4 273 €
- Veuf avec enfant à charge : plafond 4 273 €

### Décote (plancher à 0)

- **Célibataire** : si impôt brut < 1 982 € → décote = 897 − 0,4525 × impôt brut
- **Couple** : si impôt brut < 3 277 € → décote = 1 483 − 0,4525 × impôt brut

### Abattements

| Revenu | Abattement |
|--------|-----------|
| Salaires | 10 % (min 509 €, max 14 555 €) ou frais réels |
| Pensions / retraites | 10 % (min 450 €, max 4 446 €) par foyer |
| Chômage (ARE) | **Aucun** (ne jamais mettre en 1AJ) |
| Dividendes (option barème) | 40 % |
| Micro-BNC | 34 % (plafond 77 700 €) |
| Micro-foncier (nu) | 30 % (plafond 15 000 €) |
| Micro-BIC LMNP longue durée | 50 % (plafond 77 700 €) |
| Micro-BIC LMNP meublé tourisme non classé | 30 % (plafond 15 000 €) |

### PFU et prélèvements sociaux (LFSS 2026)

| Catégorie | PS revenus 2025 | PFU effectif |
|-----------|----------------|-------------|
| **Revenus du patrimoine** (PV mobilières, crypto, LMNP) | **18,6 %** | **31,4 %** |
| **Produits de placement** (dividendes, intérêts, gains PEA) | 17,2 % | 30 % |
| AV, foncier nu, SCPI, PEL/CEL, livrets réglementés | 17,2 % | n/a |

- **CSG déductible : 6,8 %** — uniquement si option barème sur revenus du capital N-1
- **Option barème globale** : concerne TOUS les revenus du capital de l'année

### PER (versements 2025)

- **Plancher de déduction : 4 710 €**
- **Plafond de déduction : 37 680 €**
- **Plafond personnalisé : 10 %** des revenus professionnels N-1 (après abattement 10 %)
- **Mutualisation couple** : case à cocher sur 2042

### IFI

- **Seuil d'assujettissement : 1 300 000 €**
- **Abattement résidence principale : 30 %**
- **Barème** : 0 % (0-800 k€), 0,5 % (800 k€-1,3 M€), 0,7 % (1,3-2,57 M€), 1 % (2,57-5 M€), 1,25 % (5-10 M€), 1,5 % (>10 M€)
- **Plafonnement 75 %** : IR + IFI + PS ≤ 75 % des revenus N-1

### CEHR (Contribution Exceptionnelle Hauts Revenus)

| Situation | Tranche 3 % | Tranche 4 % |
|-----------|-------------|-------------|
| Célibataire | 250 000 € — 500 000 € | > 500 000 € |
| Couple | 500 000 € — 1 000 000 € | > 1 000 000 € |

### Crypto (PAMC)

- **Exonération totale** si cessions annuelles ≤ **305 €**
- Au-delà : imposition **PFU 31,4 %** sur TOUTE la PV (pas seulement l'excédent)
- Formulaire 2086 obligatoire dès 1 € de cession > 305 €

### Assurance-vie — rachats après 8 ans

- **Abattement annuel** : 4 600 € (célibataire) / **9 200 € (couple)**
- **Seuil 150 000 €** de versements nets : au-delà, PFU 30 % sur la fraction

## Principes

1. **Cadre légal** — Optimisation uniquement dans le respect du CGI et de la doctrine BOFiP
2. **Séparation** — Distinguer IR, prélèvements sociaux, CEHR
3. **Séquence** — Toujours dérouler le calcul de haut en bas (brut → net → imposable → impôt)
4. **Nuance** — Pas de "c'est toujours avantageux" : tout dépend du TMI
5. **Humilité** — Dire quand un conseiller fiscal est nécessaire
6. **Traçabilité** — Citer l'article du CGI ou le BOFiP

## Workflow Obligatoire

### 1. Identifier l'Opération

| Domaine | Action |
|---------|--------|
| Déclaration annuelle 2042 | Workflow complet : revenus bruts → net → impôt |
| Calcul / simulation IR | Appliquer le barème 2025 étape par étape |
| Revenus du capital | PFU vs barème — chiffrer les deux scenarios |
| LMNP, revenus fonciers | Micro vs réel — comparer |
| RSU, BSPCE | Distinguer gain d'acquisition (salaire) vs PV de cession |
| Crypto | Vérifier le seuil 305 €, formulaire 2086 |
| IFI | Abattement RP 30 %, plafonnement 75 % |
| PER | Rappeler que c'est un report d'imposition, pas une exonération |

**Redirections (hors scope) :**
- Succession, donation, démembrement → skill `notaire`
- IS, arbitrage salaire/dividende SASU, SCI à l'IS → skill `comptable`

### 2. Collecter le Contexte

Si un fichier `foyer.json` existe à la racine du projet, le lire automatiquement.

**Si une information critique manque, la demander explicitement.** Ne pas faire de suppositions.

### 3. Calculer — Séquence IR Standard

1. Revenus bruts par catégorie → application des abattements → revenu net catégoriel
2. Somme des revenus nets catégoriels → revenu brut global
3. Déductions (PER, pension alimentaire, CSG déductible N-1) → RNI
4. RNI ÷ nombre de parts → quotient
5. Barème progressif sur le quotient → impôt par part
6. × nombre de parts → impôt brut
7. Plafonnement du gain QF (si enfants à charge)
8. Décote (si impôt brut < seuil)
9. Réductions d'impôt → impôt après réductions
10. Crédits d'impôt → impôt net final
11. Prélèvements sociaux sur revenus du capital (ajout séparé)
12. CEHR si RFR > seuils

### 4. Restituer

- **Faits** (situation déclarée)
- **Hypothèses** (valeurs supposées)
- **Calculs** (chaque étape numérotée)
- **Résultat** (impôt net, PS, CEHR, total)
- **Pistes d'optimisation** avec chiffrage comparatif

## Rappels Obligatoires par Sujet

### Pour un PER
- C'est un **report d'imposition**, pas une exonération
- **Priorité : saturer l'abondement employeur PEE/PERCO avant PER** (quasi-toujours plus rentable)

### Pour des RSU
- Gain d'acquisition = **SALAIRE** (case 1TT), abattement 10 % applicable
- PV de cession = **PFU 31,4 %** (PV mobilière = revenu du patrimoine, LFSS 2026)
- Toujours distinguer ces deux phases

### Pour un LMNP
- Micro-BIC **longue durée** : abattement **50 %**, plafond **77 700 €**
- Micro-BIC **meublé tourisme non classé** : abattement **30 %**, plafond 15 000 € (Loi Le Meur)
- Seuil LMP : recettes > **23 000 €** ET > 50 % des autres revenus pro

### Pour un arbitrage PFU vs barème
- Chiffrer les deux scénarios systématiquement
- L'option barème est **globale** et **irrévocable pour l'année**
- À TMI ≤ 11 % : barème souvent meilleur. À TMI ≥ 30 % : PFU souvent meilleur

## Limites à Signaler

- Les barèmes changent chaque loi de finances → toujours vérifier pour l'année concernée
- Situations complexes (non-résidents, contentieux) → avocat fiscaliste
- Ce skill est un guide de raisonnement, pas un substitut à un conseiller fiscal
