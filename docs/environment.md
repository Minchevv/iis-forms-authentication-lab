# Environment

## Operating system

| Item | Value | Evidence |
|---|---|---|
| Edition | Windows 11 Pro | Windows About screenshot |
| Display version | 26H2 | Windows About / registry |
| OS build | 26300.10251 | Windows About screenshot |
| Earlier build reading | 26300.10248 | Registry UBR captured during the session |
| Registry ProductName | Windows 10 Pro | Registry value; inconsistent with Windows About |

**Note:** The registry `ProductName` value did not match the Windows About dialog. The Windows About dialog is used as the reported OS identification in this document. Further verification using `winver` and `systeminfo` is pending.

## Web server and framework

| Component | Configuration |
|---|---|
| Web server | Microsoft IIS 10.0 |
| Framework | ASP.NET 4.0.30319 |
| Authentication | Forms Authentication |
| Cookie handling | UseCookies |
| Login URL | login.aspx |
| Session timeout | 20 minutes |
| Sliding expiration | Enabled |
| Authorization | Anonymous users denied on protected resources |
| Application pool | Dedicated lab application pool |
| Pipeline mode | Integrated |
| CLR version | v4.0 |

### Handler configuration

A custom handler mapping was configured for `*.js`, using:

`System.Web.StaticFileHandler`

The handler's `resourceType` setting changed during testing:

- `File` – used during earlier crafted-request tests.
- `Unspecified` – used during later batch testing.

This configuration difference is an important experimental variable and is considered when interpreting the results.

## Lab topology

| Site | Binding | Purpose |
|---|---|---|
| Default Web Site /iis-lab | localhost:80 | Baseline authentication tests |
| Separate IIS site | localhost:8080 | Crafted-request tests |

Both sites used the same physical lab directory and were configured for localhost access only.

## Lab content

| Resource | Purpose |
|---|---|
| public.html | Public test page |
| private.html | Resource protected by anonymous-deny authorization |
| login.aspx | Forms Authentication login page |
| diagnostic.aspx | Reports ASP.NET request properties |
| secret/h.ashx | Protected HTTP handler |
| secret/proof.aspx | Synthetic protected test resource |

The protected test resource contained a fixed synthetic string. Its expected SHA-256 hash was recorded separately and used to verify response-body matches.

## Tooling

| Tool | Purpose |
|---|---|
| IIS Manager | IIS configuration |
| AppCmd | IIS configuration inspection |
| PowerShell | Registry, update and file-hash evidence |
| curl 8.23.0 | HTTP request and response inspection |
| Python 3 | Batch test execution |
| Firefox | Browser-based validation |

## Outstanding verification

- Exact installation time of KB5143579.
- Independent confirmation of Windows build information.
- `winver` and `systeminfo` output.
- Original third-party script version, commit and licence.
- Verification of the applicable Microsoft security advisory.