# FMRS Beta 0.4.5.9 — Football Manager 27

Acest depozit public distribuie buildurile FMRS Beta pentru testare. Codul sursă al aplicației se află separat în depozitul `FMRS-Language-Manager`.

## Descărcare Preview

**[Descarcă instalatorul FMRS Beta 0.4.5.9 pentru Windows x64](https://preview.fmrs-release-preview-20261127.pages.dev/api/download/installer)**

[Pagină de descărcare și instrucțiuni](https://preview.fmrs-release-preview-20261127.pages.dev/)

## Versiunile componentelor

| Componentă | Versiune |
|---|---:|
| Instalator Windows NSIS | 0.4.5.9 |
| Aplicație FMRS integrată | 0.4.5.7 |
| Pachet de traducere Football Manager 27 | 0.4.5.8 |
| Versiune minimă a aplicației declarată de manifest | 0.4.5.7 |
| Driver Dokan necesar | 2.3.1.1000 sau o versiune compatibilă ulterioară din seria 2.x |

Versiunea instalatorului nu este versiunea aplicației sau a pachetului. Instalatorul 0.4.5.9 include clientul 0.4.5.7. Traducerea este pachetul semnat 0.4.5.8, iar manifestul lui declară `app_min_version: 0.4.5.7`. Release-ul anterior `v0.4.5.8` rămâne păstrat; nu a fost suprascris.

## Verificarea fișierelor

Verifică SHA-256 al fiecărui fișier descărcat înainte de folosire.

| Fișier | Dimensiune | SHA-256 |
|---|---:|---|
| `FMRS_Beta_0.4.5.9_Setup_x64.exe` | 55.177.174 bytes | `32F73496FD8370BF4399B174BB528AFB647031AB8B737F87C1DCAB1911A61410` |
| `fmrs-fm27-0.4.5.8.fmrs` | 170.052.745 bytes | `33EDC37230C7701223ECF53A1EE9D68568B633DFF5141D8CFC70318C5E7A2DEA` |
| `manifest.json` | 589 bytes | `321D1D605C264EC8D71986496CBBD594DAC93A6847E8B986BD81C2123115CFB2` |

Manifest: [FM27 manifest.json](https://preview.fmrs-release-preview-20261127.pages.dev/api/releases/FM27/manifest)

Pachet criptat: [fmrs-fm27-0.4.5.8.fmrs](https://preview.fmrs-release-preview-20261127.pages.dev/api/releases/FM27/package/0.4.5.8)

Manifestul pachetului este semnat ECDSA P-256. Pachetul criptat folosește AES-256-GCM pentru toate cele 163 de blocuri. Clientul verifică semnătura manifestului, dimensiunea și SHA-256 al pachetului înainte de folosire.

## Avertisment privind semnătura Windows

Instalatorul 0.4.5.9 **nu este semnat Authenticode**. Windows poate afișa „Editor necunoscut” sau un avertisment SmartScreen. Verifică hash-ul SHA-256 publicat și nu dezactiva Microsoft Defender SmartScreen sau alte protecții Windows.

Semnătura ECDSA a manifestului și autentificarea AES-GCM protejează pachetul de traducere; nu constituie o semnătură Authenticode a instalatorului. Instalatorul oficial Dokan își păstrează semnătura upstream.

## Instalare și dezinstalare

Este necesar Windows pe arhitectură nativă AMD64 și Football Manager 27 instalat prin Steam. Instalatorul verifică cele trei componente Dokan existente și compară versiunile lor. Dacă Dokan lipsește, cere acordul pentru instalarea MSI-ului oficial. Dacă Windows solicită repornirea, repornește calculatorul și rulează din nou instalatorul FMRS. O instalare Dokan incompletă sau incompatibilă trebuie reparată separat; instalatorul FMRS nu încearcă să o suprascrie.

La dezinstalarea FMRS, aplicația și fișierele instalate de ea sunt eliminate. Driverul Dokan este păstrat, deoarece poate fi folosit și de alte aplicații.

## Componente și licențe

Instalatorul este compilat cu NSIS 3.13 și compresorul ZLIB. Include 14 fișiere de licență și notificări pentru Dokan, DokanNet, LTRData, .NET, Windows Desktop Runtime, Microsoft.Bcl.AsyncInterfaces, System.IO.FileSystem.AccessControl, System.ValueTuple și NSIS.

## Starea distribuției

Această versiune este destinată testării prin Cloudflare Pages Preview și GitHub prerelease, nu prin Production. Instalatorul a fost compilat și extras pentru verificarea structurii; acest lucru nu înlocuiește testul de instalare/dezinstalare pe Windows curat, testul după reboot sau validarea într-o sesiune reală FM27. Release-ul public final rămâne NO-GO până la închiderea acestor verificări.

Vezi [GitHub Release v0.4.5.9](https://github.com/fmroustudio-cloud/FMRS-Releases/releases/tag/v0.4.5.9) și [release-ul anterior v0.4.5.8](https://github.com/fmroustudio-cloud/FMRS-Releases/releases/tag/v0.4.5.8).
