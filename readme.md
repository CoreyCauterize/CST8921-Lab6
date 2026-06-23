# CST8921 Lab 6

This repository contains the code-first version of the Azure static site lab.

## Prerequisites

- Python virtual environment activated in the repo root
- Azure CLI signed in with `az login`
- Azure Functions Core Tools v4 installed
- Environment variables loaded in PowerShell:

```powershell
$env:AZURE_SUBSCRIPTION_ID = "<subscription-key>"
$env:STORAGE_ACCOUNT_NAME = "cst8921lab6cm6494"
$env:AZURE_RG = "cst8921-lab6-rg"
$env:AZURE_LOCATION = "canadacentral"
```

## Run Order

1. Provision Azure resources.

```powershell
python provision.py
```

2. Enable static website hosting.

```powershell
python enable_static_website.py
```

3. Deploy the static site to the storage account.

```powershell
python deploy.py
```

4. Create and run the Azure Functions app locally.

```powershell
cd api
func start
```

5. Deploy the function app to Azure.

```powershell
func azure functionapp publish lab6app --python
```

6. Update `site/config.js` to use the deployed Function App URL, then redeploy the site.

```powershell
cd ..
.\.venv\Scripts\python.exe deploy.py
```

7. Create the Azure Front Door profile and route using the storage web endpoint as the origin.(skipped) no access to it

8. Verify the site in the browser, capture screenshots, then run cleanup when finished.

```powershell
python cleanup.py
```

## Notes

- The storage account web endpoint is `https://cst8921lab6cm6494.z9.web.core.windows.net/`.
- The Function App name currently used in this workspace is `lab6app`.
- If the visit counter shows `API unavailable`, confirm that `site/config.js` points to the deployed function URL.

