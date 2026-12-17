Ce projet est une traduction française non officielle de [linux-insides](https://github.com/0xAX/linux-insides), un ouvrage consacré au fonctionnement interne du noyau Linux.

# Processus de démarrage du noyau

Bienvenue dans cette exploration du processus de démarrage du noyau Linux, de la mise sous tension de la machine à l’exécution de la première instruction du noyau décompressé. Ce chapitre décrit étape par étape l’ensemble du processus de démarrage, depuis le moment où vous allumez votre ordinateur jusqu’au chargement du noyau Linux dans la mémoire de votre machine.

## Conseils de lecture

Ce chapitre suppose que vous maîtrisez les notions fondamentales de l’architecture des ordinateurs et que vous avez quelques connaissances du langage `C` et de la syntaxe du langage assembleur x86_64. Il n’est pas nécessaire d’être spécialiste du noyau, mais savoir lire de courts extraits de code et connaître la terminologie matérielle vous sera utile.

Chaque partie de ce chapitre porte sur une phase du démarrage. Lors de votre première lecture, suivez l’ordre des parties. Vous pourrez ensuite revenir sur certaines étapes pour situer un symbole particulier ou la configuration d’un registre dans la séquence de démarrage. Pour suivre les explications en détail, il est particulièrement utile de disposer du code source du noyau Linux sur votre machine. Vous pouvez l’obtenir à l’aide de la commande suivante :

```bash
git clone git@github.com:torvalds/linux.git
```

Vous pouvez également récupérer le code source à l’aide de l’interface en ligne de commande de GitHub :

```bash
gh repo clone torvalds/linux
```

## Conventions de notation

À la lecture de ce chapitre et des suivants, vous pourrez rencontrer les notations et termes suivants :

- `CS`, `DS`, `SS`, `CR0`, `CR3`, `CR4`, `EFER` : désignent les registres de segment et de contrôle de l’architecture x86.
- `0x...` : désigne les valeurs hexadécimales.
- `entry_*` et `startup_*` : préfixes couramment utilisés pour les symboles associés aux premières étapes du démarrage.
- `setup code` (code de configuration du noyau) : désigne la partie du noyau Linux exécutée lors des premières étapes du démarrage, qui prépare le chargement en mémoire du code du noyau proprement dit.
- `decompressor` (décompresseur) : désigne la partie du code de configuration du noyau qui décompresse l’image du noyau en mémoire.

## Ce que vous allez apprendre

- Comment le processeur atteint le point d’entrée du noyau en passant par le micrologiciel et le chargeur d’amorçage.
- Les différents modes de fonctionnement des processeurs x86_64.
- Le rôle du code de configuration initiale du noyau avant que le noyau proprement dit ne soit chargé en mémoire et ne commence à s’exécuter.

## Ordre de lecture

Ce chapitre se compose des parties suivantes, à lire dans cet ordre :

1. [Du chargeur d’amorçage au noyau](linux-bootstrap-1.md) : de la mise sous tension à l’exécution de la première instruction du noyau.
2. Premières étapes dans le code de configuration du noyau : configuration initiale, initialisation du tas et détection des paramètres (EDD, IST, etc.). - *À traduire*
3. Initialisation du mode vidéo et passage en mode protégé : configuration du mode vidéo et passage en mode protégé. - *À traduire*
4. Passage en mode 64 bits : préparatifs et saut vers le mode long (*long mode*). - *À traduire*
5. Décompression du noyau : préparatifs avant la décompression et fonctionnement du décompresseur lui-même. - *À traduire*
6. Randomisation de l’adresse de chargement du noyau : comment KASLR détermine l’adresse de chargement. - *À traduire*

## Version du noyau

Ce chapitre correspond à la version `7.3.0` du noyau Linux.
