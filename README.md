<p align="center"><a href="https://heynonim.com"><img src="https://heynonim.com/assets/og.png?v=2" width="520" alt="HeyNonim — Say hey. Stay private."></a></p>

# Télécharger HeyNonim

Messagerie privée, chiffrée de bout en bout, gratuite à vie : https://heynonim.com

Cette page ne contient que les applications à installer (pas le code source). La dernière version se trouve dans
[Releases](https://github.com/demoniak-network/HeyNonim-releases/releases/latest), sous des noms qui ne changent pas :

| Système | Fichier |
|---|---|
| Android | [heynonim-android.apk](https://github.com/demoniak-network/HeyNonim-releases/releases/latest/download/heynonim-android.apk) |
| Windows | [heynonim-windows-setup.exe](https://github.com/demoniak-network/HeyNonim-releases/releases/latest/download/heynonim-windows-setup.exe) |
| Mac | [heynonim-mac.dmg](https://github.com/demoniak-network/HeyNonim-releases/releases/latest/download/heynonim-mac.dmg) (signé et notarisé par Apple) |
| Linux · Fedora x86_64 | [heynonim-linux.rpm](https://github.com/demoniak-network/HeyNonim-releases/releases/latest/download/heynonim-linux.rpm) |
| Linux · Debian, Ubuntu, Mint | [heynonim-linux.deb](https://github.com/demoniak-network/HeyNonim-releases/releases/latest/download/heynonim-linux.deb) |

### Fedora

Téléchargez le RPM et la [clé publique HeyNonim](RPM-GPG-KEY-HeyNonim) dans le même dossier. Vérifiez l’empreinte de la clé avec `gpg --show-keys --fingerprint RPM-GPG-KEY-HeyNonim`.

```
3CB1 5B6D 0F56 3538 0B35  2287 ECB8 2DE4 E995 24FC
```

Vérifiez la signature avec un trousseau temporaire, puis installez le paquet.

```bash
db=$(mktemp -d) &&
rpmkeys --dbpath "$db" --import RPM-GPG-KEY-HeyNonim &&
rpmkeys --dbpath "$db" --define '_pkgverify_level all' --checksig heynonim-linux.rpm &&
sudo dnf install ./heynonim-linux.rpm
```

Si vous avez installé le premier RPM 2.4.0 non signé, utilisez `sudo dnf reinstall ./heynonim-linux.rpm` après vérification. Quittez complètement HeyNonim et rouvrez-le pour charger la police couleur. Le lanceur vérifie automatiquement la signature des mises à jour.

Aussi sur l'App Store (iPhone, Mac), sur Google Play et dans le navigateur : https://chat.heynonim.com

<p align="center"><img src="https://heynonim.com/assets/screens/fr/android.webp" width="230" alt="Discussion de groupe sur Android"> &nbsp; <img src="https://heynonim.com/assets/screens/fr/ios.webp" width="238" alt="Conversation sur iPhone"></p>

Les empreintes SHA-256 de chaque fichier sont indiquées dans les notes de chaque version.

© 2026 Demoniak Network
