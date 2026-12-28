# OpenSessionForge-releases

Versioni pubblicate di OpenSessionForge, gestore di connessioni SSH e RDP per Windows e Fedora. Qui ci sono solo i
pacchetti, le novità e l'elenco firmato (`versioni.json`) che l'app legge per aggiornarsi: il codice sta in
[OpenSessionForge](https://github.com/deartibusnovis/OpenSessionForge).

Per la prima installazione, dall'[ultima versione](../../releases/latest):

- **installer** (`…-setup.exe`, dalla 0.1.34): installa per il tuo utente, senza diritti di amministratore, e si toglie dalle
  impostazioni di Windows;
- **zip**, versione portatile: estrailo e avvia `OpenSessionForge.exe`;
- **Fedora** (`….x86_64.rpm`, dalla 0.1.68, di prova): `sudo dnf install ./opensessionforge-*.rpm`.

Da lì in poi l'app si aggiorna da sola.

Licenza Apache 2.0, inclusa nei pacchetti.

## In English

Published releases of [OpenSessionForge](https://github.com/deartibusnovis/OpenSessionForge), an open source (Apache-2.0)
connection manager for Windows: SSH, SFTP and RDP sessions in a tree with inheritable profiles, and a local encrypted vault.
Download the installer (`…-setup.exe`, no administrator rights needed) or the portable zip from the
[latest release](../../releases/latest). A trial Fedora package (`….x86_64.rpm`) is available from 0.1.68.

## Code signing policy

Published releases are not signed yet: we are applying to SignPath Foundation. Once the project is accepted, new releases
will be signed as follows:

> Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org).

Team roles, what gets signed and the privacy policy are in the
[Code signing policy](https://github.com/deartibusnovis/OpenSessionForge/blob/main/CODE_SIGNING.md).
