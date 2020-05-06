## Installation

#### Prepare

The installation script is available at https://github.com/TelepathyIM/sailfish-settings-accounts-extensions-telegram/blob/master/tools/telegram-qt-tool, so you can do
```sh
curl -O https://raw.githubusercontent.com/TelepathyIM/sailfish-settings-accounts-extensions-telegram/master/tools/telegram-qt-tool
chmod +x telegram-qt-tool
```
to download and prepare it.

#### Install/update:
Use a privileged command line to install or update telepathy-morse:
```sh
devel-su -p
./telegram-qt-tool --install testing
```

## Sources

Besides to the usual pair of [TelegramQt](https://github.com/Kaffeine/telegram-qt) and [Telepathy-Morse](https://github.com/TelepathyIM/telepathy-morse), there is also a repo with [Telegram settings page](https://github.com/TelepathyIM/sailfish-settings-accounts-extensions-telegram).
To improve the UX it is strongly recommended to also use a custom ([MR](https://git.sailfishos.org/mer-core/commhistory-daemon/merge_requests/31)) [commhistory-daemon](https://git.sailfishos.org/Kaffeine/commhistory-daemon).

## Builds
### OBS
https://build.merproject.org/project/show/c:telepathy:testing:morse

https://build.merproject.org/project/show/c:telepathy:testing:mer-core

If you don't want to use the [script](#prepare), you still can manually add the repositories and install the needed packages:
```sh
devel-su -p
ssu ar tp_core http://repo.merproject.org/obs/c:/telepathy:/testing:/mer-core/latest_armv7hl/
ssu ar tp_morse http://repo.merproject.org/obs/c:/telepathy:/testing:/morse/latest_armv7hl/
pkcon repo-set-data tp_core refresh-now true
pkcon repo-set-data tp_morse refresh-now true
pkcon install telegram-qt-qt5 telegram-qt-qt5-declarative telepathy-morse sailfish-settings-accounts-extensions-telegram commhistory-daemon
```

## Setup
To add an account open `Settings` application (`jolla-settings`), scroll to the bottom, click `Accounts`, then `Add account` and then `Telegram`.

You can use pulldown menu to set up the proxy settings.

## Known limitations

- Only 1-1 chats
- Only text and contacts messages
- Only socks5 proxy supported

## See also

- General [Sailfish OS](https://github.com/TelepathyIM/wiki/wiki/Sailfish-OS) Telepathy wiki page
- [Troubleshooting](https://github.com/TelepathyIM/telepathy-morse/wiki/Troubleshooting) page
