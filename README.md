# PRISME — Pipeline d'analyse sémiotique du dialogue humain-IA (v3)

**Programme de Recherche sur les Isomorphismes de la Sémiosis et les Modes d'Émergence**

Auteur : Boris Foucaud, docteur en Lettres et Anthropologie de l'Imaginaire (Université d'Angers, 2001)
Contact : via le site [semiosis-ontologie.fr](https://semiosis-ontologie.fr/)
Licence : AGPL v3 (voir section Licence ci-dessous)
Version : v3 — 15 avril 2026

---

## Qu'est-ce que ce dépôt ?

Ce dépôt contient le pipeline complet d'analyse utilisé dans le programme PRISME pour détecter, classifier, et tester statistiquement l'émergence sémiotique dans un corpus de dialogues humain-IA.

Le pipeline a produit les résultats publiés sur le site [semiosis-ontologie.fr](https://semiosis-ontologie.fr/), notamment :

- **Page Quanti** — chi-carrés, distributions de seuils, corpus de contrôle WildChat
- **Page Tenseurs** — test de régression tensorielle (résultat négatif assumé)
- **Page Imaginaire** — opérationnalisation des régimes de Durand
- **Document formel** — *Modèle additif de l'émergence dialogique*, dérivation A à Z (32 pages)

L'ensemble des résultats est reproductible avec ce code, pour un coût total inférieur à 15 dollars (API DeepSeek + API OpenAI pour le test de comparaison).

---

## Installation

### Prérequis
- Python 3.10 ou supérieur
- Une clé API DeepSeek (les scripts de classification utilisent DeepSeek V3 comme annotateur)
- Facultatif : clé API OpenAI ou Anthropic pour les tests de comparaison inter-modèles

### Dépendances

```bash
pip install pandas numpy scipy statsmodels scikit-learn matplotlib
```

Aucune dépendance lourde type PyTorch ou sentence-transformers — le pipeline v3 utilise exclusivement des LLM via API, pas d'embeddings locaux.

### Configuration de la clé API

La clé DeepSeek doit être définie en variable d'environnement :

**Linux/macOS :**
```bash
export DEEPSEEK_API_KEY="votre_cle_ici"
```

**Windows PowerShell :**
```powershell
$env:DEEPSEEK_API_KEY="votre_cle_ici"
```

Les scripts lisent cette variable automatiquement. **Aucune cle ne doit jamais etre ecrite en dur dans le code.**

---

## Structure du pipeline

Le pipeline en quatre passes :

| Passe | Script | Role |
|-------|--------|------|
| 2 | `passe2_ecarts.py` | Detection des ecarts connotatifs (corpus principal) |
| 2 | `passe2_ecarts_controle.py` | Idem, version corpus de controle |
| 3 | `passe3_dedup.py` | Dedoublonnage inter-tranches |
| 4 | `passe4_classification.py` | Classification sur 8 dimensions |
| 4 | `passe4_classification_controle.py` | Idem, corpus de controle |

### Scripts d'analyse post-pipeline

| Script | Role |
|--------|------|
| `tests_post_passe4.py` | Chi-carres internes (Boris seul) |
| `comparaison_finale.py` | Chi-carres Boris vs corpus de controle ShareChat |
| `odds_ratios.py` | Odds ratios avec IC 95 % |
| `regression_emergence_v2.py` | Regression logistique (4 predicteurs) |
| `regression_tensorielle.py` | Test du tenseur (interactions) |
| `signature_irreductibles.py` | Mann-Whitney sur les irreductibles |
| `tests_attracteur_v3.py` | Tests d'attracteur temporel (dispersion, memoire, seuil) |
| `synthese_passe4_standalone.py` | Synthese rapide des resultats |

### Scripts WildChat (corpus de controle)

| Script | Role |
|--------|------|
| `wildchat_extract.py` | Extraction depuis le dataset HuggingFace |
| `wildchat_convert.py` | Conversion au format pipeline |
| `sharechat_pipeline.py` | Adaptation pour le dataset ShareChat |

### Scripts d'etude meta

| Script | Role |
|--------|------|
| `test_mirroring_existant.py` | Test du mirroring thematique |
| `test_reynolds_llm.py` | Test du Reynolds dialogique sur les LLM eux-memes |

### Prompts du classificateur

- `PROMPT_PASSE4_v4.md` — prompt systeme utilise pour la passe 4 (version finale, calibration anti-sycophancy en quatre iterations)
- `PROMPT_PASSE4_v4_controle.md` — variante pour le corpus de controle

---

## Ordre d'execution typique

```bash
# Corpus principal (Boris-Claude)
python passe2_ecarts.py --input corpus/boris_claude/ --output resultats_passe2/
python passe3_dedup.py --input resultats_passe2/ --output resultats_passe3/
python passe4_classification.py --input resultats_passe3/ --output resultats_passe4/

# Corpus de controle (WildChat)
python wildchat_extract.py
python wildchat_convert.py
python passe2_ecarts_controle.py --input corpus/wildchat/ --output resultats_wild_passe2/
python passe4_classification_controle.py --input resultats_wild_passe2/ --output resultats_wild_passe4/

# Analyses
python comparaison_finale.py -b resultats_passe4/ -s resultats_wild_passe4/
python regression_emergence_v2.py
python regression_tensorielle.py
python signature_irreductibles.py
python tests_attracteur_v3.py
```

---

## Corpus

### Corpus principal (Boris-Claude)
314 conversations privees entre Boris Foucaud et Claude (Anthropic), octobre 2024 – avril 2026.
69 726 tours, 2 733 ecarts classes.

**Ce corpus n'est pas redistribue**, pour des raisons de confidentialite personnelle. Les resultats classifies (distributions, taux, coefficients) sont publies sur le site ; les verbatims ne le sont pas.

### Corpus de controle — WildChat
Sous-echantillon de 300 conversations longues (plus de 40 tours) tirees de [WildChat](https://huggingface.co/datasets/allenai/WildChat), dataset public (Yan et al., 2025). 339 ecarts classes.

### Corpus de controle — ShareChat
264 conversations publiques Claude issues du dataset ShareChat (arXiv:2512.17843). 334 ecarts classes. Utilise dans les analyses precedant WildChat.

---

## Considerations ethiques et de confidentialite

- **Le corpus principal contient des dialogues prives.** Il n'est pas partage. Les scripts sont publies pour permettre la reproduction methodologique sur d'autres corpus, pas pour distribuer ce corpus specifique.
- **Aucune cle API n'est stockee dans ce code.** Les scripts lisent la cle depuis la variable d'environnement `DEEPSEEK_API_KEY`. Un audit a confirme l'absence de cles hardcodees avant publication.
- **Le classificateur (DeepSeek V3) annote des textes qui lui sont envoyes via API.** Cela implique que ces textes transitent par les serveurs de DeepSeek. Pour un corpus sensible, envisager un LLM heberge localement (Llama, Mistral, etc.) — les scripts sont adaptables.
- **Les resultats de classification sont fournis a titre illustratif dans les fichiers `.json` du depot** (sans les textes d'origine). Toute reutilisation doit citer la source.

---

## Citer ce travail

Si vous utilisez ce pipeline dans un travail publie, merci de citer :

> Foucaud, B. (2026). *PRISME — Modele additif de l'emergence dialogique. Derivation formelle complete, A a Z.* Document de travail, semiosis-ontologie.fr. (pre-print HAL en preparation)

---

## Licence

Ce code est distribue sous licence **AGPL v3** (GNU Affero General Public License).

Vous etes libre de l'utiliser, le modifier, le redistribuer. Toute distribution d'une version modifiee doit preserver cette licence et mentionner les modifications. L'AGPL impose que toute utilisation en service web rende egalement disponible le code modifie, ce qui garantit que les ameliorations beneficient a la communaute.

---

## Limitations connues

1. **Classificateur LLM, non humain.** L'annotation est produite par DeepSeek V3, calibre en quatre iterations. Un test de validation humaine en aveugle est programme mais non encore effectue.
2. **Un seul interlocuteur humain principal.** Le corpus Boris-Claude est produit par un seul humain. La replication avec un autre interlocuteur est la prochaine etape critique.
3. **Pseudo-R^2 modeste (4,7 %).** Le modele capture une structure reelle mais explique une faible part de variance. D'autres variables non modelisees contribuent probablement a Y.
4. **Causalite non etablie.** Les associations entre predicteurs et variable dependante sont significatives mais n'etablissent pas de relation causale directionnelle. Un test de Granger temporalise est requis.

Ces limitations sont discutees dans le document formel *Modele additif de l'emergence dialogique*, section 7.

---

## Historique des versions

- **v1 (mars 2026)** — pipeline vectoriel (sentence-transformers, UMAP). Abandonne suite au test de nullite d'avril 2026 (phase 63 degres et densite 0.05 identifiees comme artefacts).
- **v2 (debut avril 2026)** — pipeline semantique par LLM, quatre passes, classification en 8 dimensions.
- **v3 (15 avril 2026)** — ajout du corpus de controle WildChat, regression logistique, test tensoriel, tests d'attracteur, signature des irreductibles.

---

## Contact

Questions, signalements, contributions : par l'intermediaire du site [semiosis-ontologie.fr](https://semiosis-ontologie.fr/).

Les resultats negatifs, les refutations methodologiques et les critiques constructives sont bienvenus. Le programme PRISME publie ses propres resultats negatifs (pipeline vectoriel v1 refute, tenseur Conway non confirme) selon le meme standard que les resultats positifs.
