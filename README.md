# msiexec relative path test

Throwaway check for https://github.com/wazuh/wazuh-dashboard-plugins/issues/9938:
does `msiexec.exe /i .\<file>.msi` fail with 1619 while `msiexec.exe /i <file>.msi` works?
