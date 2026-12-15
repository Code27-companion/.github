# CODE27 Companion

**English** · [Français](#français)

> **Unofficial project.** CODE27 Companion is a community app made by a CODE27 owner. It is **not affiliated with, endorsed by or supported by the makers of the CODE27**. “CODE27” and “Codie” belong to their respective owners and are only used here to say which device this app works with. For help with the companion, open an issue here, not with CODE27 support.

Your CODE27 watches your screen and talks to you in your headset: it comments on what you are doing, answers when you talk to it, and tells you when something happens on your PC.

## What it does

- **Screen comments**: stay on a window for a few seconds (a game, a video, a website) and it tells you what it thinks, in your headset. It reacts again when the scene changes, and stays quiet when it has nothing new to say.
- **Talk to it**: with its wake word or `Ctrl+Shift+F8`, it answers in your headset, and it sees the window in front of you.
- **It knows what you are doing**: a note, a sheet and a glossary for each game, and it remembers your sessions.
- **Add-ons**: the time, the weather, your PC's status, reminders, opening a website, and add-ons of your own.
- **A blacklist** for the apps and windows it must never see.
- **A settings app** in English or French, light or dark.

The CODE27 speaks French with the companion.

## Repositories

| Repository | What it is |
|---|---|
| [code27_desktop_companion](https://github.com/Code27-companion/code27_desktop_companion) | The companion and its settings app: start here. What changed in each version: [CHANGELOG](https://github.com/Code27-companion/code27_desktop_companion/blob/main/CHANGELOG.md) |

The companion comes with a few add-ons (date and time, PC status, reminders, her screen, browser, weather). The others live in their own repository, in the **[Code27-companion-addons](https://github.com/Code27-companion-addons)** organization. Install only the ones you want:

| Add-on or mod | What it does |
|---|---|
| [Claude Code](https://github.com/Code27-companion-addons/code27_addon_claude_code) | Tells you in your headset when Claude Code has finished a task or is waiting for you |
| [Media](https://github.com/Code27-companion-addons/code27_addon_medias) | Pause, next or previous track, and what's playing |
| [Search](https://github.com/Code27-companion-addons/code27_addon_recherche) | Looks things up on the web and in the news and answers aloud, naming its source |
| [Reading](https://github.com/Code27-companion-addons/code27_addon_lecture) | Reads aloud what you copied, or a text file |
| [Calendar](https://github.com/Code27-companion-addons/code27_addon_agenda) | Your upcoming events and a reminder in your headset before each one |
| [Home Assistant](https://github.com/Code27-companion-addons/code27_addon_home_assistant) | Turns on lights and checks your home, only for the devices you allow |
| [Middara](https://github.com/Code27-companion-addons/code27_addon_middara) | Knows the Middara board game: keywords, rules, enemies, items and adventurers |
| [Discord bot](https://github.com/Code27-companion-addons/code27_mod_discord_bot) *(mod)* | Brings your CODE27 to your Discord server: chat, voice, commands |

## Getting started

You need a CODE27 on the same network as your PC, Windows 10 or 11, and a headset.

**Without Python**: unzip `Code27-Companion-<version>-windows.zip` anywhere and double-click **`Code27 Companion.exe`**. Add-ons and mods go in the `addons/` and `mods/` folders next to it.

**From the sources**:

```powershell
git clone https://github.com/Code27-companion/code27_desktop_companion.git
```

```powershell
cd code27_desktop_companion
```

```powershell
pip install -r requirements.txt
```

Then double-click **`Code27 Companion.bat`**. In the app, pair your CODE27 in **⚙ Settings › Connection**, pick your headset in **Settings › Audio**, then click **Start** on **Home**. The repository's README has the details.

---

## Français

> **Projet non officiel.** CODE27 Companion est une application communautaire faite par un propriétaire de CODE27. Elle **n'est ni affiliée, ni approuvée, ni prise en charge par les créateurs du CODE27**. « CODE27 » et « Codie » appartiennent à leurs propriétaires respectifs et ne sont cités que pour dire avec quel appareil l'application fonctionne. Pour toute aide sur le compagnon, ouvre une issue ici, pas auprès du support CODE27.

Ton CODE27 regarde ton écran et te parle dans ton casque : il commente ce que tu fais, te répond quand tu lui parles et te prévient quand il se passe quelque chose sur ton PC.

### Ce que ça fait

- **Commentaires d'écran** : reste quelques secondes sur une fenêtre (un jeu, une vidéo, un site) et elle te dit ce qu'elle en pense, dans ton casque. Elle réagit de nouveau quand la scène change, et se tait quand elle n'a rien de neuf à dire.
- **Parle-lui** : avec son mot d'éveil ou `Ctrl+Shift+F8`, elle te répond dans ton casque, et elle voit la fenêtre que tu as devant toi.
- **Elle sait ce que tu fais** : une note, une fiche et un glossaire par jeu, et elle se souvient de vos sessions.
- **Add-ons** : l'heure, la météo, l'état de ton PC, des rappels, ouvrir un site, et tes propres add-ons.
- **Une liste noire** pour les applications et fenêtres qu'elle ne doit jamais voir.
- **Une application de réglages** en français ou en anglais, claire ou sombre.

Le CODE27 parle français avec le compagnon.

### Dépôts

| Dépôt | Ce que c'est |
|---|---|
| [code27_desktop_companion](https://github.com/Code27-companion/code27_desktop_companion) | Le compagnon et son application de réglages : commence ici. Ce qui change à chaque version : [CHANGELOG](https://github.com/Code27-companion/code27_desktop_companion/blob/main/CHANGELOG.md#français) |

Le compagnon est livré avec quelques add-ons (date et heure, état du PC, rappels, son écran, navigateur, météo). Les autres ont leur propre dépôt, dans l'organisation **[Code27-companion-addons](https://github.com/Code27-companion-addons)**. Installe seulement ceux que tu veux :

| Add-on ou mod | Ce qu'il fait |
|---|---|
| [Claude Code](https://github.com/Code27-companion-addons/code27_addon_claude_code) | Te dit dans le casque quand Claude Code a fini une tâche ou t'attend |
| [Médias](https://github.com/Code27-companion-addons/code27_addon_medias) | Pause, morceau suivant ou précédent, et ce qui joue |
| [Recherche](https://github.com/Code27-companion-addons/code27_addon_recherche) | Cherche sur le web et dans l'actualité et répond à voix haute en citant sa source |
| [Lecture](https://github.com/Code27-companion-addons/code27_addon_lecture) | Lit à voix haute ce que tu as copié, ou un fichier texte |
| [Agenda](https://github.com/Code27-companion-addons/code27_addon_agenda) | Tes rendez-vous à venir et un rappel dans le casque avant chacun |
| [Home Assistant](https://github.com/Code27-companion-addons/code27_addon_home_assistant) | Allume les lumières et consulte la maison, seulement pour les appareils que tu autorises |
| [Middara](https://github.com/Code27-companion-addons/code27_addon_middara) | Connaît le jeu de plateau Middara : mots-clés, règles, ennemis, objets et aventuriers |
| [Bot Discord](https://github.com/Code27-companion-addons/code27_mod_discord_bot) *(mod)* | Fait venir ton CODE27 sur ton serveur Discord : discussion, vocal, commandes |

### Démarrer

Il te faut un CODE27 sur le même réseau que ton PC, Windows 10 ou 11, et un casque.

**Sans Python** : dézippe `Code27-Companion-<version>-windows.zip` où tu veux et double-clique sur **`Code27 Companion.exe`**. Les add-ons et les mods vont dans les dossiers `addons/` et `mods/` à côté.

**Depuis les sources** :

```powershell
git clone https://github.com/Code27-companion/code27_desktop_companion.git
```

```powershell
cd code27_desktop_companion
```

```powershell
pip install -r requirements.txt
```

Puis double-clique sur **`Code27 Companion.bat`**. Dans l'application, appaire ton CODE27 dans **⚙ Paramètres › Connexion**, choisis ton casque dans **Paramètres › Audio**, puis clique sur **Démarrer** dans l'**Accueil**. Le README du dépôt donne les détails.
