# Arrêter le service

Stop-Service -displayname "OCS Inventory Service"

$outfile = "C:\ProgramData\OCS Inventory NG\Agent\ocsinventory.ini"

Get-Content "C:\ProgramData\OCS Inventory NG\Agent\ocsinventory.ini"
Write-Host 'Please enter the ip address: $' -NoNewline
$ip = Read-Host
Write-Host 'Please enter the actual ip address: $' -NoNewline
$ipactuel = Read-Host

(gc $outfile) -replace $ipactuel, $ip| Set-Content "C:\ProgramData\OCS Inventory NG\Agent\ocsinventory.ini"

Get-Content "C:\ProgramData\OCS Inventory NG\Agent\ocsinventory.ini" | Select-String "Server"
echo "The address ip has changed"


Start-Service -displayname "OCS Inventory Service"

Get-Service -DisplayName "OCS Inventory Service"  


Echo "Service start :)"