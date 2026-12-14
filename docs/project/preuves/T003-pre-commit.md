# T003 — Hooks pre-commit : installation et test (preuve)

Ticket : T003 · Epic EP-00 (KAN-3) · Sprint S01 · Responsable : WA · Relecteur : LH
Date du test : 2026-12-12 · pre-commit 4.7.0 · Python 3.13 · Go 1.24.7

## 1. Ce qui a été vérifié
| Contrôle | Résultat |
|---|---|
| `pre-commit install` crée le hook `.git/hooks/pre-commit` | OK |
| `pre-commit run --all-files` passe sur tout le dépôt | OK après corrections (section 3) |
| Un commit contenant un faux jeton GitHub est **refusé** par gitleaks | OK, commit bloqué (code retour 1) |

## 2. Preuve : commit avec faux secret bloqué
Fichier de test `faux_secret.env` contenant `GITHUB_TOKEN=ghp_<36 caractères aléatoires>` (jeton inventé, jamais valide), ajouté puis commité. Le fichier a été supprimé après le test ; la valeur est masquée ci-dessous.

```text
$ git add faux_secret.env && git commit -m "test: faux secret (ne doit pas passer)"
fix end of files.........................................................Passed
trim trailing whitespace.................................................Passed
check yaml...........................................(no files to check)Skipped
check json...........................................(no files to check)Skipped
check for merge conflicts................................................Passed
check for added large files..............................................Passed
detect private key.......................................................Passed
ruff.................................................(no files to check)Skipped
black................................................(no files to check)Skipped
prettier.............................................(no files to check)Skipped
Detect hardcoded secrets.................................................Failed
- hook id: gitleaks
- exit code: 1

○
    │╲
    │ ○
    ○ ░
    ░    gitleaks

Finding:     GITHUB_TOKEN=REDACTED
Secret:      REDACTED
RuleID:      github-pat
Entropy:     4.821928
File:        faux_secret.env
Line:        1
Fingerprint: faux_secret.env:github-pat:1

9:45PM INF 0 commits scanned.
9:45PM INF scanned ~54 bytes (54 bytes) in 36.1ms
9:45PM WRN leaks found: 1

code retour git commit: 1
```

Le commit n'a pas été créé : `git log` montre toujours le commit précédent.

## 3. Problèmes trouvés et corrigés
1. **gitleaks v8.22.1 plantait** (`panic: wasm error: invalid table access` dans go-re2) quand il est compilé avec Go ≥ 1.24 : le hook échouait toujours, donc il ne protégeait rien. Passage à **v8.30.1**, qui fonctionne.
2. **Ruff cassait le tri des imports de `apps/api`** : `src = ["app", "tests"]` faisait chercher le paquet `app` dans `apps/api/app/app`, donc `app` était classé comme bibliothèque tierce. Corrigé en `src = ["."]`, avec `alembic` forcé en tiers (sinon le dossier local `alembic/` le masque). La règle **BLE** est activée pour que le `# noqa: BLE001` existant ait un sens (sinon ruff le supprimait).
3. Correctifs automatiques appliqués une fois : prettier sur 10 fichiers de `apps/web` (code jamais formaté), fins de fichier et espaces en fin de ligne.

## 4. Résultat final de `pre-commit run --all-files`
```text
fix end of files.........................................................Passed
trim trailing whitespace.................................................Passed
check yaml...............................................................Passed
check json...............................................................Passed
check for merge conflicts................................................Passed
check for added large files..............................................Passed
detect private key.......................................................Passed
ruff.....................................................................Passed
black....................................................................Passed
prettier.................................................................Passed
Detect hardcoded secrets.................................................Passed
```

## 5. Reproduire sur son poste
```bash
pip install pre-commit        # ou pipx install pre-commit
pre-commit install            # une fois par clone
pre-commit run --all-files    # vérifie tout le dépôt
```
Sous Windows : Git Bash ou WSL. Le premier lancement télécharge les outils (quelques minutes) ; gitleaks a besoin de Go installé, sinon utiliser un binaire gitleaks via `language: system`.
