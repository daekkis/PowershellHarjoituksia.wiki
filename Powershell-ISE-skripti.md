# Käyttäjien massaluonti CSV-tiedostosta
<img width="893" height="192" alt="image" src="https://github.com/user-attachments/assets/7f5ee30e-08b5-491f-b201-e65ef9759a3f" />

```shell
# Skripti, jolla luodaan käyttäjätilit CSV-tiedostosta

$Password = ConvertTo-SecureString "Q2werty7" -AsPlainText -Force

$UserData = Import-Csv -Path "C:\Users\Administrator\Documents\NewUsers.csv" `
-Delimiter ";" -Encoding Default

$UserData | Out-GridView

$UserData | New-ADUser -AccountPassword $Password -Enabled 1

```

## Käyttäjien lisääminen ryhmään CSV-tiedostosta
<img width="738" height="224" alt="image" src="https://github.com/user-attachments/assets/4d3ea651-973a-4c92-a34d-c06af282b01e" />

```shell
# Luodaan uusi ryhmä projektille

# Kysytään luotavan ryhmän nimi
$RyhmänNimi = Read-Host -Prompt "Mikä on ryhmän nimi?"
Write-Host "Ryhmän nimeksi tulee $RyhmänNimi"

# Kysytään CSV-tiedoston nimi ja polku, josta jäsenet löytyvät
$JäsenTiedosto = Read-Host "Anna tiedoston nimi ja polku, josta jäsenet löytyvät"
Write-Host "Luetaan jäsenten nimet tiedostostosta $JäsenTiedosto"

# Muodostetaan lista CSV-tiedoston perusteella
$JäsenLista = Import-Csv -Path $JäsenTiedosto -Delimiter ";" -Encoding Default

# Luodaan uusi ryhmä
New-ADGroup -Name $RyhmänNimi -DisplayName $RyhmänNimi -GroupScope Global
Write-Host "Luotiin ryhmä nimeltä $RyhmänNimi"

# Luetaan listaa silmukassa ja lisätään jäsen kerraallaan ryhmään
foreach($Jäsen in $JäsenLista)
{
    $Tunnus = $Jäsen.SamAccountName
    Add-ADGroupMember -Identity $RyhmänNimi -Members $Tunnus
    Write-Host "Lisättiin $Tunnus ryhmään $RyhmänNimi"
}
```

## Käyttäjien poistaminen CSV-tiedoston perusteella
<img width="855" height="214" alt="image" src="https://github.com/user-attachments/assets/b652fc97-b32d-4ebd-91e8-deefe4217aef" />

```shell
# Poistetaan AD:n käyttäjätilejä CSV-tiedoston perusteella

$Polku = Read-Host "Tiedosto, josta poistettavat henkilöt löytyvät on"

$Henkilölista = Import-Csv -Encoding Default -Path $Polku

foreach($Henkilö in $Henkilölista)
{
    $Identity = $Henkilö.SamAccountName
    Remove-ADUser -Identity $Identity -Confirm:0
    Write-Warning "Poistettiin käyttäjä $Identity"
}
```