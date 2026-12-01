# Code of Conduct for participating in the Program E-Login

## Introduction

The application, called `E-Login` (hereafter referred to as "the system"), is the cantonal login solution of the canton of St.Gallen and is used for secure user authentication. E-Login acts as a broker between AGOV and the users of the domain-specific systems. In addition, users can view their profile information and manage deputies (for companies or individuals).

The canton of St.Gallen conducts a Bug Bounty Program for `E-Login` - all actions related to this Bug Bounty Program are hereinafter referred to as "the Program".

The goal of the program is to find and fix security issues and to improve the security-related quality of the system. The canton of St.Gallen firmly believes that openness and public scrutiny will lead to a trustworthy system of high quality.

This Code of Conduct and the [Bug Bounty Policy](./SECURITY.md#bug-bounty-policy) together establish the rules for the Program. 

We will issue updated versions of this Code of Conduct from time to time as necessary.

## Basic Rules

Scope of the Program is the disclosed material and the dedicated system for the Bug Bounty Program (as defined in chapter "Scope"). Any other information, services and systems are out of scope.

The canton of St.Gallen retains all intellectual property and related rights of all disclosed assets within the Program, including copyright. You are not allowed to use any part of the Program, or any information gained from the Program or from parts of the Program for commercial purposes or for any use in another system or for any productive use.

Everyone accessing all or parts of the Program or participating in the Bug Bounty Program agrees to be bound by the provisions of this Code of Conduct and the [Bug Bounty Policy](./SECURITY.md#bug-bounty-policy).

The canton of St.Gallen runs the Bug Bounty Program with support from SignalFisher AG. The decisions in the Bug Bounty Program are made by the canton of St.Gallen solely.

## What you can expect from us

- We carefully review all incoming reports about vulnerabilities and are interested in a constructive dialog on an equal footing.
- We recognize reports from experts as an important contribution to the improvement of the security of `E-Login`.
- We pay fair rewards in the Bug Bounty Program.
- We respect the academic freedom of researchers.

## What we expect from you

- Participants respect the privacy and property of others and avoid destroying data or disrupting systems.
- Participants report their findings to the canton of St.Gallen through the offered channel.
- Participants read the Code of Conduct and adhere to it, including responsible disclosure.

## Participation Rules

No registration is required for accessing the system, once disclosed publicly. However, you need to register if you want to participate in the Bug Bounty Program to be eligible to get rewards for valid vulnerabilities.

You may register for the Bug Bounty Program on the [SignalFisher Platform](https://signalfisher.com/programs/st-gallen-program).

## Scope

In scope for the Bug Bounty Program is a dedicated non-productive instance of `E-Login`. 

*Special remark: An `AGOV mock` is used to simulate the identity provider, allowing researchers to create users with different verification levels (level 100 to 500). Since this is not a production component, it is excluded from any security assessments.*

For more information about the details of the scope and on how to access the system, please refer to the [Bug Bounty Policy](./SECURITY.md#bug-bounty-policy).

## Submission Guidelines

Findings need to be reported exclusively through the [SignalFisher Platform](https://signalfisher.com/programs/st-gallen-program).

Please ensure to report only findings having an impact on security of `E-Login`. Your report must include a clear proof of concept (PoC) with a demonstrable exploit that validates the described scenario and its security impact. Findings which have no impact on security or which are purely theoretical are not eligible.

Your submission must contain the following details:
- Attack scenario including impact on the product E-Login in form of a step-by-step procedure to reproduce the issue (if necessary, with the help of image or video material)
- External references:
  - Academic references on the matter
  - Technical studies on the matter
  - Conference papers
  - Any other information that might help us understand the vulnerability (e.g. integration / hardening guidelines from used components like Keycloak)

**Important:** The use of automated tools in security research, including AI/LLM-assisted tools, is endorsed, provided that all activities comply with the Program Rules. All reported vulnerabilities, regardless of the tools or methods used to identify them, must be independently verified in the designated test environment and supported by reproducible technical evidence. Mass submissions of unverified or substantially similar findings are not acceptable and do not align with our expectations of responsible security research.

### Rewards

For legal reasons, rewards can only be obtained through the Bug Bounty Platform. Rewards are distributed at the discretion of the canton of St.Gallen. Reporting a finding does not mean you have a right to receive bug bounty bonuses.

The Bug Bounty reward grid for this program can be found in the [Bug Bounty Policy](./SECURITY.md#reward-grid).

## Responsible Vulnerability Disclosure

The canton of St.Gallen will communicate transparently about results and findings as soon as the public phase starts. 

Everyone who reports a relevant finding will be credited for it in accordance with the terms of the [Bug Bounty Policy](./SECURITY.md#bug-bounty-policy). If you wish, you may remain anonymous. You may also use an alias.

You are free to publish your findings only after allowing the canton of St.Gallen a maximum of 90 days (starting from the day of your submission) to analyze your submission and the opportunity to fix the vulnerability. As soon as we have deeply analysed your report, we will give you an information for publication. A coordination with the canton of St.Gallen regarding the disclosure after the set period would be appreciated, but is not specifically required.

## Consequences of non-complying with the Code of Conduct

The canton of St.Gallen values a constructive and fair collaboration with the participants. When acting in accordance with this Code of Conduct, the [Bug Bounty Policy](./SECURITY.md#bug-bounty-policy) and in compliance with the applicable laws, the canton of St.Gallen waives claims against the participants.

Any non-compliance with this Code of Conduct, the [Bug Bounty Policy](./SECURITY.md#bug-bounty-policy), or the applicable laws may result in enforcement actions proportionate to the severity and circumstances of the violation. Such actions may include, but are not limited to, warnings, rejection of submissions, temporary suspension, or permanent exclusion from the Bug Bounty Program. For severe breaches, the canton of St.Gallen reserves all rights provided by applicable laws.

## Applicable Law and Jurisdiction

The Code of Conduct is governed by and constituted in accordance with the laws of Switzerland, with the exclusion of the United Nations Convention on Contracts for the International Sale of Goods and the Conflict of Laws. Exclusive Place of Jurisdiction shall be St.Gallen, Switzerland, whereby mandatory statutory provisions to the contrary regarding the place of jurisdiction are reserved.
