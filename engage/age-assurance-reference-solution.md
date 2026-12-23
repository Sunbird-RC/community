---
description: >-
  A reference solution for age assurance that countries can understand, try and
  adopt, built on existing identity infrastructure, Sunbird RC (a Digital Public
  Good) and open source.
---

# Age Assurance - Reference Solution

**For governments and implementing agencies:** a reference solution for age assurance that your country can understand, experience and adopt. It covers why age assurance matters, how the ecosystem fits together, where it applies, a live sandbox to try it end to end, the reusable open-source components, and a roadmap from a proof of concept to national scale.

**Choose by the time you have:**

<a href="age-assurance-reference-solution.md#watch-the-video" class="button primary" data-icon="play">Watch the video · 3 min</a> <a href="age-assurance-reference-solution.md#id-4-try-the-sandbox" class="button secondary" data-icon="flask">Try the sandbox · 30 min</a> <a href="age-assurance-reference-solution.md#id-1-why-challenge-and-vision" class="button secondary" data-icon="book-open">Read the full solution · 20 min</a>

## Watch the video

A short animated story that follows Maya, aged 16, from the government issuer that already holds her verified identity, through the wallet she chooses, to verifiers checking her age: an app that checks credentials itself, and a shop that relies on an independent verification service. 2 minutes 51 seconds.

{% embed url="https://drive.google.com/file/d/1Y7x-BB1QwczNDo2GKpcaSEvRFSrEH4k-/view?usp=sharing" %}

## Why: challenge and vision

Most age checks today are either unverified or collect far more personal data than they need. Verifiable Credentials (VCs[^1]) let citizens prove their age with consent, using identity data the government already holds, and reveal nothing else.

##### **How it works today**

<table data-view="cards"><thead><tr><th></th><th></th></tr></thead><tbody><tr><td><strong>Self-declaration</strong></td><td>Citizens tick "I am over 18" with no check.</td></tr><tr><td><strong>Unverified data entry</strong></td><td>A typed date of birth that nobody validates.</td></tr><tr><td><strong>Full identity exposure</strong></td><td>Citizens upload their complete national ID.</td></tr><tr><td><strong>Video verification</strong></td><td>Live calls with an agent: slow, costly and invasive.</td></tr></tbody></table>

{% hint style="warning" %}
No verification means fraud. Full ID means privacy loss. Video calls don't scale.
{% endhint %}

##### **With Verifiable Credentials**

Citizens keep a credential, signed by an authoritative government issuer, in a digital wallet[^2]. When a service asks for proof of age, the citizen reviews the request and consents or declines. The verifier (the service provider) validates the credential, grants access, and learns nothing else.

| Party        | Role                                          |
| ------------ | --------------------------------------------- |
| **Issuer**   | Government signs the credential               |
| **Holder**   | Citizen consents to share                     |
| **Verifier** | Service validates "Over 18" and grants access |

**Why now**

* **Youth protection laws:** keep young people safe from alcohol, tobacco, gambling and age-sensitive content and purchases, online and offline.
* **Data protection laws:** the EU's [General Data Protection Regulation (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj), the [California Consumer Privacy Act (CCPA)](https://oag.ca.gov/privacy/ccpa) and similar laws call for consent and collecting only what is needed.
* **Digital identity programmes:** national ID investments can now support everyday services without exposing identity.
* **Children's online safety:** platforms are expected to confirm age while collecting as little data as possible.

##### What your country gains

<table data-view="cards"><thead><tr><th></th><th></th></tr></thead><tbody><tr><td><strong>Decentralised</strong></td><td>The credential lives in the citizen's wallet. Verifiers check the issuer's signature; no central database is queried per check.</td></tr><tr><td><strong>Issued to every citizen who wants it</strong></td><td>Any citizen who wants age-restricted services can request it once and reuse it everywhere.</td></tr><tr><td><strong>Shared only with consent</strong></td><td>Presented only when the citizen agrees to a verifier's request; if they decline, nothing is shared.</td></tr></tbody></table>

* **Trusted:** signed by government, hard to fake.
* **Private:** only the age attribute is shared.
* **Untracked:** government doesn't see where credentials are used.
* **Scalable:** instant, digital, no manual review.

## How the solution works

##### The ecosystem

