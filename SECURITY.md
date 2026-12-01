# Security

The projects published in Github based on `E-Login` are made available as part of a public Bug Bounty program.

## Code of Conduct

This project uses the [Code of Conduct](./CODE_OF_CONDUCT.md) to define expected conduct in our community.

Instances of abusive, harassing, or otherwise unacceptable behavior may be reported by contacting a project maintainer at bugbounty@sg.ch.

## Bug Bounty Policy

### Overview

The Bug Bounty Program is part of the Program as defined in the [Code of Conduct](./CODE_OF_CONDUCT.md) available on GitHub.
This Bug Bounty Policy (also called Security Policy) complements the [Code of Conduct](./CODE_OF_CONDUCT.md) with Bug Bounty specific rules and regulations.

The System subject to the Program including this Bug Bounty Program has the  product name `E-Login`. The components:

- E-Login
    - https://bbt-auth.sg.ch/
- `AGOV mock` **(out-of-scope)**
    - https://bbt-auth.sg.ch/agov-mock/*
    - An `AGOV mock` is used to simulate the identity provider, allowing researchers to create users with different verification levels (level 100 to 500). The mock uses a landing page to choose between using AGOV mock or AGOV. Since the AGOV mock and the associated landing page are not productive components and are used exclusively for testing purposes, they are excluded from any security assessments.

We will from time to time as considered necessary issue an updated version of this Bug Bounty Policy.

### Program Rules

The rules and regulations established in the [Code of Conduct](./CODE_OF_CONDUCT.md) and this Bug Bounty Policy are binding for this Bug Bounty Program.

#### Legal Safe Harbor

The canton of St.Gallen values a constructive and fair collaboration with the participants of the Program. The canton of St.Gallen will not take legal actions against participants in this Bug Bounty Program, as long as participants act in good faith and in accordance with this Bug Bounty Policy, the provisions of the [Code of Conduct](./CODE_OF_CONDUCT.md) and the applicable laws. Under these conditions:

- We interpret activities by participants within this Program as authorized access under the Swiss Penal Code. This includes Swiss Penal Code paragraphs 143, 143bis and 144bis.
- We will not file a complaint against participants within this Program for trying to circumvent the security measures deployed in order to protect the services in-scope for this Program.
- If legal action is initiated by a third party against a participant within this Program, we will take reasonable measures supporting the participant to defend the claim of the third party.

Any non-compliance with with the [Code of Conduct](./CODE_OF_CONDUCT.md), this Bug Bounty Policy, and the applicable laws may result in exclusion from the Program and legal prosecution. For minor breaches, a warning may be issued. For severe breaches, the canton of St.Gallen reserves all rights provided by applicable laws.

#### Basic Principles

All activities leading to the discovery of a vulnerability:

- are within the scope permitted by law (see section Legal Safe Harbor);
- are within the Program;
- may result in a bounty to be paid to you. The amount of compensation is based on the criticality of the vulnerability and the quality of the documentation submitted to the canton of St.Gallen;
- shall not destroy, interrupt or lower the services and products used by the canton of St.Gallen and its suppliers;
- shall respect the intellectual property rights and other rights of the canton of St.Gallen, its suppliers and third-parties;
- shall not result in third-party data to be spied on or disclosed.

#### Eligibility Bug Bounty Program

