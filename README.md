# FMRS Beta 0.4.5.8 — Football Manager 27

Depozitul public de distribuție pentru versiunile FMRS Beta. Codul sursă al aplicației este păstrat separat.

## Descărcare

**[Descarcă instalatorul FMRS Beta 0.4.5.8 pentru Windows x64](https://preview.fmrs-release-preview-20261127.pages.dev/api/download/installer)**

[Pagină de descărcare și instrucțiuni](https://preview.fmrs-release-preview-20261127.pages.dev/)

## Versiunile componentelor

| Componentă | Versiune |
|---|---:|
| Instalator Windows NSIS | 0.4.5.8 |
| Aplicație FMRS integrată | 0.4.5.7 |
| Pachet de traducere Football Manager 27 | 0.4.5.8 |
| Versiune minimă a aplicației | 0.4.5.7 |
| Driver Dokan necesar | 2.3.1.1000 sau o versiune compatibilă ulterioară din seria 2.x |

Versiunea instalatorului nu este versiunea aplicației. Instalatorul 0.4.5.8 include aplicația 0.4.5.7, iar manifestul pachetului FM27 0.4.5.8 declară corect versiunea minimă 0.4.5.7.

## Verificarea fișierelor

Verifică SHA-256 al fișierului descărcat înainte de instalare.

| Fișier | Dimensiune | SHA-256 |
|---|---:|---|
| `FMRS_Beta_0.4.5.8_Setup_x64.exe` | 55.177.402 bytes | `2F57928ED4129657D61FFF34E41661FB61FAA715513F1D7688618A1AD8E25E4C` |
| `fmrs-fm27-0.4.5.8.fmrs` | 170.052.745 bytes | `33EDC37230C7701223ECF53A1EE9D68568B633DFF5141D8CFC70318C5E7A2DEA` |
| `manifest.json` | 589 bytes | `321D1D605C264EC8D71986496CBBD594DAC93A6847E8B986BD81C2123115CFB2` |

Manifest: [FM27 manifest.json](https://preview.fmrs-release-preview-20261127.pages.dev/api/releases/FM27/manifest)

Pachet criptat: [fmrs-fm27-0.4.5.8.fmrs](https://preview.fmrs-release-preview-20261127.pages.dev/api/releases/FM27/package/0.4.5.8)

Manifestul este semnat ECDSA P-256. Pachetul criptat a trecut autentificarea AES-256-GCM pentru toate cele 163 de blocuri. Aplicația verifică semnătura manifestului și integritatea pachetului înainte de folosire.

## Avertisment privind semnătura Windows

Instalatorul 0.4.5.8 **nu este semnat Authenticode**. Windows poate afișa „Editor necunoscut” sau un avertisment SmartScreen. Verifică hash-ul SHA-256 publicat și nu dezactiva Microsoft Defender SmartScreen sau alte protecții Windows.

Semnătura ECDSA a manifestului protejează pachetul de traducere; nu este o semnătură Authenticode a instalatorului. Instalatorul oficial Dokan își păstrează semnătura originală.

## Instalare și dezinstalare

Este necesar Windows x64 și Football Manager 27 instalat prin Steam. Instalatorul verifică componentele Dokan existente. Dacă Dokan lipsește, solicită acordul pentru instalarea driverului oficial. Dacă Windows cere repornirea, repornește calculatorul și rulează din nou instalatorul FMRS.

La dezinstalarea FMRS, aplicația și fișierele instalate de ea sunt eliminate. Driverul Dokan este păstrat, deoarece poate fi folosit și de alte aplicații.

## Starea distribuției

Această versiune este publicată prin Cloudflare Pages Preview, nu printr-un deploy Production. Obiectele R2 și endpointurile Preview au fost verificate prin descărcare integrală și compararea hash-urilor.

Vezi și [GitHub Release v0.4.5.8](https://github.com/fmroustudio-cloud/FMRS-Releases/releases/tag/v0.4.5.8).
