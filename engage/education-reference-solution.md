# Education - Reference Solution

**For governments and implementing agencies:** how your country can establish trusted, portable education credentials, from proof of concept to national scale, using existing education systems and registries with Sunbird RC, a Digital Public Good (DPG[^1]), and other open-source components.

**Choose how to explore:**

<a href="education-reference-solution.md#watch-the-video" class="button primary" data-icon="play">Video overview</a> <a href="education-reference-solution.md#try-the-sandbox" class="button secondary" data-icon="flask">Try the demo · 15 min</a> <a href="education-reference-solution.md#why-challenge-and-vision" class="button secondary" data-icon="book-open">Read the full solution · 20 min</a>

## Watch the video

Follow the learner story:

* Schools and universities issue verifiable enrolment, academic and qualification credentials from trusted records.
* The learner receives and stores credentials from different institutions in a wallet of their choice.
* For admissions, transfers or employment, the learner shares the required credentials with consent.
* The receiving institution or employer verifies the credentials digitally and uses them to make its decision.

{% hint style="info" %}
**Video coming soon:** the learner journey.
{% endhint %}

## Why: challenge and vision

As students progress from schools to colleges, universities and employment, they need to carry trusted evidence of their education and achievements.

##### The challenge

<table data-view="cards"><thead><tr><th></th><th></th></tr></thead><tbody><tr><td><strong>Fragmented records</strong></td><td>Education records remain in separate institutional systems.</td></tr><tr><td><strong>Repeated documentation</strong></td><td>Students must obtain and submit records for every admission, transfer or job application.</td></tr><tr><td><strong>Manual verification</strong></td><td>Receiving institutions and employers often rely on paper documents and follow-up checks with issuers.</td></tr></tbody></table>

##### The vision

Students carry verifiable credentials (VCs[^2]) in a wallet[^3] of their choice, share the required evidence with consent, and enable institutions and employers to verify it independently.

| Party        | Role                                                       |
| ------------ | ---------------------------------------------------------- |
| **Issuer**   | Institution issues signed education credentials            |
| **Holder**   | Student stores and shares credentials from their wallet    |
| **Verifier** | Receiving institution or employer verifies the credentials |

{% hint style="success" %}
Faster admissions, smoother transfers and trusted evidence for employment, with less paperwork and greater learner control.
{% endhint %}

## How the solution works

##### The ecosystem

Education credentials operate across three ecosystem roles, on a common foundation of interoperability and trust. Countries can reuse their existing education infrastructure and choose the components that fit, without imposing a single system or wallet on every institution.

**The ecosystem at a glance**

<table data-view="cards"><thead><tr><th></th><th></th></tr></thead><tbody><tr><td><strong>1 · Issuer</strong></td><td><strong>Authoritative education records and credentials.</strong> Existing academic system or registry, credential profile and signed issuance.</td></tr><tr><td><strong>2 · Learner wallet</strong></td><td><strong>Store and control.</strong> A compatible wallet chosen by the learner; credentials are shared with consent.</td></tr><tr><td><strong>3 · Verifier</strong></td><td><strong>Request and validate evidence.</strong> Education institution, employer, benefits programme or other service provider.</td></tr></tbody></table>

##### The open foundation

The foundation spans all three roles: the same standards and trust framework connect independent institutions, wallets and verifiers.

**Built on:** Open standards · Interoperability · Learner consent · Privacy by design · PKI and trust · Decentralised verification

| Principle                      | What it means                                                                                                                                                        |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Open standards**             | W3C Verifiable Credentials with compatible credential profiles; OpenID4VCI[^4] for issuance and OpenID4VP[^5] for presentation.                                      |
| **Privacy and consent**        | Learners review each request and share only necessary evidence, with age-appropriate safeguards.                                                                     |
| **Decentralised verification** | Credentials travel with learners. Verifiers validate evidence independently, with status and trust checks as needed.                                                 |
| **Trust and security**         | Authorised issuers, secure keys (PKI[^6]), decentralised identifiers (DIDs[^7]), digital signatures, credential policies and status services establish authenticity. |
| **Choice**                     | Institutions retain autonomy, learners choose compatible wallets, and verifiers integrate credential verification into their own service workflows.                  |

