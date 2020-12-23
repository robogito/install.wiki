Repo anlegen
* zuerst auf dem Server anlegen
* danach auf dem Host und verbinden

SSH
* Schlüssel prüfen und ggf. generieren: `ls -lah ~/.ssh`, `ssh-keygen -t ed25519 -C "your_email@example.com"`
* Schlüssel aktivieren auf dem Host: `eval 'ssh-agent -s'`, `ssh-add ~/.ssh/id_ed25519`
* Schlüssel eintragen bei Git
* Repo auf dem Host mit SSH einrichten: `git remote -v`, `git remote set-url origin git@github.com:robogito/reponame.git`
