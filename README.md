# PrediMBDS

API de prédiction servie avec **FastAPI** et instrumentée avec **Prometheus**, réalisée pour le cours **DevOps du M2 MBDS**. Le modèle (régression logistique sur le jeu Iris) est volontairement simple : le but est le pipeline (tests, versionnement, supervision), pas le modèle.

## Endpoints

| Méthode | Route | Rôle |
|---|---|---|
| GET | `/health` | Statut et version |
| GET | `/version` | Version déployée (`APP_VERSION`) |
| POST | `/predict` | Prédit l'espèce à partir de 4 mesures (> 0) |
| GET | `/metrics` | Métriques Prometheus |

Exemple :

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"sepal_length": 5.1, "sepal_width": 3.5, "petal_length": 1.4, "petal_width": 0.2}'
# {"classe": "setosa", "version": "dev"}
```

Métriques : `predimbds_predictions_total{classe}` et `predimbds_prediction_seconds`.

## Lancer en local

```bash
pip install -r requirements.txt -r requirements-dev.txt
python train.py                 # crée model/model.joblib
uvicorn app.main:app --reload   # http://localhost:8000/docs
pytest
```

## Variables d'environnement

| Variable | Défaut | Rôle |
|---|---|---|
| `MODEL_PATH` | `model/model.joblib` | Modèle à charger |
| `APP_VERSION` | `dev` | Version renvoyée par l'API |

## Structure

```
train.py           entraînement du modèle
app/main.py        API FastAPI + métriques
tests/test_api.py  tests
```
