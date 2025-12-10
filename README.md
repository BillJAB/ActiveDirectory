# README -- Automatisation Active Directory

## 1. Objectif

Ce document explique le processus d'installation et de configuration
d'un domaine Active Directory, ainsi que la création automatique des
groupes et utilisateurs à partir d'un fichier CSV.

## 2. Pré-requis

-   Windows Server 20xx fraîchement installé\
-   Rôle **AD DS** installé\
-   Serveur promu en contrôleur de domaine\
-   Domaine utilisé : **laplateforme.io**
-   Deux fichiers nécessaires :
    -   `C:\utilisateurs.csv`
    -   `C:\activeDirectory.ps1`

## 3. Fichier CSV attendu

Le fichier `utilisateurs.csv` contient les informations utilisateurs et
leurs groupes associés :

    nom,prenom,groupe1,groupe2,groupe3,groupe4,groupe5,groupe6
    ALEXANDRE,MARCELLINE,Animation,,,,,
    ARAGON,ISABELLE,Animation,,,,,
    AVARO,MARINA,As,Medical,,,,
    BERNARD,ISABELLE,As,Medical,,,,
    BOUFFIER,STEPHANE,ASH,Hebergement,,,,
    BOUZIANE,FATIHA,cadre de sante,Cadres,Medical,,,
    CARLIER,CHANTAL,Comptable,Administratif,,,,
    THILLOT,MARC,Directeur,Cadres,Hebergement,Technique,Administratif,Animation
    GALLIEN,CAROLE,Maitresse de Maison,Cadres,Hebergement,,,
    GRIVEAUX,PATRICIA,Medecin,Cadres,Medical,,,
    LARGUIER,SILVANIA,Psychologue,Cadres,Medical,,,
    MALAURE,OPHYLANADRA,ASH,Hebergement,,,,
    PRATABUY,MYRIAM,Secretaire,Administratif,,,,
    SAHTIT,OIFAA,IDE,Medical,,,,
    SALVADOR,GLADYS,IDE,Medical,,,,
    SCHNEIDER,EMILE,Technique,Cadres,,,,
    VIGNOLO,VERONIQUE,Animation,Cadres,Hebergement,Administratif,,

## 4. Script PowerShell : activeDirectory.ps1

    Import-Module ActiveDirectory

    $csv = Import-Csv "C:\utilisateurs.csv"
    $mdp = ConvertTo-SecureString "Azerty_2025!" -AsPlainText -Force

    $TousGroupes = $csv | ForEach-Object {
        $_.groupe1, $_.groupe2, $_.groupe3, $_.groupe4, $_.groupe5, $_.groupe6
    } | Where-Object { $_ -ne "" } | Sort-Object -Unique

    foreach ($g in $TousGroupes) {
        if (-not (Get-ADGroup -Filter "Name -eq '$g'" -ErrorAction SilentlyContinue)) {
            New-ADGroup -Name $g -GroupScope Global -Path "CN=Users,DC=laplateforme,DC=io"
        }
    }

    foreach ($u in $csv) {
        $sam = "$($u.prenom.Substring(0,1).ToLower())$($u.nom.ToLower())"

        if (-not (Get-ADUser -Filter "SamAccountName -eq '$sam'" -ErrorAction SilentlyContinue)) {
            New-ADUser `
                -Name "$($u.prenom) $($u.nom)" `
                -GivenName $u.prenom `
                -Surname $u.nom `
                -SamAccountName $sam `
                -AccountPassword $mdp `
                -Enabled $true `
                -ChangePasswordAtLogon $true `
                -Path "CN=Users,DC=laplateforme,DC=io"
        }

        $Groupes = @(
            $u.groupe1, $u.groupe2, $u.groupe3,
            $u.groupe4, $u.groupe5, $u.groupe6
        ) | Where-Object { $_ -ne "" }

        foreach ($g in $Groupes) {
            Add-ADGroupMember -Identity $g -Members $sam -ErrorAction SilentlyContinue
        }
    }

## 5. Exécution du script

    Set-ExecutionPolicy Unrestricted -Force
    C:\activeDirectory.ps1
