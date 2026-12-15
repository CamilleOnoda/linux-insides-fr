# Processus de démarrage du noyau&nbsp;–&nbsp;1ʳᵉ&nbsp;partie

Si vous avez lu mes précédents [articles](https://github.com/0xAX/asm) sur le [langage assembleur](https://en.wikipedia.org/wiki/Assembly_language) sous Linux&nbsp;x86_64, vous avez peut-être remarqué que je commençais à m’intéresser à la programmation de bas niveau. J’ai écrit une série d’articles sur la programmation en assembleur sous Linux&nbsp;[x86_64](https://en.wikipedia.org/wiki/X86-64) et, en parallèle, j’ai commencé à explorer le code source du noyau&nbsp;Linux. Le fonctionnement interne des systèmes m’a toujours fasciné&nbsp;: comment les programmes s’exécutent sur un processeur, comment ils sont organisés en mémoire, comment le noyau ordonnance les processus et gère les ressources, comment la pile réseau fonctionne à bas niveau, et bien d’autres détails. Cette série me permet de partager ce parcours.

> [!NOTE] 
> Il ne s’agit pas de la documentation officielle du noyau&nbsp;Linux, mais d’un projet d’apprentissage. Je ne suis pas développeur professionnel du noyau&nbsp;Linux et je n’écris pas de code pour le noyau dans le cadre de mon travail. Apprendre comment fonctionne le noyau&nbsp;Linux est simplement un loisir pour moi. Si vous trouvez un passage peu clair, repérez une erreur ou avez des questions ou des suggestions, n’hésitez pas à me contacter&nbsp;: vous pouvez me mentionner sur&nbsp;X, sous le nom&nbsp;[0xAX](https://twitter.com/0xAX), m’envoyer un [courriel](mailto:anotherworldofworld@gmail.com) ou ouvrir une nouvelle [issue](https://github.com/0xAX/linux-insides/issues/new). Vos commentaires sont toujours les bienvenus.

Cette série a pour principal objectif de guider les lecteurs qui souhaitent découvrir le fonctionnement du noyau&nbsp;Linux. Nous chercherons à comprendre le rôle du noyau, son fonctionnement et les raisons pour lesquelles il fonctionne ainsi. Même si ces articles se veulent accessibles à toute personne intéressée par le noyau&nbsp;Linux, il est vivement recommandé de disposer de quelques connaissances préalables. Si vous souhaitez expérimenter avec le code du noyau, mieux vaut tout d’abord avoir installé une [distribution&nbsp;Linux](https://en.wikipedia.org/wiki/Linux_distribution). Ces articles comportent également de nombreux extraits de code en [C](https://en.wikipedia.org/wiki/C_(programming_language)) et en [assembleur](https://en.wikipedia.org/wiki/Assembly_language)&nbsp;: une bonne connaissance de ces deux langages est donc indispensable.

> [!IMPORTANT] 
> Lorsque j’ai commencé à écrire cette série, la version la plus récente du noyau était la&nbsp;`3.18`. Beaucoup de choses ont changé depuis. Je mets progressivement les articles à jour pour tenir compte, dans la mesure du possible, des versions récentes du noyau, en me concentrant actuellement sur les versions&nbsp;7.3 et ultérieures. Ces mises à jour se poursuivront au fil de l’évolution du noyau.

Voilà pour l’introduction&nbsp;–&nbsp;passons maintenant au noyau&nbsp;Linux&nbsp;!

## Le bouton magique de mise sous tension - et après ?

Bien que cette série soit consacrée au noyau&nbsp;Linux, nous n’allons pas aborder son code tout de suite. Prenons d’abord un peu de recul pour comprendre ce qui se passe avant même son entrée en scène. Tout commence lors de la mise sous tension de l’ordinateur. 

Lorsque vous appuyez sur le bouton d’alimentation «&nbsp;magique&nbsp;» de votre ordinateur portable ou de bureau, la [carte mère](https://en.wikipedia.org/wiki/Motherboard) envoie un signal au [bloc d’alimentation](https://en.wikipedia.org/wiki/Power_supply). Celui-ci fournit alors aux autres composants l’alimentation électrique nécessaire à leur fonctionnement. Dès que la carte mère reçoit le [signal *Power&nbsp;Good*](https://en.wikipedia.org/wiki/Power_good_signal), elle déclenche le démarrage du processeur. Le processeur est alors remis dans son état initial&nbsp;: ses registres sont réinitialisés avec des valeurs prédéfinies, en préparation de l’exécution des premières instructions de démarrage.

Tout processeur&nbsp;**x86_64** commence à exécuter des instructions dans un mode particulier appelé [mode réel](https://en.wikipedia.org/wiki/Real_mode). Ce mode est conservé pour des raisons historiques, afin d’assurer la compatibilité avec les premiers processeurs. Tous les processeurs compatibles&nbsp;x86 prennent en charge le mode réel, du [8086](https://en.wikipedia.org/wiki/Intel_8086) d’origine aux processeurs&nbsp;64&nbsp;bits actuels.

Le&nbsp;**8086** était un microprocesseur de&nbsp;16&nbsp;bits&nbsp;: ses registres à usage général et son pointeur d’instruction pouvaient donc contenir des valeurs sur `16`&nbsp;bits. Il disposait toutefois d’un bus d’adresses physiques de `20 bits`, constitué de lignes électriques permettant de sélectionner les emplacements en mémoire. Grâce à ces `20`&nbsp;lignes d’adresse, le processeur pouvait adresser la mémoire de&nbsp;`0x00000` à&nbsp;`0xFFFFF`, soit exactement&nbsp;`1 Mio` de mémoire physique, ou `2^20`&nbsp;octets.

Les registres du&nbsp;**8086** ayant une largeur de `16`&nbsp;bits, la plus grande valeur qu’ils pouvaient contenir était&nbsp;`0xFFFF`, soit&nbsp;65&nbsp;535 en décimal. Une seule valeur sur 16&nbsp;bits permettait donc d’adresser un espace mémoire de 64&nbsp;Kio à la fois. Comment un processeur doté de registres de&nbsp;16&nbsp;bits pouvait-il alors accéder à des adresses sur 20&nbsp;bits&nbsp;? La réponse réside dans la [segmentation mémoire](https://en.wikipedia.org/wiki/Memory_segmentation).

Pour exploiter l’intégralité de l’espace mémoire de 1&nbsp;Mio adressable grâce à son bus d’adresses de 20&nbsp;bits, le&nbsp;**8086** utilisait un mécanisme appelé&nbsp;[segmentation mémoire](https://en.wikipedia.org/wiki/Memory_segmentation). Chaque segment peut avoir une taille maximale de `65_536`&nbsp;octets et commencer à n’importe quelle adresse alignée sur 16&nbsp;octets. Les segments peuvent donc se chevaucher. Pour désigner un emplacement en mémoire, le processeur utilise deux valeurs&nbsp;:

1. la valeur de segment&nbsp;: elle permet de déterminer l’adresse de base d’un segment de 64&nbsp;Kio. Pour le code, cette valeur est contenue dans le registre&nbsp;`cs` (Code&nbsp;Segment, ou segment de code)&nbsp;;
2. le déplacement (offset)&nbsp;: il indique la position de l’emplacement visé par rapport au début du segment. Pour la prochaine instruction à exécuter, il est contenu dans le registre&nbsp;`ip` (Instruction&nbsp;Pointer, ou pointeur d’instruction).

Dans le cas des instructions à exécuter, il s’agit des registres&nbsp;`cs` et&nbsp;`ip`. L’accès aux données s’effectue de la même manière, à l’aide des registres de segment&nbsp;`ds`, `es` et `ss`.

En mode réel, l’adresse de base du segment se calcule ainsi&nbsp;:

```
Adresse de base = valeur de segment  << 4
```

Pour obtenir l’adresse physique finale, le processeur ajoute le déplacement à l’adresse de base&nbsp;:

```
Adresse physique = adresse de base + déplacement
```

Par exemple, si le couple&nbsp;`cs:ip` vaut&nbsp;`0x2000:0x0010`, l’adresse physique correspondante est&nbsp;:

```python
>>> hex((0x2000 << 4) + 0x0010)
'0x20010'
```

Avec les valeurs maximales pour le segment et le déplacement, soit&nbsp;`0xFFFF:0xFFFF`, nous obtenons&nbsp;:

```python
>>> hex((0xffff << 4) + 0xffff)
'0x10ffef'
```

L’adresse obtenue, `0x10FFEF`, dépasse de&nbsp;`65_519` octets la limite de&nbsp;1&nbsp;Mio. Le&nbsp;**8086**&nbsp;d’origine ne pouvait accéder qu’au premier&nbsp;Mio de mémoire en mode réel. Au-delà de&nbsp;`0xFFFFF`, l’adressage reprenait donc à partir de zéro. Sur les processeurs&nbsp;**386** et ultérieurs, le bus d’adresses physiques est plus large, même en mode réel, mais le calcul de l’adresse repose toujours sur le couple segment:déplacement (`segment:offset`).

Maintenant que nous avons vu les principes du mode réel et ses limites d’adressage, revenons à l’état du processeur après une réinitialisation matérielle.

## Le premier code exécuté après la réinitialisation

Le système vient d’être mis sous tension et le signal de réinitialisation a été désactivé. Le processeur s’apprête à exécuter ses premières instructions. Après une réinitialisation matérielle, les [registres](https://en.wikipedia.org/wiki/X86#x86_registers) des processeurs&nbsp;[80386](https://en.wikipedia.org/wiki/Intel_80386) et ultérieurs prennent les valeurs suivantes&nbsp;:

| Registre| Valeur| Signification|
|----------|----------|----------|
| `ip`| `0xFFF0`| Pointeur d’instruction&nbsp;: indique la position de la première instruction à exécuter dans le segment de code courant.|
| `cs`&nbsp;(sélecteur)| `0xF000`| Valeur visible du sélecteur de segment de code après la réinitialisation.|
| `cs`&nbsp;(base)| `0xFFFF0000`| Adresse de base conservée dans la partie cachée du registre&nbsp;`cs`, initialisée lors de la réinitialisation.|

En mode réel, l’adresse de base du segment est normalement obtenue en décalant de quatre bits vers la gauche la valeur du sélecteur de segment, codée sur 16&nbsp;bits. On obtient ainsi une adresse de base sur 20&nbsp;bits. Après une réinitialisation matérielle, la première instruction se trouve toutefois à une adresse particulière. Le sélecteur du registre&nbsp;`cs` prend la valeur&nbsp;`0xF000`, tandis que sa base cachée est initialisée à&nbsp;`0xFFFF0000`. Au lieu de calculer l’adresse de base selon la formule habituelle, le processeur utilise directement cette valeur. Il y ajoute ensuite le déplacement contenu dans le registre&nbsp;`ip` pour obtenir l’adresse de la première instruction&nbsp;:

```python
>>> hex(0xffff0000 + 0xfff0)
'0xfffffff0'
```

Nous obtenons&nbsp;`0xFFFFFFF0`, soit 16&nbsp;octets avant la limite de 4&nbsp;Gio. C’est à cette adresse que le processeur commence à exécuter du code après une réinitialisation. Cette adresse est appelée [vecteur de réinitialisation](https://en.wikipedia.org/wiki/Reset_vector)&nbsp;: elle désigne l’emplacement mémoire où le processeur s’attend à trouver sa première instruction. À cette adresse se trouve généralement une instruction de [saut inconditionnel](https://en.wikipedia.org/wiki/JMP_%28x86_instruction%29) (`jmp`) vers le point d’entrée du&nbsp;[BIOS](https://en.wikipedia.org/wiki/BIOS) ou de&nbsp;l’[UEFI](https://en.wikipedia.org/wiki/UEFI). On en trouve par exemple une dans le [code source](https://github.com/coreboot/coreboot/blob/main/src/cpu/x86/entry16.S) de [coreboot](https://www.coreboot.org/)&nbsp;:

<!-- https://raw.githubusercontent.com/coreboot/coreboot/refs/heads/main/src/cpu/x86/entry16.S#L155-L159 -->

```assembly
  /* Première instruction exécutée par le processeur à la sortie de la réinitialisation. */
.section ".reset", "ax", %progbits
.globl _start
_start:
    jmp		_start16bit
```

Pour vérifier que ce code se trouve bien à l’adresse&nbsp;`0xFFFFFFF0`, nous pouvons consulter le [script de l’éditeur de liens](https://github.com/coreboot/coreboot/blob/master/src/arch/x86/bootblock.ld)&nbsp;:

<!-- https://raw.githubusercontent.com/coreboot/coreboot/refs/heads/master/src/arch/x86/bootblock.ld#L8-L8 -->

```linker-script
#define RESET_VECTOR 0xfffffff0
```
<!-- https://raw.githubusercontent.com/coreboot/coreboot/refs/heads/main/src/arch/x86/bootblock.ld#L78-L81 -->
```linker-script
    . = RESET_VECTOR;
    .reset . : {
        *(.reset);
    }
```

L’adresse&nbsp;`0xFFFFFFF0` est bien supérieure à&nbsp;`0xFFFFF` (limite du premier Mio de mémoire). Comment le processeur peut-il accéder à cette adresse en mode réel&nbsp;? La réponse réside dans l’adresse de base cachée du registre cs, que nous avons vue précédemment. La formule habituelle sélecteur&nbsp;<<&nbsp;4 ne permet pas d’obtenir une adresse de base supérieure à&nbsp;0xFFFF0, mais immédiatement après la réinitialisation, cette adresse de base vaut&nbsp;0xFFFF0000. Le processeur peut donc accéder à l’extrémité supérieure de l’espace d’adressage de 4&nbsp;Gio, même en mode réel. Cette particularité ne subsiste que jusqu’au premier saut lointain (*far&nbsp;jump*) qui recharge le registre&nbsp;cs. L’adresse de base est ensuite de nouveau calculée selon la méthode habituelle.

À la sortie de la réinitialisation, le processeur lit l’instruction de saut située à l’adresse&nbsp;`0xFFFFFFF0`, puis poursuit l’exécution dans le micrologiciel (firmware). La longue séquence de démarrage commence alors&nbsp;: c’est la toute première étape du processus qui conduit au démarrage du noyau Linux.

## De la mise sous tension au chargeur d’amorçage

Nous en étions au moment où le processeur passe du vecteur de réinitialisation au micrologiciel&nbsp;: le&nbsp;BIOS sur les&nbsp;PC à micrologiciel traditionnel&nbsp;; ou l’UEFI&nbsp;sur les ordinateurs modernes. Dans les prochaines parties, nous examinerons le démarrage d’un&nbsp;PC utilisant le&nbsp;BIOS. Le processus de démarrage&nbsp;UEFI sera peut-être abordé ultérieurement.

Le&nbsp;BIOS commence par rendre le système opérationnel. Il procède à une série de vérifications et d’initialisations matérielles&nbsp;: tests de la mémoire, initialisation des périphériques et configuration du jeu de composants (chipset). Ces opérations font partie de l’autotest à la mise sous tension, ou&nbsp;[POST](https://en.wikipedia.org/wiki/Power-on_self-test) (Power-On Self-Test). Une fois ces vérifications terminées, il recherche un système d’exploitation à démarrer. Le&nbsp;BIOS ne choisit pas un disque au hasard&nbsp;: il suit un ordre de démarrage défini dans sa configuration.

Lorsqu’il tente de démarrer à partir d’un disque dur, il y recherche un&nbsp;[secteur d’amorçage](https://en.wikipedia.org/wiki/Boot_sector). Sur les disques durs utilisant le [schéma de partitionnement&nbsp;MBR](https://en.wikipedia.org/wiki/Master_boot_record), le secteur d’amorçage est le premier secteur du disque, d’une taille de&nbsp;`512`&nbsp;octets. Les `446`&nbsp;premiers octets sont disponibles pour le code d’amorçage, suivis d’une table de partitions de `64`&nbsp;octets. Les deux derniers octets doivent avoir les valeurs&nbsp;`0x55` et&nbsp;`0xAA`&nbsp;: cette signature permet au&nbsp;BIOS de reconnaître un secteur d’amorçage potentiellement valide. Une fois ce secteur identifié, le&nbsp;BIOS le copie en mémoire à l’adresse physique&nbsp;`0x7C00`, puis y transfère le contrôle pour en exécuter le code.

Voici l’organisation générale de la mémoire en mode réel&nbsp;:

| Plage d’adresses| Description|
|----------|----------|
| 0x00000000–0x000003FF| Table des vecteurs d’interruption du mode réel|
| 0x00000400–0x000004FF| Zone de données du&nbsp;BIOS|
| 0x00000500–0x00007BFF| Zone inutilisée|
| 0x00007C00–0x00007DFF| Chargeur d’amorçage|
| 0x00007E00–0x0009FFFF| Zone inutilisée|
| 0x000A0000–0x000BFFFF| Mémoire vidéo (VRAM)|
| 0x000B0000–0x000B7FFF| Mémoire vidéo monochrome|
| 0x000B8000–0x000BFFFF| Mémoire vidéo couleur|
| 0x000C0000–0x000C7FFF| BIOS&nbsp;vidéo en mémoire&nbsp;ROM|
| 0x000C8000–0x000EFFFF| Zone de copie du&nbsp;BIOS en mémoire vive|
| 0x000F0000–0x000FFFFF| BIOS&nbsp;système|

Pour illustrer cela, nous pouvons faire une petite expérience en créant un code d’amorçage rudimentaire&nbsp;:

```assembly
;;
;; Remarque : cet exemple utilise l’assembleur NASM
;;
[BITS 16]

boot:
    ;; Caractère à afficher
    mov al, '!'
    ;; Affichage d’un caractère en mode télétype (TTY)
    mov ah, 0x0e
    ;; Numéro de la page d’affichage
    mov bh, 0x00
    ;; Couleur du caractère (en mode graphique)
    mov bl, 0x07
    ;; Appel de l’interruption vidéo du BIOS
    int 0x10
    jmp $

times 510-($-$$) db 0

db 0x55
db 0xaa
```

Vous pouvez assembler et exécuter ce code à l’aide des commandes suivantes&nbsp;:

```bash
nasm -f bin boot.S && qemu-system-x86_64 boot -nographic
```

[QEMU&nbsp;](https://www.qemu.org/)utilise alors le fichier binaire&nbsp;`boot`, que nous venons de générer, comme image disque. Le binaire généré à partir du code assembleur ci-dessus respecte le format attendu d’un secteur d’amorçage, notamment grâce à la signature placée à la fin du secteur. Lorsqu’il est utilisé comme image disque dans&nbsp;QEMU, le&nbsp;BIOS de la machine virtuelle peut donc charger et exécuter son code, même en l’absence de table de partitions.

Si tout s’est bien passé, l’exécution de la commande ci-dessus affichera un résultat semblable à celui-ci&nbsp;:

```
SeaBIOS (version 1.17.0-5.fc42)

iPXE (https://ipxe.org) 00:03.0 CA00 PCI2.10 PnP PMM+06FCAEC0+06F0AEC0 CA00

Booting from Hard Disk...
!
```

Bien entendu, un véritable secteur d’amorçage contient «&nbsp;un peu&nbsp;» plus de code pour charger un système d’exploitation plutôt que d’afficher un point d’exclamation, mais cet exemple se prête bien à l’expérimentation. La directive&nbsp;`[BITS 16]` indique à l’assembleur de générer du code&nbsp;`16 bits`, destiné ici à être exécuté en mode réel. Le code appelle ensuite le service d’affichage de l’interruption&nbsp;[0x10](https://en.wikipedia.org/wiki/INT_10H) du&nbsp;BIOS pour afficher le caractère&nbsp;`!`. La directive&nbsp;`times` ajoute autant d’octets nuls que nécessaire pour atteindre une taille de `510`&nbsp;octets. Nous ajoutons ensuite explicitement les deux derniers octets&nbsp;`0x55` et&nbsp;`0xAA`, qui constituent la signature d’amorçage. Pour quitter la machine virtuelle, appuyez sur&nbsp;`Ctrl+a x`.

À ce stade, le&nbsp;BIOS a passé la main au chargeur d’amorçage.

## La phase du chargeur d’amorçage

Plusieurs chargeurs d’amorçage permettent de démarrer le noyau&nbsp;Linux, notamment&nbsp;[GRUB 2](https://www.gnu.org/software/grub/), [syslinux](http://www.syslinux.org/wiki/index.php/The_Syslinux_Project), [systemd-boot](https://www.freedesktop.org/software/systemd/man/latest/systemd-boot.html). Le noyau définit un [protocole de démarrage](https://github.com/torvalds/linux/blob/master/Documentation/arch/x86/boot.rst) qui précise les exigences à respecter pour qu’un chargeur puisse le prendre en charge. Dans cette partie, nous examinerons brièvement la manière dont&nbsp;GRUB&nbsp;2 charge le noyau.

Reprenons là où nous en étions&nbsp;: le&nbsp;BIOS a sélectionné un périphérique de démarrage, trouvé son secteur d’amorçage, chargé celui-ci en mémoire et transféré le contrôle au code qu’il contient. Le chargeur d’amorçage GRUB&nbsp;2 comporte plusieurs [étapes](https://www.gnu.org/software/grub/manual/grub/grub.html#Images). Le code de la première étape se trouve dans le fichier source&nbsp;[boot.S](https://github.com/rhboot/grub2/blob/master/grub-core/boot/i386/pc/boot.S). L’espace disponible dans le secteur d’amorçage étant très limité, ce code a un seul objectif&nbsp;: charger l’[image principale](https://www.gnu.org/software/grub/manual/grub/html_node/Images.html) de&nbsp;GRUB (*core&nbsp;image*) en mémoire, puis lui transférer le contrôle.

Cette image commence par le code issu de&nbsp;[diskboot.S](https://github.com/rhboot/grub2/blob/master/grub-core/boot/i386/pc/diskboot.S), généralement placé juste après le premier secteur du disque. Le code du fichier&nbsp;`diskboot.S` charge le reste de l’image principale en mémoire. Celle-ci contient le code du chargeur lui-même ainsi que les pilotes permettant de lire différents systèmes de fichiers. Une fois l’image principale entièrement chargée en mémoire, l’exécution se poursuit dans la fonction&nbsp;[grub_main](https://github.com/rhboot/grub2/blob/master/grub-core/kern/main.c). C’est à ce stade que&nbsp;GRUB prépare son environnement de fonctionnement&nbsp;:

- il initialise la console pour pouvoir afficher les messages et les menus&nbsp;;
- il définit le périphérique racine, à partir duquel il lira les fichiers, notamment les modules et les fichiers de configuration&nbsp;;
- il charge et analyse son fichier de configuration&nbsp;;
- il charge les modules nécessaires.

Une fois ces tâches terminées, le menu habituel de&nbsp;GRUB peut s’afficher, nous permettant de choisir le système d’exploitation à démarrer. Lorsque nous sélectionnons une entrée du menu, GRUB&nbsp;exécute la commande&nbsp;[boot](https://www.gnu.org/software/grub/manual/grub/grub.html#boot), qui démarre le système d’exploitation choisi. Mais comment le chargeur procède-t-il pour charger le noyau&nbsp;Linux&nbsp;? Pour le comprendre, revenons au protocole de démarrage du noyau.

La&nbsp;[documentation](https://github.com/torvalds/linux/blob/master/Documentation/arch/x86/boot.rst) indique que le chargeur d’amorçage doit charger le noyau en mémoire, renseigner certains champs de son en-tête de configuration (*setup&nbsp;header*), puis transférer le contrôle au code du noyau. L’image du noyau commence par un secteur d’amorçage historique, suivi du code de configuration exécuté en mode réel. Cette première partie contient une structure particulière&nbsp;: l’en-tête de configuration du noyau (*kernel&nbsp;setup&nbsp;header*). Cet en-tête se trouve à un déplacement de&nbsp;`0x01F1` par rapport au début de l’image du noyau&nbsp;; il contient des champs qui précisent comment charger et démarrer le noyau. Nous pouvons vérifier la valeur de ce déplacement dans le [script de l’éditeur de liens](https://github.com/torvalds/linux/blob/master/arch/x86/boot/setup.ld) utilisé pour le code de démarrage&nbsp;:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/setup.ld#L70-70 -->

```linker-script
    . = ASSERT(hdr == 0x1f1, "The setup header has the wrong offset!");
```

L’[en-tête de configuration](https://github.com/torvalds/linux/blob/master/arch/x86/boot/header.S) du noyau se compose de deux parties. La première commence par les champs suivants&nbsp;:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L233-L241 -->

```assembly
    .globl	hdr
hdr:
        .byte setup_sects - 1
root_flags:	.word ROOT_RDONLY
syssize:	.long ZO__edata / 16
ram_size:	.word 0			/* Obsolète */
vid_mode:	.word SVGA_MODE
root_dev:	.word 0			/* Numéros majeur/mineur 0/0 par défaut */
boot_flag:	.word 0xAA55
```

Le chargeur d’amorçage peut renseigner certains champs de cet en-tête, désignés comme étant de type&nbsp;`write` ou&nbsp;`modify` dans le protocole de démarrage du noyau&nbsp;Linux. Les valeurs qu’il y inscrit proviennent de sa configuration ou sont calculées au cours du démarrage. Nous n’allons pas détailler ici tous les champs de l’en-tête de configuration du noyau. Nous les examinerons au fur et à mesure que nous les rencontrerons dans le code.

Selon le protocole de démarrage du noyau&nbsp;Linux, la mémoire sera organisée comme suit une fois le noyau chargé&nbsp;:

```text
              ~                                            ~
              |  Noyau en mode protégé                     |
100000        +--------------------------------------------+
              |  Zone réservée aux E/S                     |
0A0000        +--------------------------------------------+
              |  Zone réservée au BIOS                     |      Laisser autant d’espace libre que possible.
              ~                                            ~
              |  Ligne de commande                         |      (Peut également se trouver en dessous de X+10000)
X+10000       +--------------------------------------------+
              |  Pile et tas                               |      Utilisés par le code du noyau en mode réel.
X+08000       +--------------------------------------------+
              |  Configuration du noyau                    |      Code du noyau exécuté en mode réel.
              |  Secteur d’amorçage du noyau               |      Secteur d’amorçage hérité.
X             +--------------------------------------------+
              |  Chargeur d’amorçage                       |      <- Point d’entrée du secteur d’amorçage : 0000:7C00.
001000        +--------------------------------------------+
              |  Zone réservée au MBR et au BIOS           |
000800        +--------------------------------------------+
              |  Zone généralement utilisée par le MBR     |
000600        +--------------------------------------------+
              |  Zone réservée au BIOS                     |
000000        +--------------------------------------------+

... l’adresse X doit être aussi basse que le permet la conception du chargeur d’amorçage.
```

Lorsque le chargeur d’amorçage transfère le contrôle au noyau, l’exécution commence juste après le secteur d’amorçage de l’image, à l’adresse&nbsp;`X` augmentée de la taille de ce secteur. La valeur de&nbsp;`X` dépend de la manière dont le noyau est chargé. Par exemple, si je charge le noyau directement avec&nbsp;[QEMU](https://www.qemu.org/), son image commence à l’adresse&nbsp;`0x10000`&nbsp;:

```bash
hexdump -C /tmp/dump | grep MZ
00010000  4d 5a 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |MZ..............|
```

Si le noyau est compilé avec l’option&nbsp;CONFIG_EFI_STUB, activée dans la plupart des configurations, l’image du noyau commence par les octets&nbsp;`4D 5A`, comme on peut le constater au début du code de configuration du noyau&nbsp;:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L42-L46 -->

```assembly
    .code16
    .section ".bstext", "ax"
#ifdef CONFIG_EFI_STUB
    # "MZ", MS-DOS header
    .word	IMAGE_DOS_SIGNATURE
```

Pour obtenir un vidage mémoire similaire, suivez les étapes ci-dessous. Commencez par compiler le noyau. Si vous ne savez pas comment procéder, vous trouverez des instructions détaillées [ici](https://github.com/0xAX/linux-insides/blob/master/Contributing/linux-contributing-1.md). Le schéma ci-dessus indique que la partie du noyau exécutée en mode protégé (`Protected-mode`) commence à l’adresse&nbsp;`0x100000`. 
À partir de cette information, nous pouvons lancer le noyau dans une machine virtuelle&nbsp;QEMU avec la commande suivante&nbsp;:

```bash
qemu-system-x86_64 -kernel ./arch/x86/boot/bzImage \
                        -nographic                            \
                        -append "console=ttyS0 nokaslr"       \
                         -s -S
```

Une fois la machine virtuelle démarrée, nous pouvons connecter le débogueur, placer un point d’arrêt au point d’entrée du noyau et extraire le contenu de la mémoire&nbsp;:

```bash
gdb vmlinux
(gdb) target remote :1234
(gdb) hbreak *0x100000
(gdb) c
Continuing.

Breakpoint 1, 0x0000000000100000 in ?? ()
(gdb) dump binary memory /tmp/dump 0x0000 0x20000
```

Vous devriez ensuite trouver le vidage mémoire dans le fichier&nbsp;`/tmp/dump`.

Si nous chargeons le noyau Linux avec le chargeur d’amorçage GRUB&nbsp;2, l’adresse&nbsp;`X` sera&nbsp;`0x90000`. Voyons comment procéder pour le vérifier. Commencez par préparer une image disque contenant le noyau et GRUB&nbsp;2. Pour cela, exécutez les commandes suivantes&nbsp;:

```bash
qemu-img create hdd.img 64M
parted hdd.img --script mklabel msdos
parted hdd.img --script mkpart primary ext2 1MiB 100%
parted hdd.img --script set 1 boot on
LO_DEVICE=$(sudo losetup -f)
sudo losetup -P "${LO_DEVICE}" hdd.img
sudo mkfs.ext2 "${LO_DEVICE}"p1
sudo mkdir -p /mnt/tmp
sudo mount "${LO_DEVICE}"p1 /mnt/tmp
sudo grub2-install \
  --target=i386-pc \
  --boot-directory=/mnt/tmp/boot \
  "${LO_DEVICE}"
sudo cp ./arch/x86/boot/bzImage /mnt/tmp/boot/
sudo umount /mnt/tmp
sudo losetup -d "${LO_DEVICE}"
```

Nous pouvons maintenant lancer une machine virtuelle&nbsp;QEMU avec notre image disque&nbsp;:

```bash
qemu-system-x86_64 -drive format=raw,file=hdd.img -m 256M -s -S -no-reboot -no-shutdown -vga virtio
```

Connectez ensuite le débogueur&nbsp;[GDB](https://sourceware.org/gdb/) à la machine virtuelle et définissez un point d’arrêt&nbsp;:

```
gdb
(gdb) target remote localhost:1234
Remote debugging using localhost:1234
(gdb) break *0x90200
Hardware assisted breakpoint 1 at 0x90200
(gdb) c
Continuing.
```

Si tout s’est bien passé, l’invite de commandes de GRUB&nbsp;2 s’affiche dans la fenêtre de QEMU. Exécutez les commandes suivantes&nbsp;:

```
set pager=1
set debug=all
linux /boot/bzImage
boot
```

Lors de l’exécution de la commande&nbsp;`linux`, la ligne de débogage suivante s’affiche&nbsp;:

```
relocator: min_addr = 0x0, max_addr = 0xffffffff, target = 0x90000
```

Elle confirme que l’image du noyau sera chargée à l’adresse&nbsp;`0x90000`. Lors de l’exécution de la commande&nbsp;`boot`, l’exécution devrait s’interrompre au point d’arrêt défini précédemment. Dans le débogueur, vous pouvez alors exécuter la commande&nbsp;`i r` pour vérifier que vous vous trouvez à l’adresse&nbsp;`0x9020:0x0000`&nbsp;:

```
rip            0x0                 0x0
cs             0x9020              36896
```
 Comme dans l’exemple avec&nbsp;QEMU ci-dessus, nous pouvons également effectuer un vidage mémoire, cette fois jusqu'à l'adresse&nbsp;`0x100000`, de manière à inclure le code de configuration du noyau&nbsp;:

```
(gdb) dump binary memory /tmp/dump 0x0000 0x100000
```

Nous pouvons maintenant examiner le vidage mémoire à l’adresse&nbsp;`0x90000`&nbsp;:

```bash
hexdump -C /tmp/dump | grep 00090000
00090000  4d 5a 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |MZ..............|
```

Nous retrouvons la signature&nbsp;`MZ` présente au début de l’image du noyau&nbsp;Linux. Nous pouvons également examiner le contenu de la mémoire à l’adresse&nbsp;`0x90200` pour y retrouver l’en-tête de configuration du noyau&nbsp;:

```bash
hexdump -C /tmp/dump | grep 00090200
00090200  eb 6a 48 64 72 53 0f 02  00 00 00 00 00 10 00 43  |.jHdrS.........C|
```

Si vous continuez à exécuter la commande &nbsp;`si` dans l’interface en ligne de commande du débogueur, vous parcourrez pas à pas le code de configuration du noyau. Si vous quittez le débogueur, vous pourrez observer la suite du processus de chargement du noyau.

## Le début de la phase de configuration initiale du noyau

Le chargeur d’amorçage a maintenant chargé en mémoire le noyau&nbsp;Linux et son code de configuration, renseigné les champs de l’en-tête, puis transféré le contrôle à l’adresse correspondante. Nous voici enfin dans le noyau&nbsp;! 🎉

À proprement parler, toutefois, le noyau lui-même ne s’exécute pas encore&nbsp;: seul son code de configuration initiale est en cours d’exécution. Il faut d’abord passer du mode réel au [mode protégé](https://en.wikipedia.org/wiki/Protected_mode), puis au [mode long](https://en.wikipedia.org/wiki/Long_mode), préparer le décompresseur du noyau et, enfin, décompresser le noyau et lui transférer le contrôle. L’exécution du code de configuration du noyau commence dans le fichier&nbsp;[arch/x86/boot/header.S](https://github.com/torvalds/linux/blob/master/arch/x86/boot/header.S), au symbole&nbsp;`_start`&nbsp;:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L246-L256 -->

```assembly
_start:
        # Encoder explicitement cette instruction sous forme d’octets,
        # sinon l’assembleur tente de générer un saut de 3 octets,
        # ce qui décale tout le reste et fausse les déplacements.
        .byte	0xeb		# saut court (2 octets)
        .byte	start_of_setup-1f
1:

    # Deuxième partie de l’en-tête, issue de l’ancien fichier setup.S

        .ascii	"HdrS"		# signature de l’en-tête
```

La toute première instruction que nous rencontrons ici est un saut&nbsp;[jmp](https://en.wikipedia.org/wiki/JMP_(x86_instruction)), encodé par un code d’opération (*opcode*)&nbsp;`0xEB`. Le deuxième octet indique le déplacement relatif du saut. Comme l’indiquent les manuels [*Intel® 64 and IA-32 Architectures Software Developer Manuals*](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)&nbsp;:

> «&nbsp;L’opérande cible indique soit un déplacement absolu, mesuré depuis l’adresse de base du segment de code, soit un déplacement relatif signé par rapport à la valeur courante du pointeur d’instruction dans le registre&nbsp;EIP.&nbsp;»
> 
> \-- *Intel® 64 and IA-32 Architectures Software Developer's Manual*, vol.&nbsp;2A, «&nbsp;JMP—Jump&nbsp;» (traduction de l’anglais).

Si la notation&nbsp;`Nf` ne vous est pas familière, `1f`&nbsp;désigne la prochaine étiquette&nbsp;`1` située plus loin dans le code. Juste après ces deux octets se trouve l’étiquette&nbsp;`1`, qui précède immédiatement la deuxième partie de l’en-tête de configuration du noyau.

Vient ensuite la section&nbsp;`.entrytext`, qui commence par l’étiquette&nbsp;`start_of_setup`. C’est à cet endroit que l’exécution se poursuit&nbsp;:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L544-L547 -->

```assembly
# End of setup header #####################################################

    .section ".entrytext", "ax"
start_of_setup:
```

Mais à quelle adresse se trouve l’instruction de saut&nbsp;? Lorsque le chargeur d’amorçage transfère le contrôle au code de configuration du noyau, la première instruction&nbsp;`jmp` se trouve à un déplacement de&nbsp;`0x200`&nbsp;octets par rapport au début de l’image du noyau chargée en mémoire. Le protocole de démarrage du noyau&nbsp;Linux le précise&nbsp;:

> Le noyau est démarré par un saut vers son point d’entrée, situé à un déplacement de&nbsp;0x20 *unités de segment* (512&nbsp;octets) par rapport au début de sa partie en mode réel.
> 
> \-- *The Linux/x86 Boot Protocol*, «&nbsp;Running the Kernel&nbsp;» (traduction de l’anglais).

GRUB&nbsp;2 suit lui aussi ce protocole, comme le montre son&nbsp;[code source](https://github.com/rhboot/grub2/blob/master/grub-core/loader/i386/pc/linux.c)&nbsp;:

```C
segment = grub_linux_real_target >> 4;
state.gs = state.fs = state.es = state.ds = state.ss = segment;
state.sp = GRUB_LINUX_SETUP_STACK;
state.cs = segment + 0x20;
state.ip = 0;
```

Ici, `grub_linux_real_target`&nbsp;désigne l’adresse physique à laquelle le code de configuration du noyau sera chargé. Dans l’exemple de la&nbsp;[section précédente](#la-phase-du-chargeur-damorçage), cette adresse était&nbsp;`0x90000`. Décaler cette adresse de quatre bits vers la droite revient à la diviser par&nbsp;`16` pour obtenir la valeur de segment correspondante&nbsp;: c’est le principe de la segmentation mémoire en mode réel.

GRUB&nbsp;attribue ensuite la valeur&nbsp;`segment + 0x20` au registre de segment de code&nbsp;`cs` avant de lancer l’exécution. Pourquoi&nbsp;`0x20`&nbsp;? Rappelons qu’en mode réel, les adresses physiques se calculent ainsi&nbsp;:

```
Physical = (cs << 4) + ip
```

Avec&nbsp;`segment = 0x9000`, en fixant&nbsp;`cs = 0x9000 + 0x20 = 0x9020` et&nbsp;`ip = 0`, nous obtenons&nbsp;:

```
Physical = (0x9020 << 4) + 0 = 0x90200
```

L’exécution commence donc à l’adresse physique&nbsp;`0x90200`, soit exactement&nbsp;`512`&nbsp;octets après l’adresse de chargement du code de configuration. Ce déplacement correspond donc à la position de l’instruction&nbsp;`jmp` dans l’image.

Après le saut vers l’étiquette&nbsp;`start_of_setup`, le code de configuration du noyau entame ses premières opérations&nbsp;:

- donner la même valeur aux registres de segment&nbsp;;
- mettre en place une pile valide&nbsp;;
- mettre à zéro la section&nbsp;`.bss`&nbsp;;
- passer à l’exécution du code&nbsp;C.

Nous examinerons chacune de ces étapes en détail dans les sections suivantes.

### Mise en cohérence des registres de segment

Le protocole de démarrage du noyau&nbsp;Linux pour l’architecture&nbsp;`x86_64` précise ce qui suit concernant le mode réel&nbsp;:

> À l’entrée, les registres ds, es et ss doivent avoir la même valeur (ds = es = ss) et pointer vers le début du code du noyau en mode réel \[…]
> 
> \-- *The Linux/x86 Boot Protocol*, «&nbsp;Running the Kernel&nbsp;» (traduction de l’anglais).

C’est la première opération effectuée après l’étiquette&nbsp;`start_of_setup`. Le code de configuration du noyau commence par s’assurer que les registres de segment&nbsp;`ds` et&nbsp;`es` pointent vers la même adresse. Il met ensuite à zéro l’[indicateur de direction](https://en.wikipedia.org/wiki/Direction_flag) à l’aide de l’instruction&nbsp;`cld`&nbsp;:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L546-L551 -->

```assembly
    .section ".entrytext", "ax"
start_of_setup:
# Force %es = %ds
    movw	%ds, %ax
    movw	%ax, %es
    cld
```

Ces deux opérations sont nécessaires pour mettre correctement à zéro la section&nbsp;[bss](https://en.wikipedia.org/wiki/.bss) un peu plus tard. Nous savons désormais que les registres de segment&nbsp;`ds` et&nbsp;`es` contiennent tous deux la même valeur, à savoir&nbsp;`0x9000`.

### Mise en place de la pile

Nous devons préparer l’environnement nécessaire à l’exécution du code&nbsp;C. L’étape suivante consiste à mettre en place la pile. Examinons les lignes de code suivantes&nbsp;:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L553-L561 -->

```assembly
# Apparemment, certaines anciennes versions de LILO lançaient le noyau
# avec %ss != %ds, ce qui fonctionnait par hasard avec l’ancien code.  
# Recalculer le pointeur de pile si %ss est invalide.
# Sinon, le laisser tel quel : LOADLIN place la pile après son propre code,  
# nous ne pouvons donc pas la placer systématiquement juste après le tas.


    movw	%ss, %dx
    cmpw	%ax, %dx	# %ds == %ss ?
    movw	%sp, %dx
    je	2f		# -> supposer que %sp est correctement initialisé
```

Nous comparons ici les valeurs des registres&nbsp;`ss` et&nbsp;`ds` pour vérifier qu’elles sont identiques et, dans le cas contraire, corriger la valeur de&nbsp;`ss`.

D’après le commentaire, seules certaines anciennes versions du chargeur d’amorçage&nbsp;[LILO](https://en.wikipedia.org/wiki/LILO_(bootloader)) pouvaient donner des valeurs différentes à ces registres. Nous laisserons donc de côté les cas particuliers pour nous concentrer sur celui où&nbsp;`ss` et&nbsp;`ds` ont la même valeur. Dans ce cas, l’exécution se poursuit à l’étiquette&nbsp;`2`&nbsp;:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L572-L578 -->

```assembly
2:	# %dx doit maintenant pointer vers la fin de l’espace réservé à la pile
    andw	$~3, %dx	# Aligner sur 4 octets (tant qu’à faire…)
    jnz	3f
    movw	$0xfffc, %dx	# S’assurer que la valeur n’est pas nulle
3:	movw	%ax, %ss
    movzwl	%dx, %esp	# Mettre à zéro les 16 bits de poids fort de %esp
    sti			# La pile devrait maintenant être opérationnelle
```

À ce stade, le registre&nbsp;`dx` contient la valeur du pointeur de pile, qui doit désigner le sommet de la pile. Cette valeur est&nbsp;`0x9000`. Le chargeur d’amorçage&nbsp;GRUB&nbsp;2 lui attribue cette valeur lors du chargement de l’image du noyau Linux, en s’appuyant sur la constante suivante&nbsp;:

<!-- https://raw.githubusercontent.com/rhboot/grub2/refs/heads/master/include/grub/i386/linux.h#L34-L34 -->

```C
#define GRUB_LINUX_SETUP_STACK		0x9000
```

À l’étape suivante, le code de configuration du noyau aligne le pointeur de pile sur la frontière de 4&nbsp;octets immédiatement inférieure ou égale. En effet, ce code empile et dépile des valeurs de 4&nbsp;octets. Cette opération n’est pas strictement nécessaire, mais elle garantit l’alignement des accès à la pile. Si la valeur obtenue après alignement est non nulle, l’exécution se poursuit à l’étiquette&nbsp;`3`. Dans le cas contraire, le pointeur de pile prend la valeur&nbsp;`0xFFFC`, qui correspond à l’adresse alignée sur 4&nbsp;octets la plus élevée strictement inférieure à&nbsp;0x10000. Cela évite notamment un débordement par le bas lors des opérations d’empilement, puisque la pile croît vers les adresses décroissantes.  

Nous disposons désormais d’une pile correctement initialisée, dont le sommet se trouve à l’adresse&nbsp;`0x9000:0x9000` et qui croît vers les adresses décroissantes&nbsp;:

![early-stack](./images/early-stack.svg)

### Initialisation de la section bss

Avant de passer à l’exécution du code&nbsp;C, le code de configuration du noyau doit encore effectuer deux opérations&nbsp;:

- vérifier la signature «&nbsp;magique&nbsp;»&nbsp;;
- mettre à zéro la section&nbsp;`.bss`.

Commençons par la vérification de la signature&nbsp;:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L588-L589 -->

```assembly
    cmpl	$0x5a5aaa55, setup_sig
    jne	setup_bad
```

Cette instruction compare simplement la valeur de la constante&nbsp;[setup_sig](https://github.com/torvalds/linux/blob/master/arch/x86/boot/setup.ld), placée par l’éditeur de liens, au nombre magique&nbsp;`0x5A5AAA55`. Si les deux valeurs diffèrent, le code de configuration signale une erreur fatale et interrompt l’exécution. Cette vérification vise principalement à s’assurer que nous exécutons bien un binaire valide contenant le code de configuration du noyau&nbsp;Linux, chargé au bon emplacement par le chargeur d’amorçage.

Une fois la signature vérifiée, et sachant que les registres de segment et la pile sont déjà correctement initialisés, il ne reste plus qu’à mettre à zéro la section&nbsp;`.bss`. Cette zone mémoire contient les données allouées statiquement qui ne sont pas explicitement initialisées. Elle doit être mise à zéro avant que le contrôle ne soit transféré au code d’initialisation de plus haut niveau du noyau.

Rien ne garantit que cette région de la mémoire soit déjà remplie de zéros lorsque l’en-tête de configuration du noyau est chargé en mémoire. L’image contenant le code de configuration ne peut pas non plus le garantir, car la section&nbsp;`.bss` peut s’étendre au-delà de la région mémoire dans laquelle le code de configuration est chargé. Vous pouvez le vérifier en calculant la taille du code de configuration du noyau et en la comparant aux adresses des symboles&nbsp;`__bss_start` et&nbsp;`__bss_end`. Cette taille peut être déterminée à partir du champ&nbsp;`setup_sects` de l’en-tête de configuration du noyau&nbsp;:

> | Champ| Valeur|
> |----------|----------|
> | **Nom du champ**| `setup_sects`|
> | **Type**| Lecture|
> | **Déplacement&nbsp;/&nbsp;taille**| `0x1f1/1`|
> | **Protocole**| Toutes les versions|

> Taille du code de configuration, exprimée en secteurs de 512&nbsp;octets. Si ce champ vaut&nbsp;`0`, la valeur à utiliser est&nbsp;`4`.
> 
> La partie exécutée en mode réel comprend le secteur d’amorçage, qui occupe toujours un secteur de 512&nbsp;octets, suivi du code de configuration.
> 
> \-- *The Linux/x86 Boot Protocol*, «&nbsp;Details of Header Fields&nbsp;», `setup_sects` (traduction de l’anglais).

Dans la version que j’ai compilée, ce champ vaut&nbsp;`31`, ce qui porte la taille totale de la partie du noyau exécutée en mode réel à&nbsp;`(31 + 1) * 512 = 0x4000`. En examinant les symboles&nbsp;`__bss_end` et&nbsp;`__bss_start` à l’aide de l’utilitaire [readelf](https://en.wikipedia.org/wiki/Readelf), nous constatons que cette zone s’étend au-delà de&nbsp;`0x4000`&nbsp;:

```bash
readelf -a arch/x86/boot/setup.elf | grep "bss"
  [12] .bss              NOBITS          00003f00 004efc 001380 00  WA  0   0 32
   00     .bstext .header .entrytext .inittext .initdata .text .text32 .rodata .videocards .data .signature .bss
   145: 00005280     0 NOTYPE  GLOBAL DEFAULT   12 __bss_end
   169: 00003f00     0 NOTYPE  GLOBAL DEFAULT   12 __bss_start
```

Maintenant que nous savons à quoi sert la section&nbsp;`.bss` et pourquoi le code de configuration du noyau doit la mettre à zéro, examinons comment cette zone mémoire est initialisée&nbsp;:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L592-L597 -->

```assembly
    movw	$__bss_start, %di
    movw	$_end+3, %cx
    xorl	%eax, %eax
    subw	%di, %cx
    shrw	$2, %cx
    rep stosl
```

Ce code a pour objectif de mettre à zéro la zone mémoire comprise entre&nbsp;`__bss_start` et&nbsp;`_end`. Il utilise pour cela l’instruction&nbsp;`rep stos`, qui écrit la valeur du registre&nbsp;`eax` à l’emplacement désigné par&nbsp;`es:di`. C’est pour cette raison que nous avons donné la même valeur aux registres&nbsp;`ds` et&nbsp;`es` au début du code de configuration du noyau. Le préfixe&nbsp;`rep` répète l’instruction&nbsp;`stos` autant de fois que l’indique le registre&nbsp;`cx`.

Nous commençons par délimiter la zone à mettre à zéro, de&nbsp;[\__bss_start](https://github.com/torvalds/linux/blob/master/arch/x86/boot/setup.ld) à&nbsp;`_end + 3`. Nous ajoutons `3`&nbsp;octets à l’adresse&nbsp;`_end`, car les écritures se font par mots doubles, soit 4&nbsp;octets à la fois. L’ajout de ces trois octets avant la division entière par quatre permet d’arrondir le nombre de mots doubles à l’entier supérieur, afin que les éventuels octets restants soient également mis à zéro. Une fois les limites définies et le registre&nbsp;`eax` mis à zéro à l’aide de l’instruction&nbsp;`xor`, l’instruction&nbsp;`rep stosl` effectue la mise à zéro de la zone mémoire comprise entre&nbsp;`__bss_start` et&nbsp;`_end`. Pour connaître leurs adresses exactes, nous pouvons examiner le fichier&nbsp;`setup.elf` avec l’utilitaire&nbsp;[readelf](https://en.wikipedia.org/wiki/Readelf)&nbsp;:

```bash
$ readelf -a arch/x86/boot/setup.elf  | grep bss
  [12] .bss              NOBITS          00003f00 004efc 001380 00  WA  0   0 32
   00     .bstext .header .entrytext .inittext .initdata .text .text32 .rodata .videocards .data .signature .bss
   145: 00005280     0 NOTYPE  GLOBAL DEFAULT   12 __bss_end
   169: 00003f00     0 NOTYPE  GLOBAL DEFAULT   12 __bss_start
```

Ces déplacements sont relatifs au début du segment de configuration. Dans notre exemple, l’image du noyau étant chargée à l’adresse physique&nbsp;`0x90000`, les adresses physiques des symboles sont les suivantes&nbsp;:

- \__bss_start - `0x90000 + 0x3f00 = 0x93F00`
- \__bss_end - `0x90000 + 0x5280 = 0x95280`

Le schéma suivant montre la disposition en mémoire de l’image de configuration, de la section&nbsp;`.bss` et de la zone réservée à la pile&nbsp;:

![bss](./images/early-bss.svg)

> [!IMPORTANT] Les adresses&nbsp;`__bss_start` et&nbsp;`__bss_end` peuvent varier d’une machine à l’autre et dépendent de la version du noyau&nbsp;Linux.

Nous pouvons le vérifier par une expérience. Modifiez le fichier source&nbsp;[arch/x86/boot/main.c](https://github.com/torvalds/linux/blob/master/arch/x86/boot/main.c) comme indiqué ci-dessous, compilez le noyau ainsi modifié, puis lancez-le dans une machine virtuelle&nbsp;QEMU en suivant la même procédure que précédemment. Voici la modification à apporter&nbsp;:

```diff
modified   arch/x86/boot/main.c
@@ -11,6 +11,7 @@
  * Main module for the real-mode kernel code
  */
 #include <linux/build_bug.h>
+#include <asm/sections.h>

 #include "boot.h"
 #include "string.h"
@@ -171,6 +172,8 @@ void main(void)
    if (IS_ENABLED(CONFIG_EDD))
 query_edd();

+        printf("BSS start: %p. BSS end: %p\n", __bss_start, _end);
+
    /* Set the video mode */
    set_video();
```

Si tout s’est bien passé, vous obtiendrez un résultat semblable à celui-ci&nbsp;:

```
BSS start: 00003F00. BSS end: 00005280
```

### Passage au code&nbsp;C

À ce stade, nous avons initialisé la&nbsp;[pile](#mise-en-place-de-la-pile) et mis à zéro la section&nbsp;[.bss](#initialisation-de-la-section-bss). La dernière instruction en assembleur transfère le contrôle au code&nbsp;C&nbsp;:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L600-L600 -->

```assembly
    calll	main
```

La fonction&nbsp;`main()` se trouve dans le fichier source&nbsp;[arch/x86/boot/main.c](https://github.com/torvalds/linux/blob/master/arch/x86/boot/main.c).

Nous examinerons son fonctionnement dans la prochaine partie.

## Conclusion

Ainsi s’achève cette première partie consacrée au fonctionnement interne du noyau&nbsp;Linux. Si vous avez des questions ou des suggestions, n’hésitez pas à me contacter sur&nbsp;X sous le nom&nbsp;[0xAX](https://twitter.com/0xAX), à m’envoyer un [courriel](mailto:anotherworldofworld@gmail.com) ou à ouvrir une&nbsp;[issue](https://github.com/0xAX/linux-insides/issues/new). Dans la prochaine partie, nous examinerons le premier code&nbsp;C exécuté lors de la configuration du noyau&nbsp;Linux, l’implémentation de fonctions de manipulation de la mémoire telles que&nbsp;`memset`, `memcpy` et&nbsp;`earlyprintk`, ainsi que l’implémentation et l’initialisation de la console utilisée au tout début du démarrage, et bien d’autres choses encore.

## Liens

Voici quelques ressources utiles pour accompagner la lecture de cette première partie&nbsp;:

- [Intel 80386 programmer's reference manual 1986](http://css.csail.mit.edu/6.858/2014/readings/i386.pdf)
- [Minimal Boot Loader in Assembler with comments](https://github.com/Stefan20162016/linux-insides-code/blob/master/bootloader.asm)
- [Intel&nbsp;8086](https://en.wikipedia.org/wiki/Intel_8086)
- [Intel&nbsp;80386](https://en.wikipedia.org/wiki/Intel_80386)
- [Reset vector](https://en.wikipedia.org/wiki/Reset_vector)
- [Mode réel](https://en.wikipedia.org/wiki/Real_mode)
- [Linux kernel boot protocol](https://github.com/torvalds/linux/blob/master/Documentation/arch/x86/boot.rst)
- [Ralf Brown's Interrupt List](https://wiki.osdev.org/Ralf_Brown%27s_Interrupt_List)
- [Alimentation électrique](https://en.wikipedia.org/wiki/Power_supply)
- [Signal Power&nbsp;Good](https://en.wikipedia.org/wiki/Power_good_signal)