Age assurance works as four roles on a common foundation of interoperability and trust, not a fixed set of systems built in sequence. Your choices at each role depend on the infrastructure and institutions your country already has.

**The ecosystem at a glance**

<table data-view="cards"><thead><tr><th></th><th></th></tr></thead><tbody><tr><td><strong>1 · Issuer</strong></td><td><strong>Authoritative issuer and credential.</strong> Registry, credential type and signed issuance, together at the issuer.</td></tr><tr><td><strong>2 · Citizen wallet</strong></td><td><strong>Store and control.</strong> A compatible wallet of the citizen's choice; nothing is shared without consent.</td></tr><tr><td><strong>3 · Verifier</strong></td><td><strong>Request and validate age.</strong> Asks only for the proof needed, such as "Over 18".</td></tr></tbody></table>

{% hint style="info" %}
**4 · Optional: VaaS, a shared verification service.** Verification as a Service (VaaS[^3]) validates for micro, small and medium enterprises (MSMEs[^4]) and others without their own VC infrastructure.
{% endhint %}

##### The open foundation

Not a step, but the base that lets issuer, wallet, verifier and VaaS work together. Countries choose the components that fit, rather than building a fixed set of systems in sequence.

**Built on:** Open standards · Interoperability · Citizen consent · Privacy by design · PKI and trust · Decentralised verification

| Principle                      | What it means                                                                                                                                                                                                        |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Open standards**             | Verifiable Credentials and standard exchange protocols (OpenID4VCI[^5] for issuing, OpenID4VP[^6] for presenting) let different issuers, wallets and verifiers interoperate.                                         |
| **Privacy and consent**        | The citizen controls when the credential is presented, and shares only what the transaction requires.                                                                                                                |
| **Decentralised verification** | Credentials sit in citizens' wallets and acceptance parties verify them directly, rather than every transaction depending on the issuing authority.                                                                  |
| **Trust and security**         | Public key infrastructure (PKI[^7]), digital signatures, decentralised identifiers (DIDs[^8]), keys and trust infrastructure let a verifier establish who issued a credential and whether it is authentic and valid. |
| **Choice**                     | Governments can have multiple issuers, citizens can use compatible wallets, and verifiers can verify locally or use a shared VaaS.                                                                                   |

{% hint style="info" %}
Issuance and verification are separate: the issuer signs once, and verifiers check the credential wherever it is presented. The government does not see where it is used.
{% endhint %}

### Role 1 · Issuer

An authorised government body or trusted institution that already holds authoritative citizen data, such as date of birth (DoB). Registry, credential type and issuance sit together at the issuer.

* Authoritative data or a registry establishes the citizen's age.
* The issuer chooses the credential type: full identity / DoB, or a privacy-preserving age credential such as "Over 18".
* The credential is digitally signed and issued to the citizen.
* The issuer's keys, DIDs, schemas and credential policies establish its source and authenticity.

##### A · Identity source

| Option       | Source                               | Description                                                                                      | Effort                                        |
| ------------ | ------------------------------------ | ------------------------------------------------------------------------------------------------ | --------------------------------------------- |
| **Option 1** | National identity registry           | ID card registry, population register or similar, with citizen DoB.                              | Low: data already exists and is authoritative |
| **Option 2** | Authoritative government institution | Health ministry, education authority or another authorised body, if no national registry exists. | Medium: may need data governance agreements   |

##### B · Credential type

| Option       | Credential                                  | Description                                                                                                                  | Format and fit                                             |
| ------------ | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **Option 1** | Full identity with selective disclosure[^9] | Name, DoB and thresholds set by your laws (e.g. 13, 16, 18, 21, 60). Citizens consent to share only what a service requests. | SD-JWT[^10] or JSON-LD[^11]; flexible across many services |
| **Option 2** | Age-only credential                         | A single threshold, such as "verified, over 18", matching one legal requirement.                                             | SD-JWT; maximum privacy, best for one use case             |

{% hint style="success" %}
Sunbird RC connects to your existing registry (or hosts one where needed) and issues both credential types over OpenID4VCI.
{% endhint %}

**Outcome:** the citizen receives a trusted, digitally signed age or identity credential.

