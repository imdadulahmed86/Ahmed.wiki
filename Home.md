$vmNameparameter = "syspreptagtest1"
$vm = Get-AzVm -ResourceGroupName 'Test' -Name $vmNameparameter
 
 $scriptContent = @"
# ErrorAction
$ErrorActionPreference = 'Stop'

$script:sysprep_tag = 'C:\Windows\System32\Sysprep\Sysprep_succeeded.tag'
try {


  # Delete the tag file so we don't think it already succeeded.
  if (Test-Path $script:sysprep_tag) {
    Remove-Item $script:sysprep_tag
  }
Write-Output '>>> Waiting for GA Service (RdAgent) to start ...'
while ((Get-Service RdAgent).Status -ne 'Running') { Start-Sleep -s 5 }
Write-Output '>>> Waiting for GA Service (WindowsAzureTelemetryService) to start ...'
while ((Get-Service WindowsAzureTelemetryService) -and ((Get-Service WindowsAzureTelemetryService).Status -ne 'Running')) { Start-Sleep -s 5 }
Write-Output '>>> Waiting for GA Service (WindowsAzureGuestAgent) to start ...'
while ((Get-Service WindowsAzureGuestAgent).Status -ne 'Running') { Start-Sleep -s 5 }
Write-Output '>>> Sysprepping VM ...'
if( Test-Path $Env:SystemRoot\system32\Sysprep\unattend.xml ) {
  Remove-Item $Env:SystemRoot\system32\Sysprep\unattend.xml -Force
}
& $Env:SystemRoot\System32\Sysprep\Sysprep.exe /oobe /generalize /quit
Write-Output 'Waiting for sysprep to complete.'
 while (-not (Test-Path $script)) {
        Start-Sleep -Seconds 15
   }
while($true) {
  $imageState = (Get-ItemProperty HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Setup\State).ImageState
  Write-Output $imageState
  if ($imageState -eq 'IMAGE_STATE_GENERALIZE_RESEAL_TO_OOBE') { break }
  Start-Sleep -s 5
       
}

Write-Output '>>> Sysprep complete ...'
Write-Log 'Shutting down.'
  Invoke-Command shutdown /s /t 00 /d p:2:4 /f
}
catch {
  Write-LogError
  exit 1
}

"@
    
 $execScriptName = 'Invoke-TempScript.ps1'
 $execScriptPath = New-Item -Path $execScriptName -ItemType File -Force -Value $scriptContent | select -Expand FullName   
 $invokeParams = @{
     VM         = $vm
     CommandId  = 'RunPowerShellScript'
     ScriptPath = $execScriptPath
 }
$result = Invoke-AzVMRunCommand @invokeParams