{% hint style="info" %}
The issuer attests the record; the verifier validates the credential and applies its own service policy. Verification should not require reporting every transaction to the issuing institution.
{% endhint %}

### Role 1 · Issuer

A ministry, examination authority, school, university or training provider authorised to attest education records. Data source, credential profile and issuance are responsibilities of the issuer, not separate ecosystem roles.

* Use reliable, approved education records, including learner identity, institution, programme and enrolment or achievement.
* Choose credential types appropriate for the use case and the institution's authority.
* Map records to agreed schemas; sign credentials securely and maintain their validity and status.

##### A · Authoritative education source

| Option       | Source                          | Description                                                                                                                                     | Fit                                                           |
| ------------ | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **Option 1** | Existing education systems      | Integrate student information systems, EMIS[^8], examination boards or university academic records via APIs or controlled batch interfaces.     | Reuse current systems whenever they are authoritative         |
| **Option 2** | Sunbird RC registries           | Configure schema-driven registries of institutions, educators, learners, programmes, enrolments and achievements, with validation and approval. | Where trusted, structured records are needed                  |
| **Option 3** | Federated institutional sources | Institutions manage their own records while using common identifiers, schemas, trust and governance.                                            | Suitable for autonomous districts, universities and providers |

##### B · Credential type

| Stage          | Credential                     | Description                                                                                           | Format and fit                                            |
| -------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| **Start here** | Student enrolment              | Independent evidence of current student status, institution, programme and validity.                  | Minimal or selectively disclosable[^9] profile            |
| **Extend**     | Achievements and completion    | Course completion, skills, microcredentials, examination results and specific learning achievements.  | Issued from approved achievement records                  |
| **Extend**     | Qualifications and transcripts | Degrees, diplomas, academic transcripts, teacher qualifications and professional development records. | Profile and format agreed according to verification needs |

{% hint style="success" %}
**Using Sunbird RC:** connect existing data sources or define a registry. Configure credential schemas, issuer identity and signing, approved claims and credential status. Use supported OpenID4VCI[^4] profiles to issue into compatible wallets.
{% endhint %}

**Outcome:** the learner receives trusted educational evidence from an authorised issuer.

**Your decision:** which organisations own and attest each record? Which credential and use case should be prioritised, and how will updates and revocation be managed?

### Role 2 · Learner wallet

Learners store credentials securely, view verifier requests and control presentations. A government, education institution or ecosystem provider may offer wallet options; the learner should retain the choice of compatible wallets. The wallet should:

* Receive and store credentials from multiple trusted issuers.
* Show the requesting organisation, purpose and proposed disclosures before presentation.
* Support appropriate consent, access and recovery, including assisted access and safeguards for minors.

##### A · Wallet options

| Your situation                  | Approach                         | Description                                                                                 | Consider                                                       |
| ------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| **Existing VC wallet**          | Citizen wallet or super-app[^10] | Issue to the existing government wallet or another compatible application.                  | Reuse an established user base                                 |
| **Existing app without wallet** | Integrate a wallet SDK           | Add credential receipt, storage, consent and presentation to a government or education app. | Keep access to existing services; ensure portability           |
| **No wallet app**               | Start with open source           | Evaluate compatible wallets such as Inji or Paradym for the chosen credential profile.      | Validate interoperability, accessibility and lifecycle support |

##### B · The learner's choice

Offer any wallet that meets the agreed credential exchange profiles, security and applicable policies. Educational credentials should not be locked into a single institutional app or learning platform.

##### C · Consent at every request

The learner can agree to a request or decline it. A compatible selective-disclosure profile or a minimal credential can avoid unnecessary disclosure.

{% tabs %}
{% tab title="Selective disclosure" %}
_Full enrolment credential · selective disclosure_

**Consent request:** a transport operator (verifier) requests current student status.

| Will be shared                   | Stays private                                             |
| -------------------------------- | --------------------------------------------------------- |
| Current student, validity period | Name (where not needed), student ID, programme and grades |

* **Consent and share:** the verifier receives "Current student: yes" and "Valid until: 30 Jun 2027". Transcript and address are not shared. Only requested evidence is shared in this example.
* **Decline:** no credential claims are sent to the verifier.
{% endtab %}

