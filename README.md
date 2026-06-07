# Sec-Mobile-Lab13
# Lab: Bypass de Root Detection avec Objection & Frida

Ce laboratoire présente l'utilisation du framework d'exploration de runtime **Objection** (basé sur Frida) pour analyser et contourner les mécanismes de détection de root (Java et natifs) sur une application Android cible (`com.pwnsec.firestorm`).

---

## 1. Configuration et Utilisation d'Objection

### Vérification de la CLI
Avant de commencer l'instrumentation, assurez-vous qu'Objection est correctement installé et accessible en ligne de commande.
<img width="510" height="238" alt="Screenshot 2026-06-07 113701" src="https://github.com/user-attachments/assets/1771fd99-a326-4404-a178-5d3b5c276ad4" />

### Recherche de Classes et Désactivation du Root (Side Java)
Une fois connecté à l'appareil (ex: Nexus 9), l'application peut être lancée avec des commandes de démarrage automatiques via l'argument `--startup-command "android root disable"`.

Pour inspecter les mécanismes internes, on utilise les commandes de recherche intégrées :
```bash
android hooking search classes root

```

<img width="613" height="176" alt="Screenshot 2026-06-07 113817" src="https://github.com/user-attachments/assets/612330d9-a280-4523-976e-c540f5fe87c2" />
---

## 2. Analyse et Hooking Ciblé (Frida)

Lorsque l'analyse via Objection nécessite des scripts de hooking plus spécifiques ou personnalisés (fichiers `.js`), on repasse sur la CLI classique de Frida pour charger notre propre logique d'instrumentation au démarrage de l'activité principale.

```bash
frida -U -f com.pwnsec.firestorm -l fridaa.js

```
<img width="617" height="30" alt="Screenshot 2026-06-07 114135" src="https://github.com/user-attachments/assets/f906bcba-9d6e-4b74-8772-ed569d9b860b" />

### Identification des Points d'Injection

L'inspection du code de l'application permet de cibler précisément les méthodes d'intérêt générant ou manipulant des chaînes (notamment pour les routines de vérification natives) :

<img width="471" height="203" alt="Screenshot 2026-06-07 114207" src="https://github.com/user-attachments/assets/23cbc655-f481-4e77-a0e6-990866ccd625" />

---

## 3. Analyse des Appels Natifs (C/C++)

Pour les applications qui ne se contentent pas de vérifications en Java et qui interrogent directement le système via des appels système (comme la recherche des binaires `su`, `busybox` ou la lecture de `/proc`), Objection est complété par l'utilisation de `frida-trace`.

La commande suivante permet de surveiller dynamiquement les fonctions de la `libc` liées aux accès fichiers :

```bash
frida-trace -U -i open -i access -i stat -i openat Firestorm

```

<img width="593" height="188" alt="Screenshot 2026-06-07 114242" src="https://github.com/user-attachments/assets/e1e44ed0-768c-45d0-bb8c-a9d7e36194de" />

```
