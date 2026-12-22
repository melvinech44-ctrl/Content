# Content : le coach LinkedIn de Melvine

Ce repo est le « cerveau » de mon coach LinkedIn : les instructions de l'agent, ma voix d'écriture, ce qu'on a appris sur ce qui marche, et l'archive de mes posts publiés. Il ne dépend d'aucun employeur, d'aucun ordinateur ni d'aucun compte Claude : ce sont des fichiers texte que n'importe quelle IA peut lire.

## Contenu

- `coach.md` : les instructions de l'agent (format skill Claude), avec un bloc Configuration à adapter à chaque environnement.
- `voix.md` : comment j'écris, ce que je rejette.
- `apprentissages.md` : ce qui marche sur mon compte, chiffres à l'appui.
- `posts/` : un fichier par post publié, texte et stats.
- `abonnes.md` : suivi hebdo des abonnés vers l’objectif de 10 000 fin 2027 (usage interne).

## Le réinstaller ailleurs

**Claude Code (Mac/PC)** :
1. `git clone` ce repo dans `~/Documents/linkedin-coach`.
2. `mkdir -p ~/.claude/skills/linkedin-coach && cp coach.md ~/.claude/skills/linkedin-coach/SKILL.md`
3. Remplir le bloc Configuration de `coach.md` (nouveau backlog, nouvelles sources, accès LinkedIn), puis recopier le fichier.
4. Créer une tâche planifiée le lundi matin : « Lance le skill linkedin-coach en Mode 1 ».

**claude.ai ou une autre IA** : créer un projet, y joindre `coach.md`, `voix.md`, `apprentissages.md` et quelques posts de `posts/` comme exemples, et demander la revue de la semaine en collant ce qui s'est passé.

## Règle du coffre

Ici, seulement ce qui m'appartient : mes posts publiés, leurs stats, ma voix, les apprentissages. Jamais d'information interne d'un employeur (backlog, Slack, meetings, clients, candidats, chiffres).