{% tab title="Minimal credential" %}
_Minimal enrolment credential_

**Consent request:** a venue (verifier) requests evidence of student status.

| Will be shared                        | Stays private                                                                             |
| ------------------------------------- | ----------------------------------------------------------------------------------------- |
| Verified current student, valid until | The credential contains no transcript, programme grades or unrelated identity attributes. |

* **Consent and share:** the verifier receives "Verified current student", valid until 30 Jun 2027. No unrelated academic data is disclosed.
* **Decline:** nothing is shared.
{% endtab %}
{% endtabs %}

**Outcome:** portable credentials that learners can use beyond the issuing institution.

**Your decision:** which wallets will be offered? What interoperability and safeguarding requirements apply, and how should consent and recovery be handled?

### Role 3 · Verifier

The organisation that needs evidence before providing a service or accepting a learner's achievement: an education institution, employer, scholarship programme, bank, transport operator or other service provider.

* Request just the claims required for the service, not the entire learner record.
* Integrate a verifier API or SDK and supported OpenID4VP presentation profiles; validate proof, trust, validity and status, where required.

##### What every verifier does

1. **Request** the evidence required for the service.
2. **Validate** proof, issuer trust, holder binding[^11], audience[^12] and status, as applicable.
3. **Decide:** apply eligibility or recognition rules separately.
4. **Protect:** retain only the data necessary for that purpose.

##### In-house flows

| Flow                     | Steps                                                                                                            |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| **Web / cross-device**   | Verifier shows a QR → learner scans it with their wallet and approves the request → verifier displays the result |
| **Mobile / same-device** | Verifier app or website launches the wallet through a compatible presentation link                               |
| **In person**            | Verifier's device requests the relevant evidence → learner presents it after review                              |

**Outcome:** trusted evidence for educational and other services, without collecting unnecessary records.

**Your decision:** which service providers should accept credentials first, and how will they be onboarded to the trust framework and credential policies?

## Use cases: where it applies

Education credentials can support services within and beyond education. Start with one independent enrolment credential and add other profiles as needs and policies mature.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><td><strong>Student concessions</strong></td><td><em>Enrolment</em></td><td>Prove current student status for transport, cultural services and student discounts.</td><td><strong>Flow:</strong> Enrolment record → student wallet → QR or online presentation</td><td><strong>Verifier:</strong> transport operator, venue or retailer</td><td><strong>Shared:</strong> current student status and validity, institution if required</td><td><strong>Privacy:</strong> no transcript or unrelated identity data</td></tr><tr><td><strong>Scholarships and student services</strong></td><td><em>Enrolment</em></td><td>Support applications for education funding, student banking or other targeted benefits.</td><td><strong>Flow:</strong> Education authority → wallet → benefit eligibility check</td><td><strong>Verifier:</strong> grant agency, bank or government programme</td><td><strong>Shared:</strong> required enrolment and programme facts; other eligibility evidence separately</td><td><strong>Privacy:</strong> only evidence necessary for the benefits application</td></tr><tr><td><strong>Further education and admissions</strong></td><td><em>Qualification</em></td><td>Share prior academic qualifications or completion records with a receiving institution.</td><td><strong>Flow:</strong> Qualification issuer → learner wallet → admissions system</td><td><strong>Verifier:</strong> school, university or training institution</td><td><strong>Shared:</strong> requested qualification or achievement</td><td><strong>Privacy:</strong> other records remain in the learner wallet</td></tr><tr><td><strong>Skills and employment</strong></td><td><em>Achievement</em></td><td>Present verified course completions and competencies to employers.</td><td><strong>Flow:</strong> Training provider → wallet → employer verification</td><td><strong>Verifier:</strong> employer or recruitment service</td><td><strong>Shared:</strong> specific skills or certifications requested</td><td><strong>Privacy:</strong> no unrelated academic or personal data</td></tr><tr><td><strong>Student trajectory</strong></td><td><em>Learning journey</em></td><td>As learners move between schools or programmes, use portable evidence of achievements and enrolments.</td><td><strong>Flow:</strong> Multiple authorised issuers → learner wallet → receiving institution</td><td><strong>Verifier:</strong> receiving education institution</td><td><strong>Shared:</strong> relevant selected credentials, not the entire learner record</td><td><strong>Privacy:</strong> learner shares only records needed for the transfer</td></tr><tr><td><strong>Teacher credentials</strong></td><td><em>Educator</em></td><td>Verify training, licences or professional development credentials, where policy permits.</td><td><strong>Flow:</strong> Authorised provider → educator wallet → verification</td><td><strong>Verifier:</strong> school, recruitment or accreditation body</td><td><strong>Shared:</strong> relevant training or qualification</td><td><strong>Privacy:</strong> other professional and personal information is not requested</td></tr></tbody></table>

