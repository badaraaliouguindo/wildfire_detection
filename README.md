#  Wildfire Image Classification using Transfer Learning (ResNet50)

Ce projet a pour objectif de **détecter automatiquement la présence de feux de forêt** (wildfires) à partir d’images, en utilisant des techniques avancées de **Deep Learning** et plus précisément du **Transfer Learning** avec le modèle **ResNet50** pré-entraîné sur ImageNet.

Il s’agit d’un projet de vision par ordinateur visant à aider à la **surveillance précoce des incendies**, un enjeu environnemental critique.

---

##  1. Objectifs du Projet

- Construire un modèle capable de classifier des images en deux catégories :
  - **wildfire** → image contenant un feu de forêt  
  - **nowildfire** → image sans feu
- Explorer le dataset (taille, équilibrage, distribution)
- Mettre en place un pipeline complet :
  - Prétraitement des images
  - Augmentation des données
  - Entraînement via Transfer Learning
  - Fine-tuning du modèle
  - Évaluation sur un dataset de test indépendant
- Assurer une **bonne capacité de généralisation** plutôt qu’un simple sur-apprentissage.

---

### Datsaset

Lien du dataset: https://www.kaggle.com/datasets/abdelghaniaaba/wildfire-prediction-dataset
Le dataset suit une organisation classique en **trois splits** :  
- **train** : utilisé pour l’apprentissage  
- **valid** : utilisé pour le réglage des hyperparamètres  
- **test** : utilisé pour l’évaluation finale  

---

##  2. Analyse du Dataset

Voici la taille des différentes classes :

### **Train**
- nowildfire : 14500 images  
- wildfire : 15750 images  

### **Valid**
- nowildfire : 2820 images  
- wildfire : 3480 images  

### **Test**
- nowildfire : 2820 images  
- wildfire : 3480 images  

Le dataset est **légèrement déséquilibré**, mais le déséquilibre reste faible et n’affecte pas fortement le modèle.

---

## 3. Prétraitement & Augmentation des Données

Un bloc complet de prétraitement est utilisé :

- **Rescaling** : normalisation des pixels `[0–255]` → `[0–1]`
- **Ajustements d’intensité** pour rendre le modèle robuste :
  - rotation aléatoire  
  - zoom  
  - flip horizontal  
  - modification de luminosité  
  - translation  
  - shear transformation  

 Objectif : **augmenter la diversité** et éviter l’overfitting.

---

## 4. Architecture du Modèle (Transfer Learning)

Le modèle est basé sur :

###  **ResNet50 pré-entraîné sur ImageNet**
- Couches de base **gelées** dans un premier temps
- Ajout d’une **tête personnalisée** :
  - GlobalAveragePooling2D  
  - Dense layers  
  - Dropout pour régularisation  
  - Dernière couche sigmoid → classification binaire

###  Fine-Tuning
Une fois la tête entraînée, on **dé-gèle une partie des couches profondes** pour améliorer la précision.  
Cette étape améliore clairement la performance finale.

---

## 5. Résultats & Performance

Après entraînement complet (avec fine-tuning), le modèle atteint :

###  **Test Accuracy : 94.33%**

Le modèle a également sauvegardé automatiquement un checkpoint lorsque :

 **Accuracy = ~93%** (étape stable et performante)  
 Ce checkpoint a été conservé comme **version finale du modèle**.

---

##  6. Visualisations

Le notebook contient :
- courbe des pertes (loss)
- courbe des accuracies
- matrice de confusion
- prédictions sur des images du test set

Ces visualisations permettent de vérifier :
- absence d’overfitting majeur  
- bon équilibre précision/recall  
- stabilité du modèle

---

## 7. Conclusion

Ce projet montre comment utiliser efficacement le Transfer Learning pour résoudre un problème de classification d’images complexe.
Grâce à ResNet50 et quelques étapes de fine-tuning, nous obtenons un modèle rapide, robuste et performant, capable d’aider dans des tâches critiques comme la détection précoce des feux de forêt.



## Contact

Si vous souhaitez améliorer le projet, ouvrir une issue ou discuter d’une optimisations :

N’hésitez pas à contribuer ou à me contacter directement via GitHub.
