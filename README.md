# Contingit AB — tools-assets

Publika binärer för Contingit AB:s interna verktyg. Källkoden är privat;
det här repot innehåller enbart installationspaket via GitHub Releases.

## RepoLens

RepoLens är ett Windows-verktyg (WinUI 3) för att granska och arbeta med
lokala git-repon: live-uppdaterad diffvy (unified/side-by-side med
ord-markering), stage/unstage av filer, mappar och enskilda block, commit,
branch- och stash-hantering samt historik med revert/cherry-pick.

### Installation

1. Gå till [senaste releasen](../../releases/latest).
2. Ladda ner **RepoLens-win-Setup.exe** och kör den.
3. Appen installeras per användare (ingen admin krävs) och startar direkt.

### Uppdateringar

RepoLens söker efter nya versioner vid varje start och laddar ner dem i
bakgrunden — uppdateringen installeras när appen avslutas. Du kan också
söka manuellt via kugghjulet ⚙ → Uppdateringar.

### Systemkrav

- Windows 10 1809 (build 17763) eller senare, x64
- Inga förinstallerade beroenden — paketet är självständigt

### Kodsignering (interna maskiner)

Releaserna signeras med Contingit AB:s interna certifikat
([ContingitAB-CodeSign.cer](ContingitAB-CodeSign.cer)). Installera det som
betrott på företagets datorer så verifieras utgivare och integritet
(kör i en administratörs-PowerShell):

```powershell
Import-Certificate -FilePath .\ContingitAB-CodeSign.cer -CertStoreLocation Cert:\LocalMachine\Root
Import-Certificate -FilePath .\ContingitAB-CodeSign.cer -CertStoreLocation Cert:\LocalMachine\TrustedPublisher
```

---

© Contingit AB. Alla rättigheter förbehållna. Se [COPYRIGHT](COPYRIGHT).
