Dieses Tutorial geht Schritt für Schritt auf die wichtigsten Befehle für git ein, damit jeder es einfach und schnell benutzen kann.

**git config**

Damit git überhaupt pushen kann ist es notwendig deinen Benutzernamen und deine E-Mail für die lokale Konfiguration einzustellen.
<username> ist der Name deines Accounts auf github und <mail> deine Email.
Bei Linux gibst du diese Befehle einfach in ein Terminal ein. Bei Windows sollte es wohl auch mit cmd funktionieren, kenne mich aber nicht genug aus.

`git config --global user.name "<username>"`

`git config --global user.email "<mail>"`

**Clone and Checkout**

Bevor man an einem Repository arbeitet, wird es irgendwo lokal auf dem Rechner kopiert. Hierfür nutzt man

`git clone <link zur Repo>`.

Zum Aktualisieren benutzt man

`git checkout`.

Am besten jedes mal bevor man anfängt zu programmieren einmal `git checkout` machen.

**How to add files/changes**

Bei git müssen vor dem Commit alle lokalen Änderungen im "working directory", die du pushen möchtest, ersteinmal zur "Staging Area" hinzugefügt werden. Hier gibt es 2 unterschiedliche Arten auf die man das üblicherweise macht.

Sagen wir du hast eine Datei erstellt und möchtest diese komplett hinzufügen, dafür benutzt du

`git add <filename>`.

Falls du in einer Datei, die bereits im Repository ist nur ein paar Zeilen Code geändert hast benutzt du

`git add -p`.

Dann geht git durch alle Zeilen Code und zeigt dir an welche Änderungen du an welcher Zeile in welcher Datei bestehen und bei jeder einzelnen kannst du diese zur Staging Area hinzufügen oder auch nicht.
Am besten ist es nicht stumpf alle lokalen Änderungen auf einmal zu commiten, sondern dies thematisch zu machen. Hast du lokal in deinem Program 3 Funktionen mit hinzugefügt, so commitest du nicht alles auf einmal, sondern jede Funktion einzeln. Das macht einem später das Leben einfacher und allen anderen es fällt anderen leichter die Commits anderer zu verstehen.
Möchte man z.B. einem commit rückgängig machen, weil er nicht mehr benötigt wird oder dadurch das Programm nicht mehr funktioniert, kann man nur den Commit umkehren der auch dafür veranwortlich ist.
Also immer `git add -p` nutzen, außer es werden neue Dateien hochgeladen.

Nach dem alle für den Commit wichtigen Änderungen in der Staging Area sind, kommt der Commit.

`git commit`

Nun werden alle Änderungen ans Repository weitergegeben. Durch das Ausführen von 'git commit' sollte ein Fenster aufpoppen in dem du einen Kommentar schreibst, damit alle wissen wofür der Commit war, ohne sich jede Änderung im Detail anzuschauen. Alternativ geht auch

`git commit -m "Kommentar"`.

Aber noch sind die Änderungen nicht auf dem Master Branch. Nach jedem commit kommt ein 'git push'. Erst nachdem die Änderungen gepusht werden, sind sie auch wirklich im Repository hochgeladen.

**Check Status and Differences**

Bevor man irgendwas Committet ist es hilfreich die Änderungen anzuschauen.

`git status`

zeigt einem alle Dateien an die nicht identisch mit denen in der Repo sind oder noch nicht in der Repo existieren.

`git diff`

zeigt die Zeilen in denen sich die Dateien unterscheiden an.

**Other Stuff**

Es kann noch zu Merge Conflicts kommen, diese müssen dann manuell behoben werden. Wenn es soweit kommt meldet euch im Slack, falls ihr Hilfe braucht. Ansonsten gibt noch ein paar Links in denen man alles was man braucht und vieles mehr nachschauen kann.

**useful presentation**: http://ekpwww.etp.kit.edu/~zeise/git/git.pdf

https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches

https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Git-and-GitHub
