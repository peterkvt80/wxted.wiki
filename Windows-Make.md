# Compiling in Windows using a make file

This is what I did to get it running. The makefile is [will be!] included in the repo. No idea if this will work yet....

* Install [Chocolately ](https://chocolatey.org/install#individual) for individual use. Follow the installation documentation which will...
* Run PowerShell as administrator
* Run `Get-ExecutionPolicy`. If it says restricted then type
* `Set-ExecutionPolicy Bypass -Scope Process`
* `Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))`
* Type `choco` to check that it worked.
* Type `choco install make`

Now it gets a bit tricky