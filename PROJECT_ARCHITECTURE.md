# Architecture Complete du Projet Smart Bracelet

## 1. Vue Generale

Smart Bracelet est une application Flutter avec un module IA pour predire si l'utilisateur va repondre a une alerte de proximite. Le projet contient trois grands blocs:

- Application mobile Flutter
- Assets IA embarques dans l'application
- Pipeline de recherche, audit, entrainement et generation de rapports

## 2. Structure Principale

```text
braclet_app/
├── lib/                         # Code Flutter principal
├── assets/                      # Modeles IA, datasets et sons
├── ai_research/                 # Pipeline IA, datasets, rapports scientifiques
├── reports/                     # Resultats finaux demandes
├── thesis_package/              # Package pret pour memoire/thesis
├── python/                      # Ancien pipeline Python
├── android/                     # Projet Android Flutter
├── ios/                         # Projet iOS Flutter
├── web/                         # Projet Web Flutter
├── windows/                     # Projet Windows Flutter
├── linux/                       # Projet Linux Flutter
├── macos/                       # Projet macOS Flutter
├── test/                        # Tests Flutter
├── pubspec.yaml                 # Dependencies et assets Flutter
└── PROJECT_ARCHITECTURE.md      # Ce fichier
```

## 3. Architecture Flutter

```text
lib/
├── main.dart                    # Point d'entree de l'application
├── app_router.dart              # Navigation principale
├── models/                      # Modeles de donnees
├── services/                    # Services metier, IA, BLE, stockage
├── providers/                   # Providers d'etat
├── state/                       # Etat global de l'application
├── theme/                       # Theme visuel
├── pages/                       # Pages speciales
└── ui/                          # Interfaces utilisateur organisees par ecran
```

### 3.1 Services importants

```text
lib/services/
├── ai_service.dart              # Service IA principal, prediction et feedback
├── tflite_service.dart          # Chargement et inference du modele TFLite
├── dataset_service.dart         # Export des datasets depuis l'application
├── ble_service.dart             # Communication Bluetooth / bracelet
├── alarm_service.dart           # Gestion alarme sonore/vibration
├── notif_service.dart           # Notifications locales
├── settings_service.dart        # Parametres utilisateur
├── backup_service.dart          # Sauvegarde / restauration
├── insights_service.dart        # Statistiques et insights
└── prefs.dart                   # Acces SharedPreferences
```

### 3.2 Flux IA dans Flutter

```text
Bracelet BLE
   ↓
ble_service.dart
   ↓
AlertContext
   ↓
ai_service.dart
   ↓
tflite_service.dart
   ↓
assets/models/attention_model.tflite
   ↓
PredictionResult
   ↓
UI + feedback utilisateur
   ↓
dataset_service.dart
   ↓
CSV exportable pour recherche
```

## 4. Assets IA et Donnees

```text
assets/
├── model_lookup.json
├── sounds/
│   └── alarm.mp3
├── dataset/
│   ├── current.csv
│   ├── generated_dataset.csv
│   └── dataset_metadata.json
└── models/
    ├── attention_model.tflite
    ├── attention_model.keras
    ├── best_model.keras
    ├── optimal_vibration_level.tflite
    ├── feature_metadata.json
    ├── feature_scaler.json
    ├── training_log.csv
    └── training_history.png
```

### 4.1 Modele actif dans Flutter

Le modele actuellement charge par l'application est:

```text
assets/models/attention_model.tflite
```

Configuration associee:

```text
assets/models/feature_metadata.json
assets/models/feature_scaler.json
assets/model_lookup.json
```

## 5. Pipeline IA / Recherche

```text
ai_research/
├── dataset/
│   └── bracelet_dataset_full.csv
├── ScientificAIPhase/
│   ├── Program.cs
│   └── ScientificAIPhase.csproj
├── reports/
│   ├── model_comparison.csv
│   ├── model_comparison.json
│   ├── classification_report.json
│   ├── feature_importance.json
│   ├── dataset_audit.json
│   ├── improved_feature_dataset.csv
│   ├── Scientific_AI_Report.docx
│   ├── Scientific_AI_Report.pdf
│   └── figures/
├── complete_training_pipeline.py
├── complete_upgraded_pipeline.py
├── convert_to_tflite.py
├── generate_thesis_report.py
└── create_academic_report.py
```

### 5.1 Pipeline scientifique execute

Le pipeline principal actuellement utilise est:

```text
ai_research/ScientificAIPhase/Program.cs
```

Il fait:

- Audit dataset
- Suppression des colonnes de leakage
- Feature engineering
- Rebalancement SMOTE / ADASYN / undersampling
- Comparaison Logistic Regression, Random Forest, XGBoost-style, MLP
- Validation Stratified 5-Fold CV
- Generation des metriques
- Generation des figures
- Export des rapports
- Generation du package thesis
- Mise a jour metadata Flutter

## 6. Rapports Finaux

```text
reports/
├── final_results.xlsx
├── model_comparison.csv
├── model_comparison.json
├── classification_report.json
├── feature_importance.json
├── training_history.json
├── methodology_report.md
├── limitations_report.md
├── deployment_report.md
├── thesis_results_summary.md
├── improved_feature_dataset.csv
└── figures/
    ├── roc_curves.png
    ├── precision_recall_curves.png
    ├── confusion_matrices.png
    ├── feature_importance.png
    ├── correlation_matrix.png
    └── learning_curves.png
```

## 7. Thesis Package

```text
thesis_package/
├── dataset_description.md
├── feature_engineering_description.md
├── data_augmentation_description.md
├── model_architectures.md
├── hyperparameters.md
├── evaluation_methodology.md
├── statistical_analysis.md
├── final_results_tables.md
├── interpretation_of_results.md
├── threats_to_validity.md
└── future_work.md
```

## 8. Donnees et Features

Dataset principal:

```text
ai_research/dataset/bracelet_dataset_full.csv
```

Dataset ameliore:

```text
reports/improved_feature_dataset.csv
ai_research/reports/improved_feature_dataset.csv
```

Features finales utilisees dans le pipeline scientifique:

```text
distance_m
rssi
battery_level
hour
day_of_week
is_weekend
is_work_hours
vibration_intensity
hour_sin
hour_cos
day_sin
day_cos
tod_morning
tod_afternoon
tod_evening
tod_night
rssi_distance_interaction
signal_quality
distance_risk
low_battery
rolling_response_rate
ignored_alert_streak
alert_frequency_24h
rssi_variance
rssi_stability
distance_trend
historical_response_rate
historical_ignore_rate
user_alert_count_log
time_since_last_alert_min
```

Colonnes exclues pour eviter le leakage:

```text
predicted_prob
predicted_will_respond
optimal_vibration
optimal_vibration_level
attention_score
attention_level
forget_score
forget_risk
confidence
user_responded comme feature
```

## 9. Architecture de Validation ML

```text
Dataset brut
   ↓
Audit scientifique
   ↓
Suppression leakage
   ↓
Feature engineering temporel et comportemental
   ↓
Split stratifie
   ↓
Scaling dans chaque fold seulement
   ↓
Rebalancement dans chaque fold seulement
   ↓
Entrainement modeles
   ↓
Stratified 5-Fold CV
   ↓
Evaluation holdout
   ↓
Selection du meilleur modele
   ↓
Rapports + thesis package
```

## 10. Resultat IA Actuel

Meilleur modele mesure:

```text
XGBoost-style + RandomUnderSampler
```

Metriques mesurees:

```text
Accuracy  = 0.627288
Precision = 0.703226
Recall    = 0.791768
F1-score  = 0.744875
ROC-AUC   = 0.540505
PR-AUC    = 0.705365
```

Note scientifique importante:

Le ROC-AUC reste faible/modeste apres suppression du leakage. Cela indique que les features independantes contiennent peu de signal predictif ou que les labels synthetiques sont bruités. Il ne faut pas presenter ces resultats comme performance reelle terrain sans validation avec donnees reelles.

## 11. Limites Connues

- Dataset genere/simule
- Pas de timestamp reel de reponse utilisateur
- Pas de validation externe terrain
- Le modele XGBoost selectionne n'a pas ete converti en TFLite dans cet environnement
- Flutter utilise encore `attention_model.tflite`
- Python/TensorFlow/LightGBM/CatBoost non executes localement faute de runtime Python disponible

## 12. Commandes Utiles

Executer le pipeline scientifique:

```powershell
dotnet run --project ai_research\ScientificAIPhase\ScientificAIPhase.csproj
```

Analyser Flutter:

```powershell
flutter analyze --no-pub
```

Ouvrir les resultats:

```text
reports/thesis_results_summary.md
reports/final_results.xlsx
thesis_package/final_results_tables.md
```

