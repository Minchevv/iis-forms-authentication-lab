# IIS Forms Authentication & URL Authorization Research Lab

**Status: Research case study – findings documented, further validation pending.**

A controlled, local investigation into IIS 10 and ASP.NET Forms Authentication, URL authorization, HTTP response behaviour and response-body integrity.

This project documents an investigation into how protected ASP.NET resources respond to anonymous and crafted HTTP requests, how potential disclosure can be verified using SHA-256 hashes, and how observed behaviour differed before and after a Windows update and restart.

The objective was to understand the behaviour, collect reproducible evidence and document the limitations of the investigation.

**This project does not claim to have independently reproduced CVE-2026-105519 or established that a particular Windows update caused the observed change.**

## Research objectives

- Understand how IIS Forms Authentication and ASP.NET URL authorization handle anonymous requests.
- Investigate HTTP response behaviour when requesting protected ASP.NET resources.
- Compare response status codes and response-body hashes.
- Document behavioural differences observed before and after a Windows update and restart.
- Identify experimental limitations and distinguish verified observations from assumptions.

## Key observations

The investigation produced the following results in a local test environment:

| Test | Requests | Observed result |
|---|---:|---|
| Anonymous baseline requests | Manual tests | HTTP 302 redirects |
| Crafted requests, before restart | 300 | 300 exact SHA-256 matches |
| Crafted requests, after restart | 300 | 300 HTTP 404 responses; 0 hash matches |

An additional manual request before the restart also produced a response matching the protected test file.

### Important qualifications

- An exact SHA-256 match was used as the criterion for identifying a response containing the synthetic protected test content.
- Windows Update records showed KB5143579 with an installation date of 17 December 2026. The exact installation time was not established.
- The handler configuration changed during the investigation, including its `resourceType` setting.
- The observed change cannot therefore be attributed exclusively to the Windows update.
- CVE attribution and patch effectiveness remain unverified.

See [Findings](docs/findings.md) for the full analysis.

## Lab environment

- Windows 11 Pro
- IIS 10.0
- ASP.NET Framework 4.0
- Forms Authentication
- ASP.NET URL authorization
- Python 3 for batch testing
- PowerShell for system and configuration evidence
- curl for HTTP request and response analysis

The investigation used two localhost-only IIS bindings:

- `localhost:80` – baseline authentication tests.
- `localhost:8080` – separate site used for crafted-request testing.

See [Environment](docs/environment.md).

## Methodology

The investigation involved:

1. Building a local ASP.NET application containing public and protected test resources.
2. Configuring Forms Authentication and anonymous-deny authorization rules.
3. Establishing baseline HTTP behaviour using anonymous and authenticated requests.
4. Reviewing and running a third-party test script against the local environment.
5. Recording HTTP status codes and response-body SHA-256 hashes.
6. Comparing results across two testing periods.
7. Collecting screenshots, Windows Update records and configuration evidence.

A response status code alone was not considered proof of disclosure. Response-body integrity was checked against the known synthetic test file.

See [Methodology](docs/methodology.md).

## Repository contents

| Location | Description |
|---|---|
| `docs/environment.md` | Operating system, IIS configuration and lab topology |
| `docs/methodology.md` | Testing approach and verification criteria |
| `docs/timeline.md` | Sequence of configuration changes and testing |
| `docs/findings.md` | Results, analysis and limitations |
| `docs/evidence-index.md` | Evidence inventory |
| `screenshots/` | Selected redacted screenshots |

## Responsible research

All testing was conducted on a machine under my control, using localhost-only IIS bindings and synthetic test content.

- No external or third-party systems were tested.
- No remote targets were accessed.
- No real user information or credentials were accessed.
- No persistence or code execution was attempted.
- Raw request captures, authentication tokens, private logs and test scripts are not included.

The third-party test script is not included in this repository. Its original authorship and licence require confirmation before any redistribution.

## My contribution

My work focused on:

- Designing and configuring the local IIS research environment.
- Implementing Forms Authentication and URL authorization test scenarios.
- Reviewing the test procedure and its outputs.
- Running repeated HTTP tests.
- Collecting and cross-checking response hashes.
- Investigating Windows Update and IIS configuration evidence.
- Analysing the results and documenting the limitations.

## References

Microsoft Security Response Center – IIS security update guidance:

https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519

Additional Microsoft documentation and update references will be added after verification.

## Licence

No licence has been assigned yet. The repository is published as research documentation, not as a redistribution of third-party exploit code.