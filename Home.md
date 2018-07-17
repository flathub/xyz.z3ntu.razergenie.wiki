Welcome to the xyz.z3ntu.razergenie wiki!

```
flatpak-builder --repo=razergenie-repo build-dir xyz.z3ntu.razergenie.json
flatpak --user remote-add --no-gpg-verify razergenie-repo razergenie-repo
flatpak --user install razergenie-repo xyz.z3ntu.razergenie
flatpak info xyz.z3ntu.razergenie/x86_64/
# test
flatpak --user uninstall xyz.z3ntu.razergenie/x86_64/master
flatpak remote-delete razergenie-repo
```