**Your decision:** which authoritative source holds reliable DoB data? Which credential type, and which age thresholds do your laws require?

### Role 2 · Citizen wallet

The credential sits in a wallet the citizen controls. Governments, issuers or ecosystem providers may offer wallet apps, but the citizen can choose any compatible wallet. The wallet:

* Securely stores credentials.
* Shows the citizen what is being requested.
* Asks for consent before sharing.
* Shares only the required credential or proof, where supported.

##### A · Wallets that can be provided

| Your situation                  | Approach                    | Description                                                                                                                                                 | Effort                                        |
| ------------------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| **Your app is a VC wallet**     | Use your government app     | Issue credentials directly into the citizen or super-app[^12] already in use.                                                                               | Low; high adoption from day one               |
| **Your app is not a VC wallet** | Add a VC wallet with an SDK | Extend your existing government app with VC wallet capability. Software development kits (SDKs) available.                                                  | Low to medium; keep your user base            |
| **You have no app**             | Start a new wallet app      | Begin from an available open-source wallet such as Inji Wallet or Paradym (customised in the Sunbird RC reference implementation), and white-label[^13] it. | Medium to high; citizens must adopt a new app |

##### B · The citizen's choice

Any compliant wallet can receive the same credential: private and open-source VC wallets that implement the same open standards and meet your country's laws and policies (for example, through a memorandum of understanding (MOU) or certification). Interoperable by standard, with no lock-in for citizens.

##### C · Consent at every request

Nothing is shared without the citizen's explicit consent. The wallet shows who is asking, what will be shared and what stays private. The citizen consents to the whole request, or declines and nothing is shared.

{% tabs %}
{% tab title="Full credential with selective disclosure" %}
**Consent request:** an online store (verifier) requests proof of age.

| Will be shared | Stays private                         |
| -------------- | ------------------------------------- |
| Over 18        | Name, date of birth, other thresholds |

* **Consent and share:** the verifier receives "Over 18" only. Name and DoB stay private.
* **Decline:** nothing is shared.
{% endtab %}

{% tab title="Age-only credential" %}
**Consent request:** a retail shop (verifier) requests proof of age.

| Will be shared    | Stays private                         |
| ----------------- | ------------------------------------- |
| Verified, over 18 | The credential contains nothing else. |

* **Consent and share:** the verifier receives "Verified, over 18".
* **Decline:** nothing is shared.
{% endtab %}
{% endtabs %}

**Outcome:** credentials travel with the citizen instead of staying locked in the issuing system.

**Your decision:** which wallet will be provided, what must other wallets meet to receive the credential, and how should consent be shown and recorded?

### Role 3 · Verifier

The organisation that needs age assurance before providing a service: an online platform, retailer, financial service, government service or other acceptance[^14] party.

* Requests only the proof required, such as "Over 18", not necessarily the DoB or full identity.
* Larger organisations verify the credential themselves, with their own infrastructure, application programming interfaces (APIs) or SDKs (e.g. the Sunbird RC verifier over OpenID4VP).

##### What every verifier does

1. **Request** only the age threshold its law or policy requires.
2. **Validate** the issuer's signature and the credential's status.
3. **Decide** to grant or deny access to its service.
4. **Protect:** keep only the result, not personal data.

##### In-house flows

| Flow             | Steps                                                                |
| ---------------- | -------------------------------------------------------------------- |
| **Web**          | Website shows QR → citizen scans and consents → credential presented |
| **Mobile**       | App requests credential → wallet opens → citizen consents            |
| **Cross-device** | Scan QR on website → consent on phone → website verified             |

{% hint style="info" %}
Typical verifiers: e-commerce and delivery platforms · social media and gaming · banks and fintech · retailers, pharmacies, alcohol and tobacco sellers · public services.
{% endhint %}

**Outcome:** trustworthy age assurance for the service, with minimal personal-data disclosure.

**Your decision:** which sectors and services must verify age in your country, and how will verifiers be onboarded?

### Role 4 (optional) · VaaS

Not every organisation needs its own verification infrastructure. MSMEs and other service providers can use Verification as a Service (VaaS), operated by:

* industry bodies;
* NGOs or third-sector organisations; or
* private-sector providers.

##### How VaaS works

{% stepper %}
{% step %}
##### The citizen consents

