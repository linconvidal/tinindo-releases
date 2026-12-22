# Tinindo Releases

Instaladores do Tinindo para macOS, Linux e Windows. O app para iPhone chega à App Store em breve.

Baixe a versão mais recente na página de [Releases](https://github.com/linconvidal/tinindo-releases/releases/latest).

## Arquivos

Cada versão publica os instaladores com o número da versão no nome:

| Plataforma | Arquivo |
| --- | --- |
| macOS 15 ou superior (Apple Silicon) | `Tinindo-<versão>-arm64.dmg` |
| macOS 15 ou superior (Intel) | `Tinindo-<versão>-x86_64.dmg` |
| Linux x86_64 (.deb) | `tinindo_<versão>_amd64.deb` |
| Linux x86_64 (AppImage) | `Tinindo-<versão>-x86_64.AppImage` |
| Windows | [Microsoft Store](https://apps.microsoft.com/detail/9P4W2PMWTPMP) ou `Tinindo-<versão>-Setup.exe` |

## Fontes correspondentes

Cada versão publica, na mesma tag dos instaladores, os kits de fontes correspondentes com SHA-256, `release.json`, `SHA256SUMS` e instruções de verificação/religação:

| Plataforma | Kit de fontes |
| --- | --- |
| Linux x86_64 | `tinindo-<versão>-linux-x86_64-sources.tar` |
| macOS arm64 | `tinindo-<versão>-macosx-arm64-sources.tar` |
| macOS x86_64 | `tinindo-<versão>-macosx-x86_64-sources.tar` |
| Windows x86_64 | `tinindo-<versão>-windows-x86_64-sources.tar` |

Os kits contêm o material de terceiros, receitas e avisos aplicáveis; o código do aplicativo continua privado.

## Assinatura GPG

Chave de release: `Tinindo Releases <support@tinindomusic.app>`

Fingerprint: `FEB8 3564 598C 6C85 0B4D 9714 2C9F 232C 1C88 AC42`

A chave pública está em [`tinindo-release-key.asc`](tinindo-release-key.asc). Cada release publica `SHA256SUMS`, `SHA256SUMS.asc` e uma assinatura destacada `.asc` para cada arquivo. O AppImage também leva assinatura GPG embutida.

Verificação:

```sh
gpg --import tinindo-release-key.asc
sha256sum --check SHA256SUMS
gpg --verify SHA256SUMS.asc SHA256SUMS
```

Site oficial: https://tinindomusic.app/
