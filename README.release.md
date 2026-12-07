```sh
git archive --format=zip --output=../klean-timer-1.0.0.plasmoid HEAD metadata.json contents LICENSE
```

Test from a separate Plasma user account without the development symlink.

```sh
kpackagetool6 --type Plasma/Applet --install ../klean-timer-1.0.0.plasmoid
```