The shop receives the credential.
{% endstep %}

{% step %}
##### The shop sends the credential

The shop sends it to the VaaS endpoint (a simple HTTPS call).
{% endstep %}

{% step %}
##### VaaS validates the credential

VaaS validates it and replies "Yes, over 18" or "No".
{% endstep %}

{% step %}
##### The shop decides

The shop allows or declines the sale.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
VaaS does the technical validation for the verifier and returns only the result. Providers use the Sunbird RC Verifier Service SDK.
{% endhint %}

**Outcome:** one trusted ecosystem serves both sophisticated organisations and small service providers.

**Your decision:** who will operate VaaS in the proof of concept (PoC[^15]), pilot and at national scale, and how will they be authorised?

## Use cases: where it applies

One credential works online and in person, for large platforms and small businesses alike. In every case, the verifier requests proof of age, the citizen consents, and the verifier grants access.

{% tabs %}
{% tab title="Restricted e-commerce" %}
_Tech-capable verifier_

Buying an age-restricted product online.

**Flow:** Checkout → verify age → scan QR → consent → done

* **Verifier:** online retailer
* **Validated by:** the retailer, using the Sunbird RC verifier
* **Shared:** only the age threshold for the purchase
* **Privacy:** seller never sees DoB, name or identity
{% endtab %}

{% tab title="Retail shop" %}
_Verifier using VaaS_

Buying tobacco or alcohol in a physical store.

**Flow:** Citizen consents → assistant scans QR → VaaS confirms → sale allowed or declined

* **Verifier:** shop owner
* **Validated by:** a third-party VaaS provider
* **Shared:** credential to VaaS, yes/no to the shop
* **Privacy:** no tech burden for the shop owner
{% endtab %}

{% tab title="Age-gated online service" %}
_Tech-capable verifier_

Accessing gaming, restricted content or apps.

**Flow:** Log in → verify age → consent → access granted

* **Verifier:** online platform
* **Validated by:** the platform, using the Sunbird RC verifier
* **Shared:** only the required threshold
* **Privacy:** platform never sees DoB or identity
{% endtab %}
{% endtabs %}

## Try the sandbox

##### Experience it yourself

The same journey as the video, hands-on, on the Sunbird RC age verification reference implementation. Everything is already set up (a registry with synthetic citizens, a government issuer, a citizen wallet and three verifiers); nothing needs to be created. It follows the same three parties (issuer, citizen and wallet, verifier), and each step hands over to the next, so you move through them in order. Allow about 30 minutes, with a laptop browser and a smartphone.

* **Who should join:** policy lead, registry owner, IT or architecture lead, and one verifier representative.
* **What you need:** a laptop and an Android phone. No accounts to create: you sign in as a synthetic citizen the sandbox provides.
* **Data:** synthetic only, kept for 30 days. Usage is counted by country and flow; no personal data is logged.

**What the sandbox contains**

| Component        | What it does                                                                                                                                              | Source                                                                                                                            |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Citizen registry | Sunbird RC registry seeded with synthetic citizens, each with a verified date of birth                                                                    | [registry schema](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/blob/main/registry-schemas/AgeCitizen.json)  |
| Age issuer       | Derives the age condition from the registry record and signs the credential over OpenID4VCI                                                               | [services/age-issuer](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/services/age-issuer)           |
| Citizen wallet   | Open-source Paradym wallet customised for Sunbird RC                                                                                                      | [vendor/paradym-wallet](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/vendor/paradym-wallet)       |
| Web verifier     | A website that checks age across devices with a QR code, over OpenID4VP                                                                                   | [services/verifier-web](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/services/verifier-web)       |
| Mobile verifier  | A mobile app that checks age on the same device, opening the wallet with a deep link                                                                      | [services/verifier-mobile](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/services/verifier-mobile) |
| Age applications | Three demo services: an e-commerce checkout (21+), a retail counter (16+) and a social media sign-up (18+). Each asks for one age answer and nothing else | —                                                                                                                                 |

**Sandbox links**

