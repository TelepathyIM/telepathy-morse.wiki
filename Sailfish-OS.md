## Installation

#### Prepare

The installation script is available at https://github.com/Kaffeine/sailfish-settings-accounts-extensions-telegram/blob/master/scripts/telegram-qt-tool, so you can do
```sh
curl -O https://raw.githubusercontent.com/TelepathyIM/sailfish-settings-accounts-extensions-telegram/master-staging/tools/telegram-qt-tool
chmod +x telegram-qt-tool
```
to download and prepare it.

#### Install/update:
Use a privileged command line to install or update telepathy-morse:
```sh
devel-su -p
./telegram-qt-tool --install devel
```

## Sources

Besides to the usual pair of [TelegramQt](https://github.com/Kaffeine/telegram-qt) and [Telepathy-Morse](https://github.com/TelepathyIM/telepathy-morse), there is also a repo with [Telegram settings page](https://github.com/TelepathyIM/sailfish-settings-accounts-extensions-telegram).
To improve the UX it is strongly recommended to also use my custom (to be upstreamed yet) [commhistory-daemon](https://git.sailfishos.org/Kaffeine/commhistory-daemon)

## Builds
### OBS
https://build.merproject.org/project/show/c:telepathy:devel:morse

### How to install on Sailfish OS device

The project is not released for Sailfish OS yet, so ATM the most convenient way is to install it from the Mer OBS via a script that adds the repo, downloads and installs packages, disables repo, disconnects telegram account and terminates pre-exists morse process to ensure that you work with the newly installed one.

### See also

- General [Sailfish OS](https://github.com/TelepathyIM/wiki/wiki/Sailfish-OS) Telepathy wiki page
