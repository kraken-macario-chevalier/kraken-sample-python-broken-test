# kraken-sample-python-broken-test

Variante cassée de `kraken-sample-python` : un test échoue (`tests/test_transform.py`). Type détecté : `python`.

Attendu dans la CI : étape `tests` en échec, pas d'image publiée, pas de déploiement.

## Lancer en local

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
.venv/bin/pytest -q    # 1 failed, 4 passed
```

## Limites

Ce dépôt n'a pas de `Dockerfile` : il ne passe pas tel quel le workflow du Lab 3b. Il sert à la détection des types, aux tests du projet et à la soutenance.

## Branché sur Kraken

Ce dépôt appelle le workflow réutilisable de `kraken-macario-chevalier/kraken` (voir `.github/workflows/ci.yml`).
