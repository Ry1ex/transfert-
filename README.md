param(
    [Parameter(Mandatory)][string]$Sortie,
    [string]$Entree
)

if ($Entree) { $b64 = Get-Content $Entree -Raw }
else { $b64 = Get-Clipboard -Raw }

$b64 = $b64 -replace '\s', ''
[System.IO.File]::WriteAllBytes($Sortie, [Convert]::FromBase64String($b64))
Write-Host "Fichier créé : $Sortie"
