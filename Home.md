# Komentotulkki

Windows-järjestelmässä voidaan suorittaa käyttöjärjestelmän komentoja komentotulkin avulla. Komennot
muistuttavat pikälti vanhoja DOS-käyttöjärjestelmän (Disk Operation System) komentoja. Tästä syystä puhutaan usein DOS-komennoista.

# PowerShell tulkki

Nykyisin Windows-käyttöjärjestelmän mukana tulee oma ohjelmointikieli, jonka tarkoitus on korvata aikaisempi komentotulkki, josta puuttuvat
kunnolliset ohjelmarakenteet kuten silmukat. PowerShell on tarkoitettu komentojen suorittamisen automatisointiin ja siinä voi halutessaan käyttää varsinaisten PowerShell-komentojen lisäksi tutumpia DOS- tai Linux-komentoja.

|CMD/DOS| PowerShell| Linux | Tarkoitus |
|---| ---| ---| ---|
| md | mkdir | mkdir | Luo uuden hakemiston esim. md libraries |
| cd | Set-location | cd | Vaihtaa hakemistoa esim. `cd c:\users\Adm` |
| rd | Remove-item | mdir | Poistaa hakemiston |
| dir | Get-Childitem | ls | Näyttää hakemiston sisällön |
| type | Get-Content | cat | Tulostaa tekstitiedoston sisällön esim. `type requirements.txt` |
| copy | Copy-Item | cp | Kopioi tiedoston toiseen hakemistoon, esim. `Copy requirements.txt C:\Varmistukset\requirements.old` |
| del | Remove-Item | rm | Poistaa tiedoston, esim. `del requirements.txt` |



