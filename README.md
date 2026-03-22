# LAB 4 — Manipulation Dynamique des Fragments


## 🎯 Objectifs Pédagogiques

**Gestion dynamique :** Utiliser FragmentManager et FragmentTransaction pour modifier l'interface à l'exécution.

**Navigation :** Implémenter la pile de retour (BackStack) pour permettre à l'utilisateur de revenir au fragment précédent.

**Cycle de vie :** Manipuler les méthodes onViewCreated() et observer le comportement des fragments.

**Persistance d'état :** Sauvegarder les données (ex: valeur d'une SeekBar) lors d'une rotation d'écran avec onSaveInstanceState.

## 🛠️ Fonctionnalités de l'Application
L'application se compose d'une interface principale (MainActivity) agissant comme conteneur, et de deux fragments distincts :

### 1_Fragment One :

- Affiche un message de bienvenue.

- Contient un bouton d'action modifiant dynamiquement un TextView.

### 2_Fragment Two :

- Intègre une SeekBar interactive.

- Affiche la valeur en temps réel (0-100).

- Gestion de l'état : La valeur de la barre est conservée même si l'utilisateur tourne son téléphone.

## 🏗️ Structure du Projet
```
app/src/main/java/com/example/lab_4/

├── MainActivity.java      # Contrôleur principal (Gestion des transactions)
├── FragmentOne.java       # Premier fragment (Logique simple)
└── FragmentTwo.java       # Deuxième fragment (Logique SeekBar + État)

app/src/main/res/layout/

├── activity_main.xml      # Layout avec FrameLayout (Conteneur)
├── fragment_one.xml       # Interface du Fragment 1
└── fragment_two.xml       # Interface du Fragment 2
```

## Resultat  atttemdu:


https://github.com/user-attachments/assets/407d7eda-64d9-4101-adb0-eea1d42268d7


