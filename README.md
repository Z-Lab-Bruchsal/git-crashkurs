# Git-Crashkurs

## Einstieg
- Was ist Versionskontrolle und warum Git?
- Lokal und remote: kurzer Überblick
- Einmalige Einrichtung: `git config --global user.name` / `user.email`

## git lokal

### Repository anlegen
- `git init`
- Die drei Bereiche: Working Directory, Staging Area und Repository
- `git status`

### Commiten
- `git add` (einzelne Dateien und `.`)
- `git commit -m "..."` << zeigen wir jetzt >>
- Gute Commit-Messages
- `.gitignore`
- 🛠 Übung: eigenes Repo anlegen, 2–3 Commits machen

### History
- `git log`, `git log --oneline --graph`
- `git show <hash>`
- `git diff` (vor und nach dem Staging)
- 🛠 Übung: in der eigenen History stöbern

☕ **Pause

## git remote

### Klonen
- Remote-Repositories (GitHub/GitLab o. Ä.)
- `git clone <url>`
- `git remote -v`, `origin`

### Pushen und Pullen
- `git push` (beim ersten Mal mit `-u origin main`)
- `git pull`, also `fetch` + `merge`
- 🛠 Übung zu zweit: gemeinsames Repo, abwechselnd pushen und pullen

```mermaid
flowchart LR
    A["💻 Lokal<br>Person A"] -- git push --> R[("☁️ Remote<br>origin")]
    R -- git pull --> A
    B["💻 Lokal<br>Person B"] -- git push --> R
    R -- git pull --> B
```

## Branches und Tags

### Branches
- Was ist ein Branch?
- `git branch`, `git switch -c <name>` (bzw. `git checkout -b`)
- `git merge`
- Branch pushen: `git push -u origin <branch>`
- 🛠 Übung: Feature-Branch anlegen und zurück in `main` mergen

### Tags
- Wofür? Releases und Versionen markieren
- `git tag v1.0`, annotiert mit `git tag -a v1.0 -m "..."`
- `git push --tags`

## Abschluss
- Zusammenfassung und Cheat-Sheet
- Fragen

