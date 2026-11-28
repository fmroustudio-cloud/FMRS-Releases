# FMRS Beta 0.4.5.9 — Preview prerelease

## Versiuni

- Instalator Windows NSIS: **0.4.5.9**
- Aplicație integrată: **0.4.5.7**
- Pachet de traducere FM27: **0.4.5.8**
- Versiune minimă a aplicației: **0.4.5.7**
- Driver Dokan: **2.3.1.1000**

## Integritatea fișierelor

| Fișier | Dimensiune | SHA-256 |
|---|---:|---|
| `FMRS_Beta_0.4.5.9_Setup_x64.exe` | 55.177.174 bytes | `32F73496FD8370BF4399B174BB528AFB647031AB8B737F87C1DCAB1911A61410` |
| `fmrs-fm27-0.4.5.8.fmrs` | 170.052.745 bytes | `33EDC37230C7701223ECF53A1EE9D68568B633DFF5141D8CFC70318C5E7A2DEA` |
| `manifest.json` | 589 bytes | `321D1D605C264EC8D71986496CBBD594DAC93A6847E8B986BD81C2123115CFB2` |

## Instalator

- Compilator: NSIS 3.13
- Compresor: ZLIB
- Aplicație integrată: build self-contained FMRS 0.4.5.7
- Include MSI-ul oficial Dokan 2.3.1.1000 și 14 fișiere de licență/notificări.
- Identificatorul de dezinstalare este păstrat pentru upgrade peste instalarea Inno anterioară.
- Instalatorul este limitat la Windows pe arhitectură nativă AMD64.
- Instalatorul **nu este semnat Authenticode**. Windows poate afișa un avertisment privind editorul necunoscut sau SmartScreen. Nu dezactiva protecțiile Windows.

Semnătura ECDSA P-256 protejează manifestul pachetului de traducere. Autentificarea AES-256-GCM protejează blocurile criptate; niciuna dintre aceste verificări nu semnează instalatorul Windows.

## Verificări tehnice

- Poarta statică REV5: 236/236.
- Suita Python: 94 teste, un SKIP de mediu.
- Cloudflare Node: 25/25.
- Securitatea workflow-ului: 8/8.
- Release gates: 19/19.
- C# FMRSENC1 și interoperabilitate publisher: 97/97.
- Provider Dokany: build reușit, 0 avertismente și 0 erori.
- QA Host: self-test reușit.
- Arhiva instalatorului: extrasă cu 7-Zip; 22 de fișiere; 14/14 licențe; executabil și MSI cu hash-urile așteptate; zero payload-uri LTF/LTC/FMRS, PDB sau chei.

Acestea sunt verificări de build, structură și teste automate. Nu demonstrează instalarea efectivă pe Windows curat, upgrade/dezinstalare și reboot, instalarea Dokan pe un sistem fără driver, Steam Offline sau comportamentul în sesiune FM27 reală. Aceste teste rămân deschise.

Distribuția este un prerelease pentru Cloudflare Pages Preview; nu este un deploy Production. Release-ul public final rămâne NO-GO până la închiderea criteriilor de acceptanță.
