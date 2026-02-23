# x6-releases



```
tmp="$(mktemp -d)" && cd "$tmp" && wget -O appimagelauncher.deb "https://github.com/TheAssassin/AppImageLauncher/releases/download/v3.0.0-beta-3/appimagelauncher_3.0.0-beta-2-gha287.96cb937_amd64.deb" && sudo dpkg -i appimagelauncher.deb || sudo apt -f install -y
```
