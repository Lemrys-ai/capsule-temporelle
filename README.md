# Time capsule · Capsule temporelle

![Time capsule](preview.jpg)

**Write today. Open later.** · **Écris aujourd'hui. Ouvre plus tard.**

👉 **https://lemrys-ai.github.io/capsule-temporelle/**

---

## English

Write a message, pick a date, and share the link. Whoever opens it sees a wax-sealed envelope and a countdown. The envelope only opens on the chosen day: the seal breaks, the flap lifts, and the letter comes out.

Write to your kid for their 18th birthday, to your partner for your anniversary, to a friend moving abroad, or to yourself, a year from now.

- **No account, no server, no database.** The message is compressed and travels hidden inside the link itself. Nothing is stored anywhere.
- **Not a safe.** Someone technical can read a message before its date. Don't put real secrets in it.
- **Opens at local time.** A capsule set for midnight on January 1 opens at midnight wherever the reader is.
- **Four languages:** English, French, Spanish, Portuguese, picked from the browser.

A shorter version (about one text message) also runs as a Claude artifact: https://claude.ai/artifact/1vXWjxWD5GXLPVXqkhMzBf

## Français

Écris un message, choisis une date, partage le lien. La personne qui l'ouvre voit une enveloppe scellée à la cire et un compte à rebours. L'enveloppe ne s'ouvre qu'au jour choisi : le cachet se brise, le rabat se soulève, la lettre sort.

Écris à ton enfant pour ses 18 ans, à ton amour pour votre anniversaire, à un ami qui part loin, ou à toi-même, dans un an.

- **Sans compte, sans serveur, sans base de données.** Le message est compressé et voyage caché dans le lien lui-même. Rien n'est stocké nulle part.
- **Pas un coffre-fort.** Quelqu'un de technique peut lire un message avant sa date. N'y mets rien de vraiment secret.
- **Ouverture à l'heure locale.** Une capsule réglée sur minuit le 1er janvier s'ouvre à minuit, où que soit le lecteur.
- **Quatre langues :** français, anglais, espagnol, portugais, selon le navigateur.

Une version courte (l'équivalent d'un SMS) existe aussi en artefact Claude : https://claude.ai/artifact/1vXWjxWD5GXLPVXqkhMzBf

## How it works · Fonctionnement

One `index.html`, no build step. The link fragment holds `1` + a compression flag + the opening minute (4 base-62 characters) + the deflated message in base 62.

Un seul fichier `index.html`, sans compilation. La fin du lien contient `1` + un indicateur de compression + la minute d'ouverture (4 caractères en base 62) + le message compressé en base 62.

---

Made by [@lemrys](https://claude.ai/u/lemrys) with Claude · MIT License
