# Projet : Simulation d'une course de voitures

## Introduction
Ce programme en langage C simule une course de voitures. Il gère la génération de temps aléatoires pour trois tours par voiture, calcule les temps totaux, affiche les résultats sous forme de tableau dans la console et les enregistre dans un fichier CSV. Le programme trie également les voitures en fonction de leurs temps totaux et détermine la voiture ayant réalisé le meilleur temps.

---

## Détails des fonctionnalités

### 1. Initialisation des données
Le programme commence par initialiser les données suivantes :
- **voiture** : un tableau d'entiers contenant les identifiants des 20 voitures participant à la course.
- **tours** : un tableau 3D (20 x 3 x 2) pour stocker les temps (minutes et secondes) de trois tours pour chaque voiture.
- **totalTemps** : un tableau 2D (20 x 2) pour stocker les temps totaux (minutes et secondes) de chaque voiture.

### 2. Génération des temps aléatoires
La fonction `generateRandomTime` génère des temps aléatoires entre 20 et 45 secondes pour chaque segment de la course. Ces temps sont ajoutés pour calculer le temps total de chaque voiture sur trois tours.

```c
void generateRandomTime(int *minutes, int *seconds) {
    int totalSeconds = rand() % 26 + 20;  // Temps entre 20 et 45 secondes
    *minutes = totalSeconds / 60;
    *seconds = totalSeconds % 60;
}
```

### 3. Calcul du temps total
Pour chaque voiture, le programme calcule le temps total en minutes et secondes en additionnant les temps des trois tours.

### 4. Affichage des données
#### a. Affichage dans la console
La fonction `displayData` affiche les temps des voitures dans un tableau formaté. Chaque ligne correspond à une voiture avec ses temps par tour et son temps total.

```c
void displayData(int voiture[], int nombreDeVoitures, int tours[20][3][2], int totalTemps[20][2]) {
    printf("+---------+--------------------+--------------------+--------------------+--------------------+\n");
    printf("| Voiture |     S1 (mm:ss)     |     S2 (mm:ss)     |     S3 (mm:ss)     |  Total (mm:ss)     |\n");
    printf("+---------+--------------------+--------------------+--------------------+--------------------+\n");
    for (int i = 0; i < nombreDeVoitures; i++) {
        printf("|    %d    |", voiture[i]);
        for (int j = 0; j < 3; j++) {
            printf("   %2d:%02d   |", tours[i][j][0], tours[i][j][1]);
        }
        printf("   %2d:%02d   |\n", totalTemps[i][0], totalTemps[i][1]);
    }
    printf("+---------+--------------------+--------------------+--------------------+--------------------+\n");
}
```

#### b. Enregistrement dans un fichier CSV
La fonction `writeToCSV` écrit les résultats dans un fichier CSV intitulé `voitures.csv`. Cela permet de sauvegarder les données pour une consultation ultérieure.

```c
void writeToCSV(const char *filename, int voiture[], int nombreDeVoitures, int tours[20][3][2], int totalTemps[20][2]) {
    FILE *file = fopen(filename, "w");
    if (file == NULL) {
        printf("Erreur d'ouverture du fichier.\n");
        return;
    }
    fprintf(file, "+---------+--------------------+--------------------+--------------------+--------------------+\n");
    fprintf(file, "| Voiture |     S1 (mm:ss)     |     S2 (mm:ss)     |     S3 (mm:ss)     |  Total (mm:ss)     |\n");
    for (int i = 0; i < nombreDeVoitures; i++) {
        fprintf(file, "|    %d    |", voiture[i]);
        for (int j = 0; j < 3; j++) {
            fprintf(file, "   %2d:%02d   |", tours[i][j][0], tours[i][j][1]);
        }
        fprintf(file, "   %2d:%02d   |\n", totalTemps[i][0], totalTemps[i][1]);
    }
    fclose(file);
}
```

### 5. Tri des voitures par temps total
La fonction `sortCarsByTime` trie les voitures en fonction de leurs temps totaux en utilisant un algorithme de tri par insertion.

```c
void sortCarsByTime(int voiture[], int totalTemps[20][2], int nombreDeVoitures) {
    for (int i = 1; i < nombreDeVoitures; i++) {
        int currentCar = voiture[i];
        int currentTimeInSeconds = totalTemps[i][0] * 60 + totalTemps[i][1];
        int j = i - 1;
        while (j >= 0 && (totalTemps[j][0] * 60 + totalTemps[j][1]) > currentTimeInSeconds) {
            voiture[j + 1] = voiture[j];
            totalTemps[j + 1][0] = totalTemps[j][0];
            totalTemps[j + 1][1] = totalTemps[j][1];
            j--;
        }
        voiture[j + 1] = currentCar;
        totalTemps[j + 1][0] = currentTimeInSeconds / 60;
        totalTemps[j + 1][1] = currentTimeInSeconds % 60;
    }
}
```

### 6. Affichage de la meilleure voiture
La fonction `displayBestTime` détermine et affiche la voiture ayant réalisé le meilleur temps total.

```c
void displayBestTime(int voiture[], int totalTemps[20][2], int nombreDeVoitures) {
    int bestTimeMinutes = 1000, bestTimeSeconds = 1000;
    int bestCar = -1;
    for (int i = 0; i < nombreDeVoitures; i++) {
        int totalSeconds = totalTemps[i][0] * 60 + totalTemps[i][1];
        int bestTotalSeconds = bestTimeMinutes * 60 + bestTimeSeconds;
        if (totalSeconds < bestTotalSeconds) {
            bestTimeMinutes = totalTemps[i][0];
            bestTimeSeconds = totalTemps[i][1];
            bestCar = voiture[i];
        }
    }
    if (bestCar != -1) {
        printf("\nLa voiture avec le meilleur temps est la voiture %d avec un temps de %d:%02d.\n", bestCar, bestTimeMinutes, bestTimeSeconds);
    }
}
```

---

## Exécution du programme
1. **Compilation** : Compilez le programme avec `gcc` :
   ```bash
   gcc -o course course.c
   ```
2. **Exécution** : Lancez le programme :
   ```bash
   ./course
   ```
3. **Résultats** : Consultez les résultats dans la console ou dans le fichier CSV `voitures.csv`.

---

## Conclusion
Ce programme est un exemple complet d'utilisation des tableaux et des fichiers en C. Il inclut des fonctionnalités pour générer, afficher, trier et sauvegarder des données, le tout dans le contexte d'une simulation de course automobile.

