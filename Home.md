Lanzando un pipeline me da este error:

2025-02-27T14:34:49.8203936Z ##[section]Starting: Build
2025-02-27T14:34:49.8211389Z ==============================================================================
2025-02-27T14:34:49.8211574Z Task         : PowerShell
2025-02-27T14:34:49.8211662Z Description  : Run a PowerShell script on Linux, macOS, or Windows
2025-02-27T14:34:49.8211799Z Version      : 2.247.1
2025-02-27T14:34:49.8211886Z Author       : Microsoft Corporation
2025-02-27T14:34:49.8212005Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/powershell
2025-02-27T14:34:49.8212163Z ==============================================================================
2025-02-27T14:34:52.3291072Z Generating script.
2025-02-27T14:34:52.3918951Z ========================== Starting Command Output ===========================
2025-02-27T14:34:52.4011325Z ##[command]"C:\Program Files\PowerShell\7\pwsh.exe" -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Unrestricted -Command ". 'E:\agent\_work\_temp\42b4120f-2953-4657-83e6-45be3db8c644.ps1'"
2025-02-27T14:34:53.0487218Z --------------------------------------------------
2025-02-27T14:34:53.0491546Z setup
2025-02-27T14:34:53.0494978Z --------------------------------------------------
2025-02-27T14:34:53.2623150Z --------------------------------------------------
2025-02-27T14:34:53.2626496Z build: OmegaAzureFunctions
2025-02-27T14:34:53.2630272Z --------------------------------------------------
2025-02-27T14:34:53.2677696Z ##[command]dotnet restore E:\agent\_work\164\s\OmegaAzureFunctions\OmegaAzureFunctions.sln -v minimal --interactive /p:BuildNumber=20250227.4-tnc
2025-02-27T14:34:57.6175229Z   Determining projects to restore...
2025-02-27T14:35:09.9729624Z   Restored E:\agent\_work\164\s\OmegaAzureFunctions\src\OmegaAzureFunctions\OmegaAzureFunctions.csproj (in 8.52 sec).
2025-02-27T14:35:10.5525195Z   Restored E:\agent\_work\164\s\OmegaAzureFunctions\tests\OmegaAzureFunctionsTests\OmegaAzureFunctionsTests.csproj (in 8.52 sec).
2025-02-27T14:35:10.5558547Z ##[command]dotnet build E:\agent\_work\164\s\OmegaAzureFunctions\OmegaAzureFunctions.sln --no-incremental --no-restore -c release -v minimal /p:IsPreviewBuild=False /p:BuildNumber=20250227.4-tnc
2025-02-27T14:35:24.2617430Z   Determining projects to restore...
2025-02-27T14:35:24.7210175Z E:\agent\_work\_tool\dotnet\sdk\8.0.406\Microsoft.Common.CurrentVersion.targets(5321,5): error MSB3030: Could not copy the file "E:\agent\_work\164\s\OmegaAzureFunctions\src\OmegaAzureFunctions\obj\Release\net8.0\extensions.json" because it was not found. [E:\agent\_work\164\s\OmegaAzureFunctions\src\OmegaAzureFunctions\OmegaAzureFunctions.csproj]
2025-02-27T14:35:28.5446702Z   Restored E:\agent\_work\164\s\OmegaAzureFunctions\src\OmegaAzureFunctions\obj\Release\net8.0\WorkerExtensions\WorkerExtensions.csproj (in 3.5 sec).
2025-02-27T14:35:30.0345048Z   WorkerExtensions -> E:\agent\_work\164\s\OmegaAzureFunctions\src\OmegaAzureFunctions\obj\Release\net8.0\WorkerExtensions\buildout\Microsoft.Azure.Functions.Worker.Extensions.dll
2025-02-27T14:35:39.7161127Z 
2025-02-27T14:35:39.7173678Z Build FAILED.
2025-02-27T14:35:39.7174205Z 
2025-02-27T14:35:39.7175075Z E:\agent\_work\_tool\dotnet\sdk\8.0.406\Microsoft.Common.CurrentVersion.targets(5321,5): error MSB3030: Could not copy the file "E:\agent\_work\164\s\OmegaAzureFunctions\src\OmegaAzureFunctions\obj\Release\net8.0\extensions.json" because it was not found. [E:\agent\_work\164\s\OmegaAzureFunctions\src\OmegaAzureFunctions\OmegaAzureFunctions.csproj]
2025-02-27T14:35:39.7176545Z     0 Warning(s)
2025-02-27T14:35:39.7177026Z     1 Error(s)
2025-02-27T14:35:39.7187533Z 
2025-02-27T14:35:39.7188268Z Time Elapsed 00:00:32.38
2025-02-27T14:35:39.8716275Z ##[error]PowerShell exited with code '1'.
2025-02-27T14:35:39.8814069Z ##[section]Finishing: Build