{% hint style="info" %}
**Complementary education data infrastructure:** operational data such as attendance, enrolment and performance can feed education data hubs and dashboards through Sunbird Obsrv. Credential issuance remains tied to approved authoritative records; aggregated dashboards are not an issuer of credentials. Examples include data hubs for professional and vocational education, and attendance-based reporting for student support programmes.
{% endhint %}

## Try the sandbox

##### Experience the education credential journey

Explore the workflow with the same three parties: authorised issuer, learner and wallet, and verifier. The walkthrough uses synthetic education data. It is illustrative, not a live standards-compliant issuance or verification environment: no external signing, issuance, wallet connection or verification occurs in it.

* **Who should join:** education authority, institution, architecture lead and service verifier.
* **Live implementation resources:** use the Sunbird RC sandbox for technical exploration.

<a href="education-reference-solution.md#follow-the-credential-journey" class="button primary" data-icon="play">Start walkthrough</a> <a href="https://sandbox-rc.sunbird.org/" class="button secondary" data-icon="flask">Open RC sandbox</a>

##### Follow the credential journey

Walk through the issuer, wallet and verifier roles. Choose a sample credential: each tab follows one synthetic record through issuance, receipt in a wallet, a presentation request, consent and the verifier's decision.

{% tabs %}
{% tab title="Student enrolment" %}
_Start here_

| Step                          | What happens                                                                                                     |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **1.1 · Choose record**       | Sofia Costa, Example University. Enrolment record EDU-2026-001: current student, BSc Computer Science. Approved. |
| **1.2 · Issue credential**    | Example University issues a `StudentEnrollmentCredential`. Current student: yes. Valid until: 30 Jun 2027.       |
| **2.1 · Receive in wallet**   | Sofia accepts the credential from the issuer and stores it in a wallet.                                          |
| **3.1 · Request proof**       | A city transport operator requests current student status and validity, for a student concession.                |
| **3.2 · Consent and verify**  | Shared: current student, valid until. Not shared: name if not required, student ID, course results and address.  |
| **3.3 · Verification result** | Accepted: eligible under this sample student-concession policy.                                                  |
{% endtab %}

{% tab title="Course completion" %}
_Illustrative extension_

| Step                          | What happens                                                                                                                  |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **1.1 · Choose record**       | Arjun Mehta, Example Skills Institute. Achievement record EDU-2026-002: completed, Foundations of Data Analytics. Approved.   |
| **1.2 · Issue credential**    | Example Skills Institute issues a `CourseCompletionCredential`. Course: Foundations of Data Analytics. Completion: completed. |
| **2.1 · Receive in wallet**   | Arjun accepts the credential from the issuer and stores it in a wallet.                                                       |
| **3.1 · Request proof**       | A prospective employer requests course and completion, for skills verification.                                               |
| **3.2 · Consent and verify**  | Shared: course, completion. Not shared: other courses, address and unrelated grades.                                          |
| **3.3 · Verification result** | Accepted: course completion verified for the sample employer.                                                                 |
{% endtab %}

{% tab title="Qualification" %}
_Illustrative extension_

| Step                          | What happens                                                                                                      |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **1.1 · Choose record**       | Amara Silva, Example University. Qualification record EDU-2026-003: awarded, Bachelor of Science. Approved.       |
| **1.2 · Issue credential**    | Example University issues a `QualificationCredential`. Qualification: Bachelor of Science. Award status: awarded. |
| **2.1 · Receive in wallet**   | Amara accepts the credential from the issuer and stores it in a wallet.                                           |
| **3.1 · Request proof**       | A receiving university requests qualification and award status, as admissions evidence.                           |
| **3.2 · Consent and verify**  | Shared: qualification, award status. Not shared: full academic transcript and other personal data.                |
| **3.3 · Verification result** | Accepted: qualification verified; admission eligibility is a separate decision.                                   |
{% endtab %}
{% endtabs %}

