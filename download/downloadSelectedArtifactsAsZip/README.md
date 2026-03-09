# Artifactory downloadSelectedArtifactsAsZip User Plugin

Bundle artifacts scattered across repos/versions into a single ZIP. Clients POST a JSON body with a `files` array; the plugin resolves every pattern, streams the archive back (or returns JSON errors), and records misses in headers. The API is intentionally designed to integrate smoothly with **IBM DevOps Deploy (UrbanCode Deploy)** so automated deployment processes can fetch curated bundles as a single step.

## Features

1. **Cross-repo bundling** – Mix and match repository keys, folders, and versions in one request.
2. **Path normalization** – ZIP entries start at `MVS/` or `HFS/`, mirroring mainframe datasets while hiding repo/version prefixes.
3. **Partial success reporting** – `206 Partial Content` + `X-Bundle-Missing` header lists unresolved patterns.
4. **Dual delivery mode** – Streams through the servlet response when available, otherwise falls back to in-memory ZIP via the plugin bindings.

## Installation

1. Copy the plugin folder into Artifactory:
   - Artifactory 7.x: `$JFROG_HOME/artifactory/var/etc/artifactory/plugins/downloadSelectedArtifactsAsZip/`
   - Artifactory 6.x: `$ARTIFACTORY_HOME/etc/plugins/downloadSelectedArtifactsAsZip/`
2. Reload without restarting:
   ```bash
   curl -u admin:password -X POST "https://<host>/artifactory/api/plugins/reload"
   ```
3. Verify the info endpoint:
   ```bash
   curl -u admin:password "https://<host>/artifactory/api/plugins/execute/downloadSelectedArtifactsAsZipInfo"
   ```

## Usage

- **POST** `/artifactory/api/plugins/execute/downloadSelectedArtifactsAsZip`
- **Body**
  ```json
  {
    "files": [
      { "pattern": "zos-repo/lv1-release-1/MVS/JCL/JMON" },
      { "pattern": "zos-repo/lv1-release-1/HFS/USS/bharat.text" }
    ]
  }
  ```
- **Response codes**
  | Scenario | Status | Body |
  | --- | --- | --- |
  | All artifacts found | `200 OK` | ZIP binary |
  | Some missing | `206 Partial Content` | ZIP binary (`X-Bundle-Missing` header) |
  | None found | `404 Not Found` | JSON `{ error, missing }` |
  | Malformed body | `400 Bad Request` | JSON `{ error }` |

### Example curl
```bash
curl -u admin:password \
     -X POST \
     -H "Content-Type: application/json" \
     -d '{
           "files": [
             { "pattern": "zos-repo/lv1-release-1/MVS/JCL/JMON" },
             { "pattern": "zos-repo/lv1-release-1/HFS/USS/bharat.text" }
           ]
         }' \
     --output bundle.zip \
     "https://<host>/artifactory/api/plugins/execute/downloadSelectedArtifactsAsZip"
```

### Example PowerShell
```powershell
Invoke-BundleDownload.ps1 `
    -BaseUrl  "https://<host>/artifactory" `
    -Username "admin" `
    -Password "password" `
    -Patterns "zos-repo/lv1-release-1/MVS/JCL/JMON","zos-repo/lv1-release-1/HFS/USS/bharat.text" `
    -OutputFile "bundle.zip"
```

## Tests

An always-fail Spock test placeholder is provided in `test/DownloadSelectedArtifactsAsZipTest.groovy`. Replace it with real coverage when possible.