| Link                                                                                      | Use it for                                                                                                                                      |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| [Citizen wallet (Android)](https://sandbox-rc.sunbird.org/downloads/wallet.apk)           | Install on your phone before step 1.1                                                                                                           |
| [Web verifier](https://sandbox-rc.sunbird.org/verifier/?age=18)                           | Model A, steps 3.1 to 3.3, on your laptop                                                                                                       |
| [Mobile verifier (Android)](https://sandbox-rc.sunbird.org/downloads/verifier-mobile.apk) | Model B, steps 3.4 to 3.6, on the same phone as the wallet                                                                                      |
| [Age applications](https://sandbox-rc.sunbird.org/age-apps/)                              | The three use cases above, on your laptop. Uses the **Proof of Age** card: in the wallet, choose National Identity Authority, then Proof of Age |
| [Sandbox guide](https://sandbox-rc.sunbird.org/sandbox/)                                  | The demo password for the synthetic citizens below, and the same steps in English, French, Portuguese and Spanish                               |

**Synthetic citizens**

Sign in to the wallet with one of these usernames and the demo password shown on the [sandbox guide](https://sandbox-rc.sunbird.org/sandbox/). The sandbox keeps each citizen's age fixed, so Nikhil always turns 18 today and Sana tomorrow.

| Citizen      | Username         | Age               | Result at an 18+ check      |
| ------------ | ---------------- | ----------------- | --------------------------- |
| Meera Nair   | `citizen.meera`  | 28                | Approved                    |
| Leela Menon  | `citizen.leela`  | 30 (born 29 Feb)  | Approved                    |
| Nikhil Rao   | `citizen.nikhil` | Turns 18 today    | Approved                    |
| Sana Iqbal   | `citizen.sana`   | Turns 18 tomorrow | Denied                      |
| Dana Okafor  | `citizen.dana`   | 17                | Denied                      |
| Priya Sharma | `citizen.priya`  | 16                | Denied (passes a 16+ check) |
| Alex Moreau  | `citizen.alex`   | 15                | Denied                      |
| Arjun Das    | `citizen.arjun`  | 14                | Denied                      |

{% hint style="info" %}
For a guided half-day walkthrough with your team, contact the Centre for Open Societal Systems (COSS) at [info@coss.org.in](mailto:info@coss.org.in?subject=Sunbird%20RC%20Age%20Assurance%20Reference%20Solution%3A%20sandbox%20access%20and%20guided%20walkthrough\&body=Hello%20COSS%20team%2C%0A%0AWe%20would%20like%20access%20to%20the%20Sunbird%20RC%20Age%20Assurance%20sandbox%20and%20a%20guided%20walkthrough%20for%20our%20team.%0A%0ACountry%3A%0AOrganisation%3A%0ARole%3A%0ATeam%20members%20joining%3A%0APreferred%20dates%3A%0A%0AThank%20you.). To run the same sandbox on your own infrastructure, follow the [deployment and demo guide](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/blob/main/docs/deployment-and-demos.md).
{% endhint %}

##### How to use the sandbox

The sandbox follows the three parties of the ecosystem above, numbered the same way as Roles 1 to 3. You act as the citizen and watch each party respond. Each step uses the result of the one before, so go in order. Before you start, install the [citizen wallet](https://sandbox-rc.sunbird.org/downloads/wallet.apk) on your phone.

##### Stage 1 · Issuer: issue the credential

{% stepper %}
{% step %}
##### Choose a citizen from the registry

* **Ready for you:** a Sunbird RC registry seeded with synthetic citizens of different ages, each with a verified date of birth and a synthetic National ID sign-in.
* **You do:** pick a citizen from the sandbox list. No new records are needed.
* **Look for:** the authoritative DoB every later step relies on.
{% endstep %}

{% step %}
##### Issue the age credential

* **Ready for you:** a Sunbird RC issuer with a did:web[^16] identity and an age credential schema, issuing over OpenID4VCI and signing with the issuer's keys.
* **You do:** in the citizen wallet, choose the National Identity Authority and sign in as your citizen. The credential is issued straight to the wallet; there is no QR code to scan.
* **Look for:** the issuer's signature and the age condition included.
{% endstep %}
{% endstepper %}

##### Stage 2 · Citizen & wallet: hold the credential

{% stepper %}
{% step %}
##### Review and store the credential

* **Ready for you:** the citizen wallet, an open-source Paradym wallet customised for Sunbird RC, standing in for a wallet the government provides.
* **You do:** review the credential and accept it into the wallet.
* **Look for:** what the citizen sees and holds. Any wallet built on the same open standards could hold the same credential.
{% endstep %}
{% endstepper %}

##### Stage 3 · Verifier: validate and grant access

Try both verification models: A (steps 3.1 to 3.3) and B (steps 3.4 to 3.6). Each uses the Sunbird RC verifier over OpenID4VP.

**Model A · Online, across devices (web verifier)**

{% stepper %}
{% step %}
##### Verifier requests proof of age

* **You do:** open the web verifier on your laptop and press "Start age check".
* **Look for:** the threshold requested and the presentation QR.
{% endstep %}

{% step %}
##### Citizen consents or declines

* **You do:** scan the QR with the wallet. The wallet shows who is asking, what will be shared and what stays private. Consent to share, or decline.
* **Look for:** only the requested threshold is offered. Name and DoB stay in the wallet.
{% endstep %}

{% step %}
##### Verifier validates and decides

* **You do:** watch the result appear on the website.
* **Look for:** "Approved" or "Denied" at the verifier. Name and DoB never reach it.
{% endstep %}
{% endstepper %}

**Model B · In an app, on the same phone (mobile verifier)**

{% stepper %}
{% step %}
##### App requests proof of age

* **You do:** open the mobile verifier app on the phone that holds the wallet and start an age check.
* **Look for:** the wallet opens directly through a deep link; there is no QR code.
{% endstep %}

{% step %}
##### Citizen consents or declines

* **You do:** review who is asking and what will be shared, then consent or decline.
* **Look for:** only the requested threshold is offered. Name and DoB stay in the wallet.
{% endstep %}

{% step %}
##### App validates and decides

* **You do:** return to the app and watch the result appear.
* **Look for:** "Approved" or "Denied" in the app. Name and DoB never reach it.
{% endstep %}
{% endstepper %}

{% hint style="success" %}
To try another case, return to 1.1, pick a different citizen (for example, one aged 16) and see the verifier deny access. Try declining consent too: the verifier receives nothing.

To switch citizen, first remove the previous age card from the wallet: the wallet shares the first matching card without asking. If Android asks which app to open, choose **Sunbird Wallet (Preview)**.
{% endhint %}

## Reusable components

Everything in the sandbox is open source and can be reused as it is, adapted, or replaced by a component your country already has.

| Component                             | Use it for                                                                                      | Code                                                                                                                                                                                                                                         | Documentation                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Registry**                          | Hosting or modelling the authoritative citizen records                                          | [sunbird-rc-core](https://github.com/Sunbird-RC/sunbird-rc-core)                                                                                                                                                                             | [Schema setup](https://rc.sunbird.org/use/developer-guide/schema-setup)                                                                                                                                                                                                                                                        |
| **Credential services**               | Credential schemas, DIDs and signing (credential-schema, credentials-service, identity-service) | [sunbird-rc-core/services](https://github.com/Sunbird-RC/sunbird-rc-core/tree/main/services)                                                                                                                                                 | [Credentialling services setup](https://rc.sunbird.org/use/getting-started/installation/credentialling-services-setup-dev-docker-helm)                                                                                                                                                                                         |
| **OpenID4VC service**                 | Issuing to wallets over OpenID4VCI and verifying presentations over OpenID4VP                   | [oid4vc-service](https://github.com/Sunbird-RC/sunbird-rc-core/tree/main/services/oid4vc-service)                                                                                                                                            | [OpenID4VCI connector](https://rc.sunbird.org/use/connectors/openid-for-verifiable-credentials-oid4vci)                                                                                                                                                                                                                        |
| **Verifier and Verifier Service SDK** | Validating credentials in your own service, or operating a VaaS                                 | [verifier service](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/services/verifier), [verification-sdk](https://github.com/Sunbird-RC/verification-sdk)                                                       | [VC verification module](https://rc.sunbird.org/use/developer-guide/vc-verification-module)                                                                                                                                                                                                                                    |
| **Citizen wallet**                    | A starting point for a white-labelled wallet                                                    | [Customised Paradym wallet](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/vendor/paradym-wallet)                                                                                                              | [Wallet integration](https://rc.sunbird.org/use/integrations/wallet-integration)                                                                                                                                                                                                                                               |
| **Web and mobile verifiers**          | Sample verifier apps to adapt for online and in-app checks                                      | [verifier-web](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/services/verifier-web), [verifier-mobile](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/services/verifier-mobile) | [Age verification application guide](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/blob/main/docs/showcase/use-cases/age-verification.md)                                                                                                                                                                 |
| **Identity integration**              | Connecting your existing sign-in and registry systems                                           | [Authority Service integration](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/blob/main/docs/authority-service-integration.md)                                                                                          | [SSO with existing systems](https://rc.sunbird.org/use/integrations/sso-with-existing-systems)                                                                                                                                                                                                                                 |
| **Deployment**                        | Running the stack locally, then in production                                                   | [Reference stack (Docker Compose)](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/deploy), [Helm charts](https://github.com/Sunbird-RC/devops)                                                                 | [Docker Compose setup](https://rc.sunbird.org/use/getting-started/installation/docker-compose-setup), [Helm setup](https://rc.sunbird.org/use/getting-started/installation/helm-setup), [Deployment and demo guide](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/blob/main/docs/deployment-and-demos.md) |

<a href="https://rc.sunbird.org/use/getting-started" class="button primary" data-icon="book">Getting started</a> <a href="https://github.com/Sunbird-RC/sunbird-rc-reference-implementations" class="button secondary" data-icon="github">Reference implementation on GitHub</a>

## Implementation roadmap

Adoption is progressive: each phase proves the next is ready. The same open-source components run locally for a PoC and scale to production for the pilot and national rollout.

{% stepper %}
{% step %}
##### Phase 1 · Proof of concept

|                               |                                                                                                                                                                                                                                              |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Objective**                 | Prove the flow end to end with a small, controlled setup.                                                                                                                                                                                    |
| **Scope**                     | One issuer, synthetic or test data, one or two verifiers.                                                                                                                                                                                    |
| **Key activities**            | Identify the authoritative DoB source. Confirm the government issuer. Choose the credential type and the wallet options offered to citizens. Select one or two verifiers to take part. Watch the video and run the full flow in the sandbox. |
| **Deployment considerations** | Local testing on the Sunbird RC reference stack with Docker Compose[^17] (provided). PKI with test keys and certificates for issuer signing.                                                                                                 |
| **Expected outcome**          | A working flow your team has seen and run, and decisions on source, issuer, credential type and wallet.                                                                                                                                      |
{% endstep %}

{% step %}
##### Phase 2 · Pilot

|                               |                                                                                                                                                                                                                                                                     |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Objective**                 | Real citizens and services, in a limited region or sector.                                                                                                                                                                                                          |
| **Scope**                     | A citizen group, verifiers in priority sectors, and VaaS for MSMEs.                                                                                                                                                                                                 |
| **Key activities**            | Onboard verifiers in priority sectors. Appoint VaaS providers for MSMEs: industry bodies, NGOs, third sector or private partners. Test with government IT partners, verifiers and a citizen group.                                                                  |
| **Deployment considerations** | Production cloud: Sunbird RC on Kubernetes[^18] with Helm[^19] charts for AWS, Azure or GCP. Security: PKI for issuer keys and certificates, TLS[^20], key management (hardware security module (HSM[^21]) or cloud key management service (KMS[^22])), encryption. |
| **Expected outcome**          | Evidence from real use, verifiers and VaaS providers ready to scale, and the operating model proven.                                                                                                                                                                |
{% endstep %}

{% step %}
##### Phase 3 · National scale

|                               |                                                                                                                                                                                                                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Objective**                 | Open to all citizens and services.                                                                                                                                                                                                                                    |
| **Scope**                     | Every citizen who wants a credential, all regulated sectors, VaaS nationwide.                                                                                                                                                                                         |
| **Key activities**            | Scale infrastructure, monitoring and recovery. Open verifier onboarding to all regulated sectors. Expand VaaS for MSMEs nationwide. Publish verifier onboarding and compliance rules. Go live.                                                                        |
| **Deployment considerations** | Security: national PKI trust chain, key rotation and revocation, HSM-backed keys. Scaling: multi-instance, load balancing, database replication. Monitoring: logging, metrics, alerting, incident response. Disaster recovery: backup, failover, business continuity. |
| **Expected outcome**          | Privacy-preserving age assurance available nationwide, online and in person.                                                                                                                                                                                          |
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
**On issuance:** only authorised government entities should issue credentials, using your country's authoritative identity source. Self-declared or unverified data undermines the integrity of the whole ecosystem.
{% endhint %}

Questions? Contact us on the [community forum](https://rc.sunbird.org/engage/discussions) or by [email](mailto:info@coss.org.in?subject=Sunbird%20RC%20Age%20Assurance%20Reference%20Solution%3A%20implementation%20support\&body=Hello%20COSS%20team%2C%0A%0AWe%20are%20exploring%20the%20Sunbird%20RC%20Age%20Assurance%20Reference%20Solution%20and%20would%20like%20implementation%20support.%0A%0ACountry%3A%0AOrganisation%3A%0ARole%3A%0ACurrent%20phase%20%28exploring%2C%20proof%20of%20concept%2C%20pilot%20or%20national%20scale%29%3A%0AAuthoritative%20date%20of%20birth%20source%3A%0AWhat%20we%20need%20help%20with%3A%0A%0AThank%20you.) for implementation support.

## Reference: Brazil PoC

Brazil has run an age verification proof of concept on its national identity infrastructure, using the open-source components described here. It shows how issuer, wallet and verifiers come together in practice.

| Role                     | In Brazil                                                                              |
| ------------------------ | -------------------------------------------------------------------------------------- |
| **Registry**             | CPF (citizen ID with DoB): 200M+ citizens                                              |
| **Issuer**               | MGI (Ministry of Management and Innovation in Public Services)                         |
| **Wallet**               | Gov.BR (super-app)                                                                     |
| **Verification service** | Dataprev (federal state-owned IT company) in the PoC; third-sector organisations later |

**Resources**

* Open standards for issuance and presentation (OpenID4VCI / OpenID4VP)
* Sunbird RC (DPG[^23]) for registry, issuance and verification, with an open-source wallet
* [GitHub repository](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations)
* [Privacy-preserving age verification: technical write-up](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/blob/main/docs/showcase/use-cases/age-verification.md)
* [Age verification test evidence](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations/tree/main/docs/evidence/01-age)

<p align="center"><em>Built with Sunbird RC · Open source · Proof of concept in Brazil · Ready for global adoption</em></p>

[^1]: A digitally signed statement, such as "over 18", that a verifier can check without contacting the issuer.

[^2]: The app where the citizen stores credentials and approves each request to share.

[^3]: Verification as a Service: a provider that checks credentials on behalf of businesses that can't do it themselves.

[^4]: Micro, small and medium enterprise, such as a corner shop or a small online seller.

[^5]: OpenID for Verifiable Credential Issuance: the open standard a wallet uses to receive a credential from the issuer.

[^6]: OpenID for Verifiable Presentations: the open standard a wallet uses to present a credential to a verifier.

[^7]: Public key infrastructure: the keys, certificates and trust rules that make digital signatures verifiable.

[^8]: Decentralised identifier: a public identifier for the issuer and its keys, used to check its signature.

[^9]: Sharing only some facts from a credential, such as "over 18", while the rest stays private.

[^10]: Selective Disclosure JSON Web Token: a credential format that lets the holder reveal only the facts a verifier asks for.

[^11]: The linked-data format used by W3C Verifiable Credentials.

[^12]: One government app that bundles many services, such as Gov.BR in Brazil.

[^13]: Rebrand an existing app as your own.

[^14]: Any organisation that accepts the credential as proof of age.

[^15]: Proof of concept: a small, controlled trial that proves the flow works.

[^16]: A type of DID that publishes the issuer's identifier and keys on its own website.

[^17]: A tool to run all the services on a single machine, used for local testing.

[^18]: A platform that runs and scales the services in production.

[^19]: Ready-made packages for installing the services on Kubernetes.

[^20]: The encryption that protects data travelling over the internet (the "https" in web addresses).

[^21]: Hardware security module: tamper-resistant hardware that protects signing keys.

[^22]: Key management service: a cloud service that stores and protects signing keys.

[^23]: Digital Public Good: open-source software that countries can adopt freely. Sunbird RC is one.