**Ways to present the credential**

| Method           | How it works                                                                                        |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| **QR**           | Cross-device request: the verifier displays a QR code and the learner opens their wallet.           |
| **Deep link**    | Same-device request: the verifier opens the learner's wallet using a compatible presentation link.  |
| **In-person QR** | An in-person verifier displays a presentation QR and the learner reviews the request in the wallet. |

In each case, the requesting verifier validates the presentation.

**What the verifier sees in each case**

| Case                 | Result                       | What it means                                                                            |
| -------------------- | ---------------------------- | ---------------------------------------------------------------------------------------- |
| **Valid, consented** | Accepted                     | Issuer trusted, proof and status valid; only the requested claims are shared.            |
| **Expired**          | Rejected: credential expired | The status check fails. Ask the issuer to renew or correct the record where appropriate. |
| **Revoked**          | Rejected: credential revoked | The status check fails. Ask the issuer to renew or correct the record where appropriate. |
| **Consent declined** | No presentation received     | The learner declined the request. No claims are shared, so nothing is checked.           |

{% hint style="info" %}
**In a real implementation,** Sunbird RC signs the credential with an authorised issuer key and issues it through a compatible protocol such as OpenID4VCI. Sharing only the requested claims requires a compatible selective-disclosure profile or a dedicated minimal credential. Test the live credentials, trust policy and protocol interoperability with a deployed sandbox.
{% endhint %}

##### How to use the sandbox

The three stages below correspond to the core roles in the ecosystem. For a real deployment, first ensure the relevant education registry, issuer, wallet and verifier are configured.

##### Stage 1 · Issuer: issue the education credential

{% stepper %}
{% step %}
##### Choose the education record

* **Ready for you:** an approved synthetic learner and enrolment record in the configured registry.
* **You do:** select the appropriate learner, institution and programme.
* **Look for:** the record is authoritative and approved for issuance.
{% endstep %}

{% step %}
##### Issue a credential

* **Ready for you:** an authorised issuer, education credential schema and signing configuration.
* **You do:** map the record and request or trigger credential issuance.
* **Look for:** a signed credential with applicable validity and status information.
{% endstep %}
{% endstepper %}

##### Stage 2 · Learner and wallet: receive and hold the credential

{% stepper %}
{% step %}
##### Accept into a compatible wallet

* **Ready for you:** a wallet supporting the configured credential profile and issuance protocol.
* **You do:** receive the credential through the configured issuance link or QR.
* **Look for:** the learner can view the credential, issuer and validity.
{% endstep %}
{% endstepper %}

##### Stage 3 · Verifier: request, present and validate

{% stepper %}
{% step %}
##### Request educational evidence

* **Ready for you:** a configured verifier for a student benefit, admissions or employment use case.
* **You do:** start a presentation request using the available QR or deep-link flow.
* **Look for:** the verifier, purpose and requested claims appear in the wallet.
{% endstep %}

{% step %}
##### Learner consents or declines

* **Ready for you:** a wallet consent screen showing requested information and disclosures.
* **You do:** accept the request or decline it.
* **Look for:** only agreed claims are presented, or nothing is shared.
{% endstep %}

{% step %}
##### Validate and decide

* **Ready for you:** a verifier configured to check proof, issuer trust, credential status and applicable policy.
* **You do:** inspect the verification result, including a status failure.
* **Look for:** the verifier validates the evidence and applies its eligibility policy.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
For a guided workshop with your team, contact the Centre for Open Societal Systems (COSS) at [info@coss.org.in](mailto:info@coss.org.in?subject=Sunbird%20RC%20Education%20Reference%20Solution%3A%20guided%20workshop).
{% endhint %}

## Reusable components

Adopt the open-source components needed for your ecosystem. The credential services can be used with existing authoritative education systems without replacing them; adopt registry services where appropriate. Adapt the reference implementation's common issuer, wallet and verification components to education-specific claims and policies.

