# Installer et configurer Debian 13 dans une machine virtuelle

**Réalisation R2 · BTS SIO option SISR · H3 Hitema**

Dans ce projet, je montre pas à pas comment j’ai installé **Debian 13** dans la machine virtuelle créée dans le projet [Creation-VM-Debian13](https://github.com/Lugane14/Creation-VM-Debian13), avec l’installateur graphique de Debian. Pendant l’installation, je configure le système : langue, nom de la machine, comptes, partitionnement du disque avec **LVM**, miroir de paquets, bureau **GNOME** et démarrage avec **GRUB**. Pour chaque étape, il y a la capture d’écran, le réglage choisi et la raison de ce choix.

📄 **[Lire le guide complet en PDF](Installation_Debian13_Lugane_LUCIATHE.pdf)** (10 pages, 26 captures commentées)

---

## Le système en bref

| Réglage | Valeur |
|---|---|
| Système | Debian 13.7 « Trixie », 64 bits (ISO DVD officielle) |
| Langue | Français · France · clavier français |
| Nom de machine | `debian`, sans nom de domaine |
| Comptes | `root` et `user` |
| Disque | `sda`, 100 Go, partitionnement assisté avec LVM (groupe `debian-vg` : `root` en ext4 et `swap_1`) |
| Paquets | miroir `deb.debian.org` (France) |
| Logiciels | bureau GNOME, utilitaires usuels du système |
| Démarrage | GRUB sur `/dev/sda` (mode BIOS) |

## Avant de commencer

- La VM du projet [Creation-VM-Debian13](https://github.com/Lugane14/Creation-VM-Debian13) est créée, avec l’ISO de Debian 13 dans son lecteur CD/DVD virtuel.
- La VM est en réseau NAT : elle a accès à Internet pour télécharger des paquets.
- Un mot de passe robuste est prévu pour le compte `root` et un autre pour le compte utilisateur.

## Les 26 étapes

Cliquez sur une étape pour voir la capture d’écran.

### 1. Lancer l’installation

<details>
<summary><b>01 · Démarrer l’installateur</b> → Graphical install</summary>
<br>
<img src="captures/01.png" width="420" alt="Menu de l’installateur Debian">

L’installation graphique se pilote à la souris, avec des fenêtres claires.
</details>

<details>
<summary><b>02 · Choisir la langue</b> → Français</summary>
<br>
<img src="captures/02.png" width="420" alt="Choix de la langue">

L’installation, puis le système, seront en français.
</details>

<details>
<summary><b>03 · Indiquer le pays</b> → France</summary>
<br>
<img src="captures/03.png" width="420" alt="Choix du pays">

Le pays règle le fuseau horaire et le format des dates, des nombres et de la monnaie.
</details>

<details>
<summary><b>04 · Configurer le clavier</b> → Français</summary>
<br>
<img src="captures/04.png" width="420" alt="Disposition du clavier">

La disposition doit correspondre au clavier du PC, sinon les mots de passe tapés ensuite seraient faux.
</details>

### 2. Nommer la machine

<details>
<summary><b>05 · Donner un nom à la machine</b> → debian</summary>
<br>
<img src="captures/05.png" width="420" alt="Nom de machine">

Le nom proposé suffit pour une VM de test seule sur son réseau NAT.
</details>

<details>
<summary><b>06 · Laisser le domaine vide</b> → (vide)</summary>
<br>
<img src="captures/06.png" width="420" alt="Nom de domaine">

La VM ne fait partie d’aucun domaine.
</details>

### 3. Créer les comptes

<details>
<summary><b>07 · Définir le mot de passe de root</b> → mot de passe robuste (masqué)</summary>
<br>
<img src="captures/07.png" width="420" alt="Mot de passe root">

`root` a tous les droits : son mot de passe ne doit pas pouvoir être deviné. Avec un mot de passe root, le premier utilisateur n’est pas ajouté au groupe `sudo`.
</details>

<details>
<summary><b>08 · Indiquer le nom de l’utilisateur</b> → user</summary>
<br>
<img src="captures/08.png" width="420" alt="Nom complet de l’utilisateur">

Un compte normal, différent de root, pour l’utilisation de tous les jours.
</details>

<details>
<summary><b>09 · Choisir l’identifiant du compte</b> → user</summary>
<br>
<img src="captures/09.png" width="420" alt="Identifiant du compte">

Un identifiant court et en minuscules, facile à taper.
</details>

<details>
<summary><b>10 · Définir le mot de passe de l’utilisateur</b> → mot de passe robuste (masqué)</summary>
<br>
<img src="captures/10.png" width="420" alt="Mot de passe de l’utilisateur">

Chaque compte a son propre mot de passe, saisi deux fois pour éviter une faute de frappe.
</details>

### 4. Partitionner le disque

<details>
<summary><b>11 · Choisir la méthode de partitionnement</b> → Assisté, tout un disque avec LVM</summary>
<br>
<img src="captures/11.png" width="420" alt="Méthode de partitionnement">

LVM permet d’agrandir un volume ou d’ajouter un disque plus tard, sans réinstaller.
</details>

<details>
<summary><b>12 · Choisir le disque</b> → sda, 107.4 GB</summary>
<br>
<img src="captures/12.png" width="420" alt="Disque à partitionner">

C’est le disque virtuel de 100 Go de la VM (107,4 GB = 100 Go : l’installateur compte par 1000, VMware par 1024).
</details>

<details>
<summary><b>13 · Choisir le schéma de partitionnement</b> → Tout dans une seule partition</summary>
<br>
<img src="captures/13.png" width="420" alt="Schéma de partitionnement">

Le schéma recommandé pour débuter, le plus simple pour une VM de test.
</details>

<details>
<summary><b>14 · Écrire le schéma et configurer LVM</b> → Oui</summary>
<br>
<img src="captures/14.png" width="420" alt="Configurer LVM">

Le disque est vide et c’est bien le bon. L’écriture est irréversible, d’où la confirmation.
</details>

<details>
<summary><b>15 · Fixer l’espace utilisé par LVM</b> → 106.3 GB (le maximum)</summary>
<br>
<img src="captures/15.png" width="420" alt="Taille du groupe de volumes">

Tout l’espace du disque est disponible pour Debian.
</details>

<details>
<summary><b>16 · Appliquer les changements sur le disque</b> → Oui</summary>
<br>
<img src="captures/16.png" width="420" alt="Résumé du partitionnement">

Groupe de volumes `debian-vg` : `root` en ext4 et `swap_1`, plus une partition ext4 sur `sda` pour le démarrage.
</details>

### 5. Paquets et logiciels

<details>
<summary><b>17 · Ne pas analyser d’autre support</b> → Non</summary>
<br>
<img src="captures/17.png" width="420" alt="Analyse d’autres supports">

Un seul support (l’ISO). Les paquets manquants viendront du miroir réseau.
</details>

<details>
<summary><b>18 · Utiliser un miroir sur le réseau</b> → Oui</summary>
<br>
<img src="captures/18.png" width="420" alt="Miroir réseau">

Le miroir apporte les paquets absents du DVD et des versions plus récentes.
</details>

<details>
<summary><b>19 · Choisir le pays du miroir</b> → France</summary>
<br>
<img src="captures/19.png" width="420" alt="Pays du miroir">

Un serveur proche répond en général plus vite.
</details>

<details>
<summary><b>20 · Choisir le miroir</b> → deb.debian.org</summary>
<br>
<img src="captures/20.png" width="420" alt="Miroir de l’archive Debian">

Le choix conseillé par Debian : il redirige vers un serveur rapide et à jour.
</details>

<details>
<summary><b>21 · Refuser l’envoi de statistiques</b> → Non</summary>
<br>
<img src="captures/21.png" width="420" alt="popularity-contest">

Pas utile pour une VM de test. Modifiable plus tard avec `dpkg-reconfigure popularity-contest`.
</details>

<details>
<summary><b>22 · Choisir les logiciels à installer</b> → Bureau Debian + GNOME + utilitaires usuels</summary>
<br>
<img src="captures/22.png" width="420" alt="Sélection des logiciels">

GNOME donne un bureau graphique complet. Le serveur SSH pourra être ajouté plus tard.
</details>

### 6. Démarrer et terminer

<details>
<summary><b>23 · Installer le programme de démarrage GRUB</b> → Oui</summary>
<br>
<img src="captures/23.png" width="420" alt="Installer GRUB">

GRUB lance Debian quand la VM s’allume.
</details>

<details>
<summary><b>24 · Choisir où installer GRUB</b> → /dev/sda</summary>
<br>
<img src="captures/24.png" width="420" alt="Périphérique de démarrage">

Le disque principal de la VM (mode BIOS : GRUB s’écrit dans le secteur d’amorçage).
</details>

<details>
<summary><b>25 · Terminer l’installation</b> → Continuer</summary>
<br>
<img src="captures/25.png" width="420" alt="Installation terminée">

La VM redémarre sur son disque et non plus sur l’ISO.
</details>

<details>
<summary><b>26 · Se connecter à Debian</b> → user</summary>
<br>
<img src="captures/26.png" width="420" alt="Écran de connexion GNOME">

L’écran de connexion GNOME s’affiche : Debian démarre seul et le compte utilisateur est prêt.
</details>

## À retenir

- `root` a tous les droits : on s’en sert seulement pour administrer, et on travaille avec un compte normal.
- **LVM** permet d’agrandir les volumes ou d’ajouter un disque plus tard.
- Le **miroir réseau** donne accès aux paquets les plus récents.
- **GRUB** lance le système au démarrage de la machine.

## Compétences du BTS SIO mobilisées

- **5.2** Déployer un service
- **6.1** Mettre en place son environnement d’apprentissage personnel

## La suite

Mettre le système à jour, installer le serveur SSH, puis prendre un instantané (snapshot) de la VM : à venir.

---

**Lugane Luciathe**, étudiant en BTS SIO option SISR à H3 Hitema
Portfolio : [lugane.fr](https://lugane.fr) · [LinkedIn](https://www.linkedin.com/in/lugane-luciathe-62610438b/)
