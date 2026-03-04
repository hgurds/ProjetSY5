# Architecture du Projet - Planificateur de Tâches (ERRAID)

Ce document détaille l'architecture logicielle, les choix techniques, les structures de données et les algorithmes mis en œuvre dans le cadre du projet de planificateur de tâches.

## 1. Architecture Générale

Le système suit une architecture **Client-Serveur** (ou plus précisément Client-Daemon) locale, reposant sur le système de fichiers UNIX pour la persistance et la communication.

Le système est découpé en deux exécutables distincts :

1.  **`erraid` (Daemon)** :
    *   S'exécute en arrière-plan.
    *   Gère le cycle de vie des tâches (création, suppresion, listage).
    *   Planifie et exécute les tâches selon leur configuration temporelle.
    *   Écoute les requêtes du client via un tube nommé.

2.  **`tadmor` (Client)** :
    *   Interface en ligne de commande (CLI) pour l'utilisateur.
    *   Envoie des commandes au daemon (`LIST`, `CREATE`, `REMOVE`, etc.).
    *   Affiche les résultats formatés (tableaux, contenu de fichiers).

### Communication

La communication inter-processus (IPC) est assurée par deux **Tubes Nommés (Named Pipes)** situés par défaut dans le répertoire `pipes/` :

*   `erraid-request-pipe` : Canal d'envoi des commandes du Client vers le Daemon.
*   `erraid-reply-pipe` : Canal de réponse du Daemon vers le Client.

Le protocole est synchrone : le client envoie une requête (Opcode + Données) et attend une réponse immédiate (Status + Données).

---

## 2. Structures de Données Clés

Les structures principales sont définies dans `types.h`.

### `timing_t` (Planification)
Utilisation de masques de bits pour une vérification rapide et compacte :
```c
typedef struct {
    u64 minutes; // 60 bits utilisés (1 bit par minute)
    u32 heures;  // 24 bits utilisés (1 bit par heure)
    u8 jours;    // 7 bits utilisés (1 bit par jour de la semaine)
} timing_t;
```
*   **Algorithme de vérification** : Pour savoir si une tâche doit s'exécuter, on effectue un `AND` bit-à-bit entre le masque de la tâche et l'heure actuelle (`1 << current_minute`). Si le résultat est non-nul pour minutes, heures ET jours, la tâche s'exécute.

### `command_t` (Commandes Récursives)
Supporte des structures complexes (tâches simples ou composées) :
```c
typedef struct command {
    u16 type;           // SIMPLE, PIPE, AND, OR
    // Si SIMPLE
    arguments_t args;
    // Si COMPOSITE
    u32 nsub;
    struct command *subcmds; // Tableau dynamique de sous-commandes
} command_t;
```

### `string_t` (Chaînes Sérialisables)
Pour faciliter la lecture/écriture binaire :
```c
typedef struct {
    u32 length;
    char *data;
} string_t;
```

---

## 4. Algorithmes Principaux

### Boucle du Daemon (`erraid.c`)

Le daemon suit une boucle événementielle hybride (Timer + Polling) :

1.  **Synchronisation** : Au démarrage ou après une action, le daemon calcule le temps restant avant la prochaine minute pleine.
2.  **Attente active (Polling)** : Pendant ce temps d'attente (jusqu'à 60s), il vérifie chaque seconde (`sleep(1)`) la présence de requêtes dans le `request-pipe` (ouvert en mode `O_NONBLOCK`).
3.  **Traitement des Tâches (Chaque minute)** :
    *   Parcours du répertoire `tasks/`.
    *   Pour chaque tâche, un processus fils est créé (`fork`).
    *   Le fils vérifie le timing (`timing & now`).
    *   Si le timing correspond, exécution de la commande.
    *   Le père n'attend pas les fils (exécution concurrente) mais nettoie les processus zombies via un gestionnaire `SIGCHLD`.

### Exécution (`executeur.c`)

L'exécution repose sur les appels système POSIX :
*   **Commandes Simples** : Utilisation de `fork()` puis `execvp()`.
*   **Redirections** : Avant l'exec, `dup2` redirige `stdout` et `stderr` vers les fichiers correspondants dans le dossier de la tâche.
*   **Code de retour** : Le père attend la fin du processus (`waitpid`) et enregistre le code de sortie et le timestamp dans `times-exitcodes`.

### Communication & Parsing

*   Les entiers sont sérialisés en format binaire (big/little endian selon l'implémentation des helpers `read_u*`/`write_u*`).
*   Les chaînes sont précédées de leur taille (`u32`).
*   Le parsing des arguments en ligne de commande de `tadmor` convertit les entrées utilisateur (ex: `15h00`, `*h30`) en masques de bits `timing_t`.