| Component                             | What it enables                                                                       | Code                                                                                                                                                                                   | Documentation                                                                                                                                                                  |
| ------------------------------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Registries and education data**     | Schema-based records, data validation, APIs and institutional onboarding              | [Sunbird RC core](https://github.com/Sunbird-RC/sunbird-rc-core)                                                                                                                       | [Getting started](https://rc.sunbird.org/use/getting-started)                                                                                                                  |
| **Credential services**               | Schema definitions, issuer identities, digital signing and credential lifecycle       | [Core services](https://github.com/Sunbird-RC/sunbird-rc-core/tree/main/services)                                                                                                      | [Credentialling services setup](https://rc.sunbird.org/use/getting-started/installation/credentialling-services-setup-dev-docker-helm)                                         |
| **OpenID4VC services**                | Standards-based wallet issuance and presentation verification                         | [OpenID4VC service](https://github.com/Sunbird-RC/sunbird-rc-core/tree/main/services/oid4vc-service)                                                                                   | [OpenID4VCI connector](https://rc.sunbird.org/use/connectors/openid-for-verifiable-credentials-oid4vci)                                                                        |
| **Learner wallet**                    | Adapting a compatible wallet with secure storage, issuance and presentation           | [Paradym reference wallet](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/vendor/paradym-wallet)                                                         | [Wallet integration](https://rc.sunbird.org/use/integrations/wallet-integration)                                                                                               |
| **Verifier and verification SDK**     | Credential verification integrated into the accepting institution or service provider | [Verifier service](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/services/verifier), [Verification SDK](https://github.com/Sunbird-RC/verification-sdk) | [VC verification module](https://rc.sunbird.org/use/developer-guide/vc-verification-module)                                                                                    |
| **Identity integration**              | Connecting existing sign-in, education registry and issuer onboarding systems         | [Authority integration](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/blob/main/docs/authority-service-integration.md)                                            | [SSO integration](https://rc.sunbird.org/use/integrations/sso-with-existing-systems)                                                                                           |
| **Deployment**                        | Local testing and production deployment of the stack                                  | [Docker Compose](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/deploy), [Helm charts](https://github.com/Sunbird-RC/devops)                             | [Docker setup](https://rc.sunbird.org/use/getting-started/installation/docker-compose-setup), [Helm setup](https://rc.sunbird.org/use/getting-started/installation/helm-setup) |
| **Education reference material**      | Earlier registry-oriented education ecosystem patterns                                | [Education registries](https://github.com/Sunbird-RC/community/blob/main/example-use-cases/edu-registries.md)                                                                          | [Sunbird RC documentation](https://rc.sunbird.org/)                                                                                                                            |
| **Complementary data infrastructure** | Education operational data processing, metrics and dashboards                         | [Sunbird Obsrv](https://github.com/Sunbird-Obsrv)                                                                                                                                      | [Obsrv documentation](https://obsrv.sunbird.org/)                                                                                                                              |

<a href="https://rc.sunbird.org/use/getting-started" class="button primary" data-icon="book">Getting started</a> <a href="https://github.com/Sunbird-RC/sunbird-rc-reference-implementations" class="button secondary" data-icon="github">Reference implementations on GitHub</a>

[^1]: Digital Public Good: open-source software that countries can adopt freely. Sunbird RC is one.

[^2]: A digitally signed statement, such as "current student", that a verifier can check without contacting the issuer.

[^3]: The app where the learner stores credentials and approves each request to share.

[^4]: OpenID for Verifiable Credential Issuance: the open standard a wallet uses to receive a credential from the issuer.

[^5]: OpenID for Verifiable Presentations: the open standard a wallet uses to present a credential to a verifier.

[^6]: Public key infrastructure: the keys, certificates and trust rules that make digital signatures verifiable.

[^7]: Decentralised identifier: a public identifier for the issuer and its keys, used to check its signature.

[^8]: Education management information system: the system a ministry uses to collect and manage school and student data.

[^9]: Sharing only some facts from a credential, such as "current student", while the rest stays private.

[^10]: One government app that bundles many services, such as ID, payments and benefits.

[^11]: A check that the person presenting the credential is the one it was issued to.

[^12]: A check that the presentation was made for this verifier, so it can't be reused elsewhere.