- This is a public Program – everyone can participate.
- We reserve the right to terminate the Program at any moment and not accept nor award any new vulnerability reports. This termination will be announced by the canton of St.Gallen suitable means.
- You must avoid tests that could cause degradation or interruption of our service (refrain from using automated tools and limit yourself about requests per second).
- You must not leak, manipulate, or destroy any user data.
- You must not be a former or current employee of the canton of St.Gallen (ownership of the application), the provider of the application, the operator of the application, SignalFisher, one of its contractors or project participants within the last six months.
-  Strictly follow a “report first” approach (in contrast to “exploit first”). All activities that are not absolutely necessary to identify vulnerability should be omitted and permission asked to further exploit.
- Any vulnerability must be reported exclusively through the channel specified in the [Submission Guidelines (CoC)](./CODE_OF_CONDUCT.md#submission-guidelines).

#### Responsible Vulnerability Disclosure

Vulnerability disclosure is possible from the start of the public phase of the Program, respecting the “Responsible Vulnerability Disclosure” section in the [Code of Conduct](./CODE_OF_CONDUCT.md). The canton of St.Gallen will communicate transparently about results and will credit researchers publicly, if agreed.

#### Reporting Requirements

Please ensure to report only findings with a real impact on security of the product `E-Login` and report clear proof of concepts that demonstrate the scenario.

Please make sure to complete your report in accordance with the guidelines set forth in the [Submission Guidelines (CoC)](./CODE_OF_CONDUCT.md#submission-guidelines).

### Scope

|System|URL|Description|
|---|---|---|
|E-Login |https://bbt-auth.sg.ch/|UI|

### Out-of-Scope

Any other (sub-)domain or IP address that's not https://bbt-auth.sg.ch/ (exception AGOV mock; see below). Connected business applications and peripheral systems (e.g. AGOV, ENTRA ID, BUR Web) are out of scope. 

The AGOV mock (for creating and simulating test users) and the associated landing page (for choosing between using AGOV mock or AGOV) are not productive components of the system and are **out of scope (https://bbt-auth.sg.ch/agov-mock/*)**.

As for Keycloak (part of the identity component), only the adapted configuration for `E-Login` as well as the specific extensions are in-scope (Keycloak itself is out of scope). 



### Account Access

No user accounts are required for the pentest. However, productive AGOV accounts can be used for a more substantial result (registration at [agov.admin.ch](https://www.agov.admin.ch/en)).



### Qualifying Vulnerabilities

Everything with a real impact on security of `E-Login` – e.g.:

- Remote code execution (RCE)
- Local files access and manipulation (LFI, RFI, XXE, SSRF, XSPA)
- Code injections (HTML, JS, SQL, PHP, ...)
- Cross-Site Scripting (XSS)
- Cross-Site Requests Forgery (CSRF) with real security impact
- Session Management
- Identification and authentication failures
- Insecure direct object references (IDOR)
- CORS with demonstrated security impact
- Broken access control: Horizontal and vertical privilege escalation
- Open redirects
- Verifiable technical evidence demonstrating that the vulnerability can be successfully exploited in the designated test environment. Evidence must include relevant requests and responses, used payloads, screenshots, logs, or executed exploit scripts with their observed results.

### Non-Qualifying Vulnerabilities

- All attacks which can be considered denial of service, resource starvation or brute force attacks
- Social engineering attacks
- Physical attacks on people, buildings and devices
- Issues that require physical access to a victim’s computer/device
- For system or infrastructure: Missing best practices or other guidelines which do not indicate a security issue.
- Testing for weak credentials of prepared test users in the System
- Known issues listed on [Exclusions](./Exclusions.pdf)
- "Self" XSS
- Missing cookie flags on non-sensitive cookies
- SameSite cookie properties without demonstrated impact
- Missing "HTTP Host Header" XSS
- Clickjacking/UI redressing without a demonstrated security impact (i.e. state changing actions)
- Stack traces or path disclosure unless they leak sensitive information
- Server and software version disclosure
- Presence of autocomplete attribute on web forms
- Lack of HTTP Strict Transport Security Header
- Missing security-related HTTP headers which do not lead directly to a vulnerability
- SSL/TLS best practices
- Mixed content warnings
- Logout and other instances of low-severity Cross-Site Request Forgery
- Vulnerabilities related to E-Mail Server Configuration
- Vulnerabilities affecting outdated browsers or platforms
- Reports from automated web vulnerability scanners that have not been validated by hand
- Recently disclosed 0-day vulnerabilities in third-party components not maintained or controlled by the solution owner, including those for which a patch has only recently become available
- Any hypothetical flaw or best practices without exploitable POC
- Bypassing rate-limits or the non-existence of rate-limits
- Username / email enumeration

### Reward Grid

The Bug Bounty Grid defines in which framework and methodology bounties can be defined. It is based on the CVSS Scoring Model. Rewards are distributed at the discretion of the canton of St.Gallen. For the Public Bug Bounty, the following static grid is used.

#### Bounties

|Scope|Low|Medium|High|Critical|
|---|---|---|---|---|
|E-Login|CHF 250|CHF 750|CHF 2'000|CHF 6'000|

#### Eligibility Bounties

- You must be the first reporter of a vulnerability to be eligible for a bounty
- The vulnerability must be a qualifying vulnerability to be eligible for a bounty
- In case of exploits on different endpoints, parameters or components caused by the same underlying weakness, we reserve the right to honor only the first report and reject the subsequent ones as 'Duplicate' or 'Informative' depending on the case.
- Claims related to the reporting of a vulnerability before, after or without actually reporting a vulnerability are not considered by the canton of St.Gallen.
