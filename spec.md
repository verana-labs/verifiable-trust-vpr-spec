# Verifiable Public Registry v5 Specification

**Latest draft:** [spec v5-draft4](https://verana-labs.github.io/verifiable-trust-vpr-spec/)

**Latest stable:** [spec v4](https://verana-labs.github.io/verifiable-trust-vpr-spec/versions/v4/)

**Previous stable:** [spec v3](https://verana-labs.github.io/verifiable-trust-vpr-spec/versions/v3/)

**Editors:**

~ [Fabrice Rochette](https://www.linkedin.com/in/fabricerochette) ([The Verana Foundation](https://veranafoundation.org))

**Contributors:**

~ [Ariel Gentile](https://www.linkedin.com/in/aogentile/)
~ [Mathieu Gauthron](https://www.linkedin.com/in/mathieugauthron/)
~ [Pratik Kumar](https://www.linkedin.com/in/pratik-kumar-/)
~ [Tarun Vadde](https://www.linkedin.com/in/tarunvadde/)

**Participate:**

~ [GitHub repo](https://github.com/verana-labs/verifiable-trust-vpr-spec)

~ [File a bug](https://github.com/verana-labs/verifiable-trust-vpr-spec/issues)

~ [Commit history](https://github.com/verana-labs/verifiable-trust-vpr-spec/commits/main)

---

## Abstract

Decentralized trust ecosystems need shared infrastructure to answer a fundamental question: who is authorized to issue, verify, or govern credentials in a given context? Without a common registry layer, each ecosystem operates in isolation, trust decisions depend on ad hoc configurations, and there is no interoperable way for Verifiable Services and Verifiable User Agents to resolve the legitimacy of a credential or its issuer.

The **Verifiable Public Registry (VPR)** is a decentralized "registry of registries" that provides this foundational infrastructure. It allows corporations to create and manage ecosystems, define credential schemas with fine-grained onboarding policies, and assign roles — issuers, verifiers, grantors — through a transparent, on-chain governance model.

The VPR holds the entries, and emits the events, that Verifiable Services and Verifiable User Agents read during trust resolution, through an indexer of their choice, to confirm whether a given participant is authorized to perform a specific action under a specific credential schema. This is what makes the trust in [Verifiable Trust](https://verana-labs.github.io/verifiable-trust-spec/) actually verifiable.

The VPR is DID-method-agnostic — it stores registrations, not validations — leaving trust decisions and cryptographic verification where they belong: with the relying parties. It supports flexible onboarding modes (open, credential-gated, ecosystem-controlled, or grantor-delegated), enabling ecosystems to tailor governance to their specific requirements.

This specification defines the data model, API, and normative requirements for implementing and interacting with a Verifiable Public Registry.

## About this Document

In order to fully understand the concepts developed in this document, you should have some basic knowledge of [[ref:DID]], trusted channels such as [[ref:DIDComm]] ([[ref: VT spec]]), [[ref:VS]], [[ref:ecosystem]], ledger-based applications, and more generally, all terms present in the [Terminology](#terminology) section.

:::note
Before exploring this spec, it is highly recommended to **first read** the [Verifiable Trust Spec](https://verana-labs.github.io/verifiable-trust-spec/).
:::

## Introduction

### What is an Ecosystem?

*This section is non-normative.*

An [[ref: ecosystem]] is a trust domain controlled by a corporation, that publishes credential schemas and a governance framework and decides who onboards participants and who issues and verifies the credentials of those schemas.

An ecosystem typically exposes APIs that are consumed by services that would like to [[ref: query]] its database, and take decisions based on the returned result:

- can [[ref: participant]] #1 issue credential for `schema` ABC of `ecosystem` E1?
- can [[ref: participant]] #2 request credential presentation of credential issued by `issuer` DEF from `schema` GHI of `ecosystem` E2 in `context` CONTEXT?

### What is a Verifiable Public Registry?

*This section is non-normative.*

A Verifiable Public Registry (VPR) is a “registry of registries”, a public service that provides foundational infrastructure for decentralized trust ecosystems. It offers:

- [[ref: corporation]] lifecycle and directory:
  - corporation registration, with associated [[ref: DID]] and [[ref: corporation governance framework]] publication
  - multi-member governance through an on-chain `policy_address` (a Cosmos SDK group policy account)
  - a public corporation registry, served by indexers to [[ref: verifiable services]] and [[ref: verifiable user agents]]
  - corporations are the foundational actors of the VPR: they control `Accreditation` entries and may themselves control [[ref: ecosystems]].

- ecosystem management:  
  - governance framework publication, versioning and acceptance
  - [[ref: credential schemas]] publication
  - onboarding of ecosystem participants (issuers, verifiers, grantors, holders)
  - custom business models and permission policies
  - and more.

- data for trust resolution:  
  The entries and events that [[ref: verifiable services]] (VSs) and [[ref: verifiable user agents]] (VUAs) read, through an [[ref: indexer]] of their choice, to perform trust resolution as the [[ref: VT spec]] specifies.

```plantuml

@startuml
scale max 800 width
 
package "Verifiable Public Registry" as vpr {

    object "Ecosystem #A" as tra #3fbdb6 {
    }

    object "Ecosystem #B" as trb #3fbdb6 {

    }

    object "Ecosystem #C" as trc #3fbdb6 {

    }

    object "Ecosystem #D" as trd #3fbdb6 {

    }
    object "Ecosystem #E" as tre #3fbdb6 {

    }
    
   
}


@enduml

```

The registry is intended to be **consumed by indexers**, which follow its registration, rotation and accreditation events, resolve each identifier, identify the associated [[ref: verifiable services]], and index them.

Indexers may expose this data through APIs for querying the indexed services or use it to build a search engine for querying the database of indexed [[ref: verifiable services]].

### Conformance

As well as sections marked as non-normative, all authoring guidelines, diagrams, examples, and notes in this specification are non-normative. Everything else in this specification is normative.
The key words MAY, MUST, MUST NOT, OPTIONAL, RECOMMENDED, REQUIRED, SHOULD, and SHOULD NOT in this document are to be interpreted as described in [BCP 14](https://datatracker.ietf.org/doc/html/bcp14) [RFC2119](https://w3c.github.io/vc-data-model/#bib-rfc2119) [RFC8174](https://w3c.github.io/vc-data-model/#bib-rfc8174) when, and only when, they appear in all capitals, as shown here.

## Terminology

[[def: account, accounts]]:
~ A [[ref: verifiable public registry]] account.

[[def: active accreditation, active accreditations]]:
~ An `Accreditation` entry whose `effective_from` is not null and lower than or equal to the current timestamp, whose `effective_until` is null or greater than the current timestamp, and whose participation and corporation are not [[ref: barred]]. A revoked or expired entry no longer exists.

[[def: applicant, applicants]]:
~ A [[ref: corporation]] that starts an [[ref: onboarding process]] to obtain an `Accreditation` entry.

[[def: barred, barred participation, barred corporation]]:
~ The state of a [[ref: participation]] or a [[ref: corporation]] whose trust deposit carries a slash debt or is excluded. A barred party cannot act under the schema (participation) or in the VPR (corporation), and a corporation with a barred participation cannot act in the ecosystem of its schema. See [ParticipationTrustDeposit](#participationtrustdeposit) and [TrustDeposit](#trustdeposit).

[[def: bonded tokens, bonded native denom]]:
~ [[ref: native denom]] bonded to earn the capped yield of the [[ref: distribution pool]]; bonding confers no consensus power and no governance power. See [[DIST-2]](#dist-2-bonding).

[[def: corporation, corporations]]:
~ A legal or organizational entity that acts in a [[ref: VPR]]: it can control [[ref: ecosystems]] and hold `Accreditation` entries in ecosystems, its own or others'. A `Corporation` is a VPR-level entity with VPR-specific attributes (identifier, governance framework, lifecycle) anchored on-chain by a `policy_address` account that signs on its behalf.

[[def: corporation governance framework, CGF]]:
~ The [[ref: governance framework]] of a [[ref: corporation]], which binds it as its author and the delegates it authorizes. See [[GF-CHECK-2]](#gf-check-2-corporation-governance-framework-acceptance-by-a-delegate).

[[def: council, Council]]:
~ The [[ref: governance authority]] of a [[ref: VPR]]: a group of the chain whose members are [[ref: corporations]]. See [Network Governance](#network-governance).

[[def: council account]]:
~ The group policy account of the [[ref: council]], `GlobalVariables.council_account`: the authority that executes the messages a [[ref: governance proposal]] carries.

[[def: creation fee, creation fees]]:
~ A non-refundable amount that the creation of an entry costs, set by the [[ref: council]] in [[ref: main fiat currency]] and paid in [[ref: native denom]], at the rate of the block, to the [[ref: distribution pool]]. It prices the place the entry takes on the ledger and deters spam; it mints no [[ref: trust units]] and can be zero. There is one parameter per kind of entry, named `<entity>_creation_fee`. See [GlobalVariables](#globalvariables).

[[def: credential schema, credential schemas]]:
~ A [[ref: VPR]] resource which represents a verifiable credential definition and the associated accreditations and business rules for issuing, verifying or holding a credential linked to this credential schema.

[[def: credential schema accreditation, credential schema accreditations]]:
~ An `Accreditation` entry, linked to a [[ref: credential schema]], that represents, in a given [[ref: ecosystem]], a grant for being [[ref: issuer]], [[ref: verifier]], [[ref: issuer grantor]], [[ref: verifier grantor]] or [[ref: holder]] of credentials of a [[ref: credential schema]], or its root (the ECOSYSTEM entry of the controlling ecosystem).

[[def: decentralized identifier, DID, DIDs]]:
~ A decentralized identifier, as specified in [[spec-norm:DID-CORE]].

[[def: decentralized identifier communication, DIDComm]]:
~ [DIDComm](https://identity.foundation/didcomm-messaging/spec/) uses [[ref: DIDs]] to establish confidential, ongoing connections.

[[def: delegable message, delegable messages]]:
~ A message that a [[ref: corporation]] can let another account sign on its behalf: a [[ref: delegate]], a [[ref: VS account]], or either, as each message states. See [MsgType](#msgtype).

[[def: delegate, delegates]]:
~ An [[ref: account]] that a [[ref: corporation]] authorizes, through a `DelegateAuthorization` entry, to sign delegable messages on its behalf. See [[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks).

[[def: denom, denoms]]:
~ Token that has been configured and is recognized in a [[ref: VPR]], example: uvna, USDC.  

[[def: distribution pool]]:
~ The module account that collects every deposit-bound amount, repayment, [[ref: creation fee]] and [[ref: network fee]], and is paid out at each [[ref: epoch]] boundary. See [[DIST-1]](#dist-1-epoch-payout-order).

[[def: ecosystem, ecosystems]]:
~ An `Ecosystem` entry: a trust domain controlled by a [[ref: corporation]], that publishes [[ref: credential schemas]] and an [[ref: EGF]], and decides who issues and verifies credentials of those schemas. See [Ecosystem](#ecosystem).

[[def: ecosystem governance authority, EGA]]:
~ The governance authority (GA) of an [[ref: ecosystem]].

[[def: ecosystem governance framework, EGF]]:
~ The [[ref: governance framework]] of an [[ref: ecosystem]], which binds the corporations acting in it. See [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance).

[[def: effective accreditation, effective accreditations, effective entry, effective entries]]:
~ An `Accreditation` entry whose `effective_from` is not null and lower than or equal to the timestamp considered: it has been validated and has started. Nothing else is required of it. An [[ref: active accreditation]] is an effective accreditation that has not reached its `effective_until` and is not [[ref: barred]].

[[def: entity, entities]]:
~ An [[ref: account]] controller.

[[def: epoch, epochs]]:
~ The fixed period (`epoch_length`) at whose boundary the trust unit index moves, the [[ref: distribution pool]] is paid out and the [[ref: network gas price]] is converted. See [Trust Unit Index](#trust-unit-index).

[[def: escrow account, validation escrow account]]:

~ The module account of the Accreditation module that holds the `onboarding_fees` and `onboarding_deposit` of PENDING `Accreditation` entries until the onboarding process is validated, withdrawn or revoked.

[[def: estimated transaction fees]]:
~ The fee a [[ref: transaction]] declares, at least the [[ref: network fee]] it requires. See [[NET-FEE-2]](#net-fee-2-required-fee).

[[def: exchange record, exchange records]]:
~ The record of a credential exchange: a `CredentialIssuance` or a `CredentialPresentation`, emitted as an event by the transaction that records it and not stored. See [CredentialIssuance](#credentialissuance) and [CredentialPresentation](#credentialpresentation).

[[def: funding account, funding accounts]]:
~ The account a VPR method debits or credits on behalf of a [[ref: corporation]]: its own `policy_address` or that of its active [[ref: sponsor]]. Resolved by [[FUND-CHECK]](#fund-check-funding-account-resolution).

[[def: future accreditation, future accreditations]]:
~ An `Accreditation` entry whose `effective_from` is higher than the current timestamp, whose `effective_until` is null or greater than `effective_from`, and whose participation and corporation are not [[ref: barred]].

[[def: governance authority]]:
~ The body that governs a [[ref: VPR]] (its [[ref: council]]), an [[ref: ecosystem]] (its controller corporation, the [[ref: EGA]]) or a [[ref: corporation]] (its own group of members): each decides through the group mechanism of the chain, at its level.

[[def: governance framework, GF]]:
~ A set of rules that bind the parties of a [[ref: VPR]] ([[ref: NGF]]), of an [[ref: ecosystem]] ([[ref: EGF]]) or of a [[ref: corporation]] ([[ref: CGF]]), anchored on the ledger as versions and documents ([GovernanceFrameworkVersion](#governanceframeworkversion)).

[[def: governance framework acceptance, governance framework acceptances]]:
~ The recorded act by which a party bound by a [[ref: governance framework]] accepts a version of it. Required before the party acts under that framework. See [[GF-CHECK]](#gf-check-governance-framework-acceptance-checks).

[[def: governance proposal, governance proposals]]:
~ A proposal of the [[ref: council]] group carrying one or more messages, voted by the member corporations and executed by the [[ref: council account]] when the council's decision policy is met ([Network Governance](#network-governance)).

[[def: grantor, grantors]]:
~ A role an [[ref: entity]] is granted by an [[ref: ecosystem]] for operating its [[ref: ecosystem]].

[[def: group, groups]]:
~ A Cosmos SDK `x/group` on-chain membership group with an associated decision policy. Each [[ref: corporation]] is realized as a group whose group policy account is the corporation's `policy_address` (see [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation)).

[[def: holder, holders]]:
~ A role an [[ref: entity]] performs by holding one or more [[ref: verifiable credentials]] of a [[ref: credential schema]], of which it is usually the [[ref: subject]], and presenting them to [[ref: verifiers]].

[[def: indexer, indexers]]:
~ A service that follows the transactions and the events of a [[ref: VPR]] and serves its current state, its history and its [[ref: exchange records]] to [[ref: verifiable services]] and [[ref: verifiable user agents]].

[[def: issuer, issuers]]:
~ A role an [[ref: entity]] performs by issuing credentials of a given [[ref: credential schema]] to [[ref: holders]]. Depending on the issuer onboarding mode of the schema, the role is granted by the [[ref: ecosystem]] or by an [[ref: issuer grantor]] and recorded by an `ISSUER` `Accreditation` entry, or is open to any [[ref: corporation]] (`OPEN`), which then needs no entry.

[[def: issuer grantor, issuer grantors]]:
~ A role under a [[ref: credential schema]], held through an `ISSUER_GRANTOR` `Accreditation` entry, whose holder validates and revokes the [[ref: issuers]] of the schema.

[[def: issuer reference, issuer references]]:
~ In a `CredentialIssuance` or `CredentialPresentation` transaction, what designates the issuer of the credential: the id of an `ISSUER` `Accreditation` entry of the issuer (`issuer_accreditation_id`) or, when the issuer holds no [[ref: active accreditation]] for the schema, the id of its [[ref: verifiable service entry]] (`issuer_vs_id`). Exactly one of the two is given. The fees of the issuer's branch are routed by it ([[MOD-AC-QRY-4]](#mod-ac-qry-4-find-beneficiaries)).

[[def: JSON Schema, json schema, json schemas, JSON Schemas]]:

~ A schema for JSON documents, as defined by [JSON Schema](https://json-schema.org/); the `json_schema` of a [[ref: credential schema]] is one, written for draft 2020-12 ([[MOD-CS-MSG-1]](#mod-cs-msg-1-create-credential-schema)).

[[def: linked-vp]]:
~ A presentation of a [[ref: verifiable credential]] as specified in [LINKED-VP](https://identity.foundation/linked-vp/).

[[def: main fiat currency]]:
~ The ISO-4217 currency, fixed at genesis, in which the VPR denominates its fiat-fixed values; fiat amounts are stored in its minor unit. See [GlobalVariables](#globalvariables).

[[def: native denom]]:
~ Native token of a [[ref: VPR]], example: uvna.

[[def: network fee, network fees]]:
~ The fee a [[ref: transaction]] pays in [[ref: native denom]] for its execution, its gas limit times the [[ref: network gas price]]. See [[NET-FEE-2]](#net-fee-2-required-fee).

[[def: network gas price]]:
~ The price of one unit of gas, a network parameter in the [[ref: main fiat currency]], the same for every validator and every block of an [[ref: epoch]]. See [[NET-FEE-1]](#net-fee-1-network-gas-price).

[[def: network governance framework, NGF]]:
~ The [[ref: governance framework]] of the [[ref: VPR]] itself, which binds its validators, its [[ref: governance proposals]] and its participants network-wide. See [[NGG]](#ngg-genesis-network-governance-framework).

[[def: onboarding process]]:
~ A process run by [[ref: applicants]] that want to, for a specific [[ref: credential schema]], be an [[ref: issuer grantor]], a [[ref: verifier grantor]], an [[ref: issuer]], a [[ref: verifier]], or simply hold a verifiable credential linked to the [[ref: credential schema]]. A successful onboarding process creates or renews the [[ref: applicant]]'s `Accreditation` entry.

[[def: participant, participants]]:
~ An entity that is recognized by one or several ecosystem(s) in a [[ref: VPR]].

[[def: participation, participations]]:
~ A service entry taking part in a [[ref: credential schema]] in a role: the triple (`vs_id`, `schema_id`, `role`) that keys its [ParticipationTrustDeposit](#participationtrustdeposit) and groups its `Accreditation` entries, successive or concurrent; a participation outlives its entries, and the ecosystem's sanctions apply to it.

[[def: query]]:
~ A read-only action that perform some reading in a [[ref: VPR]] and returns value.

[[def: resolver, resolvers]]:
~ A component that performs trust resolution on an identifier, as the [[ref: VT spec]] defines it, for its own decisions or for others. It reads the VPR through an [[ref: indexer]], and learns that an identifier needs a new resolution from the event of [[MOD-AC-MSG-15]](#mod-ac-msg-15-trigger-resolver).

[[def: sponsor, sponsors, sponsorship, sponsored corporation]]:
~ A [[ref: corporation]] that pays the fund movements and, optionally, the [[ref: network fees]] of another corporation, the sponsored corporation, under a `Sponsorship` entry. See [Sponsored Corporations](#sponsored-corporations).

[[def: subject, subjects]]:
~ A thing about which claims are made. Example subjects include human beings, animals, things, and organization, a [[ref: DID]]...

[[def: transaction, transactions]]:
~ An action that modifies the ledger of a [[ref: VPR]] and which execution requires transaction fees.

[[def: transaction fees]]:
~ The [[ref: network fees]] required to execute a [[ref: transaction]] in a [[ref: VPR]]: its gas limit times the [[ref: network gas price]], in [[ref: native denom]] ([[NET-FEE-2]](#net-fee-2-required-fee)).

[[def: transition window, transition windows]]:
~ The period during which a former identifier remains acceptable to trust resolution after it was replaced: from the transaction that replaced it to the `transition_until` of the event of that transaction. An identifier is replaced by its rotation ([[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier)), or for an ecosystem by its move to another verifiable service entry ([[MOD-ES-MSG-2]](#mod-es-msg-2-update-ecosystem)). The VPR stores no transition window: it is known from the event, and the [[ref: VT spec]] defines what a former identifier remains acceptable for.

[[def: trust deposit, trust deposits]]:
~ The [[ref: trust unit]] balance of a [[ref: corporation]], its trust guarantee and the basis of its trust score; it can be slashed but never withdrawn. See [TrustDeposit](#trustdeposit).

[[def: trust fee, trust fees]]:
~ Fees paid by a [[ref: participant]] that are distributed to other [[ref: participants]].

[[def: trust unit, trust units, TU, TUs]]:
~ A non-transferable, non-convertible accounting unit, the only balance a [[ref: trust deposit]] holds. Trust units are minted when a deposit-bound amount of [[ref: native denom]] is spent, at the current [[ref: trust unit peg value]], and are used only to compute trust scores.

[[def: trust unit peg value, tu_peg_value]]:
~ The value of one [[ref: trust unit]] in the [[ref: main fiat currency]], a protocol index that declines every [[ref: epoch]]. See [Trust Unit Index](#trust-unit-index).

[[def: validator]]:
~ A role an [[ref: entity]] performs by participating in onboarding processes with [[ref: applicants]] in order to register them as [[ref: issuer grantor]], [[ref: verifier grantor]], [[ref: issuer]] or [[ref: verifier]] of a [[ref: credential schema]], or to deliver a verifiable credential to them. This is the meaning of the word in this specification, except in the rules on network governance, network fees and distribution, which speak of the validators of the network: the members of its validator set, which produce its blocks.

[[def: verifiable credential, verifiable credentials]]:
~ A verifiable credential as defined in [[spec-norm:VC-DATA-MODEL]].

[[def: verifiable identifier, VID, VIDs]]:
~ A digital identifier bound to cryptographic key material, so that another party can verify control of the identifier and resolve it to keys and, when in public use, to endpoint addresses. Defined by the [Trust Spanning Protocol (TSP) Specification](https://trustoverip.github.io/tswg-tsp-specification/). A [[ref: DID]] is a VID. In this version, the identifiers registered in a [[ref: VPR]] are DIDs ([VerifiableService](#verifiableservice)).

[[def: verifiable public registry, VPR, VPRs]]:
~ A public, decentralized, ledger-based network that stores [[ref: ecosystems]], their [[ref: credential schemas]] and the [[ref: credential schema accreditations]] of their participants, and that charges and rewards participants for their use of it. This specification defines a VPR.

[[def: verifiable service, verifiable services, VS, VSs]]:
~ A service, identified by a resolvable [[ref: DID]] that can be deployed anywhere by its owner, and that conforms to the [[ref: VT spec]] and has a resolvable proof of trust. See [[ref: VT Spec]].

[[def: verifiable service entry, verifiable service entries]]:
~ A `VerifiableService` entry: the registration of a [[ref: VID]] in a [[ref: VPR]], owned by a single [[ref: corporation]], that every other entity binding that identifier (`Corporation`, `Ecosystem`, `Accreditation`) references by `vs_id`. See [VerifiableService](#verifiableservice).

[[def: Verifiable Trust Specification, Verifiable Trust Spec, VT Specs, VT Spec]]:
~ The specification that defines Verifiable Services, Verifiable User Agents and trust resolution over a VPR. See [Verifiable Trust Specification](https://verana-labs.github.io/verifiable-trust-spec/).

[[def: verifiable user agent, verifiable user agents, VUA, VUAs]]:
~ A user agent that accesses [[ref: verifiable services]] and enforces the trust rules of the [[ref: VT spec]], such as a wallet. See [[ref: VT spec]].

[[def: verifier, verifiers]]:
~ A role an [[ref: entity]] performs by verifying credentials of a given [[ref: credential schema]]. Depending on the verifier onboarding mode of the schema, the role is granted by the [[ref: ecosystem]] or by a [[ref: verifier grantor]] and recorded by a `VERIFIER` `Accreditation` entry, or is open without an entry: to any [[ref: corporation]] (`OPEN`), or to any corporation whose service holds a credential that the schema names (`CREDENTIAL`).

[[def: verifier grantor, verifier grantors]]:
~ A role under a [[ref: credential schema]], held through a `VERIFIER_GRANTOR` `Accreditation` entry, whose holder validates and revokes the [[ref: verifiers]] of the schema.

[[def: verifier reference, verifier references]]:
~ In a `CredentialPresentation` transaction, what designates the verifier: the id of its `VERIFIER` `Accreditation` entry for the schema (`verifier_accreditation_id`) or, when it holds no [[ref: active accreditation]] for the schema, the id of its [[ref: verifiable service entry]] (`verifier_vs_id`). Exactly one of the two is given.

[[def: VS account, VS accounts]]:
~ The [[ref: account]] that a [[ref: VS]] signs VPR messages with, recorded as `vs_account` on its [[ref: verifiable service entry]]. See [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks).

## Naming Conventions

### In this spec

- For clarity, Camel Case is used for naming Modules, Entities, Objects, etc.

### In Implementations

- All APIs MUST return valid JSON.
- All JSON content MUST use Snake Case for object, attribute... names.
- Object attributes and Json Content in general can be returned in any order.

## Features of a Verifiable Public Registry (VPR)

### Ecosystem Management

*This section is non-normative.*

In a [[ref: VPR]], any [[ref: corporation]] can create an `Ecosystem` entry to represent an [[ref: ecosystem]] it controls. Each `Ecosystem` entry provides, at a minimum:

- a registered [[ref: verifiable service entry]] for the ecosystem's identifier (a [[ref: DID]] it controls);
- its [[ref: ecosystem governance framework]] document(s);
- its [[ref: credential schemas]].

The Verifiable Public Registry (VPR) is agnostic to the specific DID methods used. Trust resolution is performed externally, outside the VPR, allowing flexibility and interoperability across ecosystems.

```plantuml

@startuml
scale max 800 width
 
object "Ecosystem" as tra #3fbdb6 {
    ecosystem identifier (service entry)
    ecosystem credential schemas
    ecosystem governance framework docs
}

@enduml

```

### Credential Schemas and Accreditations

*This section is non-normative.*

[[ref: Credential schemas]] are created and managed by the [[ref: corporation]] controlling each [[ref: ecosystem]]. Each [[ref: Credential schema]] includes, at a minimum:

- A **JSON Schema** that defines the structure of the corresponding [[ref: verifiable credential]].
- A **declaration** of what credentials of this schema are for and how agents handle them (see [CredentialSchema](#credentialschema)):
  - a **SubjectKind**: `SERVICE` or `PERSON`;
  - a **PresentationMode**, for service credentials: `PUBLIC`, `ON_REQUEST` or `ON_APPROVAL`;
  - a single **CredentialFormat**: `W3C_JSONLD`, `ANONCREDS`, `SD_JWT` or, for persons, `MDOC`;
  - a **CredentialAnchoring**: `NO_DIGEST`, `DIGEST` or `REVOCABLE_DIGEST`.
- An **IssuerOnboardingMode** for **issuance policy**, which determines how `ISSUER` `Accreditation` entries are created. Modes include:
  - `OPEN`: any [[ref: corporation]] issues without an entry, and can self-create an `ISSUER` entry.
  - `ECOSYSTEM_ONBOARDING_PROCESS`: `ISSUER` Accreditations are created directly by the controlling [[ref: ecosystem]] through an [[ref: onboarding process]].
  - `GRANTOR_ONBOARDING_PROCESS`: `ISSUER` Accreditations are created by one or several [[ref: issuer grantor]](s) — participants accredited to onboard issuers for the credential schema of this [[ref: ecosystem]] — selected by the [[ref: ecosystem]] through an [[ref: onboarding process]].
- A **VerifierOnboardingMode** for **verification policy**, which determines how `VERIFIER` `Accreditation` entries are created. Modes include:
  - `OPEN`: any [[ref: corporation]] verifies without an entry, and can self-create a `VERIFIER` entry.
  - `CREDENTIAL`: any [[ref: corporation]] whose service holds a credential of one of the schemas listed in `verifier_credential_schema_ids` verifies without an entry, and can self-create a `VERIFIER` entry, as under `OPEN`.
  - `ECOSYSTEM_ONBOARDING_PROCESS`: `VERIFIER` Accreditations are created directly by the controlling [[ref: ecosystem]] through an [[ref: onboarding process]].
  - `GRANTOR_ONBOARDING_PROCESS`: `VERIFIER` Accreditations are created by one or several [[ref: verifier grantor]](s) — participants accredited to onboard verifiers for the credential schema of this [[ref: ecosystem]] — selected by the [[ref: ecosystem]] through an [[ref: onboarding process]].
- A **HolderOnboardingMode** for **holder policy**, which determines how `HOLDER` `Accreditation` entries are created. Modes include:
  - `ISSUER_ONBOARDING_PROCESS`: `HOLDER` Accreditations are created for holders through an [[ref: onboarding process]] validated by the [[ref: issuers]].
  - `NO_ONBOARDING_PROCESS`: no onboarding process runs on the VPR for holders. A holder that wants to obtain credentials from an [[ref: issuer]] does not require an `Accreditation` entry in the VPR; the issuer still decides whom it issues to.
- An **Accreditation tree** that defines the roles and relationships involved in managing the schema’s lifecycle. Each `Accreditation` entry in the tree can define business rules; see [Business Models](#business-models) below.

```plantuml

@startuml
scale max 800 width
 
package "Example Credential Schema Accreditation Tree" as cs {

    object "Ecosystem A" as tr #3fbdb6 {
        role: ECOSYSTEM (Root)
        did:example:ecosystemA
    }
    object "Issuer Grantor B" as ig {
        role: ISSUER_GRANTOR
        did:example:igB
    }
    object "Issuer C" as issuer #7677ed  {
        role: ISSUER
        did:example:iC
    }
    object "Verifier Grantor D" as vg {
        role: VERIFIER_GRANTOR
        did:example:vgD
    }
    object "Verifier E" as verifier #00b0f0 {
        role: VERIFIER
        did:example:vE
    }

    object "Holder Z " as holder #FFB073 {
        role: HOLDER
        did:example:vZ
    }
}



tr --> ig : creates schema accreditation
ig --> issuer : creates schema accreditation

tr --> vg : creates schema accreditation
vg --> verifier : creates schema accreditation

issuer --> holder: creates schema accreditation

@enduml

```

Accreditation roles are defined in the table below:

| **Accreditation Role**   | **Description**                                                  |
|-----------------------|------------------------------------------------------------------|
| **Ecosystem**    | Create and control [[ref: ecosystems]] and credential schemas. Recognize other participants by validating them onto the schema (creating their `Accreditation` entries).        |
| **Issuer Grantor**    | Participant that holds a grantor accreditation and validates the `ISSUER` `Accreditation` entries of candidate issuers.                   |
| **Verifier Grantor**  | Participant that holds a grantor accreditation and validates the `VERIFIER` `Accreditation` entries of candidate verifiers.               |
| **Issuer**            | Can issue credentials of this schema.                            |
| **Verifier**          | Can request presentation of credentials of this schema.          |
| **Holder**            | Holds credentials of this schema. A `HOLDER` `Accreditation` entry is the relationship the issuer validated, which bounds the trust in the credentials issued to that holder. |

Example of a JSON Schema credential schema:

```json
{
  "$id": "vpr:verana:VPR_ID:cs:VPR_CREDENTIAL_SCHEMA_ID", // ignored: set by the VPR to vpr:verana:<vpr id>:cs:<id>
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ExampleCredential",
  "description": "ExampleCredential using JsonSchema",
  "type": "object",
  "properties": {
    "credentialSubject": {
      "type": "object",
      "properties": {
        "id": {
          "type": "string",
          "format": "uri"
        },
        "firstName": {
          "type": "string",
          "minLength": 0,
          "maxLength": 256
        },
        "lastName": {
          "type": "string",
          "minLength": 1,
          "maxLength": 256
        },
        "expirationDate": {
          "type": "string",
          "format": "date"
        },
        "birthDate": {
          "type": "string",
          "format": "date"
        },
        "countryOfResidence": {
          "type": "string",
          "minLength": 2,
          "maxLength": 2
        }
      },
      "required": [
        "id",
        "lastName",
        "birthDate",
        "expirationDate",
        "countryOfResidence"
      ]
    }
  }
}
```

To participate in an [[ref: ecosystem]] and assume a role associated with a specific [[ref: credential schema]]:

- if the schema is `OPEN` for issuance and/or verification: a [[ref: corporation]] that sends exchange transactions under it needs a registered `Corporation` entry in the [[ref: VPR]] and a registered verifiable service entry for its identifier (a Verifiable User Agent, which sends no exchange transaction and belongs to no corporation, needs no entry; a service that verifies with zero fees and no digest to anchor sends no transaction either, but the holder still checks it against its corporation's entries, [[ref: VT spec]]); an `Accreditation` entry is optional under `OPEN` (an issuer self-creates one to declare fees, either party to bind its participation with a window) (see [CredentialSchema](#credentialschema)).

- if the schema requires an onboarding process for the role (an issuance mode other than `OPEN`, a verification mode other than `OPEN` and `CREDENTIAL`): a [[ref: corporation]] needs a registered `Corporation` entry in the [[ref: VPR]] and completes an [[ref: onboarding process]] to obtain its `Accreditation` entry; under `CREDENTIAL`, a verifier needs no entry but its service holds a credential of one of the listed schemas.

The [[ref: onboarding process]] involves two parties:

- The [[ref: applicant]] — the [[ref: corporation]] requesting an `Accreditation` entry for a credential schema within the ecosystem.
- The [[ref: validator]] — a corporation that already holds an `Accreditation` entry for the same credential schema and has been delegated authority to validate applicants and create new `Accreditation` entries.

Running an [[ref: onboarding process]] **typically involves the payment of [[ref: trust fees]]**. The [[ref: trust fee]] amount to be paid by the [[ref: applicant]] is defined in the [[ref: validator]]'s `Accreditation` entry:

```plantuml

@startuml
scale max 800 width
 
package "Pay per validation Fee Structure" as cs {

    object "Ecosystem A - Credential Schema Root Accreditation" as tr #3fbdb6 {
        did:example:ecosystemA
        Grantor applicant validation cost: 100 VNA
    }
    object "Issuer Grantor B - Credential Schema Accreditation" as ig {
        did:example:igB
        Issuer applicant validation cost: 100 VNA
    }
    object "Issuer C - Credential Schema Accreditation" as issuer #7677ed  {
        did:example:iC
        Holder applicant validation cost: 1 VNA
    }
    object "Verifier Grantor D -  Credential Schema Accreditation" as vg {
        did:example:vgD
        Verifier applicant validation cost: 20 VNA
    }
    object "Verifier E - Credential Schema Accreditation" as verifier #00b0f0 {
        did:example:vE
    }

    object "Holder Z - Credential Schema Accreditation" as holder #FFB073 {
        role: HOLDER
    }
}

tr --> ig : creates schema accreditation
ig --> issuer : creates schema accreditation
issuer --> holder: creates schema accreditation
tr --> vg : creates schema accreditation
vg --> verifier : creates schema accreditation

@enduml

```

### Corporation Management

*This section is non-normative.*

A [[ref: corporation]] is the VPR-level entity that represents an authority acting in the registry. A `Corporation` carries VPR-specific attributes — the [[ref: verifiable service entry]] of its identifier, a [[ref: corporation governance framework]] (CGF), and lifecycle metadata — and is anchored on-chain by a `policy_address` account that signs on its behalf. The `Corporation` entry has its own `id`; the entities it owns point to it through `corporation_id`, or through the [[ref: verifiable service entries]] it owns.

A corporation interacts with the VPR in two independent ways:

- as the **controller** of ecosystems: the corporation owns the `Ecosystem` entries and manages each ecosystem's [[ref: EGF]], its [[ref: credential schemas]] and the root `ECOSYSTEM` `Accreditation` entries of those schemas;
- as the **owner** of `Accreditation` entries in ecosystems, its own or others': the corporation acts as `ISSUER`, `VERIFIER`, `ISSUER_GRANTOR`, `VERIFIER_GRANTOR` or `HOLDER` for [[ref: credential schemas]] of those ecosystems.

A corporation can act in either way, in both, or in neither.

```plantuml

@startuml
scale max 800 width

object "Corporation X" as corpX #FFD580 {
  did:example:corpX
}

' Ecosystems controlled by Corporation X
object "Ecosystem A" as eA #3fbdb6 {
  did:example:eA
}
object "Ecosystem B" as eB #3fbdb6 {
  did:example:eB
}

' Ecosystems where Corporation X is just a participant
object "Ecosystem C" as eC #3fbdb6 {
  did:example:eC
}
object "Ecosystem D" as eD #3fbdb6 {
  did:example:eD
}

' Corporation X's Accreditation entries
object "ISSUER Accreditation\n(Ecosystem C, Schema #1)" as pC #7677ed
object "VERIFIER Accreditation\n(Ecosystem D, Schema #1)" as pD #00b0f0
object "HOLDER Accreditation\n(Ecosystem A, Schema #2)" as pA #FFB073

corpX --> eA : controls
corpX --> eB : controls

corpX --> pC : owns
corpX --> pD : owns
corpX --> pA : owns

pC ..> eC : in
pD ..> eD : in
pA ..> eA : in

@enduml

```

The same `Corporation` entry is the single entry point for the corporation's governance (the CGF), authorization delegation (via `DelegateAuthorization` to one or more `delegate` accounts), and trust-deposit accounting (`TrustDeposit`). See the [Corporation Module](#corporation-module) for the methods that manage `Corporation` entries.

A corporation that must not hold [[ref: native denom]] itself (a public entity, for example) can be **sponsored** by another corporation: the sponsor's `policy_address` then funds the sponsored corporation's escrows, exchange payments, slash repayments and, optionally, its network fees, while every `Accreditation` entry, trust unit, slash debt and authorization remains the sponsored corporation's own. See [Sponsored Corporations](#sponsored-corporations).

### DID Indexing

*This section is non-normative.*

The registry of [[ref: verifiable service entries]] and `Accreditation` entries is the foundation for building **searchable indexes of [[ref: verifiable services]] and the verifiable metadata they expose**. Indexers follow the registration, rotation and accreditation events of the VPR, resolve each service identifier (currently a [[ref: DID]], extensible in the future), verify that the service is a [[ref: verifiable service]], and extract its verifiable metadata — most notably the credentials presented through [[ref: linked-vp]] — together with the [[ref: ecosystem]] memberships, [[ref: credential schema]] accreditations, and [[ref: trust deposit]] level associated with the controlling [[ref: corporation]].

Unlike a traditional web index, this index is **trust-typed**: every entry carries cryptographically verifiable claims about *what* the service is, *who* operates it, and *under which governance frameworks* it is accredited. This unlocks a class of discovery use cases that traditional search engines cannot serve.

#### AI agent discovery

AI agents are first-class consumers of the index. Before delegating a task or accepting a connection, an agent needs to find counterparts whose **presented credentials match the capabilities required for the interaction**. Querying the index, an AI agent can:

- find [[ref: verifiable services]] qualified for a specific task — for example, a payment processor accredited in a given jurisdiction, a KYC issuer recognized by a target [[ref: ecosystem]], or an MCP-style service whose owner holds a recognized organization credential;
- discover other AI agents whose credentials prove the right scope, authority, or owner;
- restrict the search to a specific [[ref: ecosystem]] or to services that comply with a chosen [[ref: credential schema]];
- rank candidates by [[ref: trust deposit]] size, accreditations held, slashing history, or credential freshness, in order to bias selection toward parties with stronger economic accountability.

Because every indexed claim is anchored in the [[ref: VPR]], an AI agent can verify a counterpart end-to-end *before* initiating the interaction, avoiding spoofed services and unaccredited issuers.

#### Verifiable User Agent content discovery

[[ref: Verifiable user agents]] (VUAs) — such as social browsers, agentic browsers, or CDN-aware clients — use the index to **find content and services that are compatible with the user's context**: the credentials the user holds, the [[ref: ecosystems]] the user trusts, the jurisdictions and languages that apply, and the schemas that the user's wallet can satisfy.

Typical VUA queries include:

- *"Show only services accredited under ecosystem X"* — filter by [[ref: ecosystem]] membership.
- *"Show services that accept the credentials currently in my wallet"* — match the holder's credentials against each [[ref: VS]]'s expected presentations.
- *"Show issuers of schema Y operating in jurisdiction Z"* — combine [[ref: credential schema]] accreditations with corporation metadata.
- *"Show services my user has previously interacted with successfully"* — combine the index with the VUA's local history.

The result is a feed of [[ref: VSs]] for which a proof of trust can be displayed to the user *before* connection, in line with the VUA enforcement obligations defined in this spec and in the [[ref: VT Spec]].

#### Other consumers

The same index serves additional consumers:

- **Trust-aware and traditional, form-based search engines**, which can return ordinary links to [[ref: VSs]] enriched with verifiable trust signals (issuer accreditations, [[ref: ecosystem]] memberships, [[ref: trust deposit]] level).
- **Ecosystem controllers and governance authorities**, which use the index to monitor accredited issuers, verifiers, and grantors, observe schema adoption across [[ref: ecosystems]], and detect rogue or expired accreditations.
- **Auditors, regulators, and compliance tools**, which rely on the index to map the supply chain of trust behind a given service or credential, and to verify that participants are still in good standing.
- **Analytics and reputation services**, which combine indexed metadata with on-chain history (trust-deposit movements, slashing events, exchange volumes) to produce reputational signals at the [[ref: corporation]] level.

#### Indexing pipeline


```plantuml

@startuml
scale max 1000 width

object "VPR events\n(service entries, accreditations)" as didd
object "Crawler" as crawler #3fbdb6
object "Index" as index #3fbdb6

object "VS #1" as dts1 #7677ed
object "VS #2" as dts2 #7677ed

object "AI agent" as aiagent #ffb347
object "VUA" as browser #00b0f0
object "Search engine" as search #d3d3d3
object "Governance /\nAudit / Analytics" as gov #f5b7b1

object "User" as user

didd <|-- crawler : follow registration and\naccreditation events
crawler --|> dts1 : resolve DID, fetch linked-vps,\nindex verifiable metadata
crawler --|> dts2 : resolve DID, fetch linked-vps,\nindex verifiable metadata
crawler --|> index : create / update index

aiagent --|> index : query (find counterparts\nby credentials presented)
browser --|> index : query (find content\ncompatible with user context)
search --|> index : query (enrich links\nwith trust signals)
gov --|> index : query (monitor accreditations,\naudit, build reputation)

user <|-- browser : show feed of\nverifiable services
user <|-- search : show enriched\nsearch results
@enduml

```

### Business models

#### Trust Deposit

*This section is non-normative.*

In a [[ref: VPR]], each [[ref: corporation]] is associated with a [[ref: trust deposit]], which holds [[ref: trust units]] (TU).

The trust deposit is automatically funded through transactions involving **trust operations**, such as onboarding processes, credential issuance, or presentation: each time a deposit-bound amount of [[ref: native denom]] is spent, the [[ref: native denom]] is routed to the [[ref: distribution pool]] and the equivalent trust units, computed at the current [[ref: trust unit peg value]], are minted to the corporation's trust deposit. No [[ref: native denom]] is ever held in reserve: trust units are **not collateralized**. The [[ref: native denom]] can be paid by a [[ref: sponsor]] on the corporation's behalf; the trust units are always minted to the corporation that performs the trust operation, never to its sponsor.

The trust deposit is fundamental to the **proof of trust** mechanism of the [[ref: Verifiable Trust Specification]], and it operates as follows:

- The more a [[ref: corporation]] uses the [[ref: VPR]], the more its [[ref: trust deposit]] grows.
- **Trust is a subscription**: because the [[ref: trust unit peg value]] declines each [[ref: epoch]] by `tu_decay_rate`, a static deposit loses fiat value over time. The trust score therefore reflects **recent** paid usage: it is paid for through the registry, cannot be transferred or acquired from another party, and fades if not maintained.
- **network-level penalties**: If a participant violates the [[ref: NGF]] or engages in **fraudulent activity**, their **trust deposit may be partially or fully slashed** by the [[ref: VPR]]'s governance authority. The debt is recorded in [[ref: main fiat currency]] at the **mint-time cost basis** of the slashed trust units — what was originally paid for them, not their decayed value: trust scores decay, **liabilities do not**, and misbehavior costs the same whether the deposit was funded yesterday or a year ago.
- **ecosystem-level penalties**: If a participant operates within an ecosystem (e.g., as a [[ref: grantor]], [[ref: issuer]], [[ref: verifier]], or [[ref: holder]],...) and **fails to comply** with that ecosystem’s governance framework (EGF), the **trust units attributed to the offending participation** (service entry, schema, role) can be slashed by the corresponding [[ref: ecosystem governance authority]], or by a validator above it in the `Accreditation` tree ([[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)).
- While a slash debt is unrepaid, the slashed participation (ecosystem slash) or every participation of the corporation (network slash) is **barred**: its entries are not active and no new trust units can be minted to it. The debt is recorded on the slashed [ParticipationTrustDeposit](#participationtrustdeposit) or [TrustDeposit](#trustdeposit) entry, at the mint-time cost basis. Repayment is made in [[ref: native denom]] worth that cost basis at current rates, and **restores the slashed trust units** at their decayed current value: the gap between the basis paid and the value restored is the penalty premium, and restoring trust costs **more tokens when the token is cheap**.
- A slash can also **exclude**, by decision of the ecosystem controller (a participation) or of network governance (a corporation), never of a validator ancestor: the participation, or the whole corporation, stays barred after repayment until the exclusion is lifted, and everything it issued or validated resolves as untrusted while the exclusion stands ([[ref: VT spec]]). A debt alone withdraws nothing from the past.
- Holding a large trust deposit **does not grant governance rights** in the [[ref: VPR]]: participants who generate high transaction volume **cannot gain control** over the governance of the [[ref: VPR]] solely through usage or deposit size. Nor does staking: a VPR is governed by its [[ref: council]] ([Network Governance](#network-governance)).

This system ensures that participation in the trust ecosystem is backed by economic accountability, reinforcing the integrity, governability and verifiability of the [[ref: VPR]].

#### Why Trust Deposits Are Non-Withdrawable

*This section is non-normative.*

A [[ref: trust deposit]] cannot be withdrawn. This is structural, not merely a policy choice:

- **Trust units are not money.** Trust units are non-transferable and non-convertible; the [[ref: native denom]] spent to mint them was distributed or burned through the [[ref: distribution pool]] and is not held in reserve. There is no redemption path, and therefore **no run risk**.
- **Lasting accountability to the ecosystem.** A trust deposit is bound to the ecosystems it was accumulated in. Choosing to stop using an ecosystem does not release a participant from its obligations toward it — a participant cannot simply walk away and harm the ecosystem because they no longer need it. Since the accumulated trust units cannot be moved or cashed out, the participant remains economically accountable: any harmful behavior can still be slashed, lowering their trust score and creating a fiat-fixed repayment obligation.
- **Recurring demand instead of locked value.** Trust decay makes trust a subscription: keeping a trust score requires ongoing paid activity, which creates recurring demand for the token that scales with adoption — rather than a one-time locked amount that could be gamed through exit-and-rejoin timing.

#### Onboarding Process Trust Fees

*This section is non-normative.*

We've explained in the [Credential Schemas and Accreditations](#credential-schemas-and-accreditations) section above what is an onboarding process.

The table below summarizes the possible combinations of applicants and validators:

| Payee → Payer ↓  | Ecosystem                      | Issuer Grantor                        | Verifier Grantor                    | Issuer                              | Verifier | Holder                                  |
|------------------|-------------------------------------|---------------------------------------|-------------------------------------|-------------------------------------|----------|-----------------------------------------|
| Issuer Grantor   | renewable subscription (1)          |                                       |                                     |                                     |          |                                         |
| Verifier Grantor | renewable subscription (2)          |                                       |                                     |                                     |          |                                         |
| Issuer           | renewable subscription (3)          | renewable subscription (1)            |                                     |                                     |          |                                         |
| Verifier         | renewable subscription (4)          |                                       | renewable subscription (2)          |                                     |          |                                         |
| Holder           |                                     |                                       |                                     | renewable subscription  (5)         |          |                                         |

- (1): if *issuer onboarding mode* is set to GRANTOR_ONBOARDING_PROCESS.
- (2): if *verifier onboarding mode* is set to GRANTOR_ONBOARDING_PROCESS.
- (3): if *issuer onboarding mode* is set to ECOSYSTEM_ONBOARDING_PROCESS.
- (4): if *verifier onboarding mode* is set to ECOSYSTEM_ONBOARDING_PROCESS.
- (5): if *holder onboarding mode* is set to ISSUER_ONBOARDING_PROCESS.

Onboarding process is started by the applicant.

*Example of a candidate [[ref: issuer]] ([[ref: applicant]]) that would like to obtain an `ISSUER` `Accreditation` entry for a credential schema of an ecosystem, validated by a [[ref: validator]] that holds an `ISSUER_GRANTOR` `Accreditation` entry:*

```plantuml
scale max 800 width
actor "Applicant\n(issuer candidate)\nAccount" as ApplicantAccount 
actor "Applicant\n(issuer candidate)\nVUA" as ApplicantVS 

actor "Validator\n(issuer grantor)\nVS" as ValidatorVS
actor "Validator\n(issuer grantor)\nAccount" as ValidatorAccount

participant "Verifiable Public Registry" as VPR #3fbdb6

ApplicantAccount --> VPR: start onboarding process with Validator
VPR <-- VPR: create applicant Accreditation entry\n(onboarding_state = PENDING)
ApplicantAccount <-- VPR: applicant Accreditation entry created
ApplicantVS --> ValidatorVS: connect to the validator VS, VerifiableService[validator_accreditation.vs_id].vid,\nby establishing a trusted channel bound to the applicant's identifier
ApplicantVS <-- ValidatorVS: trusted channel established.
ApplicantVS --> ValidatorVS: I want to proceed with applicant_accreditation.id=...
ValidatorVS --> ValidatorVS: load applicant Accreditation with this id, verify validator_accreditation_id refers to me\nand that VerifiableService[applicant_accreditation.vs_id].vid is the identifier the channel authenticated
ApplicantVS <-- ValidatorVS: you control the applicant's identifier, I trust you.
note over ApplicantVS, ValidatorVS #EEEEEE: (*optional*) repeat the following until tasks completed
ApplicantVS <-- ValidatorVS: Are you a legitimate issuer?\nProve it, by filling forms, sending documents...
ApplicantVS --> ValidatorVS: perform requested tasks...
note over ApplicantVS, ValidatorVS #EEEEEE: tasks completed
ApplicantVS <-- ValidatorVS: You are a legitimate candidate. I'll now finalize your `ISSUER` `Accreditation` entry.
ValidatorAccount --> VPR #3fbdb6: set applicant_accreditation.onboarding_state to VALIDATED\n(finalize the `ISSUER` `Accreditation` entry)
VPR --> ValidatorAccount: Receive trust fees.
ApplicantVS <-- ValidatorVS: notify `ISSUER` `Accreditation` entry validated for your service entry.\nIt can now issue credentials of this schema.
```

The **total amount** paid by the applicant consists of:

- The validation [[ref: trust fees]] defined in the validator's `Accreditation` entry (the one acting as the validator in the onboarding process), **plus**
- an additional amount equal to the `trust_deposit_rate` of that validation [[ref: trust fees]] (the applicant's deposit-bound amount), **plus**
- [[ref: network fees]] (not part of the escrowed amount).

While the onboarding process is PENDING, both the validation fees **and** the deposit-bound amount are **held in the escrow account**: no trust units are minted and nothing enters the [[ref: distribution pool]]. If the process is cancelled, or the entry under renewal is revoked or slashed, the escrowed amount is refunded as-is: refunds exist only at the escrow level; trust deposits themselves are never freed.

Example, using 5% for `trust_deposit_rate` and validation fees of 100 VNA:

```plantuml

@startuml
scale max 1200 width
 


package "Applicant" as issuer #7677ed {
    object "A Account" as issuera {
         \t-105 VNA
    }
}

object "Escrow Account" as escrow {
    \t100 VNA validation fees
    \t+5 VNA deposit-bound
}

issuera -r-> escrow: \t+105 VNA


@enduml

```

Upon completion of the onboarding process (VALIDATED), **the escrow is settled** as follows:

- the validator receives its validation fees minus their deposit-bound portion (`trust_deposit_rate`) **directly in its account**;
- the deposit-bound amounts — `trust_deposit_rate` of the validation fees for the validator, plus the applicant's surcharge — are converted: [[ref: trust units]] are minted to the validator's and the applicant's trust deposits at the current [[ref: trust unit peg value]], and the corresponding [[ref: native denom]] is routed to the [[ref: distribution pool]].

```plantuml

@startuml
scale max 1200 width

package "Issuer Grantor B (validator)" as ig {
    object "IG Account" as iga {
        \t+95 VNA
    }
    object "IG Trust Deposit" as igtd {
        \tmint TU worth 5 VNA
    }
}
package "Applicant" as a #7677ed {
    object "A Trust Deposit" as atd {
        \tmint TU worth 5 VNA
    }
}
object "Escrow Account" as escrow
object "Distribution Pool" as pool #cccccc



escrow -r-> iga: \t+95 VNA
escrow --> pool: \t+10 VNA (deposit-bound)
pool ..> igtd: \tmint
pool ..> atd: \tmint

@enduml

```

#### "Pay-Per" trust fees

*This section is non-normative.*

**Pay-per-issuance** and **pay-per-verification** [[ref: trust fees]] are defined **on each `Accreditation` entry** for each role within the ecosystem. Fees are priced in the credential schema's pricing asset — a COIN (e.g. the [[ref: native denom]] or a stablecoin) or a FIAT currency; [[ref: trust units]] are **not** a pricing asset. In the examples below, the schema prices fees in VNA (the native denom).

```plantuml

@startuml
scale max 800 width
 
package "Ecosystem #A - Credential Schema #1" as cs {

    object "Ecosystem #A - Credential Schema #1 Root Accreditation" as tr #3fbdb6 {
        did:example:ecosystemA
        issuance cost: 2 VNA
        verification cost: 3 VNA
    }
    object "Issuer Grantor #B - Credential Schema #1 Accreditation" as ig {
        did:example:igB
        issuance cost: 1 VNA
        verification cost: 1.5 VNA
    }
    object "Issuer #C - Credential Schema #1 Accreditation" as issuer #7677ed  {
        did:example:iC
        verification cost: 5 VNA
    }
    object "Verifier Grantor #D - Credential #1 Schema Accreditation" as vg {
        did:example:vgD
        verification cost: 0.5 VNA
    }
    object "Verifier #E - Credential Schema #1 Accreditation" as verifier #00b0f0 {
        did:example:vE
    }
}



tr --> ig : creates schema accreditation
ig --> issuer : creates schema accreditation

tr --> vg : creates schema accreditation
vg --> verifier : creates schema accreditation

@enduml

```

[[ref: Corporations]] acting as **issuers** or **verifiers** for a given credential schema **may be required to pay trust fees** based on the schema's configuration and `Accreditation` tree.

If trust fee payment is required, or the schema sets a presentation validity period, or the verifier anchors the presentation digest, or a credential of a schema whose `credential_anchoring` is DIGEST or REVOCABLE_DIGEST is issued (its digest is anchored through the issuance transaction), the entity **must execute a transaction** in the [[ref: VPR]] to pay the appropriate [[ref: trust fees]] **before issuing or verifying a credential**, else the holder will not accept the operation.

Key Points for "Pay-Per" Business Models

- For a given credential schema, the **ecosystem** and its participants may define **pay-per-issuance** (or **pay-per-verification**) [[ref: trust fees]] on their respective `Accreditation` entries.

- In such cases, an issuer (or verifier), with or without an `Accreditation` entry, **must pay**:
  - the corresponding **issuance** (or **verification**) trust fees for each involved `Accreditation` entry along the `Accreditation` tree;
  - an additional amount equal to the `trust_deposit_rate` of the calculated trust fees, which is deposit-bound: minted as [[ref: trust units]] to the **payer's [[ref: trust deposit]]**;
  - (optional) an amount equal to the `vua_reward_rate` of the calculated trust fees, used to **reward the Verifiable User Agent** of the peer: paid to the vendor that issued its User Agent credential, at the rate that vendor declares on its `ISSUER` entry, at most `GlobalVariables.vua_reward_rate`.

Fee Distribution Model

Trust fees are **consistently distributed** across participants:

- A portion defined by `trust_deposit_rate` of each payee's share is deposit-bound: it is minted as [[ref: trust units]] to the **payee's trust deposit** and the corresponding [[ref: native denom]] is routed to the [[ref: distribution pool]].
- The remaining portion is **transferred directly to the payee's account** — ordinary flow-through revenue, neither burned nor restricted.

:::note
Agents that implement the [[ref: VT spec]] **must verify** that the ISSUER or VERIFIER has fulfilled the required trust fee payment, or has recorded the required [[ref: exchange record]], a `CredentialIssuance` or a `CredentialPresentation` transaction, whenever [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance) or [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation) requires one (fees greater than 0, a `presentation_validity_period` greater than 0, a presentation digest to anchor, or the issuance of a credential of an anchored schema).  
If not, they **must reject** the issuance or verification request.

:::

Distribution example for the issuance by `ISSUER` #C of a credential, using the `Accreditation` tree above, 5% for `trust_deposit_rate` and 5% for `vua_reward_rate`. Total fees along the tree: 2 + 1 = 3 VNA; the issuer pays 3 × (1 + 0.05 + 0.05) = 3.30 VNA. Deposit-bound amounts (payer surcharge and 5% of each payee share, the VUA issuer's included) total 0.3075 VNA, routed to the [[ref: distribution pool]] with the equivalent trust units minted to each party's deposit.

```plantuml

@startuml
scale max 800 width
 

package "Ecosystem #A" as tr #3fbdb6 {
    object "E Account" as tra {
         \t+1.9 VNA
    }
    object "E Trust Deposit" as trtd {
         \tmint TU worth 0.1 VNA
    }
}

package "Issuer Grantor #B" as ig {
    object "IG Account" as iga {
        \t+0.95 VNA
    }
    object "IG Trust Deposit" as igtd {
        \tmint TU worth 0.05 VNA
    }
}
package "Issuer #C" as issuer #7677ed {
    object "I Account" as issuera {
         \t-3.30 VNA
    }
    object "I Trust Deposit" as issuertd {
         \tmint TU worth 0.15 VNA
    }

}

package "VUA Issuer" as ua {
    object "UA Account" as uaa {
         \t+0.1425 VNA
    }
    object "UA Trust Deposit" as uatd {
        \tmint TU worth 0.0075 VNA
    }

}

object "Distribution Pool" as pool #cccccc {
    \t+0.3075 VNA (deposit-bound)
}

issuera -r-> tr: \t+2 VNA

issuera -r-> ig: \t+1 VNA

issuera -d-> ua: \t+0.15 VNA

issuera --> pool:  \t+0.15 VNA

@enduml

```

Distribution example for the verification by `VERIFIER` #E of a credential issued by `ISSUER` #C, using the `Accreditation` tree above, 5% for `trust_deposit_rate` and 5% for `vua_reward_rate`. Total fees along the tree: 3 + 0.5 + 1.5 + 5 = 10 VNA; the verifier pays 10 × 1.10 = 11 VNA. Deposit-bound amounts total 1.025 VNA, routed to the [[ref: distribution pool]] with the equivalent trust units minted to each party's deposit.

```plantuml

@startuml
scale max 800 width
 

package "Ecosystem #A" as tr #3fbdb6 {
    object "E Account" as tra {
         \t+2.85 VNA
    }
    object "E Trust Deposit" as trtd {
         \tmint TU worth 0.15 VNA
    }
}

package "Issuer Grantor #B" as ig {
    object "IG Account" as iga {
        \t+1.425 VNA
    }
    object "IG Trust Deposit" as igtd {
        \tmint TU worth 0.075 VNA
    }
}
package "Issuer #C" as issuer #7677ed {
    object "I Account" as issuera {
         \t+4.75 VNA
    }
    object "I Trust Deposit" as issuertd {
         \tmint TU worth 0.25 VNA
    }

}
package "Verifier Grantor #D" as vg {
    object "VG Account" as vga {
        \t+0.475 VNA
    }
    object "VG Trust Deposit" as vgtd {
        \tmint TU worth 0.025 VNA
    }

}
package "Verifier #E" as verifier #00b0f0 {
    object "V Account" as verifiera {
        \t-11 VNA
    }
    object "V Trust Deposit" as verifiertd {
        \tmint TU worth 0.5 VNA
    }

}
package "VUA Issuer" as ua {
    object "UA Account" as uaa {
         \t+0.475 VNA
    }
    object "UA Trust Deposit" as uatd {
        \tmint TU worth 0.025 VNA
    }

}

object "Distribution Pool" as pool #cccccc {
    \t+1.025 VNA (deposit-bound)
}


verifiera -r-> tr: \t+3 VNA

verifiera -r-> vg: \t+0.5 VNA

verifiera -r-> ig: \t+1.5 VNA

verifiera -d-> issuer: \t+5 VNA

verifiera -d-> ua: \t+0.5 VNA

verifiera --> pool:  \t+0.5 VNA

@enduml

```

## Governance of a VPR

*This section is non-normative.*

The [[ref: NGF]] defines the governance rules that apply to a [[ref: VPR]]; it is anchored on the ledger like every governance framework ([GovernanceFrameworkVersion](#governanceframeworkversion), [[NGG]](#ngg-genesis-network-governance-framework)).

The [[ref: council]], a group of member corporations ([Network Governance](#network-governance)), is responsible for **enforcing these rules** and, when necessary, **applying financial sanctions** to participants who violate the rules.

:::note
**Ecosystem Governance Frameworks (EGFs)** operate **independently** from the [[ref: NGF]].

While the **network governance framework** defines the global rules for operating the Verifiable Public Registry (e.g., trust deposits, fee distribution, slashing conditions), each **ecosystem** must define its own **EGF** to govern roles, accreditations, credential policies, and compliance within its specific domain.

This separation ensures that ecosystems remain autonomous and can tailor governance to their unique needs, within the network-level rules of the [[ref: NGF]], which bind every participant.
:::

## Data model

For simplicity, the data model is presented using an **object-relational structure**. However, this representation may not be optimal for all implementation scenarios.

Implementors are responsible for **adapting the data model** to suit their chosen architecture.  
For example, a **key-value store** may be more appropriate for a **ledger-based implementation** than a relational model.

```plantuml

@startuml
scale max 800 width

entity "Ecosystem" as tr {
  *id: uint64
  +created: timestamp
  +archived: boolean
  +active_version: int
  acceptance_deadline: timestamp
  +language: string
}

entity "Corporation" as corp {
  *id: uint64
  +created: timestamp
  +active_version: int
  +accepted_ngf_version: int
  acceptance_deadline: timestamp
  +language: string
  sponsor_corporation_id: uint64
}

entity "EcosystemAcceptance" as eacc {
  *ecosystem_id: uint64
  *corporation_id: uint64
  +version: int
  +accepted: timestamp
}

entity "GovernanceFrameworkVersion" as gfv {
  *id: uint64
  +created: timestamp
  +version: integer
  active_since: timestamp
}

entity "GovernanceFrameworkDocument" as gfd {
  *id: uint64
  +created: timestamp
  +language: string
  +url: string
  +digest_sri: string
}


entity "CredentialSchema" as cs {
  *id: uint64
  +created: timestamp
  +archived: boolean
  +json_schema: string
  +issuer_grantor_accreditation_validity_period: number
  +verifier_grantor_accreditation_validity_period: number
  +issuer_accreditation_validity_period: number
  +verifier_accreditation_validity_period: number
  +holder_accreditation_validity_period: number
  verifier_credential_schema_ids: uint64[]
  presentation_validity_period: duration
  +pricing_asset: string
  +digest_algorithm: string
  root_accreditation_ids: uint64[]
}



enum "IssuerOnboardingMode" as iom {
  OPEN
  GRANTOR_ONBOARDING_PROCESS
  ECOSYSTEM_ONBOARDING_PROCESS
}

enum "VerifierOnboardingMode" as vom {
  OPEN
  GRANTOR_ONBOARDING_PROCESS
  ECOSYSTEM_ONBOARDING_PROCESS
  CREDENTIAL
}

enum "HolderOnboardingMode" as hom {
  ISSUER_ONBOARDING_PROCESS
  NO_ONBOARDING_PROCESS
}
enum "SubjectKind" as subjectkind {
  SERVICE
  PERSON
}
enum "PresentationMode" as presentationmode {
  PUBLIC
  ON_REQUEST
  ON_APPROVAL
}
enum "CredentialFormat" as credentialformat {
  W3C_JSONLD
  ANONCREDS
  SD_JWT
  MDOC
}
enum "CredentialAnchoring" as credentialanchoring {
  NO_DIGEST
  DIGEST
  REVOCABLE_DIGEST
}


entity "(SDK) Account" as account {
}

enum "MsgType" as msgtype {
  UpdateCorporation
  CreateEcosystem
  UpdateEcosystem
  ArchiveEcosystem
  AddGovernanceFrameworkDocument
  IncreaseActiveGovernanceFrameworkVersion
  CreateCredentialSchema
  UpdateCredentialSchema
  ArchiveCredentialSchema
  StartOnboarding
  RenewOnboarding
  ValidateOnboarding
  WithdrawOnboardingRequest
  CreateRootAccreditation
  SetAccreditationEffectiveUntil
  RevokeAccreditation
  RecordCredentialIssuance
  SlashParticipationTrustDeposit
  SelfCreateAccreditation
  TriggerResolver
  RepaySlash
  GrantDelegateAuthorization
  RevokeDelegateAuthorization
  StoreDigest
  RevokeDigest
  RegisterVerifiableService
  UpdateVerifiableService
  SetParticipationExclusion
  RevokeSponsorship
  AcceptGovernanceFrameworkVersion
  AcceptCorporationGovernanceFramework
  RecordCredentialPresentation
}

entity "DelegateAuthorization" as dauthz {
   expiration: timestamp
   period: duration
   accepted_cgf_version: int
}

entity "VsAccountBudget" as vsbudget {
   expiration: timestamp
}

entity "VerifiableService" as vs {
  *id: uint64
  +vid: string
  reserved_vid: string
  period: duration
  +created: timestamp
}

entity "DenomAmount" as da {
  denom: string
  amount: number
}

enum "PricingAssetType" as pricingassettype {
  COIN
  FIAT
}

entity "ExchangeRate" as xr {
  *id: uint64
  +base_asset: string
  +quote_asset: string
  +rate: uint64
  +rate_scale: uint32
  +anchor_rate: uint64
  +anchor_epoch: uint64
  +updated: timestamp
  +expires: timestamp
  +validity_duration: duration
  +state: boolean
}

entity "FeeGrant" as fg {
  expiration: timestamp
  period: duration
}

entity "Sponsorship" as sp {
  +covers_fees: boolean
  expiration: timestamp
  period: duration
  +created: timestamp
}

entity "ExchangeRateAuthorization" as xrauthz {
   +expiration: timestamp
   min_interval: duration
   max_deviation_bps: uint32
}


entity "Accreditation" as csp {
  *id: uint64
  +created: timestamp
  effective_from: timestamp
  effective_until: timestamp
  +validation_fees: number
  +issuance_fees: number
  +verification_fees: number
  onboarding_exp: timestamp
  +onboarding_last_state_change: timestamp
  +onboarding_fees: number
  +onboarding_deposit: number
  onboarding_summary_digest: bytes
  +issuance_fee_discount: number
  +verification_fee_discount: number
  vua_reward_rate: decimal
}

entity "EcosystemBar" as ebar {
  *ecosystem_id: uint64
  *corporation_id: uint64
}

entity "ParticipationTrustDeposit" as pdep {
  *(vs_id, schema_id, role)
  +tu: decimal
  +fiat_cost: decimal
  +unrepaid_slash: decimal
  +unrepaid_fiat: decimal
  +slash_count: number
  +excluded: boolean
}


enum "OnboardingState" as valstate {
  PENDING
  VALIDATED
}

entity "Digest" as digest {
  *digest: bytes
  +created: timestamp
  revoked: timestamp
  expires: timestamp
}

enum "AccreditationRole" as cspt {
  ISSUER
  VERIFIER
  ISSUER_GRANTOR
  VERIFIER_GRANTOR
  ECOSYSTEM
  HOLDER
}


entity "GlobalVariables" as gv {
  +credential_schema_schema_max_size: number
  +credential_schema_issuer_grantor_accreditation_validity_period_max_days: number
  +credential_schema_verifier_grantor_accreditation_validity_period_max_days: number
  +credential_schema_issuer_accreditation_validity_period_max_days: number
  +credential_schema_verifier_accreditation_validity_period_max_days: number
  +credential_schema_holder_accreditation_validity_period_max_days: number
  +credential_schema_presentation_validity_period_max_days: number
  +accreditation_max_entries_per_participation: number
  +trust_deposit_rate: decimal
  +main_fiat_currency: string
  +tu_peg_value_genesis: decimal
  +tu_decay_rate: decimal
  +epoch_length: duration
  +vua_reward_rate: decimal
  +validator_node_budget: decimal
  +validator_target_uptime: decimal
  +validator_min_uptime: decimal
  +council_budget: decimal
  +foundation_budget: decimal
  +foundation_account: account
  +vna_holder_max_yield_rate: decimal
  +unbonding_period: duration
  +bonding_enabled: boolean
  +vna_total_supply: number
  +twap_window: duration
  +vs_account_fee_period: duration
  +corporation_creation_fee: number
  +ecosystem_creation_fee: number
  +credential_schema_creation_fee: number
  +digest_creation_fee: number
  +vs_creation_fee: number
  +gf_document_creation_fee: number
  +vid_rotation_max_transition: duration
  +vs_max_published_credentials: number
  +vs_max_document_size: number
  +network_gas_price: decimal
  ngf_acceptance_deadline: timestamp
  +gf_acceptance_grace_min: duration
  +vpr_id: string
  +max_gas_per_msg_type: map<string, number>
}

entity "TrustDeposit" as td {
  +tu: decimal
  +fiat_cost: decimal
  +unrepaid_slash: decimal
  +unrepaid_fiat: decimal
  +slash_count: number
  +excluded: boolean
}


corp --o fg: grantor_corporation_id
account --o fg: grantee
fg o-- "0..n" msgtype: msg_types
fg "1" --- "0..n" da: spend_limit
fg "1" --- "0..n" da: remaining_spend

corp --o sp: sponsor_corporation_id
corp --o sp: sponsored_corporation_id
sp o-- "0..n" msgtype: msg_types
corp o-- "0..1" corp: sponsor_corporation_id
sp "1" --- "0..n" da: spend_limit
sp "1" --- "0..n" da: remaining_spend
sp "1" --- "0..n" da: fee_spend_limit

xrauthz o-- xr: xr_id
xrauthz o-- account: feeder

xr o-- pricingassettype: base_asset_type
xr o-- pricingassettype: quote_asset_type

cs o-- pricingassettype: pricing_asset_type 
cs o-- subjectkind: subject_kind
cs o-- presentationmode: presentation_mode
cs o-- credentialformat: credential_format
cs o-- credentialanchoring: credential_anchoring
cs o-- iom: issuer_onboarding_mode
cs o-- vom: verifier_onboarding_mode
cs o-- hom: holder_onboarding_mode

corp --o dauthz: corporation_id
account --o dauthz: delegate
dauthz o-- "0..n" msgtype: msg_types

vs "1" --- "0..1" vsbudget: vs_id
vs o-- "0..n" msgtype: msg_types

csp o-- cspt: role
csp o-- cs: schema_id
cs o-- "0..2" csp: root_accreditation_ids
csp o-- "0..1" csp: validator_accreditation_id
cs o-- tr: ecosystem_id



dauthz "1" --- "0..n" da: spend_limit
dauthz "1" --- "0..n" da: remaining_spend

vsbudget "1" --- "0..n" da: spend_limit
vs "1" --- "0..n" da: fee_spend_limit
vsbudget "1" --- "0..n" da: remaining_spend

tr "1" --- "0..n" gfv: versions (ecosystem_id)
corp "1" --- "0..n" gfv: versions (corporation_id)
gv "1" --- "0..n" gfv: network_governance_framework_versions
gfv "1" --- "1..n" gfd: documents
tr "1" --- "0..n" eacc: ecosystem_id
corp "1" --- "0..n" eacc: corporation_id
tr "1" --- "0..n" ebar: ecosystem_id
corp "1" --- "0..n" ebar: corporation_id
ebar o-- "1..n" pdep: participations

account "1" --- "1" corp : policy_address


corp --o vs: corporation_id
account --o vs: vs_account
account --o gv: council_account
vs --o corp: vs_id
vs --o tr: vs_id
vs --o csp: vs_id
account --o csp: onboarding_funding_account

valstate --o csp: onboarding_state
corp --o td: corporation_id
pdep o-- "0..n" csp: accreditation_ids
vs --o pdep: vs_id
cs --o pdep: schema_id
pdep o-- cspt: role
vs --o digest: vs_id
cs --o digest: schema_id

@enduml

```

### Identifier conventions

Unless otherwise stated, every entity's `id` field is:

- a server-assigned, strictly monotonically increasing `uint64`;
- globally unique within the entity class (the entity's primary key);
- assigned at the entity's creation by the corresponding Create-* Msg, and immutable thereafter;
- never reused after deletion: if a new entry is later created for the same logical referent (e.g. a new `Accreditation` entry for the same participation after the previous one was revoked), it is a brand-new entry with a brand-new `id`; the previous `id` is never re-issued.

Clients MAY rely on `id` ordering as a deterministic cursor for keyset pagination.

Several entities deviate from this convention and document their own key scheme explicitly: `Digest` (bytes PK on its `digest` content), `TrustDeposit` (single-field PK on `corporation_id`), `DelegateAuthorization` (composite PK on `(corporation_id, delegate)`), `ParticipationTrustDeposit` (composite PK on `(vs_id, schema_id, role)`), `Sponsorship` (composite PK on `(sponsor_corporation_id, sponsored_corporation_id)`), `VsAccountBudget` (single-field PK on `vs_id`), `FeeGrant` (composite PK on `(grantor_corporation_id, grantee)`), `EcosystemAcceptance` and `EcosystemBar` (composite PK on `(ecosystem_id, corporation_id)`), and `ExchangeRateAuthorization` (composite PK on `(xr_id, feeder)`). In every case the `(key)` annotation on a field marks the entity's primary key.

**Indexes.** Besides primary keys, the VPR maintains only the lookups its checks need: `Corporation` by `policy_address` ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check), on every delegable message), `VerifiableService` by identifier string, `vid` or `reserved_vid` ([VID ownership](#vid-ownership)) and by `vs_account` ([[MOD-DE-MSG-5-2]](#mod-de-msg-5-2-set-vs-account-authorization-basic-checks)), and nothing on `Accreditation`: the current entries of a participation are listed on its [ParticipationTrustDeposit](#participationtrustdeposit) (`accreditation_ids`), which the sibling checks and the exchange guards read by key, and the deposits of a service entry are a key-prefix scan ([[MOD-AC-QRY-1]](#mod-ac-qry-1-list-accreditations)). Lookups that would need an index over a large entity are replaced by a few ids kept on the parent, as the root entries of a schema (`CredentialSchema.root_accreditation_ids`). Every other way of finding entries, by corporation, by schema, by validator, by state or by time, is a function of an [[ref: indexer]]. A query of this specification adds no state and scans no entity: it reads by primary key, by key prefix or by one of these three indexes. A secondary index entry costs as much state as the row it points to. Receipts are not state at all: an [[ref: exchange record]] ([CredentialIssuance](#credentialissuance), [CredentialPresentation](#credentialpresentation)) exists only as the event of its transaction. Composite primary keys serve the remaining lookups: `DelegateAuthorization` by (`corporation_id`, `delegate`), `EcosystemAcceptance` and `EcosystemBar` by (`ecosystem_id`, `corporation_id`), `FeeGrant` by (`grantor_corporation_id`, `grantee`), `Sponsorship` by (`sponsor_corporation_id`, `sponsored_corporation_id`), `ParticipationTrustDeposit` by (`vs_id`, `schema_id`, `role`), whose sanctions every guard reads by key. Entities that stay few, `Ecosystem`, `CredentialSchema` and `ExchangeRate` (looked up by its asset pair), are scanned by the checks that need them. `GovernanceFrameworkVersion` and `GovernanceFrameworkDocument` entries are found through their owner (`ecosystem_id`, `corporation_id`, or the list `GlobalVariables.network_governance_framework_versions`) and their version or language, a lookup an implementation realizes with a key prefixed by the owner. The expiry sweeps of `Accreditation` and `Digest` entries keep time-bucketed queues: schedules, not lookups.

**Renewing balances in queries.** The balance of an entry that renews by cycle is reset by the first check that follows the end of the cycle, not at the end of the cycle itself: `DelegateAuthorization` ([[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks) step 2), `VsAccountBudget` ([[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) step 5) and `Sponsorship` ([[FUND-CHECK-1]](#fund-check-1-debit)). A query that returns such an entry MUST return it as that check would leave it at the block time of the query: when the cycle has ended, `remaining_spend` is `spend_limit` and `expiration` is the end of the cycle that the check would open. The query writes nothing. A client thus never reads an exhausted balance and a past date for an account that can spend in full. The fee budgets (`FeeGrant`, the fee allowance of a VS account, the `fee_spend_limit` of a sponsorship) are read through the `x/feegrant` allowance query, which returns the stored period: after the end of a cycle it shows the former balance and a past `period_reset` until the next draw.

**Events.** The VPR stores current state only: an entry that expires or is revoked is deleted, and no entity keeps its own history. History is read from the transactions and from the events they emit, which indexers keep. A method that creates, changes or deletes an entry MUST therefore emit an event that carries the key of each entry it wrote or deleted and every value it computed that its message does not carry (an id it assigned, a timestamp, an amount it converted or derived); the values the message carries are read from the transaction that carries it. A method executed through a proposal, of the group of a corporation or of the council, is the exception: the executing transaction carries the id of the proposal, not the message, so the event of the method MUST also carry the values of its parameters. The same holds for the operations that no message carries, the end-of-block deletions and the closing of an [[ref: epoch]]. A method called by another method emits its own event unless the event of its caller carries the same values. The methods state the events on whose content trust resolution or accounting depends: the content they list is a minimum, to which this rule adds. The running balances a message consumes (the `remaining_spend` of an authorization, of a budget, of a fee grant or of a sponsorship, and the reset of their cycles) are not entries in the sense of this rule: they follow from the transactions.

### VID ownership

Every [[ref: VID]] known to the VPR is registered once, as a [VerifiableService](#verifiableservice) entry owned by a single `Corporation` (`VerifiableService.corporation_id`). The entities that bind an identifier, `Corporation` (`vs_id`), `Ecosystem` (`vs_id`) and `Accreditation` (`vs_id`), like `Digest` and `ParticipationTrustDeposit`, which key their rows by `vs_id`, never store the identifier string: they reference the entry, and MUST reference an entry owned by their own corporation (for a `Corporation`, by itself; an `Ecosystem` or an `Accreditation` stores no corporation of its own: the owner of the entry is its corporation). The **owner `Corporation`** of an identifier is therefore a total function given by the entry, and a `vs_id` reference is checked with a single lookup at every binding message: [[MOD-CO-MSG-2-2-1]](#mod-co-msg-2-2-1-update-corporation-basic-checks), [[MOD-ES-MSG-1-2-1]](#mod-es-msg-1-2-1-create-ecosystem-basic-checks) / [[MOD-ES-MSG-2-2-1]](#mod-es-msg-2-2-1-update-ecosystem-basic-checks), [[MOD-AC-MSG-1-2-1]](#mod-ac-msg-1-2-1-start-onboarding-basic-checks), [[MOD-AC-MSG-7-2-1]](#mod-ac-msg-7-2-1-create-root-accreditation-basic-checks) and [[MOD-AC-MSG-14-2-1]](#mod-ac-msg-14-2-1-self-create-accreditation-basic-checks).

Uniqueness is enforced on the identifier string wherever a string enters the registry, by [[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service), [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation) and [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service): at any block height, a string is held by at most one entry, as its `vid` or as its `reserved_vid`, and one lookup from a string to the entry that holds it serves every check. A reserved identifier is held, not used: it is the string a rotation will give the entry, placed there before the proposal that rotates is submitted, so that the proposal discloses nothing another corporation could register first ([[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier)). The VPR stores only these two strings. The former strings of an entry, and the [[ref: transition window]] during which each of them remains acceptable to trust resolution, are known from the events emitted at registration and rotation; indexers keep that history and apply the continuity rules of the [[ref: VT spec]]. An entry MAY be referenced by several `Ecosystem` and `Accreditation` entries of its owner and by the owner `Corporation` itself: one service, one identifier, many roles.

> Rationale: an identifier is attached to a single service and thus controlled by a single organization; two corporations claiming the same identifier anywhere in the registry is always an error or an attack. Registering the identifier once also gives off-chain consumers ([[ref: indexers]], [[ref: resolvers]], trust graphs) the owner function directly, lets a [[ref: VS]] exist in the registry before it holds any `Accreditation` entry, and makes identifier rotation ([[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier)) a change of one string instead of a re-creation of every entry that named it.

### VerifiableService

A [[ref: verifiable service entry]] (`VerifiableService`) registers a [[ref: VID]] in the VPR: who owns it, which account its [[ref: VS]] signs with, and what that account may do. Its [[ref: creation fee]] (`GlobalVariables.vs_creation_fee`) is paid at registration. It is the single place where an identifier string is stored; `Corporation`, `Ecosystem` and `Accreditation` entries reference it by `vs_id`. An entry MAY exist with no `Accreditation` entry at all: a registered service is indexable and can request trust resolution ([[MOD-AC-MSG-15]](#mod-ac-msg-15-trigger-resolver)) before, or without ever, taking a role in an ecosystem.

`VerifiableService`:

- `id` (uint64) (*mandatory*) (key): the id of this entry.
- `corporation_id` (uint64) (*mandatory*): id of the [[ref: corporation]] that owns the identifier. Set at registration and never changed.
- `vid` (string) (*mandatory*): the current identifier string. MUST, in this version, be a DID as defined by the DID syntax of [[spec-norm:DID-CORE]] ([DID Syntax](https://www.w3.org/TR/did/#did-syntax)): `did:`, a method name and a method-specific identifier, with no path, no query and no fragment (a DID URL is not a DID). It is at most 512 characters, its percent-encoded characters are written with upper-case hexadecimal digits, no letter, digit, `.`, `-` or `_` is percent-encoded, and `did` is written in lower case, so that one DID has one spelling as far as the syntax common to every DID goes. The form of the method-specific identifier is defined by each DID method, which [[spec-norm:DID-CORE]] requires to state its sensitivity and its normalization: a corporation registers a DID in the canonical form of its method, which the VPR does not verify. Identifiers are compared as strings: an equivalence that only a DID method defines (the case of a domain name, for instance) is not resolved by the VPR, and a registration gives no standing by itself, since trust comes from the credentials the service presents ([[ref: VT spec]]). No other entry holds it, as its `vid` or as its `reserved_vid` (see [VID ownership](#vid-ownership)). Changed only by [[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier), which swaps it with `reserved_vid` and emits the former value.
- `reserved_vid` (string) (*optional*): a second identifier string that the entry holds in reserve: the identifier its next rotation gives it, or the one its last rotation took from it. Same form as `vid`, and no other entry holds it, as its `vid` or as its `reserved_vid` (see [VID ownership](#vid-ownership)). It gives the entry no standing: the service is identified by `vid` alone, in every query and in trust resolution. Set, replaced or cleared by [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service), which charges `GlobalVariables.vs_creation_fee` for a new one; swapped with `vid` by [[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier). Null when the entry reserves none.
- `vs_account` (account) (*optional*): the [[ref: VS account]]: the account that the service identified by `vid` signs with, authorized to execute the entry's `msg_types` in the context of this entry and of every `Accreditation` entry that references it ([[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks)); null when none is set. One account MAY be the VS account of many entries of the same corporation; an entry has at most one. Set or replaced by [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service) when the message names it, and cleared only when the message asks for it (`clear_vs_account`): never by omission.
- `msg_types` ([MsgType](#msgtype)[]) (*optional*): the delegable message types `vs_account` is authorized to execute on behalf of the owner corporation in the context of this entry and of every `Accreditation` entry that references it ([[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks)). Permitted values: `RecordCredentialIssuance`, `RecordCredentialPresentation`, `ValidateOnboarding`, `StoreDigest`, `RevokeDigest`, `TriggerResolver`. Empty when the VS account is authorized for nothing. With `period` and `fee_spend_limit`, this is the VS account configuration of the entry: set with the VS account by [[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service), [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation) and [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service), changed only when the corporation changes it. The role-specific checks of each message decide what the VS account can actually do with a given `Accreditation` entry. What an operation changes, the running budget, is kept apart in [VsAccountBudget](#vsaccountbudget), so that consuming it never rewrites the entry.
- `period` (duration) (*optional*): length of the operation-budget cycle of the entry's [VsAccountBudget](#vsaccountbudget). Requires a budget. Does not apply to fees: the fee budget cycles on the network-wide `GlobalVariables.vs_account_fee_period`.
- `fee_spend_limit` (DenomAmount[]) (*optional*): the entry's **contribution** to the transaction fee allowance the corporation grants to `vs_account`: added to the per-period limit of that allowance, per `GlobalVariables.vs_account_fee_period`, when the configuration is set and subtracted when it is cleared or replaced ([[MOD-DE-MSG-5-5]](#mod-de-msg-5-5-adjust-vs-account-fee-allowance)). The allowance is per account: it pays the fees of every transaction `vs_account` signs with the corporation as granter, whichever entry the messages concern. Empty when the corporation does not pay the VS account's transaction fees; when set, every amount is strictly positive, the entry contributes to the allowance, and [[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks) accepts corporation-paid fees for messages executed in the context of this entry.
- `created` (timestamp) (*mandatory*): registration timestamp.

> Note: `vs_account` is an attribute of the identifier, not of a role: the [[ref: VS]] that controls the identifier performs every operation the identifier performs. The authorization configuration of its account (message types, spend limits, fee grant) is carried by the entry itself (`msg_types`, `period`, `fee_spend_limit`) and its [VsAccountBudget](#vsaccountbudget); the transaction fee allowance of the account is the sum of the contributions of the entries it is the VS account of ([[MOD-DE-MSG-5-5]](#mod-de-msg-5-5-adjust-vs-account-fee-allowance)).

### Corporation

A `Corporation` is the VPR-level entity representing an authority that acts in the registry. It references the [VerifiableService](#verifiableservice) entry of its identifier, carries a governance framework, and lifecycle attributes, and is anchored on-chain by a `policy_address` account that signs on its behalf. A Corporation can hold `Accreditation` entries in [[ref: ecosystems]], its own or others', and can itself be the controller of ecosystems.

`Corporation`:

- `id` (uint64) (*mandatory*) (key): the id of the Corporation.
- `policy_address` (account) (*mandatory*): the on-chain account that signs on behalf of this Corporation. MUST be **globally unique** across all `Corporation` entries (1:1): at any block height, no two `Corporation` entries MAY share the same `policy_address`. (The group policy account of the corporation's [[ref: group]], created by [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation) or at genesis.)
- `vs_id` (uint64) (*optional*): id of the [VerifiableService](#verifiableservice) entry of the Corporation's own identifier; null while the Corporation has named none. The referenced entry MUST be owned by this Corporation (`VerifiableService.corporation_id` = `id`), which makes it unique across `Corporation` entries, since only the owner may reference an entry. Set at creation by [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation) when it is given an identifier, which it then registers in the same transaction, and set or changed afterwards by [[MOD-CO-MSG-2]](#mod-co-msg-2-update-corporation): a Corporation MAY be created before the service that will carry its identifier exists. The identifier string itself is `VerifiableService.vid`; it is rotated through [[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier) (see [VID ownership](#vid-ownership)).
- `created` (timestamp) (*mandatory*): timestamp this Corporation has been created.
- `language` (string(17)) (*mandatory*): primary language tag ([BCP 47](https://www.rfc-editor.org/info/bcp47)) of this Corporation.
- `active_version` (int) (*mandatory*): active [[ref: CGF]] version.
- `accepted_ngf_version` (int) (*mandatory*): the version of the [[ref: NGF]] this Corporation accepted: the version in force at its creation ([[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation)), then every version it accepted through [[MOD-GF-MSG-3]](#mod-gf-msg-3-accept-governance-framework-version) with `network` true. Read by [[GF-CHECK-1]](#gf-check-1-network-governance-framework-acceptance).
- `acceptance_deadline` (timestamp) (*optional*): end of the grace period opened by the last activation of a [[ref: CGF]] version ([[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version)), during which the delegates of this Corporation that accepted a former version keep using their authorization ([[GF-CHECK-2]](#gf-check-2-corporation-governance-framework-acceptance-by-a-delegate)); null until the first activation after creation.
- `sponsor_corporation_id` (uint64) (*optional*): id of the [[ref: corporation]] elected as [[ref: sponsor]] by this Corporation ([[MOD-CO-MSG-4]](#mod-co-msg-4-set-sponsor)); null when the Corporation funds itself. The sponsorship is **active** only while a `Sponsorship` entry exists for (`sponsor_corporation_id`, `id`) and is not expired (see [[FUND-CHECK]](#fund-check-funding-account-resolution)).

> Note: every other VPR entity that points to a Corporation does so through `corporation_id` (uint64), the FK referencing `Corporation.id`. The `policy_address` is the on-chain identity that signs Msgs on behalf of the Corporation: the policy account of its [[ref: group]], whose members decide under its decision policy ([GOV-6](#network-governance)); it is never a single key or a multisig.

### Ecosystem

`Ecosystem`:

- `id` (uint64) (*mandatory*) (key): the id of the ecosystem.
- `vs_id` (uint64) (*mandatory*): id of the [VerifiableService](#verifiableservice) entry of the ecosystem's identifier. The referenced entry MUST be owned by the corporation that creates or updates the entry. MAY be shared with other `Ecosystem` entries of the same corporation (a single identifier MAY be the identifier of several ecosystems); the `Ecosystem` identity is its `id`. Set by [[MOD-ES-MSG-1]](#mod-es-msg-1-create-ecosystem) and changed by [[MOD-ES-MSG-2]](#mod-es-msg-2-update-ecosystem); the identifier string is rotated through [[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier). The corporation of an ecosystem is not stored: for an entry `ecosystem`, `ecosystem.corporation_id` denotes `VerifiableService[ecosystem.vs_id].corporation_id` throughout this specification (one lookup).
- `created` (timestamp) (*mandatory*): timestamp this Ecosystem has been created.
- `archived` (boolean) (*mandatory*): whether this Ecosystem is archived. Initialized to `false` at creation by [[MOD-ES-MSG-1-3]](#mod-es-msg-1-3-create-ecosystem-execution) and toggled by [[MOD-ES-MSG-3]](#mod-es-msg-3-archive-ecosystem). MUST never be null. Archiving is informational: it hides the entry from listings filtered by `only_active`, and no message refuses an archived ecosystem.
- `language` (string(17)) (*mandatory*): primary language tag ([BCP 47](https://www.rfc-editor.org/info/bcp47)) of this ecosystem.
- `active_version` (int): (*mandatory*) active governance framework version.
- `acceptance_deadline` (timestamp) (*optional*): end of the grace period opened by the last activation of an [[ref: EGF]] version ([[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version)), during which the corporations that accepted a former version keep acting in the ecosystem ([[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance)); null until the first activation after creation.

### GovernanceFrameworkVersion

A `GovernanceFrameworkVersion` represents a single version of an [[ref: EGF]], of a [[ref: CGF]] or of the [[ref: NGF]]. Its owning subject is identified by `ecosystem_id`, by `corporation_id`, or by neither: a version with no owner is a version of the network governance framework, listed in `GlobalVariables.network_governance_framework_versions`.

`GovernanceFrameworkVersion`:

- `id` (uint64) (*mandatory*) (key): the id of the GFV.
- `ecosystem_id` (uint64) (*conditional*): the id of the [[ref: ecosystem]] that controls this `GovernanceFrameworkVersion` entry; null for a [[ref: CGF]] or [[ref: NGF]] version.
- `corporation_id` (uint64) (*conditional*): id of the [[ref: corporation]] that controls this `GovernanceFrameworkVersion` entry; null for an [[ref: EGF]] or [[ref: NGF]] version.
- `created` (timestamp) (*mandatory*): timestamp this GovernanceFrameworkVersion has been created.
- `version` (int) (*mandatory*): version of this GF. MUST start at 1.
- `active_since` (timestamp) (*optional*): the datetime from which this version is valid.

> Constraint: at most one of `ecosystem_id` and `corporation_id` MAY be set; both null denotes the [[ref: NGF]].

### GovernanceFrameworkDocument

`GovernanceFrameworkDocument`

- `id` (uint64) (*mandatory*) (key): the id of the GFD.
- `gfv_id` (uint64) (*mandatory*): the id of the `GovernanceFrameworkVersion` entry.
- `created` (timestamp) (*mandatory*): timestamp this GovernanceFrameworkDocument has been created.
- `language` (string(17)) (*mandatory*): primary language tag ([BCP 47](https://www.rfc-editor.org/info/bcp47)) of this governance framework document.
- `url` (string(512)) (*mandatory*): URL where the document is published.
- `digest_sri` (string) (*mandatory*): digest_sri of the document.

> Constraint: a `GovernanceFrameworkVersion` has at most one document per language. Wherever this specification compares language tags, the case of ASCII letters is ignored, as [BCP 47](https://www.rfc-editor.org/info/bcp47) asks: `en-US` and `en-us` are one language. `language` is stored as it was sent when the entry was created, and a replacement of the document keeps it.

### EcosystemAcceptance

An `EcosystemAcceptance` records the [[ref: governance framework acceptance]] of the [[ref: EGF]] of an ecosystem by a corporation: the last version it accepted. One entry per (ecosystem, corporation) pair, written by [[MOD-GF-MSG-3]](#mod-gf-msg-3-accept-governance-framework-version) and read by [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance) on every act of the corporation in the ecosystem; the history of acceptances is the event stream of the message, served by indexers. The controller of the ecosystem has no entry.

`EcosystemAcceptance`:

- `ecosystem_id` (uint64) (*mandatory*) (key): the id of the [[ref: ecosystem]]. With `corporation_id`, forms the composite key.
- `corporation_id` (uint64) (*mandatory*) (key): the id of the accepting [[ref: corporation]].
- `version` (int) (*mandatory*): the last [[ref: EGF]] version accepted.
- `accepted` (timestamp) (*mandatory*): block time of the last acceptance.

### CredentialSchema

`CredentialSchema`:

**General Info**:

- `id` (uint64) (*mandatory*) (key): the id of the schema.
- `ecosystem_id` (uint64) (*mandatory*): the id of the ecosystem that controls this `CredentialSchema` entry.
- `created` (timestamp) (*mandatory*): timestamp this CredentialSchema has been created.
- `archived` (boolean) (*mandatory*): whether this CredentialSchema is archived. Initialized to `false` at creation by [[MOD-CS-MSG-1-3]](#mod-cs-msg-1-3-create-credential-schema-execution) and toggled by [[MOD-CS-MSG-3]](#mod-cs-msg-3-archive-credential-schema). MUST never be null. Archiving is informational: it hides the entry from listings filtered by `only_active`, and the only messages that refuse an archived schema are those naming it in `verifier_credential_schema_ids` ([[MOD-CS-MSG-1-2-1]](#mod-cs-msg-1-2-1-create-credential-schema-basic-checks)); a schema archived afterwards stays in the lists that name it.
- `json_schema` (string) (*mandatory*): JSON Schema used for issuing credentials based on this schema.
- `issuer_grantor_accreditation_validity_period` (number) (*mandatory*): number of days after which an issuer grantor `Accreditation` entry expires and must be renewed.
- `verifier_grantor_accreditation_validity_period` (number) (*mandatory*): number of days after which a verifier grantor `Accreditation` entry expires and must be renewed.
- `issuer_accreditation_validity_period` (number) (*mandatory*): number of days after which an issuer `Accreditation` entry expires and must be renewed.
- `verifier_accreditation_validity_period` (number) (*mandatory*): number of days after which a verifier `Accreditation` entry expires and must be renewed.
- `holder_accreditation_validity_period` (number) (*mandatory*): number of days after which a holder `Accreditation` entry expires and must be renewed.
- `issuer_onboarding_mode` (IssuerOnboardingMode) (*mandatory*): defines how accreditations are managed for issuers of this `CredentialSchema`. OPEN means anyone can issue credentials of this schema without an onboarding process: an issuer acts under its [VerifiableService](#verifiableservice) entry ([[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance)); the [ParticipationTrustDeposit](#participationtrustdeposit) of its participation, created by the first trust units minted on its payments, holds what the ecosystem can slash ([[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)); it MAY self-create an `ISSUER` entry ([[MOD-AC-MSG-14]](#mod-ac-msg-14-self-create-accreditation)) to declare the `verification_fees` and `validation_fees` it charges; GRANTOR_ONBOARDING_PROCESS means an onboarding process MUST be run between a candidate ISSUER and an ISSUER_GRANTOR in order to create an ISSUER entry; ECOSYSTEM_ONBOARDING_PROCESS means an onboarding process MUST be run between a candidate ISSUER and the ecosystem owner (ecosystem) of the `CredentialSchema` entry in order to create an ISSUER entry;
- `verifier_onboarding_mode` (VerifierOnboardingMode) (*mandatory*): defines how accreditations are managed for verifiers of this `CredentialSchema`. OPEN means any service can verify credentials of this schema without an onboarding process: a verifier acts under its [VerifiableService](#verifiableservice) entry ([[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation)); the [ParticipationTrustDeposit](#participationtrustdeposit) of its participation, created by the first trust units minted on its payments, holds what the ecosystem can slash; it MAY self-create a `VERIFIER` entry ([[MOD-AC-MSG-14]](#mod-ac-msg-14-self-create-accreditation)); CREDENTIAL means any service whose identifier is the subject of a valid credential of one of the schemas listed in `verifier_credential_schema_ids`, as established by the holder's trust resolution ([[ref: VT spec]]), can verify, under its service entry likewise; GRANTOR_ONBOARDING_PROCESS means an onboarding process MUST be run between a candidate VERIFIER and a VERIFIER_GRANTOR in order to create a VERIFIER entry; ECOSYSTEM_ONBOARDING_PROCESS means an onboarding process MUST be run between a candidate VERIFIER and the ecosystem owner (ecosystem) of the `CredentialSchema` entry in order to create a VERIFIER entry;
- `verifier_credential_schema_ids` (uint64[]) (*conditional*): ids of the `CredentialSchema` entries whose holders are authorized verifiers when `verifier_onboarding_mode` is CREDENTIAL; MUST be set, non-empty, iff the mode is CREDENTIAL. Each id MUST refer to a `CredentialSchema` entry whose `subject_kind` is SERVICE and whose `presentation_mode` is PUBLIC, so that a holder can establish the verifier's credential from its DID Document alone, before any exchange. The VPR stores the list and does not evaluate it; the holder does, per the [[ref: VT spec]]. Updatable through [[MOD-CS-MSG-2]](#mod-cs-msg-2-update-credential-schema); a change applies to the presentations that follow it.
- `holder_onboarding_mode` (HolderOnboardingMode) (*mandatory*): defines how accreditations are managed for holders of this `CredentialSchema`. ISSUER_ONBOARDING_PROCESS means an onboarding process MUST be run between a candidate HOLDER and an ISSUER in order to create a HOLDER entry; NO_ONBOARDING_PROCESS means no onboarding process runs on the VPR for holders: a holder needs no `Accreditation` entry, the issuer applies its own checks off the VPR (and thus an ISSUER cannot use the VPR to charge validation fees to candidate holders);
- `subject_kind` (SubjectKind) (*mandatory*): declares to whom credentials of this schema are issued. SERVICE: the subject is a software: a [[ref: VS]] identified by a [[ref: DID]], or an instance of a software such as a Verifiable User Agent (the User Agent credential identifies a running instance of a wallet software, not its user); the credential is held by that software. PERSON: the subject is a natural person, and the credential is held in the person's Verifiable User Agent (user wallet); a PERSON schema sets `holder_onboarding_mode` to NO_ONBOARDING_PROCESS, since a natural person holds no `Accreditation` entry. Immutable.
- `presentation_mode` (PresentationMode) (*conditional*): declares how a credential of this schema is made available to verifiers. MUST be set if `subject_kind` is SERVICE and MUST be null if `subject_kind` is PERSON (a person decides in its wallet what to present). PUBLIC: the credential is published by the holder service, and anyone can read it; reading a published credential is not a Credential Presentation: no exchange is recorded and no fees are computed, so the `verification_fees` of a PUBLIC schema's `Accreditation` entries SHOULD be 0, since they can never be collected. ON_REQUEST: the credential is not published; the holder service presents it, without an approval on its side, to a verifier authorized under the schema's `verifier_onboarding_mode`. ON_APPROVAL: as ON_REQUEST, after each request has been approved on the holder's side. The VPR stores this declaration and checks nothing else about it: what an agent does under each value is defined by [[VT-DECL-MODE]](https://verana-labs.github.io/verifiable-trust-spec/#vt-decl-mode-presentation-mode-of-service-credentials) of the [[ref: VT spec]]. Immutable.
- `credential_format` (CredentialFormat) (*mandatory*): the single format in which credentials of this schema are issued: W3C_JSONLD (W3C Verifiable Credentials in JSON-LD), ANONCREDS, SD_JWT, or MDOC (ISO/IEC 18013-5 mobile documents, `mso_mdoc`). MDOC is only allowed when `subject_kind` is PERSON. A PUBLIC credential is necessarily W3C_JSONLD, since it is published as a Linked Verifiable Presentation; the VPR accepts ANONCREDS and SD_JWT for a presented (non-published) service credential, for which selective disclosure or unlinkability can matter, as for the User Agent credential. The [[ref: VT spec]] can accept, in a given version, fewer combinations of `subject_kind`, `credential_format` and `credential_anchoring` than the VPR stores: agents apply its restrictions, which the VPR does not enforce. An ecosystem that needs the same claims in several formats creates one schema per format. Future versions of this specification MAY add values. Immutable.
- `credential_anchoring` (CredentialAnchoring) (*mandatory*): declares what the VPR holds of every credential of this schema. NO_DIGEST: no credential digest is anchored. DIGEST: the `CredentialIssuance` transaction carries the credential digest; its event gives the credential's effective issuance time and the entry it was issued under; nothing is written. REVOCABLE_DIGEST: as DIGEST, and the issuance transaction persists the digest as a [Digest](#digest) entry, revocable by the owner of the anchoring entry, by a grantor above the issuer's current entries or by the ecosystem controlling the schema ([[MOD-DI-MSG-2]](#mod-di-msg-2-revoke-digest)) and kept until the credential expires: the issuance transaction MUST give that expiry (`credential_valid_until`). MUST be DIGEST or REVOCABLE_DIGEST when `credential_format` is W3C_JSONLD and MUST be NO_DIGEST when it is ANONCREDS (a verifier never sees an AnonCreds credential, only a proof derived from it); the VPR accepts every value for SD_JWT and MDOC, subject to the restrictions of the [[ref: VT spec]] (see `credential_format`). [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance) requires the `credential_digest` unless the value is NO_DIGEST, and refuses one under NO_DIGEST. How the digest of each container is computed, when the issuer anchors it and how a credential is revoked under each value are defined by [[VT-DECL-ANCHOR]](https://verana-labs.github.io/verifiable-trust-spec/#vt-decl-anchor-credential-anchoring) of the [[ref: VT spec]]. Immutable.
- `presentation_validity_period` (duration) (*optional*): the duration in seconds during which a presentation of a credential of this schema is valid evidence of a verification; 0 means no reliance period and no digest requirement; the attribute is never null, an absent parameter at creation being stored as 0. MUST be 0 when `presentation_mode` is PUBLIC (published credentials are read, not presented, and produce no receipt). At most `GlobalVariables.credential_schema_presentation_validity_period_max_days` days (3,650 by default), a network governance parameter ([[MOD-CS-MSG-4]](#mod-cs-msg-4-update-module-parameters)). A value greater than 0 makes a `CredentialPresentation` transaction carrying the presentation digest mandatory for every presentation of a credential of the schema: [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation) reads the value in force at the block to require the digest. The end of the reliance period of a presentation is not stored: it is the block time of the exchange transaction that carried the presentation digest plus the value of this attribute in force at that time, computed by the parties, and by indexers from the schema's update history. Updatable through [[MOD-CS-MSG-2]](#mod-cs-msg-2-update-credential-schema): a change applies to the presentations that follow it and does not change the reliance period of the presentations already anchored; agents read the value in force at the time of the presentation. The legal effect of the period is stated by the ecosystem in its governance framework.
- `pricing_asset_type` (PricingAssetType) (*mandatory*): used asset for pricing business fees. Can be COIN (a token available on the VPR chain) or FIAT (fees are priced in a fiat currency; the fee itself is settled off-chain, while deposit-bound amounts and Verifiable User Agent rewards are settled on-chain in [[ref: native denom]] at the oracle rate). [[ref: Trust units]] are **not** a pricing asset: a decaying unit cannot label prices. Note that in all cases, deposit-bound amounts are always paid in [[ref: native denom]] and minted as [[ref: trust units]].
- `pricing_asset` (string) (*mandatory*): examples: COIN: `denom` `"uvna"`, `"ufoo"`, `"ibc/3A0F9C2E4E2A9B7D6F..."`, `"factory/verana1.../ueurv"`, FIAT: `"USD"`, `"GBP"`,... (multi-fiat pricing is supported; protocol-level accounting uses the [[ref: main fiat currency]]).
- `digest_algorithm` (string) (*mandatory*): algorithm used to compute the credential digests of credentials issued under this schema (when `credential_anchoring` is DIGEST or REVOCABLE_DIGEST) and the presentation digests anchored by [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation), as defined in [W3C VTCs: Determining Credential Issuance Time](https://verana-labs.github.io/verifiable-trust-spec/#w3c-vtcs-determining-credential-issuance-time). MUST be one of the lowercase tokens `sha384` or `sha512`. This attribute is immutable: it is set when the entry is created and cannot be updated (see [[MOD-CS-MSG-2-1]](#mod-cs-msg-2-1-update-credential-schema-parameters)).
- `root_accreditation_ids` (uint64[]) (*optional*): the root ECOSYSTEM `Accreditation` entries of this schema, in creation order, appended by [[MOD-AC-MSG-7]](#mod-ac-msg-7-create-root-accreditation) and removed when the entry is deleted; absent until the first is created. At most one of them is an [[ref: active accreditation]] at any time ([[MOD-AC-MSG-7-2-4]](#mod-ac-msg-7-2-4-create-root-accreditation-overlap-checks)): that one is the **active root entry** of the schema, read by [[MOD-AC-QRY-4]](#mod-ac-qry-4-find-beneficiaries), which [[MOD-AC-MSG-17]](#mod-ac-msg-17-settle-exchange-fees) calls. At most two ids per schema, the current root entry and one successor ([[MOD-AC-MSG-7-2-4]](#mod-ac-msg-7-2-4-create-root-accreditation-overlap-checks)), in place of an index of `Accreditation` entries by schema.

### Accreditation

`Accreditation`:

- `id` (uint64) (*mandatory*) (key): the id of the accreditation. An entry exists while it is pending, effective or future: it is deleted when it expires (the expiry sweep below), when it is revoked ([[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation)) or by an ecosystem slash ([[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)), or when a never-validated onboarding process is cancelled ([[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request)); a new entry for the same participation is created afresh and shares its [ParticipationTrustDeposit](#participationtrustdeposit). The VPR keeps no expired or revoked entry; they live in the transaction history that indexers serve.
- `schema_id` (uint64) (*mandatory*): the id of the related `CredentialSchema` entry.
- `role` (AccreditationRole) (*mandatory*): ISSUER, VERIFIER, ISSUER_GRANTOR, VERIFIER_GRANTOR, ECOSYSTEM, HOLDER. Set at create time and never rotated thereafter.
- `vs_id` (uint64) (*mandatory*): id of the [VerifiableService](#verifiableservice) entry of the [[ref: VS]] this entry refers to. The referenced entry MUST be owned by the corporation that creates the entry (see [VID ownership](#vid-ownership)). MAY be shared with other `Accreditation` entries (a single identifier MAY hold several roles, and several entries for one role, under different validators or successive windows); the `Accreditation` identity is its `id`, its participation is (`vs_id`, `schema_id`, `role`). Set at create time and never changed thereafter; the identifier string is read from `VerifiableService[vs_id].vid` and rotated through [[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier) without touching this entry. The corporation of an entry is not stored: for an entry `p`, `p.corporation_id` denotes `VerifiableService[p.vs_id].corporation_id` throughout this specification (one lookup).
- `created` (timestamp) (*mandatory*): timestamp this `Accreditation` has been created.
- `effective_from` (timestamp) (*optional*): timestamp from which (inclusive) this `Accreditation` is effective. It is null if, and only if, the entry was created by [[MOD-AC-MSG-1]](#mod-ac-msg-1-start-onboarding) and has not yet been validated by [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding); such an entry is deleted at cancellation ([[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request)). Entries created by [[MOD-AC-MSG-7]](#mod-ac-msg-7-create-root-accreditation) and [[MOD-AC-MSG-14]](#mod-ac-msg-14-self-create-accreditation) always have `effective_from` set at creation time.
- `effective_until` (timestamp) (*optional*): timestamp until when (exclusive) this `Accreditation` is effective, null if no time limit has been set for this entry.
- `validation_fees` (number) (*mandatory*): price to pay by an applicant to a validator (the `corporation` of this entry) for running an onboarding process for a given validation period. Must be an integer. Default to 0. Considered unit depends on `pricing_asset_type` and `pricing_asset` configuration of related schema.
- `issuance_fees` (number) (*mandatory*): fees requested by the `corporation` of this entry when a credential is issued. Must be an integer. Default to 0. Considered unit depends on `pricing_asset_type` and `pricing_asset` configuration of related schema.
- `verification_fees` (number) (*mandatory*): fees requested by the `corporation` of this entry when a credential is verified. Must be an integer. Default to 0. Considered unit depends on `pricing_asset_type` and `pricing_asset` configuration of related schema.
- `validator_accreditation_id` (uint64) (*optional*): the validator entry assigned to the onboarding process of this entry, i.e. its *parent node* in the `Accreditation` tree.
- `onboarding_state` (enum) (*mandatory*): one of PENDING, VALIDATED.
- `onboarding_exp` (timestamp) (*optional*): validation expiration timestamp. This expiration timestamp is for the onboarding process itself, not for the issued credential or `Accreditation` expiration timestamp.
- `onboarding_last_state_change` (timestamp) (*mandatory*)
- `onboarding_fees` (number) (*mandatory*): current action escrowed fees, settled to the [[ref: validator]] upon onboarding process completion (net of their deposit-bound portion under native-denom pricing, [[MOD-AC-MSG-3-3]](#mod-ac-msg-3-3-validate-onboarding-execution)), in [[ref: denom]].
- `onboarding_deposit` (number) (*mandatory*): current action deposit-bound amount, in [[ref: native denom]], **held in the escrow account** while the onboarding process is PENDING. No trust units are minted and nothing is routed to the [[ref: distribution pool]] while PENDING: upon completion (VALIDATED), this amount is converted to trust units (minted to the applicant's [ParticipationTrustDeposit](#participationtrustdeposit) entry under native-denom pricing, where the validator's deposit-bound portion comes out of `onboarding_fees`; split between the applicant's and the validator's entries under the other pricing cases, [[MOD-AC-MSG-3-3]](#mod-ac-msg-3-3-validate-onboarding-execution)) and the [[ref: native denom]] is routed to the [[ref: distribution pool]]; upon cancellation, it is refunded as-is from escrow.
- `onboarding_funding_account` (account) (*optional*): the account that funded the escrowed `onboarding_fees` and `onboarding_deposit` of the current onboarding process (the [[ref: funding account]] selected by [[FUND-CHECK-1]](#fund-check-1-debit) at [[MOD-AC-MSG-1]](#mod-ac-msg-1-start-onboarding) or [[MOD-AC-MSG-2]](#mod-ac-msg-2-renew-onboarding)); the escrow is refunded to this account by [[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request). Null while nothing is escrowed.
- `onboarding_summary_digest` (bytes) (*optional*): an optional digest, set by the [[ref: validator]], of a summary of the information, proofs... provided by the [[ref: applicant]]; computed with the `digest_algorithm` of the schema, given in SRI form at the API and stored as the decoded 48 or 64 bytes.
- `issuance_fee_discount`: (number) (*mandatory*): default to 0 (no discount). Maximum 1 (100% discount). On an ISSUER entry, the share of the issuance fees of every beneficiary that this issuer does not pay ([[MOD-AC-MSG-17]](#mod-ac-msg-17-settle-exchange-fees)). On an ISSUER_GRANTOR entry, the highest discount this grantor may give to an issuer it validates ([[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding)): it reduces nothing by itself. 0 on any other entry. Note: this should generally not be used because it reduces or void commission of all related ecosystem participants.
- `verification_fee_discount`: (number) (*mandatory*): default to 0 (no discount). Maximum 1 (100% discount). On a VERIFIER entry, the share of the verification fees of every beneficiary that this verifier does not pay ([[MOD-AC-MSG-17]](#mod-ac-msg-17-settle-exchange-fees)). On a VERIFIER_GRANTOR entry, the highest discount this grantor may give to a verifier it validates ([[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding)): it reduces nothing by itself. 0 on any other entry. Note: this should generally not be used because it reduces or void commission of all related ecosystem participants.
- `vua_reward_rate` (decimal) (*optional*): on an `ISSUER` entry of a User Agent schema, the rate of the reward the vendor claims on the trust fees of the exchanges its Verifiable User Agents take part in ([[MOD-AC-MSG-17]](#mod-ac-msg-17-settle-exchange-fees)), between 0 and `GlobalVariables.vua_reward_rate`; null means the global rate. Declared by the applicant at [[MOD-AC-MSG-1]](#mod-ac-msg-1-start-onboarding) like its fees, fixed for the life of the entry (a renewal keeps it); ignored on any entry that is never referenced as `vua_issuer_accreditation_id`.

**Expiry.** At the end of every block, the accreditation module deletes every entry whose `onboarding_state` is VALIDATED and whose `effective_until` is not null and not later than the block time (implementations keep an expiry queue, bucketed by time, written whenever `effective_until` is set or changed), removes its id from its [ParticipationTrustDeposit](#participationtrustdeposit) and, for a root entry, from `CredentialSchema.root_accreditation_ids`, deletes that deposit if it is now empty, and emits an event for each. An entry whose `onboarding_state` is PENDING (a renewal in progress) is not swept: while its window is open it is validated, with its new `effective_until`; once its window has ended it can no longer be validated nor extended, and its applicant withdraws the request ([[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request)), which deletes it at once. The window of an entry therefore never covers a period in which the entry was not effective.

> Note: the account that signs for an `Accreditation` entry is `VerifiableService[vs_id].vs_account`, and its authorization settings (message types, spend limits, operation-budget cycle, fee grant) are the entry's own `msg_types`, `period` and `fee_spend_limit`, with its [VsAccountBudget](#vsaccountbudget). An `Accreditation` entry carries no VS account configuration of its own. See [[MOD-DE-MSG-5]](#mod-de-msg-5-set-vs-account-authorization) and [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks).

### ParticipationTrustDeposit

A `ParticipationTrustDeposit` is the part of a corporation's single [[ref: trust deposit]] attributed to a **participation**: a service entry, a schema and a role; the corporation is the owner of the service entry. Every `Accreditation` entry of that participation, successive or concurrent, uses the same deposit: the trust units minted on its onboarding, on its validations as a validator and on its exchanges accrue here, the ecosystem slashes here ([[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)), and a party acting under an OPEN or CREDENTIAL mode without any entry has a deposit all the same, created by its first mint. The deposit outlives its entries and is the lasting record of a slash: an ecosystem slash revokes validated entries of the participation (all of them, or those of the branch of the validator that slashes, [[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)), leaves a debt until repaid and, when the ecosystem so decides, excludes the participation until the ecosystem lifts it; the participation is [[ref: barred]] meanwhile.

`ParticipationTrustDeposit`:

- `vs_id` (uint64) (*mandatory*) (key): the [VerifiableService](#verifiableservice) entry of the participation; first component of the key, so that the deposits of a service entry are a key-prefix scan ([[MOD-AC-QRY-1]](#mod-ac-qry-1-list-accreditations)). The corporation of the deposit is the owner of this entry.
- `schema_id` (uint64) (*mandatory*) (key): the `CredentialSchema` entry of the participation.
- `role` (AccreditationRole) (*mandatory*) (key): the role of the participation.
- `tu` (decimal) (*mandatory*): accumulated [[ref: trust units]] minted to the corporation's [[ref: trust deposit]] in the context of this participation. Never freed on revocation or expiry; reduced only by an ecosystem slash ([[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)) and restored by its repayment ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)); a network slash ([[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit)) does not touch it.
- `fiat_cost` (decimal) (*mandatory*): cumulative **cost basis** of `tu`, in [[ref: main fiat currency]]: the sum of the fiat value, at mint time, of the trust units currently held here. Maintained by the trust deposit module together with `tu`; used to denominate slash debts at mint-time cost.
- `unrepaid_slash` (decimal) (*mandatory*): [[ref: trust units]] slashed from this deposit by an ecosystem ([[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)) and not yet repaid, accumulated over successive slashes; set back to 0 by repayment ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)). The participation is [[ref: barred]] while it is greater than 0. A network slash ([[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit)) leaves it untouched: the network debt is on the [TrustDeposit](#trustdeposit).
- `unrepaid_fiat` (decimal) (*mandatory*): the mint-time cost basis of `unrepaid_slash`, in [[ref: main fiat currency]], fixed at each slash and accumulated with it; what its repayment costs ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)): trust scores decay, liabilities do not. 0 when `unrepaid_slash` is 0.
- `slash_count` (number) (*mandatory*): the number of times this participation has been slashed by an ecosystem ([[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)); never reset. Network slashes are counted on the [TrustDeposit](#trustdeposit).
- `excluded` (boolean) (*mandatory*): set to true by an ecosystem slash whose `exclude` parameter is true ([[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)) or directly by the ecosystem controller ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)): the ecosystem's decision to withdraw trust from what the participation issued or validated before ([[ref: VT spec]]). The participation is [[ref: barred]]: it can no longer take part in the schema, neither through a new entry ([[MOD-AC-MSG-1]](#mod-ac-msg-1-start-onboarding), [[MOD-AC-MSG-14]](#mod-ac-msg-14-self-create-accreditation)), a renewal ([[MOD-AC-MSG-2]](#mod-ac-msg-2-renew-onboarding)) or a validation ([[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding)), nor through entry-less exchanges ([[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance), [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation)), until the ecosystem controller lifts it ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)), the repayment of its debt notwithstanding. A network slash does not set it: the corporation's own flag is on its [TrustDeposit](#trustdeposit).
- `accreditation_ids` (uint64[]) (*mandatory*): the ids of the current `Accreditation` entries of the participation (pending, future or effective), bounded when an entry is created: at most `GlobalVariables.accreditation_max_entries_per_participation` entries, and at most two under one validator entry, the current one and one successor; appended when an entry is created ([[MOD-AC-MSG-1]](#mod-ac-msg-1-start-onboarding), [[MOD-AC-MSG-7]](#mod-ac-msg-7-create-root-accreditation), [[MOD-AC-MSG-14]](#mod-ac-msg-14-self-create-accreditation)), removed when it is deleted. It is how the sibling checks, the exchange guards ([[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance), [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation)) and the revocation of digests ([[MOD-DI-MSG-2]](#mod-di-msg-2-revoke-digest)) find the entries of a participation: the VPR keeps no index of `Accreditation` entries.

A deposit is created by the first entry of its participation, by the first mint to it or by an exclusion ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)), whichever comes first, with `tu`, `fiat_cost`, `unrepaid_slash`, `unrepaid_fiat` and `slash_count` at 0 and `excluded` false. It is deleted when it is **empty**: `accreditation_ids` is empty, `tu` = 0, `unrepaid_slash` = 0, `slash_count` = 0 and `excluded` is false (a slashed or excluded participation keeps its deposit, repaid or not: its count and its exclusion are its record). Two modules write the entry. The accreditation module writes `accreditation_ids`, and `excluded` when the ecosystem sets or lifts an exclusion ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)). The trust deposit module writes `tu`, `fiat_cost`, `unrepaid_slash`, `unrepaid_fiat` and `slash_count`, and `excluded` when a slash excludes ([[MOD-TD-MSG-7]](#mod-td-msg-7-record-ecosystem-slash)). Only the accreditation module deletes a deposit, in the method that leaves it empty: the one that removes its last entry ([[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request), [[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation), the expiry of an entry) or that lifts its exclusion ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)). No method of the trust deposit module can leave it empty: a mint adds trust units, a slash sets its count, and a repayment keeps that count. For an entry `p`, **deposit(`p`)** denotes `ParticipationTrustDeposit[(p.vs_id, p.schema_id, p.role)]`.

### EcosystemBar

An `EcosystemBar` lists the [[ref: barred]] participations of a corporation in an ecosystem: the `ParticipationTrustDeposit` entries of its service entries, under the schemas of the ecosystem, that carry an unrepaid slash or an exclusion. One entry per (ecosystem, corporation) pair, kept only while the list is not empty. While it exists, the acts of the corporation in the ecosystem are refused, under any of its service entries, schemas or roles ([[BAR-CHECK-1]](#bar-check-1-ecosystem-bar), which names the few messages it keeps): a sanctioned corporation does not escape the sanction of an ecosystem by registering another identifier. The entry belongs to no participation: the messages that change the debt or the exclusion of a participation maintain it ([[BAR-CHECK-2]](#bar-check-2-maintenance)), and [[MOD-TD-QRY-5]](#mod-td-qry-5-get-ecosystem-bar) reads it. It is read by key; since the key starts with the ecosystem, the sanctioned corporations of an ecosystem are a key-prefix read.

`EcosystemBar`:

- `ecosystem_id` (uint64) (*mandatory*) (key): the id of the [[ref: ecosystem]]. With `corporation_id`, forms the composite key.
- `corporation_id` (uint64) (*mandatory*) (key): the id of the [[ref: corporation]].
- `participations` ((`vs_id`, `schema_id`, `role`)[]) (*mandatory*): the keys of the barred [ParticipationTrustDeposit](#participationtrustdeposit) entries of the corporation under the schemas of the ecosystem. Never empty: the entry is deleted with its last key.

> Note: the bar binds a corporation. A party that returns as another corporation is not stopped by the VPR; it gives up the trust deposit and every accreditation of the corporation it leaves, and the Organization credential of its new service still names the same legal entity to relying parties ([[ref: VT spec]]). An ecosystem for which that is not enough does not open its schemas with the OPEN mode.

### CredentialIssuance

A `CredentialIssuance` is the [[ref: exchange record]] of the issuance of one credential, recorded by the `vs_account` of the issuer under an identifier agreed with the holder. It is a receipt, not state: [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance) checks it, routes its fees and deposits, anchors the credential digest, and emits it as an event; the VPR stores nothing for it. Indexers serve the exchange records from the events, by `exchange_id`, and notify the parties ([[ref: VT spec]]); the evidence of an exchange is its transaction, which both parties retain by hash. Each event of [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance) carries one record:

- `exchange_id` (uuid): the exchange identifier, chosen by the holder, the party that receives the issuer's offer, and shared with the issuer before the transaction.
- `schema_id` (uint64): the `CredentialSchema` entry of the credential.
- `issuer_accreditation_id` (uint64) or `issuer_vs_id` (uint64): the issuer's own `ISSUER` `Accreditation` entry, or the `VerifiableService` entry of an issuer that holds no active entry for the schema. Exactly one is set.
- `vua_issuer_accreditation_id` (uint64): in an exchange with a Verifiable User Agent, the `ISSUER` entry, under the User Agent schema, of the issuer of the VUA's User Agent credential, set by the issuer from the credential it verified at connection ([[ref: VT spec]]), when applicable.
- `credential_digest` (bytes): the credential digest, also persisted as a [Digest](#digest) entry when the schema's `credential_anchoring` is REVOCABLE_DIGEST; absent when it is NO_DIGEST.
- `credential_valid_until` (timestamp): under REVOCABLE_DIGEST, the expiry given to the `Digest` entry, so that indexers can serve a mismatch with the credential's own expiry ([[ref: VT spec]]).
- the block time of the transaction: the effective issuance time of the credential.

### CredentialPresentation

A `CredentialPresentation` is the [[ref: exchange record]] of the presentation of one credential to a verifier, recorded by the `vs_account` of the verifier, before the holder presents, under an identifier agreed with the holder. It is a receipt, not state, as a [CredentialIssuance](#credentialissuance) is: [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation) checks it, routes its fees and deposits, and emits it as an event. It states that the verifier paid for the presentation and dates it; it states nothing about the outcome of the verifier's own verification, which follows. Each event of [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation) carries one record:

- `exchange_id` (uuid): the exchange identifier, chosen by the holder, the party that receives the verifier's request, and shared with the verifier before the transaction.
- `schema_id` (uint64): the `CredentialSchema` entry of the credential.
- `verifier_accreditation_id` (uint64) or `verifier_vs_id` (uint64): the verifier's own `VERIFIER` entry, or the `VerifiableService` entry of a verifier acting without an entry (OPEN or CREDENTIAL verifier mode). Exactly one is set.
- `issuer_accreditation_id` (uint64) or `issuer_vs_id` (uint64): the issuer reference the verifier names as fee beneficiary: the `ISSUER` entry the credential was anchored under or an effective entry of the issuer for the schema (validated and its `effective_from` passed), or the `VerifiableService` entry of an issuer that holds no active entry for the schema. Exactly one is set. It anchors nothing: only a [CredentialIssuance](#credentialissuance) anchors a credential digest.
- `vua_issuer_accreditation_id` (uint64): in an exchange with a Verifiable User Agent, the `ISSUER` entry, under the User Agent schema, of the issuer of the VUA's User Agent credential, set by the verifier from the credential it verified at connection ([[ref: VT spec]]), when applicable.
- `presentation_digest` (bytes): the presentation digest, when the verifier anchors one; carried by the event only.
- the block time of the transaction: the effective presentation time of the presentation.

### TrustDeposit

`TrustDeposit`:

- `corporation_id` (uint64) (*mandatory*) (key): id of the [[ref: corporation]] this trust deposit belongs to.
- `tu` (decimal) (*mandatory*): total [[ref: trust unit]] balance of this trust deposit: the sum of `tu` over the corporation's [ParticipationTrustDeposit](#participationtrustdeposit) entries, less its own `unrepaid_slash`. Increased by minting ([[MOD-TD-MSG-1]](#mod-td-msg-1-mint-trust-units)) and by repayment ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)); decreased only by slashing ([[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit), [[MOD-TD-MSG-7]](#mod-td-msg-7-record-ecosystem-slash)). Because the [[ref: trust unit peg value]] declines each epoch, raw `tu` balances grow over time (~×1.44/year at the default `tu_decay_rate`): implementations MUST use 128-bit or arbitrary-precision decimal arithmetic.
- `fiat_cost` (decimal) (*mandatory*): cumulative **cost basis** of the current `tu` balance, in [[ref: main fiat currency]]: the sum of `fiat_cost` over the corporation's [ParticipationTrustDeposit](#participationtrustdeposit) entries, less its own `unrepaid_fiat`. Because the [[ref: trust unit peg value]] only declines, `fiat_cost` ≥ `tu × tu_peg_value(now)` always.
- `unrepaid_slash` (decimal) (*mandatory*): [[ref: trust units]] removed from this trust deposit by network slashes ([[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit)) and not yet repaid, accumulated over successive slashes; set back to 0 by repayment ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)). The corporation is [[ref: barred]] while it is greater than 0: none of its participations can act, and none of its entries is active.
- `unrepaid_fiat` (decimal) (*mandatory*): the mint-time cost basis of `unrepaid_slash`, in [[ref: main fiat currency]], fixed at each slash and accumulated with it; what its repayment costs ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)). 0 when `unrepaid_slash` is 0.
- `slash_count` (number) (*mandatory*): the number of network slashes of this corporation ([[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit)); never reset.
- `excluded` (boolean) (*mandatory*): set to true by a network slash whose `exclude` parameter is true ([[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit)) or directly by network governance ([[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion)): the network's decision to withdraw trust from everything the corporation issued or validated ([[ref: VT spec]]). The corporation is [[ref: barred]] until network governance lifts it ([[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion)), the repayment of its debt notwithstanding.

The trust deposit module owns the [ParticipationTrustDeposit](#participationtrustdeposit) entries (their ledger fields `tu`, `fiat_cost`, `unrepaid_slash`, `unrepaid_fiat`, `slash_count` and `excluded` are written only through this module; the accreditation module maintains their `accreditation_ids` and sets or clears `excluded` through [[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)) and the `TrustDeposit` entries; the accreditation module calls the trust deposit module, never the reverse.

Invariants: `td.tu` + `td.unrepaid_slash` = Σ `d.tu` and `td.fiat_cost` + `td.unrepaid_fiat` = Σ `d.fiat_cost` over the `ParticipationTrustDeposit` entries `d` of the corporation's service entries, the parts, which a network slash leaves untouched; all values are ≥ 0. While a network debt is open the trust deposit holds less than its parts say, which is why an ecosystem slash waits for its repayment ([[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)). Divisions and multiplications in [[MOD-TD-MSG-1]](#mod-td-msg-1-mint-trust-units), [[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit) and [[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit) round down to the ledger precision ([Trust Unit Index](#trust-unit-index)). Every write goes through [[MOD-TD-MSG-1]](#mod-td-msg-1-mint-trust-units), [[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit), [[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash) or [[MOD-TD-MSG-7]](#mod-td-msg-7-record-ecosystem-slash), which update the `TrustDeposit` and the `ParticipationTrustDeposit` entries together, except the `excluded` flags, which the two exclusion messages ([[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion), [[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)) write alone.

### DenomAmount

- `denom` (string) (*mandatory*): token denomination, as explain in [[ref: denom]].
- `amount` (number) (*mandatory*): amount expressed in the given denomination.

### Digest

- `digest` (bytes) (*mandatory*) (key): the raw digest bytes, 48 for `sha384` and 64 for `sha512`, decoded from the base64 form defined by the Verifiable Trust specification; the API accepts and returns that base64 form. Globally unique across all `Digest` entries. For a digest anchored at credential issuance, this is the credential digest defined by the Verifiable Trust specification for the container (the `digestJCS` of a W3C credential, the digest of the issuer-signed JWT of an SD-JWT credential, the digest of the `issuerAuth` of an mdoc credential), computed as the Verifiable Trust specification defines for each container ([W3C VTCs](https://verana-labs.github.io/verifiable-trust-spec/#w3c-vtcs-determining-credential-issuance-time), [SD-JWT VTCs](https://verana-labs.github.io/verifiable-trust-spec/#sd-jwt-vtcs-digest-and-issuance-time), [mdoc VTCs](https://verana-labs.github.io/verifiable-trust-spec/#mdoc-vtcs-digest-and-issuance-time)).
- `vs_id` (uint64) (*mandatory*): the [VerifiableService](#verifiableservice) entry under which the digest was anchored: the issuer's entry when the digest is stored by [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance), the entry named by the signer when stored directly with [[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest). The **owner** of the digest is the corporation of this entry (`VerifiableService.corporation_id`).
- `schema_id` (uint64) (*optional*): the `CredentialSchema` entry of the credential, set when the digest is stored by [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance); null for a direct notarization. With `vs_id`, it names the issuer's participation, whose current entries and their validator chains determine who may revoke the digest besides the owner and the ecosystem ([[MOD-DI-MSG-2]](#mod-di-msg-2-revoke-digest)). The digest outlives the issuer's entries.
- `created` (timestamp) (*mandatory*): block execution timestamp at which this digest was first persisted. For a digest anchored at credential issuance, this timestamp is the **effective issuance time** of the credential.
- `revoked` (timestamp) (*optional*): block execution timestamp at which this digest was revoked by [[MOD-DI-MSG-2]](#mod-di-msg-2-revoke-digest); null if the digest has not been revoked. For a digest anchored at credential issuance, a non-null value means that the owning corporation, the corporation of an active ancestor of the issuer's current entries or the ecosystem controlling the schema ([[MOD-DI-MSG-2]](#mod-di-msg-2-revoke-digest)) has revoked the credential as of this timestamp; trust resolution takes it into account together with its check that the anchoring entry is the issuer's (Verifiable Trust specification).
- `expires` (timestamp) (*optional*): block time after which the entry is deleted by the expiry sweep ([Digests Module](#digests-module)): the expiry of the credential (`credential_valid_until` of the issuance transaction) for a credential digest, the value chosen by the owner for a direct notarization; null keeps the entry indefinitely.

A digest stored directly with [[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest) carries `vs_id` only, no `schema_id`: it has no anchoring context of a credential and is not a valid anchor of one (Verifiable Trust specification). It serves the other needs of its owner, such as a dated proof of the existence of a document, and is kept until the `expires` its owner gave, or indefinitely when none.

:::note
A `Digest` entry records the digest, its anchoring context (the [VerifiableService](#verifiableservice) entry under which it was anchored, whose corporation owns the digest, and, for a credential, the schema), the timestamp at which it was first persisted, its revocation timestamp (if any) and its expiry (if any): it does not record which [[ref: account]] anchored it, and the VPR does not verify a digest against any content. A digest is revoked by its owner corporation, by the corporation of an active ancestor of the issuer's current entries or by the ecosystem controlling the schema ([[MOD-DI-MSG-2]](#mod-di-msg-2-revoke-digest)). Credential digests exist for schemas whose `credential_anchoring` is REVOCABLE_DIGEST: their revocation is anchored here, their issuance time in the event of the issuance transaction like that of every anchored credential; other schemas carry their own revocation mechanisms or none.
:::

### MsgType

`MsgType` enumerates the [[ref: delegable messages]] of the VPR: the messages a `corporation` executes through a `delegate` under a [DelegateAuthorization](#delegateauthorization) or, in the context of a [VerifiableService](#verifiableservice) entry, through its `vs_account` under the entry's `msg_types`; the same values scope a [FeeGrant](#feegrant), which is why `AcceptCorporationGovernanceFramework`, signed by a delegate alone, has a value: a corporation may pay the fee of its delegate's acceptance, but no authorization or entry configuration may list it. Every `msg_types` list of the data model and of the message parameters is a list of `MsgType` values, never of message names or protobuf type URLs: a configured entry exists per registered service, and a type URL costs about fifty bytes per value where an enumeration value costs one.

Each value names the message type `Msg<value>` of the chain: `StartOnboarding` is `MsgStartOnboarding`. The value is the message name without the `Msg` prefix that the Cosmos SDK convention gives every message type.

Values and their numbers, which are stable and only ever appended to (0 is reserved for an unspecified value):

| # | Value | Message |
|---|---|---|
| 1 | `UpdateCorporation` | [[MOD-CO-MSG-2]](#mod-co-msg-2-update-corporation) |
| 2 | `CreateEcosystem` | [[MOD-ES-MSG-1]](#mod-es-msg-1-create-ecosystem) |
| 3 | `UpdateEcosystem` | [[MOD-ES-MSG-2]](#mod-es-msg-2-update-ecosystem) |
| 4 | `ArchiveEcosystem` | [[MOD-ES-MSG-3]](#mod-es-msg-3-archive-ecosystem) |
| 5 | `AddGovernanceFrameworkDocument` | [[MOD-GF-MSG-1]](#mod-gf-msg-1-add-governance-framework-document) |
| 6 | `IncreaseActiveGovernanceFrameworkVersion` | [[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version) |
| 7 | `CreateCredentialSchema` | [[MOD-CS-MSG-1]](#mod-cs-msg-1-create-credential-schema) |
| 8 | `UpdateCredentialSchema` | [[MOD-CS-MSG-2]](#mod-cs-msg-2-update-credential-schema) |
| 9 | `ArchiveCredentialSchema` | [[MOD-CS-MSG-3]](#mod-cs-msg-3-archive-credential-schema) |
| 10 | `StartOnboarding` | [[MOD-AC-MSG-1]](#mod-ac-msg-1-start-onboarding) |
| 11 | `RenewOnboarding` | [[MOD-AC-MSG-2]](#mod-ac-msg-2-renew-onboarding) |
| 12 | `ValidateOnboarding` | [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding) |
| 13 | `WithdrawOnboardingRequest` | [[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request) |
| 14 | `CreateRootAccreditation` | [[MOD-AC-MSG-7]](#mod-ac-msg-7-create-root-accreditation) |
| 15 | `SetAccreditationEffectiveUntil` | [[MOD-AC-MSG-8]](#mod-ac-msg-8-set-accreditation-effective-until) |
| 16 | `RevokeAccreditation` | [[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation) |
| 17 | `RecordCredentialIssuance` | [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance) |
| 18 | `SlashParticipationTrustDeposit` | [[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit) |
| 19 | `SelfCreateAccreditation` | [[MOD-AC-MSG-14]](#mod-ac-msg-14-self-create-accreditation) |
| 20 | `TriggerResolver` | [[MOD-AC-MSG-15]](#mod-ac-msg-15-trigger-resolver) |
| 21 | `RepaySlash` | [[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash) |
| 22 | `GrantDelegateAuthorization` | [[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization) |
| 23 | `RevokeDelegateAuthorization` | [[MOD-DE-MSG-4]](#mod-de-msg-4-revoke-delegate-authorization) |
| 24 | `StoreDigest` | [[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest) |
| 25 | `RevokeDigest` | [[MOD-DI-MSG-2]](#mod-di-msg-2-revoke-digest) |
| 26 | `RegisterVerifiableService` | [[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service) |
| 27 | `UpdateVerifiableService` | [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service) |
| 28 | `SetParticipationExclusion` | [[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion) |
| 29 | `RevokeSponsorship` | [[MOD-DE-MSG-11]](#mod-de-msg-11-revoke-sponsorship) |
| 30 | `AcceptGovernanceFrameworkVersion` | [[MOD-GF-MSG-3]](#mod-gf-msg-3-accept-governance-framework-version) |
| 31 | `AcceptCorporationGovernanceFramework` | [[MOD-GF-MSG-4]](#mod-gf-msg-4-accept-corporation-governance-framework), in a [FeeGrant](#feegrant) only |
| 32 | `RecordCredentialPresentation` | [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation) |

> Note: the realization of fee allowances through `x/feegrant` ([Delegation Module](#delegation-module)) requires protobuf type URLs. The implementation maps each `MsgType` value to the type URL of its message when it creates or updates an allowance, and maps the type URL of an incoming message to its `MsgType` value when it checks an authorization ([[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks), [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks)). Which values a list may contain is stated by each message: every value except `RecordCredentialIssuance`, `RecordCredentialPresentation` and `AcceptCorporationGovernanceFramework` in a [DelegateAuthorization](#delegateauthorization) ([[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization)), the values listed by [VerifiableService](#verifiableservice) in an entry's `msg_types`.

### DelegateAuthorization

- `corporation_id` (uint64) (*mandatory*) (key): id of the [[ref: corporation]] granting the authorization. With `delegate`, forms the composite key: at most one entry exists for a given (`corporation_id`, `delegate`).
- `delegate` (account) (*mandatory*) (key): the delegate account receiving the authorization. With `corporation_id`, forms the composite key.
- `msg_types` ([MsgType](#msgtype)[]) (*mandatory*): the delegable messages this authorization applies to; any value except `RecordCredentialIssuance` and `RecordCredentialPresentation`, which are reserved to VS accounts ([[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization)), and `AcceptCorporationGovernanceFramework`, which no authorization lists ([[MOD-GF-MSG-4]](#mod-gf-msg-4-accept-corporation-governance-framework)).
- `spend_limit` (DenomAmount[]) (*optional*): maximum amount of funds that the grantee is allowed to spend
  as a direct consequence of executing authorized messages.
- `remaining_spend` (DenomAmount[]) (*conditional*): runtime balance for `spend_limit`. Present iff `spend_limit` is set. Initialized to `spend_limit` at create time. Decremented per matching `denom` after each authorized operation. Reset to `spend_limit` when the current cycle ends (see `expiration` and `period` below).
- `expiration` (timestamp) (*optional*): authorization window boundary. If `period` is unset, this is the absolute end-of-life: when `now() >= expiration`, the authorization is dead. If `period` is set, this is the end of the current cycle: when `now() >= expiration`, `remaining_spend` is reset to `spend_limit` and `expiration` is advanced to `now() + period` (the authorization auto-renews until the corporation revokes it).
- `period` (duration) (*optional*): reset period for `spend_limit`. If set, `expiration` MUST also be set.
- `accepted_cgf_version` (int) (*optional*): the last version of the granting corporation's [[ref: CGF]] the delegate accepted ([[MOD-GF-MSG-4]](#mod-gf-msg-4-accept-corporation-governance-framework)); null at grant, until the delegate accepts. Read by [[GF-CHECK-2]](#gf-check-2-corporation-governance-framework-acceptance-by-a-delegate): the authorization is usable only while this equals the corporation's `active_version`, or during the grace period of a later activation.

### FeeGrant

`FeeGrant`:

- `grantor_corporation_id` (uint64) (*mandatory*) (key): id of the [[ref: corporation]] granting the fee allowance. Together with `grantee`, forms the composite key.
- `grantee` (account) (*mandatory*) (key): the account that receives the fee grant from the corporation referenced by `grantor_corporation_id`. Together with `grantor_corporation_id`, forms the composite key.
- `msg_types` ([MsgType](#msgtype)[]) (*mandatory*): list of VPR delegable message types, plus `AcceptCorporationGovernanceFramework`, for which the fee allowance applies.
- `spend_limit` (DenomAmount[]) (*optional*): maximum amount of fees that can be spent using this grant.
- `remaining_spend` (DenomAmount[]) (*conditional*): runtime balance for `spend_limit`. Present iff `spend_limit` is set. Initialized to `spend_limit` at create time. Decremented per matching `denom` after each authorized operation. Reset to `spend_limit` when the current cycle ends (see `expiration` and `period` below).
- `expiration` (timestamp) (*optional*): grant window boundary. If `period` is unset, this is the absolute end-of-life: when `now() >= expiration`, the grant is dead. If `period` is set, this is the end of the current cycle: when `now() >= expiration`, `remaining_spend` is reset to `spend_limit` and `expiration` is advanced to `now() + period` (the grant auto-renews until the grantor revokes it).
- `period` (duration) (*optional*): reset period for `spend_limit`. If set, `expiration` MUST also be set.

### Sponsorship

A `Sponsorship` records the agreement of a [[ref: sponsor]] corporation to fund another corporation. It is created by the sponsor ([[MOD-DE-MSG-10]](#mod-de-msg-10-grant-sponsorship)) and takes effect only once the sponsored corporation elects it ([[MOD-CO-MSG-4]](#mod-co-msg-4-set-sponsor)). The `(sponsor_corporation_id, sponsored_corporation_id)` tuple MUST be **unique** across all `Sponsorship` entries.

`Sponsorship`:

- `sponsor_corporation_id` (uint64) (*mandatory*) (key): id of the [[ref: corporation]] that pays; with `sponsored_corporation_id`, forms the composite key. Its `policy_address` is the [[ref: funding account]] of the sponsored corporation while the sponsorship is active.
- `sponsored_corporation_id` (uint64) (*mandatory*) (key): id of the [[ref: corporation]] whose fund movements are paid; with `sponsor_corporation_id`, forms the composite key. MUST differ from `sponsor_corporation_id`.
- `msg_types` ([MsgType](#msgtype)[]) (*optional*): the paying message types covered by this sponsorship, among those of [[MOD-AC-MSG-1]](#mod-ac-msg-1-start-onboarding), [[MOD-AC-MSG-2]](#mod-ac-msg-2-renew-onboarding), [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance), [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation), [[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash), [[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service), [[MOD-ES-MSG-1]](#mod-es-msg-1-create-ecosystem), [[MOD-CS-MSG-1]](#mod-cs-msg-1-create-credential-schema), [[MOD-GF-MSG-1]](#mod-gf-msg-1-add-governance-framework-document), [[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest) and [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service). Absent means all of them.
- `spend_limit` (DenomAmount[]) (*optional*): maximum amount the sponsor pays, per cycle, for the operation fund movements of the sponsored corporation (escrows, exchange payments, Verifiable User Agent rewards, slash repayments, [[ref: creation fees]]). Network fees are not counted here (see `covers_fees`).
- `remaining_spend` (DenomAmount[]) (*conditional*): runtime balance for `spend_limit`. Present iff `spend_limit` is set. Initialized to `spend_limit`. Decremented per matching `denom` by each debit paid by the sponsor ([[FUND-CHECK-1]](#fund-check-1-debit)). Reset to `spend_limit` when the current cycle ends (see `expiration` and `period` below).
- `expiration` (timestamp) (*optional*): window boundary, with the same semantics as `DelegateAuthorization.expiration`: absolute end of the sponsorship when `period` is unset; end of the current cycle when `period` is set (`remaining_spend` is reset and `expiration` advanced by `period`; the sponsorship auto-renews until revoked).
- `period` (duration) (*optional*): reset period for `spend_limit`. If set, `spend_limit` and `expiration` MUST also be set.
- `covers_fees` (boolean) (*mandatory*): if true, the sponsor also pays the [[ref: network fees]] of the transactions whose fee `granter` is the sponsored corporation's `policy_address`, through an on-chain allowance from the sponsor's `policy_address` to the sponsored corporation's `policy_address` (see the [Delegation Module](#delegation-module) note). The amount paid per transaction is bounded by the network: the required fee of [[NET-FEE-2]](#net-fee-2-required-fee) and the per-message gas cap of [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions) apply to every fee-granted transaction, so the sponsorship carries no cap of its own.
- `fee_spend_limit` (DenomAmount[]) (*optional*): maximum network fees the sponsor pays per `period` (or in total when `period` is unset) under `covers_fees`; unlimited when absent. Ignored if `covers_fees` is false.
- `created` (timestamp) (*mandatory*): creation timestamp.

A `Sponsorship` entry is immutable except for **raise-only** updates by the sponsor ([[MOD-DE-MSG-10]](#mod-de-msg-10-grant-sponsorship)): every other change of terms requires a revocation, which clears the sponsored corporation's election, and a fresh grant that the sponsored corporation elects again.

> Note: a sponsorship moves money only. Trust units minted by a sponsor-funded operation are credited to the corporations that performed the trust operation, never to the sponsor (the payer's sponsor also funds the deposit-bound amounts of the payees and of the VUA issuer under FIAT and foreign-coin pricing, and those trust units go to the payees and to the VUA issuer); slash debts, excludes, `Accreditation` entries, `DelegateAuthorization` and `FeeGrant` entries and the VS account configuration of `VerifiableService` entries are unaffected by the existence, change or end of a sponsorship. Nothing owned by the sponsored corporation references the sponsor: the sponsor is resolved at execution time from `Corporation.sponsor_corporation_id`.

### VsAccountBudget

The running operation budget of the `vs_account` of a [VerifiableService](#verifiableservice) entry: one row per entry whose VS account was given a spend limit, created when the VS account configuration is set with one, kept with its balance while the limit is unchanged, and deleted when the configuration is cleared or the limit removed ([[MOD-DE-MSG-5]](#mod-de-msg-5-set-vs-account-authorization), [[MOD-DE-MSG-6]](#mod-de-msg-6-revoke-vs-account-authorization)). It is the only state written when an authorized operation consumes budget ([[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) steps 5 and 6): a few bytes, apart from the entry and its identifier string.

- `vs_id` (uint64) (*mandatory*) (key): the `VerifiableService` entry.
- `spend_limit` (DenomAmount[]) (*mandatory*): maximum amount `vs_account` is allowed to spend, in the context of the entry, as a direct consequence of executing authorized messages: per cycle when the entry's `period` is set, in total otherwise.
- `remaining_spend` (DenomAmount[]) (*mandatory*): runtime balance for `spend_limit`. Initialized to `spend_limit` when the row is created. Decremented per matching `denom` after each authorized operation. Reset to `spend_limit` when the current cycle ends.
- `expiration` (timestamp) (*conditional*): end of the current **operation-budget cycle**. Set if, and only if, the entry's `period` is set: written to `now() + period` when the row is created and advanced by [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) step 5. Carries no window semantics: the configuration is usable as long as it is set.

### ExchangeRate

Represents an on-chain exchange rate between two assets.

`ExchangeRate`:

- `id` (uint64) (*mandatory*) (key): the id of this `ExchangeRate`.
- `base_asset_type` (PricingAssetType) (*mandatory*): Type of the base asset.
- `base_asset` (string) (*mandatory*): Identifier of the base asset (a [[ref: denom]] for COIN, an ISO-4217 code for FIAT).
- `quote_asset_type` (PricingAssetType) (*mandatory*): Type of the quote asset.
- `quote_asset` (string) (*mandatory*): Identifier of the quote asset.
- `rate` (uint64) (*mandatory*): fixed-point integer representing the exchange rate from base asset to quote asset, in base units of both (the ISO-4217 minor unit for FIAT, the base denomination for COIN): one base unit of `base_asset` is worth `rate` / 10^`rate_scale` base units of `quote_asset`.
- `rate_scale` (uint32) (*mandatory*): Number of decimal digits used to scale rate. Chosen at creation and changed only by [[MOD-XR-MSG-7]](#mod-xr-msg-7-rescale-exchange-rate), which keeps the value of the rate.
- `anchor_rate` (uint64) (*mandatory*): the value of `rate` at the start of the [[ref: epoch]] numbered `anchor_epoch`, at the same `rate_scale`: the reference against which the circuit breaker of [[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate) bounds every update of that epoch (`ExchangeRateAuthorization.max_deviation_bps`). Equal to `rate` at creation; the first update of each later epoch sets it to the rate it replaces.
- `anchor_epoch` (uint64) (*mandatory*): the number of the [[ref: epoch]] ([Trust Unit Index](#trust-unit-index)) at whose start `rate` had the value `anchor_rate`: the epoch of the creation, then the epoch of the last update that moved the anchor.
- `validity_duration` (duration) (*mandatory*): when updated, set `expires` to block time plus `validity_duration`.
- `updated` (timestamp) (*mandatory*): Timestamp of the last exchange rate update.
- `expires` (timestamp) (*mandatory*): Timestamp after which the exchange rate is considered invalid.
- `state` (boolean) (*mandatory*): true means enabled, false means disabled.

### ExchangeRateAuthorization

Represents the authorization granted by network governance to a specific feeder account to execute [[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate) Update Exchange Rate on a given `ExchangeRate` entry.

Exchange rates are a *protocol-level oracle*: they are consumed by [[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price) Get Price and used across the protocol (trust unit minting, fee settlement, distribution budgets, slash repayment). Therefore, ownership and update permission of an `ExchangeRate` is scoped to the network (governance), not to a corporation. `ExchangeRateAuthorization` is the on-chain record that designates which feeder account is authorized to push fresh values for a given `ExchangeRate`, and under what runtime constraints.

`ExchangeRateAuthorization`:

- `xr_id` (uint64) (*mandatory*) (key): id of the `ExchangeRate` this authorization applies to. Together with `feeder`, forms the composite key.
- `feeder` (account) (*mandatory*) (key): account authorized to execute [[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate) on `xr_id`. Together with `xr_id`, forms the composite key.
- `expiration` (timestamp) (*mandatory*): authorization end-of-life. When `now() >= expiration`, the authorization is dead and [[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate) MUST be rejected.
- `min_interval` (duration) (*conditional*): pace of the updates. MUST be set on every authorization of the [[XRG]](#xrg-genesis-exchange-rate) entry; optional on the others. If set, two successive successful [[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate) calls on the `ExchangeRate` entry, whoever pushed the previous value, MUST be separated by at least `min_interval` (measured on `xr.updated`). Since it is strictly positive and measured in block time, a block carries at most one update by an authorization that sets it: on the genesis entry, a rate cannot be moved and moved back within a block.
- `max_deviation_bps` (uint32) (*conditional*): circuit breaker, expressed in basis points (1 bps = 0.01%). MUST be set on every authorization of the [[XRG]](#xrg-genesis-exchange-rate) entry, the rate every fee and every mint depends on; optional on the others. If set, [[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate) MUST be rejected if the new `rate` is more than (1 + `max_deviation_bps` / 10000) times the rate at the start of the current [[ref: epoch]] (`ExchangeRate.anchor_rate`), or less than that rate divided by the same factor. The bound is the same in both directions (at 10000, the rate can at most double or halve), and it is on the move of the rate within an epoch, however many updates the epoch counts. A market move larger than the bound is followed over successive epochs, each epoch starting from the rate the previous one ended with. A larger move within an epoch requires a fresh [[ref: governance proposal]] (an updated authorization with a wider `max_deviation_bps`, [[MOD-XR-MSG-4]](#mod-xr-msg-4-grant-exchange-rate-authorization)).

### GlobalVariables

`GlobalVariables`:

Amounts in [[ref: main fiat currency]] below are in its minor units ([[ref: main fiat currency]]).

Each group below is owned by the module whose Update Module Parameters message changes it: Credential Schema by [[MOD-CS-MSG-4]](#mod-cs-msg-4-update-module-parameters); Accreditation by [[MOD-AC-MSG-11]](#mod-ac-msg-11-update-accreditation-module-parameters); Trust Deposit and Trust Unit Index, Native denom and Network fees by [[MOD-TD-MSG-4]](#mod-td-msg-4-update-module-parameters); Distribution by [[MOD-DS-MSG-1]](#mod-ds-msg-1-update-module-parameters); Exchange Rate by [[MOD-XR-MSG-6]](#mod-xr-msg-6-update-module-parameters); Delegation by [[MOD-DE-MSG-12]](#mod-de-msg-12-update-module-parameters); Digests by [[MOD-DI-MSG-3]](#mod-di-msg-3-update-module-parameters); Verifiable Service by [[MOD-VS-MSG-4]](#mod-vs-msg-4-update-module-parameters); Corporation by [[MOD-CO-MSG-3]](#mod-co-msg-3-update-module-parameters); Ecosystem by [[MOD-ES-MSG-4]](#mod-es-msg-4-update-module-parameters). The Network governance group is set at genesis and maintained by the Governance Framework module; no Update Module Parameters message changes it. The Governance Framework group is changed by [[MOD-GF-MSG-5]](#mod-gf-msg-5-update-module-parameters). The immutable parameters, `main_fiat_currency`, `tu_peg_value_genesis`, `epoch_length`, `vna_total_supply`, `council_account` and `vpr_id`, are refused by every Update Module Parameters message. Every `*_creation_fee` below is a [[ref: creation fee]].

**Corporation:**

- `corporation_creation_fee` (number) (*mandatory*): [[ref: creation fee]] of a `Corporation` entry, paid by the signer of [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation), the only account that exists before the corporation does.

**Ecosystem:**

- `ecosystem_creation_fee` (number) (*mandatory*): [[ref: creation fee]] of an `Ecosystem` entry, paid by its controller at creation ([[MOD-ES-MSG-1]](#mod-es-msg-1-create-ecosystem)).

**Credential Schema:**

- `credential_schema_creation_fee` (number) (*mandatory*): [[ref: creation fee]] of a `CredentialSchema` entry, paid by the corporation that controls its ecosystem at creation ([[MOD-CS-MSG-1]](#mod-cs-msg-1-create-credential-schema)).
- `credential_schema_schema_max_size` (number) (*mandatory*): maximum size of the `json_schema` string attribute of a `CredentialSchema`.
- `credential_schema_issuer_grantor_accreditation_validity_period_max_days` (number) (*mandatory*): maximum number of days an issuer grantor `Accreditation` entry can be valid for.
- `credential_schema_verifier_grantor_accreditation_validity_period_max_days` (number) (*mandatory*): maximum number of days a verifier grantor `Accreditation` entry can be valid for.
- `credential_schema_issuer_accreditation_validity_period_max_days` (number) (*mandatory*): maximum number of days an issuer `Accreditation` entry can be valid for.
- `credential_schema_verifier_accreditation_validity_period_max_days` (number) (*mandatory*): maximum number of days a verifier `Accreditation` entry can be valid for.
- `credential_schema_holder_accreditation_validity_period_max_days` (number) (*mandatory*): maximum number of days a holder `Accreditation` entry can be valid for.
- `credential_schema_presentation_validity_period_max_days` (number) (*mandatory*): maximum number of days a `CredentialSchema.presentation_validity_period` can span ([[MOD-CS-MSG-1]](#mod-cs-msg-1-create-credential-schema), [[MOD-CS-MSG-2]](#mod-cs-msg-2-update-credential-schema)); a change applies to the schemas created or updated after it.

**Accreditation:**

- `accreditation_max_entries_per_participation` (number) (*mandatory*): maximum number of current `Accreditation` entries (pending, future or effective) of one participation, the length of `ParticipationTrustDeposit.accreditation_ids`. Checked when an entry is created ([[MOD-AC-MSG-1]](#mod-ac-msg-1-start-onboarding), [[MOD-AC-MSG-14]](#mod-ac-msg-14-self-create-accreditation)); a lower value applies to the entries created afterwards and removes none. Default value: 8. Adjustable by [[ref: governance proposal]] ([[MOD-AC-MSG-11]](#mod-ac-msg-11-update-accreditation-module-parameters)).

**Trust Deposit and Trust Unit Index:**

- `trust_deposit_rate` (decimal) (*mandatory*): Rate used for dynamically calculating trust deposits from trust fees. Default value: 5% (0.05). Adjustable by [[ref: governance proposal]].
- `main_fiat_currency` (string) (*mandatory*): ISO-4217 code of the [[ref: main fiat currency]], defined in the genesis state and **immutable** thereafter (a change would re-denominate every fiat-fixed obligation and budget). Used to denominate the trust unit peg value, distribution budgets, slash debts and the network gas price. The genesis state MUST also contain the exchange rate between this currency and the [[ref: native denom]] ([[XRG]](#xrg-genesis-exchange-rate)).
- `tu_peg_value_genesis` (decimal) (*mandatory*): value of one [[ref: trust unit]] in minor units of the [[ref: main fiat currency]] at genesis (index start): 10^e, e being the ISO-4217 exponent of the main fiat currency (100 for a currency with two decimals), so that at genesis one trust unit equals one unit of [[ref: main fiat currency]] and a trust score reads directly as recent fiat-equivalent spend. Immutable: the index only moves through decay.
- `tu_decay_rate` (decimal) (*mandatory*): per-[[ref: epoch]] decline of the [[ref: trust unit peg value]]. Default value: 0.001 (0.1% per epoch; with the default 1-day `epoch_length`, an index half-life of ≈ 693 days ≈ 23 months). A governance change is **prospective only**: it applies from the next epoch; the index path already elapsed, past mints, and fiat-fixed slash debts are never recomputed.
- `epoch_length` (duration) (*mandatory*): trust unit index update / distribution payout period. Default value: 1 day. Set at genesis and **immutable**: epochs are counted from `epoch_origin` ([[TUG]](#tug-genesis-trust-unit-index)), which is the genesis time at the first genesis only ([Trust Unit Index](#trust-unit-index)).
- `vua_reward_rate` (decimal) (*mandatory*): default and maximum rate of the reward a payer adds to its trust fees for the Verifiable User Agent of its peer, paid to the vendor that issued the VUA's User Agent credential at the rate declared on its `ISSUER` entry (`Accreditation.vua_reward_rate`, [[MOD-AC-MSG-17]](#mod-ac-msg-17-settle-exchange-fees)). Default value: 5% (0.05). Adjustable by [[ref: governance proposal]].

**Distribution:**

- `validator_node_budget` (decimal) (*mandatory*): target payment per active validator node per [[ref: epoch]], in [[ref: main fiat currency]] (sized to cover node operating costs). Docked by uptime, see the [Distribution Module](#distribution-module).
- `validator_target_uptime` (decimal) (*mandatory*): signed-block ratio at or above which a node receives its full epoch payment. Example value: 0.99.
- `validator_min_uptime` (decimal) (*mandatory*): signed-block ratio below which the epoch payment is zero. Example value: 0.90.
- `council_budget` (decimal) (*mandatory*): council treasury budget per [[ref: epoch]], in [[ref: main fiat currency]]. Set and reviewed by the council through [[ref: governance proposals]].
- `foundation_budget` (decimal) (*mandatory*): foundation treasury budget per [[ref: epoch]], in [[ref: main fiat currency]]. Set and reviewed by the council through [[ref: governance proposals]].
- `foundation_account` (account) (*mandatory*): the account the foundation treasury budget is paid to ([[DIST-1]](#dist-1-epoch-payout-order)). Set at genesis, changed by [[ref: governance proposal]] ([[MOD-DS-MSG-1]](#mod-ds-msg-1-update-module-parameters)). It is an account that can receive native denom and spend it: it MUST NOT be the [[ref: distribution pool]] account, nor an account of a module of the chain from which no message can move funds ([[MOD-DS-MSG-1]](#mod-ds-msg-1-update-module-parameters)).
- `vna_holder_max_yield_rate` (decimal) (*mandatory*): yearly cap on the fee-funded yield paid to [[ref: bonded tokens]], expressed as a fraction of the bonded amount. No oracle needed. Converted to a per-epoch cap by linear pro-rata, × `epoch_length` / 365 days ([[DIST-1]](#dist-1-epoch-payout-order)).
- `unbonding_period` (duration) (*mandatory*): exit delay for [[ref: bonded tokens]]. Default value: 28 days.
- `bonding_enabled` (boolean) (*mandatory*): whether item 4 of [[DIST-1]](#dist-1-epoch-payout-order), the yield to [[ref: bonded tokens]], is active. False at the first genesis of the chain; set to true by [[ref: governance proposal]] only once the bonding mechanism of [[DIST-2]](#dist-2-bonding) is specified and implemented and legal counsel has reviewed the yield. While false, bonding is not available and the pool remainder after the budgets is burned in full.

**Native denom:**

- `vna_total_supply` (number) (*mandatory*): total [[ref: native denom]] supply at the first genesis of the chain, in base units. Immutable.

**Exchange Rate:**

- `twap_window` (duration) (*mandatory*): averaging window of the source price feed for [[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate). Adjustable by [[ref: governance proposal]].

**Delegation:**

- `vs_account_fee_period` (duration) (*mandatory*): network-wide cycle length of the VS account fee allowance (see [[MOD-DE-MSG-5-5]](#mod-de-msg-5-5-adjust-vs-account-fee-allowance)): each entry's `fee_spend_limit` is a budget contribution per `vs_account_fee_period`. Default value: 1 day. Adjustable by [[ref: governance proposal]] ([[MOD-DE-MSG-12]](#mod-de-msg-12-update-module-parameters)); a change applies to the allowances granted or adjusted afterwards.

**Digests:**

- `digest_creation_fee` (number) (*mandatory*): [[ref: creation fee]] of a `Digest` entry stored directly ([[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest) sent as a message), paid by the corporation that stores it. A digest stored by an issuance transaction ([[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance)) does not pay it.

**Verifiable Service:**

- `vs_creation_fee` (number) (*mandatory*): [[ref: creation fee]] of a `VerifiableService` entry, paid once at its registration ([[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service), and [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation) when it registers an identifier), and of a reserved identifier, paid when [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service) sets one. It prices the holding of an identifier and is not a proof of control.
- `vid_rotation_max_transition` (duration) (*mandatory*): maximum, and default, transition window of an identifier rotation ([[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier)) and of an ecosystem's move to another service entry ([[MOD-ES-MSG-2]](#mod-es-msg-2-update-ecosystem)).
- `vs_max_published_credentials` (number) (*mandatory*): maximum number of credentials that trust resolution reads in the DID Document of a service beyond its essential credentials, and of the Linked Verifiable Presentations that it reads for them ([[ref: VT spec]]). Default value: 16. The VPR enforces nothing with this value, since a DID Document is not on the registry: it publishes one value for every resolver of this VPR. Adjustable by [[ref: governance proposal]]. A resolver applies the value in force when it reads a DID Document, so a change reaches a service at the next read of its DID Document, not before.
- `vs_max_document_size` (number) (*mandatory*): maximum size, in bytes, of the body of a response that trust resolution accepts when it fetches a DID Document, a Linked Verifiable Presentation or a VTJSC ([[ref: VT spec]]). Default value: 1,048,576 (1 MiB). As for `vs_max_published_credentials`, the VPR enforces nothing with it, and a change reaches a document at its next read.

**Network fees:**

- `network_gas_price` (decimal) (*mandatory*): price of one unit of gas in [[ref: main fiat currency]] ([[NET-FEE-1]](#net-fee-1-network-gas-price)). Converted once per [[ref: epoch]] into the derived state `network_gas_price_native`, which every validator applies to every transaction of the epoch. Adjustable by [[ref: governance proposal]]; a change takes effect at the next epoch boundary.
- `max_gas_per_msg_type` (map<string, number>) (*mandatory*): maximum gas per message type, keyed by the protobuf type URL of the message, that a transaction may declare when its fee is paid by an account other than its signer ([[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions)). Keyed by type URL rather than by [MsgType](#msgtype) because it MUST list every VPR message, delegable or not (Create Corporation, Set Sponsor, Grant Sponsorship, Update Exchange Rate and the governance messages included), and the messages of the group module (proposal submission, vote, execution, withdrawal, membership update); a message type absent from the map cannot be fee-granted. Set at genesis from the measured gas profile of each message type with a margin for state-dependent messages, and adjusted by [[ref: governance proposal]].

**Network governance:**

- `vpr_id` (string(32)) (*mandatory*): the identifier of this [[ref: VPR]], from which the identifiers of its credential schemas are built (`vpr:verana:<vpr id>:cs:<id>`, [[MOD-CS-MSG-1]](#mod-cs-msg-1-create-credential-schema)). Lower-case letters, digits and hyphens, starting with a letter, at most 32 characters. Set at the first genesis of the chain, to the chain id of that genesis with its trailing `-<n>` removed, `<n>` being a positive integer without leading zero (`vna-mainnet` for a chain that starts as `vna-mainnet-1`), or to the whole chain id when it has no such ending; a first genesis whose chain id does not give a string of this form is invalid. It is immutable: a chain restarted under another chain id keeps it, so that no schema identifier ever changes. A network started anew, not from an exported genesis, is another registry and takes a chain id that gives another `vpr_id`.
- `council_account` (account) (*mandatory*): the group policy account of the [[ref: council]] ([GOV-1](#network-governance)); set at genesis, immutable.
- `network_governance_framework_versions` (uint64[]) (*mandatory*): the ids of the `GovernanceFrameworkVersion` entries of the [[ref: NGF]], in version order, a few ids ever: the version in force is the last one whose `active_since` is set, a draft in preparation is a last one with `active_since` null ([[MOD-GF-MSG-1]](#mod-gf-msg-1-add-governance-framework-document), [[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version)). Set at genesis ([[NGG]](#ngg-genesis-network-governance-framework)).
- `ngf_acceptance_deadline` (timestamp) (*optional*): end of the grace period opened by the last activation of an [[ref: NGF]] version ([[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version) through a [[ref: governance proposal]]), during which the corporations that accepted a former version keep acting ([[GF-CHECK-1]](#gf-check-1-network-governance-framework-acceptance)); null at the first genesis of the chain.

**Governance Framework:**

- `gf_acceptance_grace_min` (duration) (*mandatory*): the minimum grace period an activation of a governance framework version MUST give to the parties bound by it, whatever the framework ([[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version)); no maximum.
- `gf_document_creation_fee` (number) (*mandatory*): [[ref: creation fee]] of a `GovernanceFrameworkDocument` entry, paid for every document that is created, not for one that is replaced: one created by [[MOD-GF-MSG-1]](#mod-gf-msg-1-add-governance-framework-document), the network's own included, and the first document that [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation) and [[MOD-ES-MSG-1]](#mod-es-msg-1-create-ecosystem) create.

## Network Governance

A [[ref: VPR]] is governed by its [[ref: council]], a group of [[ref: corporations]]. This section is normative.

- [GOV-1] **The council is a group of corporations.** The [[ref: council]] is an x/group of the chain whose members are [[ref: corporations]]: each member address MUST be the `policy_address` of a `Corporation` entry, and a membership update that would add any other address MUST be rejected. Its group policy account is the [[ref: council account]], `GlobalVariables.council_account`, set at genesis and immutable: the members and the decision policy change, the account does not. Realization: the group module's membership messages that target the council group (`MsgUpdateGroupMembers`, `MsgLeaveGroup`) are intercepted by the VPR: every member address MUST resolve to a `Corporation` through the index of [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check), and a member leaves only by council decision ([GOV-4](#network-governance)); the council account is the admin of the council group and of its policy, as a corporation's policy account is of its own group. `MsgUpdateGroupAdmin` and `MsgUpdateGroupPolicyAdmin` that target the council group or its policy MUST be rejected on every path, a council proposal included.
- [GOV-2] **Every network-level decision is a council decision.** The [[ref: council account]] is the sole authority of every message this specification reserves to a [[ref: governance proposal]]: the Update Module Parameters message of every module, [[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit), [[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion), the network path of [[MOD-GF-MSG-1]](#mod-gf-msg-1-add-governance-framework-document) and [[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version), [[MOD-XR-MSG-1]](#mod-xr-msg-1-create-exchange-rate), [[MOD-XR-MSG-3]](#mod-xr-msg-3-set-exchange-rate-state), [[MOD-XR-MSG-4]](#mod-xr-msg-4-grant-exchange-rate-authorization), [[MOD-XR-MSG-5]](#mod-xr-msg-5-revoke-exchange-rate-authorization) and [[MOD-XR-MSG-7]](#mod-xr-msg-7-rescale-exchange-rate). It is also the authority of everything the chain's own modules reserve to a governance authority: software upgrades, consensus and module parameters, and the rules of the validator set. A VPR MUST NOT submit any of these to a vote weighted by bonded or held tokens: holding or bonding tokens confers no governance right, as holding a trust deposit confers none; who validates is itself a council decision under the [[ref: NGF]].
- [GOV-3] **Proposals and votes.** A [[ref: governance proposal]] is a proposal of the council group carrying the messages to execute, submitted by a member corporation. A vote is cast by a member corporation and signed by its `policy_address`: the corporation decides its vote under its own decision policy first, then casts it. No other account votes or proposes in its name: a vote or a proposal made for a member corporation under an authorization of another module is rejected ([Signers](#signers)). The proposal passes when the council's decision policy is met (threshold or percentage, quorum, voting period) and its messages are executed by the [[ref: council account]] in one [[ref: transaction]]; a message that fails aborts the execution, and a proposal is final once one of its messages has failed in an execution. An execution refused before any message runs (before the minimum execution period of the decision policy, for instance) is not a failed execution and leaves the proposal as it was. The messages of a final proposal MUST NOT be executed again, and the council takes the decision again through a new proposal and a new vote. The same rule applies to the proposals of every corporation ([Corporation Module](#corporation-module)).
- [GOV-4] **Membership and policy.** Adding or removing a member and changing the decision policy are council decisions. The criteria to sit on the council, the terms, the quorum and the majorities are stated by the [[ref: NGF]]; this specification requires only that every member be a corporation and that the council keep a member: an update that would leave it without one MUST be rejected. The NGF SHOULD state what becomes of the seat of a corporation that is [[ref: barred]], or that has not accepted the version in force of the NGF once its grace period has ended: the VPR neither removes the seat nor withholds its vote by itself ([[GF-CHECK-1]](#gf-check-1-network-governance-framework-acceptance) applies to the messages of the VPR modules, not to the proposals and votes of the council).
- [GOV-5] **Genesis.** The genesis state MUST contain the council group and its decision policy, and `GlobalVariables.council_account` MUST be its policy account. At the first genesis of the chain, the group MUST have at least three member corporations (`Corporation` entries created at genesis) ([GCO](#gco-genesis-council)).
- [GOV-6] **Ecosystems and corporations.** The same mechanism applies one level down: the [[ref: EGA]] of an ecosystem is its controller corporation, which decides through its own group, and a corporation's own acts are decided by its members under its decision policy ([Corporation](#corporation)). Nothing in an ecosystem's governance goes through the council.

## Module Requirements

### Authorization and Fee Grants

#### Delegable Module Messages

Most VPR module messages (Msg) **support delegation** and follow the pattern described below.

Delegable messages are defined as messages that a `corporation` lets another account sign on its behalf, provided that the appropriate authorization has been granted: a [[ref: delegate]] under a [DelegateAuthorization](#delegateauthorization), the [[ref: VS account]] of one of its [VerifiableService](#verifiableservice) entries ([[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks)), or either, as each message states.

Such messages conceptually involve **two roles**:

- `corporation` (account):
  The `policy_address` of the `Corporation` that owns the created or manipulated resource. It is a **field** of the Msg, not a signer: a group policy account holds no key and cannot sign a transaction. When a delegate executes the Msg, [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) authenticates the field through the authorization the corporation granted to that delegate; when the corporation executes the Msg itself, through a passed proposal of its [[ref: group]], the policy account executes it and is then its only signer.

- `signer` (account):
  The `account` that signs and executes the Msg. It is one of three:
  a [[ref: delegate]], which MUST be explicitly authorized by the `corporation` for the given message type;
  the [[ref: VS account]] of an entry, on the VS Account Authorization path of a message that offers one;
  or the `corporation` account itself, when the corporation executes the Msg through a passed proposal of its group.
  The path is known from the field: `signer` equal to `corporation` is the group-proposal path. The messages reserved to VS accounts ([[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance), [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation)) use the same field: there `signer` is always the VS account of the entry, as each of them states.

When a delegable message is executed by a delegate or by a VS account, that account is the only signer and both roles are authenticated and enforced by the authorization system; every message that a delegate can execute can also be executed by the corporation itself, through a passed proposal of its group: `signer` is then the `corporation` account, which is the only signer, [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) is the only authorization check, and no delegate authorization, spend limit or fee grant applies. The two messages reserved to VS accounts ([[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance), [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation)) offer no such path: they are executed during an exchange, by the service itself.

Using this model makes it possible to:

- identify, within the Msg, both the authenticated `corporation` and the executing `signer`,
- allow network fees to be paid either by the `signer` account or by the `corporation` account via a fee grant.

For the execution of delegable messages:

- a delegate MUST have a valid authorization from the `corporation` for the specific message type being executed.

A `corporation` is not required to authorize the same delegate for all message types.  
It is entirely up to the `corporation` to decide **which accounts may execute which messages**.

- Authorizations are granted to individual `account`s through corporation-level proposals (a Cosmos SDK group proposal, the `policy_address` being a group policy account) or by a delegate that holds the `GrantDelegateAuthorization` authorization ([[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization)).
- Authorizations MAY include an optional `spend_limit` and an optional `expiration` date.
- A `spend_limit` bounds what the delegate's own messages debit. It does not bound what an account appointed by the delegate spends: a delegate that holds `GrantDelegateAuthorization` appoints other delegates ([[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization)), and one that holds `RegisterVerifiableService` or `UpdateVerifiableService` appoints VS accounts and sets their budgets ([[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service)). Granting these message types is a decision of the corporation about whom it trusts with its funds.

#### Not Delegable Module Messages

Some module messages are not [[ref: delegable messages]] and specify only a `signer`:

- `signer` (account):
  The `policy_address` of the `Corporation` that owns the manipulated resource: the policy account of the corporation's [[ref: group]] executes the Msg when a proposal passes, and is its only signer. These messages carry no `corporation` field.

Such messages **cannot be delegated** and MUST be executed exclusively through a **corporation proposal**.

#### Governance-Signed Module Messages

Some module messages can be executed **only through a VPR council [[ref: governance proposal]]**.

These messages are executable only by the [[ref: council account]], through a proposal of the council group ([GOV-2](#network-governance), [GOV-3](#network-governance)); they are not delegable, and no other account, delegate or corporation, can execute them. Their signer field is `signer`, as in every other message, and it MUST be `GlobalVariables.council_account`.

#### Signers

The account named in the `signer` field of a VPR message MUST itself be a signer of the transaction that carries the message. The only exception is a policy account that executes a passed proposal of its own group, whether the group is a corporation's, the council's or any other. No other dispatch is accepted: a VPR message carried by an `x/authz` `MsgExec`, or by any other message through which an account acts in the name of another, MUST be rejected. A delegate therefore cannot pass its authorization on: an account acts for a corporation only under a `DelegateAuthorization` of its own, with the acceptance and the limits that go with it ([[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks)), or as the VS account of an entry.

A policy account acts only through the proposals of its own group. An `x/authz` grant whose granter is the `policy_address` of a corporation or the [[ref: council account]] MUST be rejected, and so MUST any message executed in the name of such an account otherwise than by a passed proposal of its group. This holds for every VPR message, the non-delegable ones included, and for the messages of the group module: a member corporation casts its vote in the council, and submits a proposal to it, only by a proposal of its own group ([GOV-3](#network-governance)). A corporation that wants an account to act for it grants that account a `DelegateAuthorization`; no other form of delegation exists.

#### Fee Grants

A `corporation` MAY allow its delegates and VS accounts to pay **network transaction fees** using the `corporation`’s funds.

The fee grants of this specification, the `FeeGrant` entries, are **not created directly**.  
They are created, updated, and revoked **exclusively by Delegation module messages**.  
When an authorization is created or updated, it MAY optionally include an associated fee grant.

Every fee-granted transaction pays the required fee of [[NET-FEE-2]](#net-fee-2-required-fee), never the declared excess, and is subject to the per-message gas cap of [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions).

#### Sponsored Corporations

A `corporation` MAY be funded by another `corporation`, its [[ref: sponsor]]. The sponsor declares the budget it is willing to pay ([[MOD-DE-MSG-10]](#mod-de-msg-10-grant-sponsorship)); the sponsored corporation elects that sponsor ([[MOD-CO-MSG-4]](#mod-co-msg-4-set-sponsor)); either side can end the arrangement at any time ([[MOD-DE-MSG-11]](#mod-de-msg-11-revoke-sponsorship), or [[MOD-CO-MSG-4]](#mod-co-msg-4-set-sponsor) with a null sponsor). Both the grant and the election are treasury decisions and are executed through corporation proposals only; revocation is delegable.

While a sponsorship is active, every fund movement a VPR method performs for the sponsored corporation (escrow funding, exchange payments and Verifiable User Agent rewards, slash repayment, [[ref: creation fees]], fee receipts; an escrow refund returns to the account that funded it, [[FUND-CHECK-2]](#fund-check-2-credit)) is performed on its [[ref: funding account]], resolved by [[FUND-CHECK]](#fund-check-funding-account-resolution) at execution time, and the sponsored corporation's `policy_address` never needs to hold [[ref: native denom]]. The sponsorship changes **who pays**, nothing else:

- trust units are minted to the sponsored corporation, which keeps its trust score, its slash debts and its bars ([[ref: barred]]);
- `Accreditation` entries, `DelegateAuthorization` and `FeeGrant` entries, the VS account configuration of `VerifiableService` entries, and their spend limits, are untouched: the sponsor adds a payer in front of the corporation's own account and never widens what a delegate may do;
- the sponsor's own trust deposit and debts are unaffected by what it funds; its exposure is bounded by the sponsorship's `spend_limit`, `fee_spend_limit` and `expiration`, and by its right to revoke.

Network fees are covered through the standard fee-grant machinery: the grantee keeps naming the sponsored corporation's `policy_address` as fee `granter`, the corporation's own allowance is checked as usual, and the debit is then taken from the funding account (see the [Delegation Module](#delegation-module) note). What a transaction can draw is bounded by the network, not by the sponsorship: the required fee of [[NET-FEE-2]](#net-fee-2-required-fee) is deducted exactly, and the per-message gas cap of [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions) applies to every fee-granted transaction. Resolution is one level deep: a sponsor pays from its own `policy_address`; its own sponsor, if any, is never consulted.

#### [AUTHZ-CHECK] Common Authorization and Fee Grant Checks

For any **delegable message** executed by a delegate or by a VS account on behalf of a `corporation`, the checks of the authorization mode in use MUST hold: [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) then [[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks) for a delegate acting under a [DelegateAuthorization](#delegateauthorization), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) then [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) for a VS account where the method names that path (the two modes are exclusive for a given account, [[MOD-DE-MSG-3-2]](#mod-de-msg-3-2-grant-delegate-authorization-basic-checks)); if any fails, the [[ref: transaction]] MUST abort. The [[ref: governance framework acceptance]] checks follow: [[GF-CHECK-1]](#gf-check-1-network-governance-framework-acceptance) for the corporation on every message (run by [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check), so that the non-delegable messages and the group-proposal paths, which invoke that check alone, are gated too), [[GF-CHECK-2]](#gf-check-2-corporation-governance-framework-acceptance-by-a-delegate) for a delegate acting under a `DelegateAuthorization` ([[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks) step 4). The authorization checks ([[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks), [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) — existence, message-type membership, cycle reset, corporation registration, and the operation `spend_limit`) are **preconditions** verified by the VPR method before any method-specific checks. The fee-grant checks ([[AUTHZ-CHECK-2]](#authz-check-2-fee-grant-checks) and the fee-payment part of [[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks)) are instead realized at **transaction-fee-processing time** (see the note below), not as VPR preconditions.

> Note: the grantee elects corporation-paid fees by setting the transaction's fee `granter` to the corporation's `policy_address`; the corporation's `x/feegrant` allowance then performs the fee-grant checks ([[AUTHZ-CHECK-2]](#authz-check-2-fee-grant-checks), and the fee-payment part of [[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks)) during fee processing — see the [Delegation Module](#delegation-module) note. The VPR method does not re-check or deduct those fees.

##### [AUTHZ-CHECK-1] Delegate Authorization checks

1. A `DelegateAuthorization` `dauthz` MUST exist where `dauthz.corporation_id` = `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account by [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), `dauthz.delegate` = `signer`, and `dauthz.msg_types` includes the current message type.
2. If `dauthz.expiration` is set:
   - if `dauthz.period` is set and `now() >= dauthz.expiration`:
     - if `dauthz.spend_limit` is set, set `dauthz.remaining_spend := dauthz.spend_limit`.
     - set `dauthz.expiration := now() + dauthz.period`.
   - else, `dauthz.expiration` MUST be strictly greater than `now()`. Abort otherwise.
3. If `dauthz.spend_limit` is set, `dauthz.remaining_spend` MUST be sufficient for the operation. After successful execution, the consumed amount MUST be deducted from `dauthz.remaining_spend` (per matching `denom` entry). The **consumed amount** of a message is what its method debits for the corporation through [[FUND-CHECK-1]](#fund-check-1-debit), per [[ref: denom]], whichever account funds it, the corporation's own or its sponsor's. It is zero for a message that debits nothing, such as [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding), whose amounts all come from the escrow: what a corporation receives, in its account or as [[ref: trust units]], is never counted.
4. [[GF-CHECK-2]](#gf-check-2-corporation-governance-framework-acceptance-by-a-delegate) MUST pass for `dauthz` and `co`: the delegate has accepted the corporation's [[ref: CGF]] version in force, or a former one within the grace period of the activation.

##### [AUTHZ-CHECK-2] Fee Grant checks

If the transaction fees are paid by the `corporation` account (via fee grant) instead of the `signer` account:

> Realization: this check is performed by the corporation's `x/feegrant` allowance during standard transaction-fee processing (see the [Delegation Module](#delegation-module) note), not by the VPR message handler. The allowance enforces steps 1–3 below — existence + message-type filter (step 1), cycle reset (step 2), and sufficiency (step 3) — and the fee-deduction path performs the debit from the corporation's account, or from its sponsor's under the sponsored-fees rule of the [Delegation Module](#delegation-module). Steps 1–3 therefore specify the behaviour the allowance MUST realize, not separate handler logic; `fg.remaining_spend` reflects the allowance's running balance (see the [FeeGrant](#feegrant) entity). The same fee-processing step enforces the per-message gas cap of [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions) and deducts the required fee of [[NET-FEE-2]](#net-fee-2-required-fee).

1. A `FeeGrant` `fg` MUST exist where `fg.grantor_corporation_id` = `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account by [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), `fg.grantee` = `signer`, and `fg.msg_types` includes the current message type. That the fee granter is the corporation of the message, which an allowance cannot see, is enforced at fee processing by the rule "A corporation pays only for its own messages" of the [Delegation Module](#delegation-module).
2. If `fg.expiration` is set:
   - if `fg.period` is set and `now() >= fg.expiration`:
     - if `fg.spend_limit` is set, set `fg.remaining_spend := fg.spend_limit`.
     - set `fg.expiration := now() + fg.period`.
   - else, `fg.expiration` MUST be strictly greater than `now()`. Abort otherwise.
3. If `fg.spend_limit` is set, `fg.remaining_spend` MUST be sufficient for the required fee of [[NET-FEE-2]](#net-fee-2-required-fee), the only amount deducted. The fee is then deducted from `fg.remaining_spend` (per matching `denom`) **by the `x/feegrant` allowance during fee processing — the VPR method MUST NOT deduct it again** (a second, handler-side deduction would double-charge the corporation).

##### [AUTHZ-CHECK-3] VS Account Authorization checks

A second authorization mode exists for [[ref: VS accounts]]. It is used when a corporation lets the `vs_account` of one of its [VerifiableService](#verifiableservice) entries execute a set of message types, scoped to that entry and to the `Accreditation` entries that reference it. The authorization model differs from other delegable messages: it relies on the configuration fields of the [VerifiableService](#verifiableservice) entry and its [VsAccountBudget](#vsaccountbudget) instead of [DelegateAuthorization](#delegateauthorization) entries, and the signing account is the one recorded on the `VerifiableService` entry.

> Note: the set of messages a `vs_account` is authorized to execute in the context of an entry is declared when the configuration is set ([[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service), [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation)) or replaced ([[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service)) and stored in `vs.msg_types`. One configuration covers every role the identifier holds: the role-specific checks of each message decide what the VS account can do with a given `Accreditation` entry.

Given a `corporation`, the signing account `signer`, a **primary entry** `perm` (an `Accreditation` entry determined by the calling method, or null when the calling method takes a `vs_id` directly, as [[MOD-AC-MSG-15]](#mod-ac-msg-15-trigger-resolver) does or as [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance) and [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation) do for a party acting without an entry), the `VerifiableService` entry `vs` (`VerifiableService[perm.vs_id]`, or the entry identified by the given `vs_id`) and the current message type `msg_type`:

1. If `perm` is not null, it MUST be an [[ref: active accreditation]]. Abort otherwise.
2. `vs.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account by [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), and `vs.vs_account` MUST equal `signer`. Abort otherwise.
3. `vs.msg_types` MUST be non-empty. Abort otherwise (step 2 already ties the entry to `co` and `signer`).
4. `msg_type` MUST be in `vs.msg_types`. Abort otherwise.
5. Operation-budget cycle. If `vs.period` is set (which implies a [VsAccountBudget](#vsaccountbudget) exists for `vs.id`), load that `budget`; if `now() >= budget.expiration`:
   - set `budget.remaining_spend := budget.spend_limit`.
   - set `budget.expiration := now() + vs.period`.

   This step never aborts: `budget.expiration` is the end of the current budget cycle, not a validity window (an entry has none; step 1 enforces the window of the primary entry when there is one). The advance is `now() + vs.period`, so cycles drift with usage — intentional: drift never yields more budget per unit of time.
6. If a [VsAccountBudget](#vsaccountbudget) `budget` exists for `vs.id` (loading it if step 5 did not), `budget.remaining_spend` MUST be sufficient for the operation. After successful execution, the consumed amount MUST be deducted from `budget.remaining_spend` (per matching `denom` entry); the entry itself is not written. The consumed amount is the one [[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks) step 3 defines: what the method debits for the corporation, and zero when it debits nothing, as when the VS account of a validator executes [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding).

> Note: step 1 is what prevents the use of an `Accreditation` entry that is not, or is no longer, an [[ref: active accreditation]]: an entry that has never been validated has no `effective_from` yet, a revoked or expired entry no longer exists, and a slashed participation fails the definition. The configuration itself is unaffected by the state of any single `Accreditation` entry: the same VS account keeps acting for the identifier's other entries, unless the bar of one participation stops its corporation in the whole ecosystem ([[BAR-CHECK-1]](#bar-check-1-ecosystem-bar)). A renewal is unaffected too: [[MOD-AC-MSG-2]](#mod-ac-msg-2-renew-onboarding) sets `onboarding_state` back to PENDING, but the entry stays active until its `effective_until`.

##### [AUTHZ-CHECK-4] VS Account Fee Grant checks

If the [[ref: transaction]] fees are paid by the `corporation` account (via fee grant) instead of the signing account, using the same entry `vs` resolved in [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks):

> Realization: the corporation's fee **payment and its periodic cap** are both enforced by the account's `x/feegrant` allowance at transaction-fee-processing time — an `AllowedMsgAllowance` over every [MsgType](#msgtype) value, wrapping a `PeriodicAllowance` whose `period` is `GlobalVariables.vs_account_fee_period` and whose per-period limit is the **sum** of the `fee_spend_limit` of the entries the account is the VS account of with a non-empty `fee_spend_limit` ([[MOD-DE-MSG-5-5]](#mod-de-msg-5-5-adjust-vs-account-fee-allowance)). The `PeriodicAllowance` resets itself during fee deduction, so a transaction arriving after a fee-cycle boundary needs no prior reset. There is no per-entry fee ledger: the VPR checks no fee amount and deducts nothing; step 1 below, made by the method, is its only check. The per-message gas cap of [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions) applies to every transaction paid through this allowance.

1. `vs.fee_spend_limit` MUST be non-empty, else abort (the corporation has not enabled fee payment for this entry).

> Ordering caveat: the corporation's fee is paid by the `x/feegrant` allowance **during fee processing, before** the VPR method runs. If the method then aborts (any failed precondition, including [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) step 1), the already-paid fee is **NOT** refunded (the reverted transaction still consumed gas). The periodic cap bounds this exposure to the allowance's per-period limit, whichever entry or message type the failed transaction concerned.

##### [AUTHZ-CHECK-5] Corporation Registration check

A `Corporation` entry `co` MUST exist whose `co.policy_address` equals the message's `corporation` account, or its `signer` account for the messages that carry no `corporation` field ([[MOD-CO-MSG-4]](#mod-co-msg-4-set-sponsor), [[MOD-DE-MSG-10]](#mod-de-msg-10-grant-sponsorship), [[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier)). If none exists, the [[ref: transaction]] MUST abort with an error indicating that the message's `corporation` account has not yet been registered as the `policy_address` of a [[ref: corporation]] (see [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation)). The resolved `co.id` is the `corporation_id` used by the message.

> Exception: this check MUST NOT be applied for [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation), whose explicit purpose is to register a new `Corporation` and bind a `policy_address` to it. Uniqueness holds there by construction: the group policy account is created by the method itself, so no `Corporation` entry can reference it yet.

This check applies to every message of a VPR module executed for a corporation (it carries a `corporation` account, or its `signer` is the corporation's own account): through [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) for a delegable message executed by a delegate or by a VS account, and directly for a non-delegable message and for a group-proposal path, whose checks name it. As a result, every such message requires the message's `corporation` account to be the `policy_address` of a registered `Corporation`. Once `co` is resolved, this check MUST also run [[GF-CHECK-1]](#gf-check-1-network-governance-framework-acceptance) on `co`, except for [[MOD-GF-MSG-3]](#mod-gf-msg-3-accept-governance-framework-version) with `network` true, which renews the acceptance: no path, delegate or proposal, reaches an act of a corporation in a VPR module without the network governance framework gate.

#### [GF-CHECK] Governance Framework Acceptance Checks

A party acts under a [[ref: governance framework]] only after recording its [[ref: governance framework acceptance]] of the version in force ([[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation), [[MOD-GF-MSG-3]](#mod-gf-msg-3-accept-governance-framework-version), [[MOD-GF-MSG-4]](#mod-gf-msg-4-accept-corporation-governance-framework)). When a new version is activated, the activation opens a grace period ([[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version)) during which the parties that accepted a former version keep acting; after it, a party that has not accepted the new version is blocked until it does; a corporation blocked this way re-accepts through a delegate authorized for [[MOD-GF-MSG-3]](#mod-gf-msg-3-accept-governance-framework-version) or, when it has none, through a group proposal, since [[MOD-GF-MSG-3]](#mod-gf-msg-3-accept-governance-framework-version) with `network` true is exempt from [[GF-CHECK-1]](#gf-check-1-network-governance-framework-acceptance) on both paths. Let `now` be the block time. Each check is one key lookup: the deadline is stored on the subject of the framework (`GlobalVariables`, `Ecosystem`, `Corporation`) by the activation that set it; a deadline in the past has no effect, and a second activation during a grace replaces the deadline by the new version's.

##### [GF-CHECK-1] Network governance framework acceptance

Applies to every message executed for a corporation, delegable or not (it carries a `corporation` account, or its `signer` is the corporation's own account), except [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation), which records the acceptance, and [[MOD-GF-MSG-3]](#mod-gf-msg-3-accept-governance-framework-version) with `network` true, which renews it; it is evaluated by [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check), after the resolution of the `Corporation` entry `co`, on every path that resolves it. It applies to the messages of the VPR modules only. The messages of the group module are outside it, the proposals and votes of the council included ([GOV-3](#network-governance)): a member corporation that has not accepted the version in force still votes, and what becomes of its seat is for the [[ref: NGF]] to state ([GOV-4](#network-governance)); to create an ecosystem, register a service or execute any other VPR message, it accepts the version in force like every corporation. Let `ngf` be the version in force of the [[ref: NGF]] (the last entry of `GlobalVariables.network_governance_framework_versions` whose `active_since` is set).

1. The check passes when `co.accepted_ngf_version` = `ngf.version`.
2. Else it passes when `GlobalVariables.ngf_acceptance_deadline` is not null and `now` < `GlobalVariables.ngf_acceptance_deadline` (the grace period of the version in force).
3. Else the [[ref: transaction]] MUST abort with an error naming the version to accept.

##### [GF-CHECK-2] Corporation governance framework acceptance by a delegate

Applies to a delegate acting under a [DelegateAuthorization](#delegateauthorization) `dauthz` ([[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks)). It does not apply to a corporation acting for itself through its group policy (the author of its [[ref: CGF]] accepts nothing), nor to a VS account ([[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks)), the account of a service run by the corporation or by its integrator, whose obligations are contractual: a CGF activation never stops a running service.

1. The check passes when `dauthz.accepted_cgf_version` = `co.active_version`.
2. Else it passes when `dauthz.accepted_cgf_version` is not null, `co.acceptance_deadline` is not null and `now` < `co.acceptance_deadline`.
3. Else the [[ref: transaction]] MUST abort with an error naming the version to accept. A newly authorized delegate therefore accepts the version in force before its first use of the authorization, grace period or not ([[MOD-GF-MSG-4]](#mod-gf-msg-4-accept-corporation-governance-framework)).

##### [GF-CHECK-3] Ecosystem governance framework acceptance

Applies to every message of the [Accreditation Module](#accreditation-module) that acts under a `CredentialSchema` entry `cs`, as applicant, validator, grantor, issuer, verifier or holder, for the ecosystem `e` = `Ecosystem[cs.ecosystem_id]` and the message's corporation `co`, except when `co.id` = `e.corporation_id` (the controller of the ecosystem is the author of its [[ref: EGF]]), and except the sanction messages of the ecosystem ([[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit), [[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)) and the two exits a party keeps whatever it has accepted: [[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request), which recovers its escrow, and [[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation) when the corporation revokes its own entry (Option #3), which lets it leave the ecosystem. It does not apply either to [[MOD-AC-MSG-15]](#mod-ac-msg-15-trigger-resolver), in its `vs_id` form or in its `id` form: that message writes nothing and only asks for a new trust resolution. Let `acc` be `EcosystemAcceptance[(e.id, co.id)]`.

1. The check passes when `acc` exists and `acc.version` = `e.active_version`.
2. Else it passes when `acc` exists, `e.acceptance_deadline` is not null and `now` < `e.acceptance_deadline`.
3. Else the [[ref: transaction]] MUST abort with an error naming the version to accept. A party that has never accepted the EGF of an ecosystem, including an issuer or a verifier acting with no entry under an `OPEN` or `CREDENTIAL` schema, accepts the version in force before its first act in the ecosystem ([[MOD-GF-MSG-3]](#mod-gf-msg-3-accept-governance-framework-version)).

A message that runs this check MUST then run [[BAR-CHECK-1]](#bar-check-1-ecosystem-bar) for the same `co` and `e`.

> Note: an act that reaches no transaction (a credential issued, or a presentation requested, under a schema whose exchange requires no record) is not checked by the VPR; the counterparty enforces the acceptance through the acceptance history that indexers serve from the events of [[MOD-GF-MSG-3]](#mod-gf-msg-3-accept-governance-framework-version) ([[ref: VT spec]]), and the ecosystem bar likewise.

#### [BAR-CHECK] Ecosystem Bar Checks

A corporation that has a [[ref: barred]] participation in an ecosystem cannot act in that ecosystem until the debt is repaid ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)) and the exclusion lifted ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)). The barred participations of a corporation in an ecosystem are listed on its [EcosystemBar](#ecosystembar) entry, so that the check is one key lookup.

##### [BAR-CHECK-1] Ecosystem bar

Applies to every message that runs [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance), after it, for the same ecosystem `e` and corporation `co`, and to a slash executed by a validator ancestor ([[MOD-AC-MSG-12-2-2]](#mod-ac-msg-12-2-2-slash-participation-trust-deposit-authority-checks) Option #1). It does not apply to the controller of the ecosystem, nor to the messages a barred corporation keeps: [[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request), and [[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation) when the corporation revokes its own entry.

1. `EcosystemBar[(e.id, co.id)]` MUST NOT exist, else the [[ref: transaction]] MUST abort with an error naming the participations it lists.

> Note: the checks each message makes on the participation it acts for are unchanged; this check adds the other participations of the corporation in the ecosystem. It refuses acts only: it makes no `Accreditation` entry inactive, and a corporation it stops still receives the fees its entries are beneficiaries of. Repay Slash ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)) is not subject to it, so a barred corporation can always repay; nor is Revoke Digest ([[MOD-DI-MSG-2]](#mod-di-msg-2-revoke-digest)), which only withdraws trust. The messages in which another party depends on the corporation name the check for that party: the applicant of [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding), the validator of [[MOD-AC-MSG-1]](#mod-ac-msg-1-start-onboarding) and [[MOD-AC-MSG-2]](#mod-ac-msg-2-renew-onboarding).

##### [BAR-CHECK-2] Maintenance

A method that changes `unrepaid_slash` or `excluded` on a `ParticipationTrustDeposit` entry `d` ([[MOD-TD-MSG-7]](#mod-td-msg-7-record-ecosystem-slash), [[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash), [[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)) MUST, after the change, with `e_id` = `CredentialSchema[d.schema_id].ecosystem_id` and `c_id` = `VerifiableService[d.vs_id].corporation_id`:

1. if `d` is barred (`d.unrepaid_slash` > 0 or `d.excluded` is true): add the key of `d` to `EcosystemBar[(e_id, c_id)].participations` unless it is already listed, creating the entry if it does not exist;
2. else: remove the key of `d` from `EcosystemBar[(e_id, c_id)].participations` if it is listed, and delete the entry if its list becomes empty.

The list is the set of the barred participations, never a count: applied twice, the rule changes nothing. When the rule adds or removes a key, the event of the calling method also carries `e_id`, `c_id` and whether the key was added or removed.

#### [FUND-CHECK] Funding Account Resolution

Given a `Corporation` entry `co`, its **active sponsor** `sp` is the `Corporation` entry whose `id` equals `co.sponsor_corporation_id`, provided that `co.sponsor_corporation_id` is not null and a `Sponsorship` entry `s` exists with `s.sponsor_corporation_id` = `sp.id`, `s.sponsored_corporation_id` = `co.id`, and (`s.period` is set, or `s.expiration` is null, or `s.expiration` > `now()`). Otherwise `co` has no active sponsor. Before any use of `s`, if `s.period` is set and `now() >= s.expiration`, the cycle is reset: if `s.spend_limit` is set, `s.remaining_spend` := `s.spend_limit`; `s.expiration` := `now() + s.period`.

##### [FUND-CHECK-1] Debit

A method that debits funds **from** a corporation `co` resolves its funding account **once per message**. Let `totals` be the set of amounts the method must debit, summed per [[ref: denom]] (for instance the deposit-bound amounts, the Verifiable User Agent rewards and, under COIN pricing, the fees, all added per denom), and let `msg_type` be the type of the message being executed. The accounts below are tried in order; the first account that qualifies pays **every** amount of `totals`, and the method MUST abort if none does:

1. the active sponsor's `policy_address` `sp.policy_address`, if `co` has an active sponsor `s`, `msg_type` is in `s.msg_types` (or `s.msg_types` is absent), and, for every denom of `totals`, `s.remaining_spend` (when `s.spend_limit` is set) covers the total for that denom and `sp.policy_address` has an available balance of at least that total. A denom absent from `s.spend_limit` is not covered. After the debits, if `s.spend_limit` is set, `s.remaining_spend` MUST be decremented by each total for its denom, exactly once, by the calling method;
2. the corporation's own `co.policy_address`, if it has an available balance of at least the total for every denom of `totals`.

The account selected in step 1 or 2 is the **funding account** of the message: every transfer and every [[MOD-TD-MSG-1]](#mod-td-msg-1-mint-trust-units) call of the method names it as source, and the called methods only transfer, they never resolve or decrement. When the debit funds an escrow, the method records the selected account (see `Accreditation.onboarding_funding_account`), so that one escrow always has one funder.

> Note: step 2 is the pre-sponsorship behaviour. A sponsorship is strictly additive: it never lets a delegate spend more than its own authorization allows, and a corporation that keeps its `policy_address` empty is simply blocked, with an explicit error, whenever its sponsor cannot pay. Implementations SHOULD emit an event when step 1 fails for a corporation that has an active sponsor, so that the sponsor can be alerted. A precondition of the form "the funding account of `corporation` MUST cover …" means that this resolution succeeds for the message's totals.

##### [FUND-CHECK-2] Credit

When a method MUST credit an amount **to** a corporation `co` (fees received as a validator or as a beneficiary, Verifiable User Agent rewards), the amount MUST be transferred to `sp.policy_address` if `co` has an active sponsor `sp`, else to `co.policy_address`. Escrow refunds are the exception: they return to the recorded `Accreditation.onboarding_funding_account`, whoever the sponsor is at refund time.

> Note: the credit rule keeps a sponsored corporation free of [[ref: native denom]] and of other on-chain assets under any schema pricing; the sponsor and the sponsored corporation settle such receipts off-chain under their agreement. Trust units are never affected by this rule: they are minted to the corporation that performed the trust operation.

#### Example

A corporation `corporationABC` wants to authorize a delegate account `accountABC` to execute the  
[Start Onboarding](#mod-ac-msg-1-start-onboarding),
[Validate Onboarding](#mod-ac-msg-3-validate-onboarding), and
[Trigger Resolver](#mod-ac-msg-15-trigger-resolver)
 messages.

Additionally, the corporation wants `accountABC` to pay the transaction fees for this message using the corporation's funds.

To achieve this, `corporationABC` MUST:

- create an **authorization** from `corporationABC` to `accountABC` for the  
  [Start Onboarding](#mod-ac-msg-1-start-onboarding),
[Validate Onboarding](#mod-ac-msg-3-validate-onboarding), and
[Trigger Resolver](#mod-ac-msg-15-trigger-resolver) message types, optionally enabling an associated fee grant.

As a result, `accountABC` is authorized to:

- execute the specified messages type on behalf of `corporationABC`, including any state changes and fund movements that are a direct consequence of that message, and
- pay the network transaction fees for that message using the funds of `corporationABC`, via the associated fee grant.

### Method List

| Module                         | Method Name                             | Relative REST API path           | Type   |Requirements      | Signers |
|--------------------------------|-----------------------------------------|----------------------------------|--------|------------------|---|
| Corporation               | Create Corporation                       | N/A (Tx)                         | Msg    | [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation)   | any account |
|                                | Update Corporation                           | N/A (Tx)                         | Msg    | [[MOD-CO-MSG-2]](#mod-co-msg-2-update-corporation)   | corporation (group proposal) OR corporation + delegate |
|                                | Update Corporation Module Parameters         | N/A (Tx)                         | Msg    | [[MOD-CO-MSG-3]](#mod-co-msg-3-update-module-parameters)   | [[ref: governance proposal]] |
|                                | Set Sponsor                                  | N/A (Tx)                         | Msg    | [[MOD-CO-MSG-4]](#mod-co-msg-4-set-sponsor)   | corporation (group proposal) |
|                                | Get Corporation                              | /co/v1/get                       | Query  | [[MOD-CO-QRY-1]](#mod-co-qry-1-get-corporation)   | N/A |
|                                | List Corporation Module Parameters           | /co/v1/params                    | Query  | [[MOD-CO-QRY-3]](#mod-co-qry-3-list-module-parameters)   | N/A |
| Ecosystem                 | Create Ecosystem                 |    N/A (Tx)                    | Msg    | [[MOD-ES-MSG-1]](#mod-es-msg-1-create-ecosystem)   | corporation (group proposal) OR corporation + delegate |
|                                | Update Ecosystem                   |       N/A (Tx)                   | Msg    | [[MOD-ES-MSG-2]](#mod-es-msg-2-update-ecosystem)   |corporation (group proposal) OR corporation + delegate |
|                                | Archive Ecosystem                  |        N/A (Tx)                 | Msg    | [[MOD-ES-MSG-3]](#mod-es-msg-3-archive-ecosystem)   |corporation (group proposal) OR corporation + delegate |
|                                | Update Ecosystem Module Parameters             |         N/A (Tx)                 | Msg    | [[MOD-ES-MSG-4]](#mod-es-msg-4-update-module-parameters)   |[[ref: governance proposal]] |
|                                | Get Ecosystem                      | /ec/v1/get                  | Query  | [[MOD-ES-QRY-1]](#mod-es-qry-1-get-ecosystem)   |N/A |
|                                | List Ecosystem Module Parameters               | /ec/v1/params                 | Query  | [[MOD-ES-QRY-3]](#mod-es-qry-3-list-module-parameters)   |N/A |
| Governance Framework      | Add Governance Framework Document            | N/A (Tx)                         | Msg    | [[MOD-GF-MSG-1]](#mod-gf-msg-1-add-governance-framework-document)   | corporation (group proposal) OR corporation + delegate, or [[ref: governance proposal]] (NGF) |
|                                | Increase Active Governance Framework Version | N/A (Tx)                         | Msg    | [[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version)   | corporation (group proposal) OR corporation + delegate, or [[ref: governance proposal]] (NGF) |
|                                | Accept Governance Framework Version          | N/A (Tx)                         | Msg    | [[MOD-GF-MSG-3]](#mod-gf-msg-3-accept-governance-framework-version)   | corporation (group proposal) OR corporation + delegate |
|                                | Accept Corporation Governance Framework      | N/A (Tx)                         | Msg    | [[MOD-GF-MSG-4]](#mod-gf-msg-4-accept-corporation-governance-framework)   | delegate |
|                                | Update Governance Framework Module Parameters | N/A (Tx)                        | Msg    | [[MOD-GF-MSG-5]](#mod-gf-msg-5-update-module-parameters)   | [[ref: governance proposal]] |
|                                | Get Governance Framework Version             | /gf/v1/get                       | Query  | [[MOD-GF-QRY-1]](#mod-gf-qry-1-get-governance-framework-version)   | N/A |
|                                | Get Ecosystem Acceptance                     | /gf/v1/acceptance                | Query  | [[MOD-GF-QRY-2]](#mod-gf-qry-2-get-ecosystem-acceptance)   | N/A |
|                                | List Governance Framework Module Parameters  | /gf/v1/params                    | Query  | [[MOD-GF-QRY-3]](#mod-gf-qry-3-list-module-parameters)   | N/A |
| Credential Schema              | Create Credential Schema              |       N/A (Tx)                   | Msg    | [[MOD-CS-MSG-1]](#mod-cs-msg-1-create-credential-schema)   |corporation (group proposal) OR corporation + delegate |
|                                | Update a Credential Schema              |      N/A (Tx)                     | Msg    | [[MOD-CS-MSG-2]](#mod-cs-msg-2-update-credential-schema)   |corporation (group proposal) OR corporation + delegate |
|                                | Archive Credential Schema               |       N/A (Tx)                      | Msg    | [[MOD-CS-MSG-3]](#mod-cs-msg-3-archive-credential-schema)   |corporation (group proposal) OR corporation + delegate |
|                                | Update CS Module Parameters             |       N/A (Tx)                      | Msg    | [[MOD-CS-MSG-4]](#mod-cs-msg-4-update-module-parameters)   |[[ref: governance proposal]] |
|                                | Get a Credential Schema                 | /cs/v1/get                  | Query  | [[MOD-CS-QRY-2]](#mod-cs-qry-2-get-credential-schema)   |N/A  |
|                                | Render JSON Schema                      | /cs/v1/js/{id}               | Query  | [[MOD-CS-QRY-3]](#mod-cs-qry-3-render-json-schema)   |N/A  |
|                                | List CS Module Parameters               | /cs/v1/params                 | Query  | [[MOD-CS-QRY-4]](#mod-cs-qry-4-list-module-parameters)   |N/A  |
| Accreditation                    | Start Onboarding                     |     N/A (Tx)                       | Msg    | [[MOD-AC-MSG-1]](#mod-ac-msg-1-start-onboarding)    |corporation (group proposal) OR corporation + delegate |
|                                | Renew Onboarding                   |       N/A (Tx)                     | Msg    | [[MOD-AC-MSG-2]](#mod-ac-msg-2-renew-onboarding)    |corporation (group proposal) OR corporation + delegate |
|                                | Validate Onboarding          |        N/A (Tx)                     | Msg    | [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding)    |corporation (group proposal) OR corporation + delegate OR corporation + vs_account of the validator's entry |
|                                | Withdraw Onboarding Request       |         N/A (Tx)                    | Msg    | [[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request)    |corporation (group proposal) OR corporation + delegate |
|                                | Create Root Accreditation                  |         N/A (Tx)                | Msg    | [[MOD-AC-MSG-7]](#mod-ac-msg-7-create-root-accreditation)   |corporation (group proposal) OR corporation + delegate |
|                                | Set Accreditation Effective Until                       |         N/A (Tx)            | Msg    | [[MOD-AC-MSG-8]](#mod-ac-msg-8-set-accreditation-effective-until)  |corporation (group proposal) OR corporation + delegate |
|                                | Revoke Accreditation                       |          N/A (Tx)              | Msg    | [[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation)  |corporation (group proposal) OR corporation + delegate |
|                                | Record Credential Issuance     |           N/A (Tx)              | Msg    | [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance)  |corporation + vs_account (VS Account Authorization) |
|                                | Update Accreditation Module Parameters     |           N/A (Tx)             | Msg    | [[MOD-AC-MSG-11]](#mod-ac-msg-11-update-accreditation-module-parameters) |[[ref: governance proposal]] |
|                                | Slash Participation Trust Deposit          |                N/A (Tx)       | Msg    | [[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit) |corporation (group proposal) OR corporation + delegate |
|                                | Set Participation Exclusion                  |                N/A (Tx)       | Msg    | [[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion) |corporation (group proposal) OR corporation + delegate |
|                                | Self Create Accreditation (OPEN / CREDENTIAL modes) |         N/A (Tx)              | Msg    | [[MOD-AC-MSG-14]](#mod-ac-msg-14-self-create-accreditation) |corporation (group proposal) OR corporation + delegate  |
|                                | Trigger Resolver                        |         N/A (Tx)              | Msg    | [[MOD-AC-MSG-15]](#mod-ac-msg-15-trigger-resolver) |corporation (group proposal) OR corporation + delegate OR corporation + vs_account |
|                                | Record Credential Presentation |           N/A (Tx)              | Msg    | [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation)  |corporation + vs_account (VS Account Authorization) |
|                                | Settle Exchange Fees           |           N/A (Tx)              | Msg    | [[MOD-AC-MSG-17]](#mod-ac-msg-17-settle-exchange-fees)  | module call |
|                                | List Accreditations                        | /ac/v1/list                | Query  | [[MOD-AC-QRY-1]](#mod-ac-qry-1-list-accreditations)    |N/A |
|                                | Get an Accreditation                        | /ac/v1/get                 | Query  | [[MOD-AC-QRY-2]](#mod-ac-qry-2-get-accreditation)    |N/A |
|                                | Find Beneficiaries                      | /ac/v1/beneficiaries       | Query  | [[MOD-AC-QRY-4]](#mod-ac-qry-4-find-beneficiaries)  |N/A |
|                                | List Accreditation Module Parameters     |  /ac/v1/params         | Query    | [[MOD-AC-QRY-6]](#mod-ac-qry-6-list-accreditation-module-parameters)   |N/A |
| Trust Deposit                  | Mint Trust Units                    |   N/A (Tx)                       | Msg    | [[MOD-TD-MSG-1]](#mod-td-msg-1-mint-trust-units)   | module call |
|                                | Update TD Module Parameters             |      N/A (Tx)               | Msg  | [[MOD-TD-MSG-4]](#mod-td-msg-4-update-module-parameters)   |[[ref: governance proposal]] |
|                                | Slash Trust Deposit             |           N/A (Tx)               | Msg  | [[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit)   |[[ref: governance proposal]] |
|                                | Repay Slash          |         N/A (Tx)                    | Msg  | [[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)   |corporation (group proposal) OR corporation + delegate |
|                                | Record Ecosystem Slash          |     N/A (Tx)               | Msg  | [[MOD-TD-MSG-7]](#mod-td-msg-7-record-ecosystem-slash)   | module call|
|                                | Set Corporation Exclusion           |     N/A (Tx)               | Msg  | [[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion)   | [[ref: governance proposal]] |
|                                | Get Trust Deposit                       | /td/v1/get                  | Query  | [[MOD-TD-QRY-1]](#mod-td-qry-1-get-trust-deposit)   |N/A |
|                                | List TD Module Parameters               | /td/v1/params                 | Query  | [[MOD-TD-QRY-2]](#mod-td-qry-2-list-module-parameters)   |N/A |
|                                | Get Network Gas Price                   | /td/v1/gas-price              | Query  | [[MOD-TD-QRY-3]](#mod-td-qry-3-get-network-gas-price)   |N/A  |
|                                | Get Participation Trust Deposit                 | /td/v1/deposit/get            | Query  | [[MOD-TD-QRY-4]](#mod-td-qry-4-get-participation-trust-deposit)   |N/A  |
|                                | Get Ecosystem Bar                               | /td/v1/bar/get                | Query  | [[MOD-TD-QRY-5]](#mod-td-qry-5-get-ecosystem-bar)   |N/A  |
| Distribution                   | Update Module Parameters                | N/A (Tx)                      | Msg    | [[MOD-DS-MSG-1]](#mod-ds-msg-1-update-module-parameters)   | [[ref: governance proposal]] |
| Delegation  | Grant Fee Allowance         |   N/A (Tx)  | Msg  | [[MOD-DE-MSG-1]](#mod-de-msg-1-grant-fee-allowance)   |module call|
|             | Revoke Fee Allowance        |    N/A (Tx)  | Msg  | [[MOD-DE-MSG-2]](#mod-de-msg-2-revoke-fee-allowance)   |module call|
|             | Grant Delegate Authorization         |     N/A (Tx)| Msg  | [[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization)   |corporation (group proposal) OR corporation + delegate|
|             | Revoke Delegate Authorization        |     N/A (Tx) | Msg  | [[MOD-DE-MSG-4]](#mod-de-msg-4-revoke-delegate-authorization)   |corporation (group proposal) OR corporation + delegate|
|             | Set VS Account Authorization         |     N/A (Tx)| Msg  | [[MOD-DE-MSG-5]](#mod-de-msg-5-set-vs-account-authorization)   |module call|
|             | Revoke VS Account Authorization        |     N/A (Tx) | Msg  | [[MOD-DE-MSG-6]](#mod-de-msg-6-revoke-vs-account-authorization)   |module call|
|             | Grant Sponsorship | N/A (Tx) | Msg | [[MOD-DE-MSG-10]](#mod-de-msg-10-grant-sponsorship) |corporation (group proposal)|
|             | Revoke Sponsorship | N/A (Tx) | Msg | [[MOD-DE-MSG-11]](#mod-de-msg-11-revoke-sponsorship) |corporation (group proposal) OR corporation + delegate|
|             | List Delegate Authorizations              | /de/v1/authz/list | Query  | [[MOD-DE-QRY-1]](#mod-de-qry-1-list-delegate-authorizations)   |N/A |
|             | Get Delegate Authorization                | /de/v1/authz/get | Query  | [[MOD-DE-QRY-3]](#mod-de-qry-3-get-delegate-authorization)   |N/A |
|             | Get Sponsorship                           | /de/v1/sponsorship/get | Query  | [[MOD-DE-QRY-5]](#mod-de-qry-5-get-sponsorship)   |N/A |
|             | List Sponsorships                         | /de/v1/sponsorship/list | Query  | [[MOD-DE-QRY-6]](#mod-de-qry-6-list-sponsorships)   |N/A |
|             | Update Delegation Module Parameters       | N/A (Tx) | Msg  | [[MOD-DE-MSG-12]](#mod-de-msg-12-update-module-parameters)   |[[ref: governance proposal]] |
|             | List Delegation Module Parameters         | /de/v1/params | Query  | [[MOD-DE-QRY-7]](#mod-de-qry-7-list-module-parameters)   |N/A |
| Digests  | Store Digest         |   N/A (Tx) | Msg  | [[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest)   |corporation (group proposal) OR corporation + delegate OR corporation + vs_account of the entry OR module call|
|          | Revoke Digest        |   N/A (Tx) | Msg  | [[MOD-DI-MSG-2]](#mod-di-msg-2-revoke-digest)   |corporation (group proposal) OR corporation + delegate of the owner, of an active ancestor or of the schema's ecosystem (DelegateAuthorization), or vs_account of the anchoring entry or of an active ancestor |
|          | Get Digest           | /di/v1/get | Query  | [[MOD-DI-QRY-1]](#mod-di-qry-1-get-digest)   |N/A |
|          | Update Digests Module Parameters | N/A (Tx) | Msg  | [[MOD-DI-MSG-3]](#mod-di-msg-3-update-module-parameters)   |[[ref: governance proposal]] |
|          | List Digests Module Parameters   | /di/v1/params | Query  | [[MOD-DI-QRY-2]](#mod-di-qry-2-list-module-parameters)   |N/A |
| Exchange Rate     | Create Exchange Rate              | N/A (Tx)                         | Msg    | [[MOD-XR-MSG-1]](#mod-xr-msg-1-create-exchange-rate)   | [[ref: governance proposal]]|
|                   | Update Exchange Rate              | N/A (Tx)                         | Msg    | [[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate)   | feeder |
|                   | Set Exchange Rate State           | N/A (Tx)                         | Msg    | [[MOD-XR-MSG-3]](#mod-xr-msg-3-set-exchange-rate-state)   |[[ref: governance proposal]]|
|                   | Grant Exchange Rate Authorization |     N/A (Tx)                     | Msg    | [[MOD-XR-MSG-4]](#mod-xr-msg-4-grant-exchange-rate-authorization)   |[[ref: governance proposal]]|
|                   | Revoke Exchange Rate Authorization|     N/A (Tx)                     | Msg    | [[MOD-XR-MSG-5]](#mod-xr-msg-5-revoke-exchange-rate-authorization)   |[[ref: governance proposal]]|
|                   | Rescale Exchange Rate             | N/A (Tx)                         | Msg    | [[MOD-XR-MSG-7]](#mod-xr-msg-7-rescale-exchange-rate)   |[[ref: governance proposal]]|
|                   | Get Exchange Rate                 | /xr/v1/get                  | Query  | [[MOD-XR-QRY-1]](#mod-xr-qry-1-get-exchange-rate)   |N/A |
|                   | Get Price               | /xr/v1/price                 | Query  | [[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)   |N/A |
|                   | Update XR Module Parameters       | N/A (Tx)                         | Msg    | [[MOD-XR-MSG-6]](#mod-xr-msg-6-update-module-parameters)   | [[ref: governance proposal]] |
|                   | List XR Module Parameters         | /xr/v1/params               | Query  | [[MOD-XR-QRY-4]](#mod-xr-qry-4-list-module-parameters)   |N/A |
| Verifiable Service        | Register Verifiable Service              | N/A (Tx)                         | Msg    | [[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service)   | corporation (group proposal) OR corporation + delegate |
|                                | Update Verifiable Service               | N/A (Tx)                         | Msg    | [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service)   | corporation (group proposal) OR corporation + delegate |
|                                | Rotate Verifiable Identifier            | N/A (Tx)                         | Msg    | [[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier)   | corporation (group proposal) |
|                                | Update VS Module Parameters             | N/A (Tx)                         | Msg    | [[MOD-VS-MSG-4]](#mod-vs-msg-4-update-module-parameters)   | [[ref: governance proposal]] |
|                                | Get Verifiable Service                  | /vs/v1/get                       | Query  | [[MOD-VS-QRY-1]](#mod-vs-qry-1-get-verifiable-service)   | N/A |
|                                | List Verifiable Services                | /vs/v1/list                      | Query  | [[MOD-VS-QRY-2]](#mod-vs-qry-2-list-verifiable-services)   | N/A |
|                                | List VS Module Parameters               | /vs/v1/params                    | Query  | [[MOD-VS-QRY-3]](#mod-vs-qry-3-list-module-parameters)   | N/A |

:::note
Any method failure in the precondition/basic checks SHOULD lead to a CLI ERROR / HTTP BAD REQUEST error with a human readable message giving a clue of the reason why method failed.
:::

### Corporation Module

This module manages [[ref: corporation]] entries — the VPR-level entity that references the verifiable service entry of its identifier and carries a governance framework and lifecycle attributes, and is anchored on-chain by a `policy_address` account that signs on its behalf. A `Corporation` entry MUST exist before its `policy_address` can be named as the `corporation` of any other VPR message, or execute one through a passed proposal, and before its `id` can be referenced as `corporation_id` (see [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation)).

**Group lifecycle operations:** Membership management (adding/removing members), proposal submission, voting, and proposal execution are handled directly via the Cosmos SDK `x/group` module. VPR does not wrap these operations (except for the membership messages of the council group, [GOV-1](#network-governance)). Implementations MUST refer to the `x/group` specification for `MsgUpdateGroupMembers`, `MsgSubmitProposal`, `MsgVote`, `MsgWithdrawProposal`, and `MsgExec`. One rule departs from it, for the group of every corporation as for the council ([GOV-3](#network-governance)): a proposal is final once one of its messages has failed in an execution. An execution refused before any message runs (before the minimum execution period of the decision policy, for instance) is not a failed execution and leaves the proposal as it was. The messages of a final proposal MUST NOT be executed again, by any account, and the group decides again through a new proposal and a new vote. A decision is thus never applied after its vote in a situation its voters did not see, as would be a slash that failed for want of a deposit, or a payment that failed for want of funds and was made since through another proposal. Discovery queries (`GroupsByMember`, `ProposalsByGroupPolicy`, `VotesByProposal`) from `x/group` apply directly. Because `group_policy_as_admin` is always `true` (see [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation)), the group policy address is the admin of the group — not the account that created it. Therefore all group lifecycle operations, including member updates, MUST go through the group's own proposal and voting process (`MsgSubmitProposal` → `MsgVote` → `MsgExec`); no account can bypass this by calling group admin messages directly. This holds for the life of the corporation: the admin of a corporation's group and of its group policy MUST remain its `policy_address`, and `MsgUpdateGroupAdmin` and `MsgUpdateGroupPolicyAdmin` that target the group or the policy of a corporation MUST be rejected on whatever path they arrive, a proposal of that group included, as they are for the council group ([GOV-1](#network-governance)). A corporation that wants one person to decide gives its group a single member, or a decision policy that one member meets; it does not place itself under an account outside its own decisions. A member MAY leave a group (`MsgLeaveGroup`) as the group module allows; a corporation whose group has no member left, or whose members have lost their keys, can no longer act, and nothing in this specification restores it.

#### [MOD-CO-MSG-1] Create Corporation

Any [[ref: account]] CAN execute this method to atomically create a new on-chain `policy_address` account (a Cosmos SDK [[ref: group]] policy account) register a `Corporation` VPR entry bound to it and, when an identifier is given, register it as a [VerifiableService](#verifiableservice) entry owned by the new Corporation, in a single [[ref: transaction]]. This eliminates any window between policy-address creation and VPR registration, ensuring [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) can never observe an unregistered `policy_address`. The identifier is optional: a service cannot be deployed before the corporation it belongs to is known, so a Corporation whose service does not exist yet is created without one, registers the entry once the service has its identifier ([[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service)) and names it as its own ([[MOD-CO-MSG-2]](#mod-co-msg-2-update-corporation)).

There is no special "admin" role required to create a corporation: the signer is just the [[ref: account]] that submits the transaction, and that account holds no ongoing privileges over the resulting Corporation, group, or group policy.

##### [MOD-CO-MSG-1-1] Create Corporation parameters

An [[ref: account]] that would like to create a new [[ref: corporation]] MUST call this method by specifying:

- `signer` (account): (Signer) the account that submits this transaction. Any [[ref: account]] MAY play this role; no pre-existing privilege is required. This value is forwarded as the `admin` field of the underlying `MsgCreateGroupWithPolicy`. After creation, `signer` holds no ongoing admin privileges over the group, group policy, or Corporation — the `group_policy_address` becomes the admin of both the group and the group policy immediately, and the Corporation is governed exclusively through that group policy.
- `members` (list of MemberRequest): (*mandatory*) initial members of the group; each entry specifies `address`, `weight` (non-zero decimal string, e.g. `"1"`), and optional `metadata`. MUST contain at least one member.
- `group_metadata` (string): (*optional*) opaque metadata for the Cosmos SDK group.
- `group_policy_metadata` (string): (*optional*) opaque metadata for the Cosmos SDK group policy.
- `decision_policy` (DecisionPolicy): (*mandatory*) the decision policy for the group policy. MUST be either a `ThresholdDecisionPolicy` (minimum weighted sum of YES votes) or a `PercentageDecisionPolicy` (minimum percentage of total weight).

> `group_policy_as_admin` is not a caller parameter — it is always set to `true` by the implementation. The group policy address becomes the admin of both the group and the group policy immediately upon creation; the `signer` account retains no admin rights thereafter.
- `vid` (string) (*optional*): the [[ref: VID]] of the Corporation, registered as a `VerifiableService` entry owned by the new Corporation. When absent, no entry is registered and the Corporation has no identifier of its own until [[MOD-CO-MSG-2]](#mod-co-msg-2-update-corporation) names one.
- `vs_account` (account) (*optional*): the account that the service identified by `vid` signs with, stored on the registered entry (see [VerifiableService](#verifiableservice)). Null when no software acts for the corporation's identifier, the common case for a legal entity known by its DID that operates through its group policy and delegates; such an entry cannot run exchanges. MUST be absent when `vid` is absent.
- `language` (string(17)) (*mandatory*): primary language tag ([BCP 47](https://www.rfc-editor.org/info/bcp47)) of this Corporation.
- `doc_url` (string(512)) (*mandatory*): URL where the v1 [[ref: CGF]] document is published.
- `doc_digest_sri` (string) (*mandatory*): digest_sri of the v1 [[ref: CGF]] document.
- `ngf_version` (int) (*mandatory*): the version of the [[ref: NGF]] the new Corporation accepts: creating the Corporation is its [[ref: governance framework acceptance]] of the network's rules, stated explicitly. MUST be the version in force.

Provided document MUST be of the same language as the primary `language` of the Corporation.

The following VS Account Authorization parameters are **optional** and collectively define the initial VS account configuration of the registered entry: its `msg_types`, `period` and `fee_spend_limit`, and its operation budget ([VsAccountBudget](#vsaccountbudget)) when `vs_account_spend_limit` is given. Presence of `vs_account_msg_types` is the trigger for the whole group, budget included, and implies that `vs_account` is provided: no configuration, and no budget, can be set without an account to apply it to. If `vs_account_msg_types` is not provided, no other parameter of the group MAY be, `msg_types` stays empty and the entry has no VS Account Authorization until [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service) sets one. They MUST be absent when `vid` is absent.

- `vs_account_msg_types[]` ([MsgType](#msgtype)[]) (*optional*): list of VPR delegable message types `vs_account` is authorized to execute on behalf of the new Corporation in the context of the entry, among `RecordCredentialIssuance`, `RecordCredentialPresentation`, `ValidateOnboarding`, `StoreDigest`, `RevokeDigest` and `TriggerResolver`. If provided, `vs_account` MUST be specified.
- `vs_account_spend_limit` (DenomAmount[]) (*optional*): maximum amount of funds `vs_account` is allowed to spend in the context of the entry as a direct consequence of executing authorized messages.
- `vs_account_fee_spend_limit` (DenomAmount[]) (*optional*): the entry's contribution to the fee allowance of `vs_account`, per `GlobalVariables.vs_account_fee_period` (see [VerifiableService](#verifiableservice)). When provided, the corporation pays the VS account's transaction fees and every amount MUST be strictly positive.
- `vs_account_period` (duration) (*optional*): operation-budget cycle length for `vs_account_spend_limit` (requires it to be provided). Does not apply to fees.

##### [MOD-CO-MSG-1-2] Create Corporation precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-CO-MSG-1-2-1] Create Corporation basic checks

- if a mandatory parameter is not present, method MUST abort.

- `signer` (account): (Signer) signature must be verified. No further restriction — any [[ref: account]] MAY be the signer.
- `members`: MUST contain at least one entry. Each entry's `address` MUST be a valid account address. Each entry's `weight` MUST be a non-zero decimal string representing a positive number (e.g. `"1"`, `"10"`).
- `decision_policy`: MUST be a valid `ThresholdDecisionPolicy` or `PercentageDecisionPolicy`.
- `vid` (string) (*optional*): if provided, MUST have the form of an identifier ([VerifiableService](#verifiableservice), `vid`): in this version, a DID of at most 512 characters, not a DID URL; else abort.
- `vid`, if provided, MUST be neither the `vid` nor the `reserved_vid` of any existing `VerifiableService` entry; else method MUST abort ([VID ownership](#vid-ownership)).
- if `vid` is not provided, `vs_account` and every `vs_account_*` parameter MUST be absent, else abort: there is no entry to configure.
- VS Account Authorization parameters: if any of `vs_account_*` parameters is provided, `vs_account_msg_types` MUST also be provided and `vs_account` MUST NOT be null, else abort. If `vs_account_msg_types` is provided, it MUST be a non-empty list of the permitted message types of `VerifiableService.msg_types`; if `vs_account_fee_spend_limit` is provided, every amount MUST be strictly positive; if `vs_account_period` is provided, `vs_account_spend_limit` MUST be provided.
- `vs_account`, if provided: no `VerifiableService` entry owned by another corporation MAY have it as its `vs_account` (a VS account cannot serve several corporations); else abort ([[MOD-DE-MSG-5-2]](#mod-de-msg-5-2-set-vs-account-authorization-basic-checks)).
- `language` (string(17)) (*mandatory*): MUST be a language tag ([BCP 47](https://www.rfc-editor.org/info/bcp47)) of at most 17 characters.
- `doc_url` (string(512)) (*mandatory*): MUST be a URI conforming to [[spec-norm:RFC3986]] with no fragment, of at most 512 characters, whose scheme is written `https` or `ipfs` in lower case and which, for `https`, has a non-empty host. It contains no space, nor any other character that RFC 3986 requires to be percent-encoded.
- `doc_digest_sri` (string) (*mandatory*): MUST be a digest in the form `<algorithm>-<value>` of the [integrity of related resources spec](https://www.w3.org/TR/vc-data-model-2.0/#integrity-of-related-resources): exactly one digest, with no option and no second digest, whose algorithm is `sha384` or `sha512` and whose value is the base64 encoding, with padding, of 48 bytes for `sha384` and of 64 bytes for `sha512`. Example: `sha384-GOp0dicJ4ufacOQxQfQojCyGoC7RJClOzqb23pJubmG2z3cqD/73j1+3kYNSrxUP`.
- `ngf_version` (int) (*mandatory*): MUST equal the `version` of the [[ref: NGF]] entry in force (the last entry of `GlobalVariables.network_governance_framework_versions` whose `active_since` is set), else abort: a corporation is created under the rules in force, a grace period notwithstanding.

###### [MOD-CO-MSG-1-2-2] Create Corporation fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]], and `signer` MUST have an available balance of at least the sum of the [[ref: creation fees]] of what this method creates, each converted to [[ref: native denom]] at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)): `GlobalVariables.corporation_creation_fee`, `GlobalVariables.gf_document_creation_fee` for the first document of the [[ref: CGF]] and, when `vid` is provided, `GlobalVariables.vs_creation_fee`. They are paid by `signer`, the only account that exists before the Corporation does. When that sum is greater than 0, the exchange rate entry of [[XRG]](#xrg-genesis-exchange-rate) MUST be enabled and not expired, else [[ref: transaction]] MUST abort: a [[ref: creation fee]] is not priced with a stale rate, any more than a mint is.

##### [MOD-CO-MSG-1-3] Create Corporation execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- create a new Cosmos SDK [[ref: group]] and group policy via `MsgCreateGroupWithPolicy` with `admin = signer`, `members`, `group_metadata`, `group_policy_metadata`, and `decision_policy`, with `group_policy_as_admin` hardcoded to `true`; let `group_policy_address` be the `group_policy_address` returned in `MsgCreateGroupWithPolicyResponse`. The `group_policy_address` becomes the admin of both the group and the group policy, and is the account named as `corporation` by every VPR message of the corporation, and the signer of those it executes through a passed proposal. If `vs_account` is provided and equals `group_policy_address`, abort: a group policy account holds no key and cannot operate a service (this check can only run here, the address existing only now).

- transfer the [[ref: native denom]] value of `GlobalVariables.corporation_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)) and the [[ref: native denom]] value of `GlobalVariables.gf_document_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)) from `signer` to the [[ref: distribution pool]] account.

- create and persist a new `Corporation` entry `co`:

- `co.id`: auto-incremented uint64
- `co.policy_address`: `group_policy_address`
- `co.vs_id`: `vs.id` if `vid` is provided (the `VerifiableService` entry registered below; the two entries reference each other and are persisted in the same transaction), else null
- `co.created`: current timestamp
- `co.language`: `language`
- `co.active_version`: 1
- `co.accepted_ngf_version`: `ngf_version`
- `co.acceptance_deadline`: null

- create and persist a new `GovernanceFrameworkVersion` entry `gfv`:

- `gfv.id`: auto-incremented uint64
- `gfv.ecosystem_id`: null
- `gfv.corporation_id`: `co.id`
- `gfv.created`: current timestamp
- `gfv.version`: 1
- `gfv.active_since`: current timestamp

- create and persist a new `GovernanceFrameworkDocument` entry `gfd`:

- `gfd.id`: auto-incremented uint64
- `gfd.gfv_id`: `gfv.id`
- `gfd.created`: current timestamp
- `gfd.language`: `language`
- `gfd.url`: `doc_url`
- `gfd.digest_sri`: `doc_digest_sri`

> Subsequent governance framework documents and version activations for this `Corporation` MUST be managed through [[MOD-GF-MSG-1]](#mod-gf-msg-1-add-governance-framework-document) and [[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version).

- if `vid` is provided, register the Corporation's identifier: transfer the [[ref: native denom]] value of `GlobalVariables.vs_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)) from `signer` to the [[ref: distribution pool]] account, then create and persist a new `VerifiableService` entry `vs`:

- `vs.id`: auto-incremented uint64
- `vs.corporation_id`: `co.id`
- `vs.vid`: `vid`
- `vs.reserved_vid`: null
- `vs.vs_account`: `vs_account`
- `vs.created`: current timestamp

If `vs_account_msg_types` is provided, set the entry's VS account configuration by calling [[MOD-DE-MSG-5]](#mod-de-msg-5-set-vs-account-authorization) Set VS Account Authorization with:

- `corporation_id`: `co.id`
- `vs_account`: `vs_account`
- `vs_id`: `vs.id`
- `msg_types`: `vs_account_msg_types`
- `spend_limit`: `vs_account_spend_limit`
- `period`: `vs_account_period`
- `fee_spend_limit`: `vs_account_fee_spend_limit`

The method MUST emit an event carrying `co.id`, `co.policy_address`, `co.accepted_ngf_version` and, when an identifier was registered, `vs.id` and `vs.vid`, so that indexers learn the corporation, its acceptance of the [[ref: NGF]] and its identifier, if any, without a query (the registration event of [[MOD-VS-MSG-1-3]](#mod-vs-msg-1-3-register-verifiable-service-execution)).

#### [MOD-CO-MSG-2] Update Corporation

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

##### [MOD-CO-MSG-2-1] Update Corporation parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `vs_id` (uint64) (*mandatory*): id of the `VerifiableService` entry that becomes the Corporation's own identifier: the first one, for a Corporation created without an identifier, or another one in place of the current. To rotate the identifier string itself, use [[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier) instead: it changes the string on the entry without touching this `Corporation` entry or any `Accreditation` entry.

> Note: `language` is set at creation time by [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation) and is **immutable** thereafter; it cannot be updated through this method.

##### [MOD-CO-MSG-2-2] Update Corporation precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-CO-MSG-2-2-1] Update Corporation basic checks

- if a mandatory parameter is not present, method MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- A `Corporation` entry `co` whose `co.policy_address` equals the message's `corporation` account MUST exist; if none exists, method MUST abort.
- `vs_id` (uint64) (*mandatory*): a `VerifiableService` entry `vs` with this id MUST exist and `vs.corporation_id` MUST equal `co.id`; else method MUST abort ([VID ownership](#vid-ownership)).
- Setting the value `co.vs_id` already holds is a no-op that succeeds. No other `Corporation` entry can reference the entry, since only its owner may.

###### [MOD-CO-MSG-2-2-2] Update Corporation fee checks

Fee payer MUST have available balance in its [[ref: account]] to cover the required [[ref: transaction fees]].

##### [MOD-CO-MSG-2-3] Update Corporation execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- load `Corporation` entry `co` whose `co.policy_address` equals the message's `corporation` account and set:

- `co.vs_id`: `vs_id`

The method MUST emit an event carrying `co.id`, the former `vs_id` (null when the Corporation had none) and the new one, so that indexers learn the corporation's identifier without a query (a change to the same `vs_id` is a no-op and emits nothing); the former entry stays the corporation's, and nothing a credential or an accreditation references changes.

#### [MOD-CO-MSG-3] Update Module Parameters

Update the Corporation parameters of [[GLO]](#glo-global-variables): `corporation_creation_fee`.

Can only be executed through a [[ref: governance proposal]].

##### [MOD-CO-MSG-3-1] Update Module Parameters parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `params` (KeySet<String, String>): the parameters to update and their values.

##### [MOD-CO-MSG-3-2] Update Module Parameters precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-CO-MSG-3-2-1] Update Module Parameters basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `params`: size of `params` MUST be greater than 0. For each `param` <`key`, `value`>, `key` MUST be one of the Corporation parameters of [[GLO]](#glo-global-variables), else abort: a module changes its own groups only, and no message changes the immutable parameters nor the Network governance group ([GlobalVariables](#globalvariables)).
- `corporation_creation_fee`, if updated, MUST be ≥ 0, else abort.

###### [MOD-CO-MSG-3-2-2] Update Module Parameters fee checks

provided transaction fees MUST be sufficient for execution.

##### [MOD-CO-MSG-3-3] Update Module Parameters execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

for each parameter `param` <`key`, `value`> in `params`:

- update parameter set value = `value` where key = `key`.

#### [MOD-CO-MSG-4] Set Sponsor

This method is **not delegable**: the corporation executes it alone through a corporation proposal, to elect a [[ref: sponsor]] among the corporations that granted it a `Sponsorship` ([[MOD-DE-MSG-10]](#mod-de-msg-10-grant-sponsorship)), or to stop being sponsored. Electing a sponsor redirects the corporation's receipts to it ([[FUND-CHECK-2]](#fund-check-2-credit)), which is a treasury decision of the corporation itself, not of a delegate.

##### [MOD-CO-MSG-4-1] Set Sponsor parameters

- `signer` (account) (*mandatory*): (Signer) the `policy_address` of the corporation, whose group policy account executes this message through a passed proposal. This message carries no `corporation` field: the corporation is its only possible signer.
- `sponsor_corporation_id` (uint64) (*optional*): id of the `Corporation` to elect as sponsor; null to clear the current sponsor.

##### [MOD-CO-MSG-4-2] Set Sponsor precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-CO-MSG-4-2-1] Set Sponsor basic checks

- `signer` (account): (Signer) the message is executed by the corporation's group policy account; [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `signer`.
- let `co` be the `Corporation` entry resolved from the message's `signer` account.
- if `sponsor_corporation_id` is not null:
  - a `Corporation` entry `sp` with `sp.id` = `sponsor_corporation_id` MUST exist, and `sp.id` MUST differ from `co.id`;
  - a `Sponsorship` entry `s` MUST exist with `s.sponsor_corporation_id` = `sp.id` and `s.sponsored_corporation_id` = `co.id`, and MUST NOT be expired (`s.period` is set, or `s.expiration` is null, or `s.expiration` > `now()`).

###### [MOD-CO-MSG-4-2-2] Set Sponsor fee checks

Fee payer MUST have available balance in its [[ref: account]] to cover the required [[ref: transaction fees]].

##### [MOD-CO-MSG-4-3] Set Sponsor execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- set `co.sponsor_corporation_id` to `sponsor_corporation_id` (null clears the sponsor).

> Note: this is the only state the sponsored corporation writes about its sponsor. Changing or clearing the sponsor takes effect at the next fund movement ([[FUND-CHECK]](#fund-check-funding-account-resolution)) and at the next fee deduction; no `Accreditation`, authorization, fee grant or allowance of `co` is rewritten. An onboarding process whose escrow was funded by a previous sponsor keeps that sponsor as refund target (`Accreditation.onboarding_funding_account`).

#### [MOD-CO-QRY-1] Get Corporation

Anyone CAN execute this method.

##### [MOD-CO-QRY-1-1] Get Corporation query parameters

- `corporation_id` (uint64) (*mandatory*): id of the [[ref: corporation]] to fetch.
- `active_gf_only` (boolean) (*optional*): if true, include only current governance framework data. If false or null, returns everything.
- `preferred_language` (string(17)) (*optional*): if set, return only one document per version, selected as [[MOD-GF-QRY-1-3]](#mod-gf-qry-1-3-get-governance-framework-version-execution) does.

##### [MOD-CO-QRY-1-2] Get Corporation query checks

If any of these checks fail, [[ref: query]] MUST fail.

- `corporation_id` (uint64) (*mandatory*): MUST be a valid uint64.

##### [MOD-CO-QRY-1-3] Get Corporation execution

Return the `Corporation` entry whose `id` equals `corporation_id` (if any), as well as *all its nested* `GovernanceFrameworkVersion` and `GovernanceFrameworkDocument` entries, the documents filtered by `preferred_language` if set, as [[MOD-GF-QRY-1]](#mod-gf-qry-1-get-governance-framework-version) does. If `active_gf_only` is true, return only nested `GovernanceFrameworkVersion` and `GovernanceFrameworkDocument` entries for the active version.

#### [MOD-CO-QRY-2] Void

> Note: listing would need an index or a scan of an unbounded entity, so it is an indexer function ([Indexes](#identifier-conventions)).

#### [MOD-CO-QRY-3] List Module Parameters

Anyone CAN run this [[ref: query]].

##### [MOD-CO-QRY-3-3] List Module Parameters execution

Return the list of parameters of this module as a json file:

```json
{
  "params": {
    "key1": "value1",
    "key2": "value2",
    ...
    ...
  }
}
```

### Ecosystem Module

#### [MOD-ES-MSG-1] Create Ecosystem

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

##### [MOD-ES-MSG-1-1] Create Ecosystem parameters

An authorized [[ref: delegate]], or the `corporation` itself, that would like to create a [[ref: ecosystem]] MUST call this method by specifying:

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `vs_id` (uint64) (*mandatory*): id of the `VerifiableService` entry of the ecosystem's identifier, registered beforehand by [[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service) (or at the creation of the corporation) and owned by `corporation`.
- `language` (string(17)) (*mandatory*): primary language tag ([BCP 47](https://www.rfc-editor.org/info/bcp47)) of this ecosystem.
- `doc_url` (string(512)) (*mandatory*): URL where the document is published.
- `doc_digest_sri` (string) (*mandatory*): digest_sri of the document.

Provided document must be of the same language that the primary language of the ecosystem.

##### [MOD-ES-MSG-1-2] Create Ecosystem precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-ES-MSG-1-2-1] Create Ecosystem basic checks

- if a mandatory parameter is not present, method MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- `vs_id` (uint64) (*mandatory*): a `VerifiableService` entry `vs` with this id MUST exist and `vs.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account by [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)); else method MUST abort ([VID ownership](#vid-ownership)).
- `language` (string(17)) (*mandatory*): MUST be a language tag ([BCP 47](https://www.rfc-editor.org/info/bcp47)) of at most 17 characters.
- `doc_url` (string(512)) (*mandatory*): MUST be a URI conforming to [[spec-norm:RFC3986]] with no fragment, of at most 512 characters, whose scheme is written `https` or `ipfs` in lower case and which, for `https`, has a non-empty host. It contains no space, nor any other character that RFC 3986 requires to be percent-encoded.
- `doc_digest_sri` (string) (*mandatory*): MUST be a digest in the form `<algorithm>-<value>` of the [integrity of related resources spec](https://www.w3.org/TR/vc-data-model-2.0/#integrity-of-related-resources): exactly one digest, with no option and no second digest, whose algorithm is `sha384` or `sha512` and whose value is the base64 encoding, with padding, of 48 bytes for `sha384` and of 64 bytes for `sha512`. Example: `sha384-GOp0dicJ4ufacOQxQfQojCyGoC7RJClOzqb23pJubmG2z3cqD/73j1+3kYNSrxUP`.

:::note
Several `Ecosystem` entries MAY share the same identifier. The identity of an `Ecosystem` is its `id`; its identifier is the `vid` of its service entry, and the Verifiable Trust Spec binds each `CredentialSchema` to its ecosystem through the schema credential (VTJSC) that this identifier's DID Document publishes; proof of control of the identifier is verified by resolving it, outside the VPR.
:::

###### [MOD-ES-MSG-1-2-2] Create Ecosystem fee checks

Fee payer MUST have an available balance to cover the [[ref: estimated transaction fees]], and [[FUND-CHECK-1]](#fund-check-1-debit) MUST pass for `co` with the sum of the [[ref: creation fees]] of what this method creates, each converted to [[ref: native denom]] at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)): `GlobalVariables.ecosystem_creation_fee` and `GlobalVariables.gf_document_creation_fee` for the first document of the [[ref: EGF]]. When that sum is greater than 0, the exchange rate entry of [[XRG]](#xrg-genesis-exchange-rate) MUST be enabled and not expired, else [[ref: transaction]] MUST abort: a [[ref: creation fee]] is not priced with a stale rate, any more than a mint is.

##### [MOD-ES-MSG-1-3] Create Ecosystem execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- debit the [[ref: native denom]] value of `GlobalVariables.ecosystem_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)) and the [[ref: native denom]] value of `GlobalVariables.gf_document_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)) from `co` per [[FUND-CHECK-1]](#fund-check-1-debit) and transfer them to the [[ref: distribution pool]] account.

- create and persist a new `Ecosystem` entry `ecosystem`:

- `ecosystem.id` : auto-incremented uint64
- `ecosystem.vs_id`: `vs_id`
- `ecosystem.created`: current timestamp
- `ecosystem.archived`: false
- `ecosystem.language`: `language`
- `ecosystem.active_version`: 1
- `ecosystem.acceptance_deadline`: null

- create and persist a new `GovernanceFrameworkVersion` entry `gfv`:

- `gfv.id`: auto-incremented uint64
- `gfv.ecosystem_id`: `ecosystem.id`
- `gfv.corporation_id`: null
- `gfv.created`: current timestamp
- `gfv.version`: 1
- `gfv.active_since`: current timestamp

- create and persist a new `GovernanceFrameworkDocument` entry `gfd`:

- `gfd.id`: auto-incremented uint64
- `gfd.gfv_id`: `gfv.id`
- `gfd.created`: current timestamp
- `gfd.language`: `language`
- `gfd.url`: `doc_url`
- `gfd.digest_sri`: `doc_digest_sri`

> Subsequent governance framework documents and version activations for this ecosystem MUST be managed through [[MOD-GF-MSG-1]](#mod-gf-msg-1-add-governance-framework-document) and [[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version).

#### [MOD-ES-MSG-2] Update Ecosystem

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

##### [MOD-ES-MSG-2-1] Update Ecosystem parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `id` (uint64) (*mandatory*): the id of the ecosystem.
- `vs_id` (uint64) (*mandatory*): id of the `VerifiableService` entry that becomes the ecosystem's identifier. To rotate the identifier string itself, use [[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier).
- `transition` (duration) (*optional*): length of the transition window during which the former identifier remains acceptable to trust resolution for the schema credentials (VTJSCs) the ecosystem issued under it, as after a rotation ([[ref: VT spec]]). Defaults to `GlobalVariables.vid_rotation_max_transition`; 0 ends the former identifier at once. Carried by the event; the VPR does not store it.

##### [MOD-ES-MSG-2-2] Update Ecosystem precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-ES-MSG-2-2-1] Update Ecosystem basic checks

- if a mandatory parameter is not present, method MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- `id` (uint64) (*mandatory*): an `Ecosystem` entry `ecosystem` with id `id` MUST exist and `co.id` MUST equal `ecosystem.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account by [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)).
- `vs_id` (uint64) (*mandatory*): a `VerifiableService` entry `vs` with this id MUST exist and `vs.corporation_id` MUST equal `co.id`; else method MUST abort ([VID ownership](#vid-ownership)).
- `transition` (duration) (*optional*): if provided, MUST be between 0 and `GlobalVariables.vid_rotation_max_transition` (inclusive).

###### [MOD-ES-MSG-2-2-2] Update Ecosystem fee checks

Fee payer must have available balance in its [[ref: account]] to cover the required [[ref: transaction fees]].

##### [MOD-ES-MSG-2-3] Update Ecosystem execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- load `Ecosystem` entry `ecosystem` from `id` and set:

- `ecosystem.vs_id`: `vs_id`

The method MUST emit an event carrying `ecosystem.id`, the former `vs_id`, the new `vs_id` and `transition_until` = `now` + (`transition` if provided, else `GlobalVariables.vid_rotation_max_transition`): trust resolution treats the former entry's identifier as rotated for the ecosystem's schema credentials until `transition_until`, during which the ecosystem re-issues them under the new identifier ([[ref: VT spec]]); a change to the same `vs_id` is a no-op and emits nothing.

#### [MOD-ES-MSG-3] Archive Ecosystem

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

##### [MOD-ES-MSG-3-1] Archive Ecosystem parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `id` (uint64) (*mandatory*): id of the ecosystem.
- `archive` (boolean) (*mandatory*), true means archive, false means unarchive.

##### [MOD-ES-MSG-3-2] Archive Ecosystem precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-ES-MSG-3-2-1] Archive Ecosystem basic checks

- if a mandatory parameter is not present, method MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- load `Ecosystem` `ecosystem` from `id`. `ecosystem.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), else MUST abort.
- `archive` (boolean) (*mandatory*) MUST be a boolean.
  - If `archive` is true and `ecosystem.archived` is true, MUST abort as `Ecosystem` is already archived.
  - If `archive` is false and `ecosystem.archived` is false, MUST abort as `Ecosystem` is already not archived.

###### [MOD-ES-MSG-3-2-2] Archive Ecosystem fee checks

Fee payer MUST have an available balance in its [[ref: account]] to cover the required [[ref: transaction fees]].

##### [MOD-ES-MSG-3-3] Archive Ecosystem execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- update `Ecosystem` entry `ecosystem` with `ecosystem.id` equal to `id`:
- set `ecosystem.archived` to `archive` (the boolean message parameter).

#### [MOD-ES-MSG-4] Update Module Parameters

Update the Ecosystem parameters of [[GLO]](#glo-global-variables): `ecosystem_creation_fee`.

Can only be executed through a [[ref: governance proposal]].

##### [MOD-ES-MSG-4-1] Update Module Parameters parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `params` (KeySet<String, String>): the parameters to update and their values.

##### [MOD-ES-MSG-4-2] Update Module Parameters precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-ES-MSG-4-2-1] Update Module Parameters basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `params`: size of `params` MUST be greater than 0. For each `param` <`key`, `value`>, `key` MUST be one of the Ecosystem parameters of [[GLO]](#glo-global-variables), else abort: a module changes its own groups only, and no message changes the immutable parameters nor the Network governance group ([GlobalVariables](#globalvariables)).
- `ecosystem_creation_fee`, if updated, MUST be ≥ 0, else abort.

###### [MOD-ES-MSG-4-2-2] Update Module Parameters fee checks

provided transaction fees MUST be sufficient for execution

##### [MOD-ES-MSG-4-3] Update Module Parameters execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

for each parameter `param` <`key`, `value`> in `params`:

- update parameter set value = `value` where key = `key`.

#### [MOD-ES-QRY-1] Get Ecosystem

Anyone CAN execute this method.

##### [MOD-ES-QRY-1-1] Get Ecosystem parameters

- `id` (uint64) (*mandatory*): id of the [[ref: ecosystem]].
- `active_gf_only` (boolean) (*optional*): if true, include only current governance framework data. If false or null, returns everything.
- `preferred_language` (string(17)) (*optional*): if set, return only one document per version, selected as [[MOD-GF-QRY-1-3]](#mod-gf-qry-1-3-get-governance-framework-version-execution) does. If not set, return all documents of all languages.

##### [MOD-ES-QRY-1-2] Get Ecosystem checks

##### [MOD-ES-QRY-1-3] Get Ecosystem execution

return found `Ecosystem` entry (if any), as well as *all its nested* `GovernanceFrameworkVersion` and `GovernanceFrameworkDocument` entries, the documents filtered by `preferred_language` if set, as [[MOD-GF-QRY-1]](#mod-gf-qry-1-get-governance-framework-version) does. If `active_gf_only` is true, return only nested `GovernanceFrameworkVersion` and `GovernanceFrameworkDocument` entries for the active version.

#### [MOD-ES-QRY-2] Void

> Note: listing would need an index or a scan of an unbounded entity, so it is an indexer function ([Indexes](#identifier-conventions)).

#### [MOD-ES-QRY-3] List Module Parameters

Anyone CAN run this [[ref: query]].

##### [MOD-ES-QRY-3-2] List Module Parameters parameters and query checks

##### [MOD-ES-QRY-3-3] List Module Parameters execution of the query

Return the list of the existing parameters and their values.

##### [MOD-ES-QRY-3-4] List Module Parameters API result example

```json
{
  "params": {
    "key1": "value1",
    "key2": "value2",
    ...
    ...
  }
}
```

### Governance Framework Module

This module handles [[ref: governance framework]] documents and version activation for [[ref: ecosystems]], [[ref: corporations]] and the network itself ([[ref: NGF]]). Methods are polymorphic over the owning subject: the document and activation messages ([[MOD-GF-MSG-1]](#mod-gf-msg-1-add-governance-framework-document), [[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version)) take an optional `ecosystem_id` parameter to designate whose governance framework is being modified — if set, the target subject is that `Ecosystem` (and the `corporation` MUST be its controller, i.e., the `Corporation` resolved from the `corporation` account MUST equal `Ecosystem.corporation_id`); if not set, the target subject is the `corporation`'s own [[ref: CGF]] (a Corporation may only edit its own CGF, so no extra parameter is needed); with `network` true, the target subject is the [[ref: NGF]] and the message is carried by a [[ref: governance proposal]].

The initial `GovernanceFrameworkVersion` and its first `GovernanceFrameworkDocument` are created atomically by [Create Ecosystem](#mod-es-msg-1-create-ecosystem) (and, by parallel construction, by [Create Corporation](#mod-co-msg-1-create-corporation)). After that, subsequent versions and documents are added through this module.

#### [MOD-GF-MSG-1] Add Governance Framework Document

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal. For the [[ref: NGF]] (`network` true) it can only be executed through a [[ref: governance proposal]].

##### [MOD-GF-MSG-1-1] Add Governance Framework Document parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)). When `network` is true, it is the [[ref: council account]].
- `ecosystem_id` (uint64) (*optional*): id of the target [[ref: ecosystem]] whose governance framework will be modified. If set, the `corporation` MUST be the controller of the target `Ecosystem`. If not set, the target subject is the `corporation`'s own [[ref: CGF]].
- `network` (boolean) (*optional*): if true, the target subject is the [[ref: NGF]]: `ecosystem_id` and `corporation` MUST be absent, `signer` is the [[ref: council account]], and the message is executed through a [[ref: governance proposal]].
- `doc_language` (string(17)) (*mandatory*): language tag ([BCP 47](https://www.rfc-editor.org/info/bcp47)) of the governance framework document.
- `doc_url` (string(512)) (*mandatory*): URL where the document is published.
- `doc_digest_sri` (string) (*mandatory*): digest_sri of the document.
- `version` (int) (*mandatory*): targeted version.

If for a given language, a document already exists, the execution of this transaction will replace the corresponding entry. Else, a new entry is created. It is only possible to edit future versions. Active version cannot be modified.

##### [MOD-GF-MSG-1-2] Add Governance Framework Document precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-GF-MSG-1-2-1] Add Governance Framework Document basic checks

if a mandatory parameter is not present, method MUST abort. When `network` is true the message MUST be carried by a [[ref: governance proposal]]: `signer` MUST be `GlobalVariables.council_account`, else abort; the checks below on `corporation` and on the authorization of `signer` then do not apply.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- Define `subject` as:
  - if `network` is true: the [[ref: NGF]]; `ecosystem_id` MUST be absent.
  - if `ecosystem_id` is set: the `Ecosystem` entry with this id. The entry MUST exist and `subject.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account).
  - if `ecosystem_id` is not set: the `Corporation` entry `co` whose `co.policy_address` equals the message's `corporation` account. The entry MUST exist (a Corporation may only edit its own governance framework, so no further check is required).
- `version`: there MUST exist a `GovernanceFrameworkVersion` entry `gfv` whose owner matches `subject` (i.e., `gfv.ecosystem_id = ecosystem_id` if subject is an Ecosystem, else `gfv.corporation_id = co.id`) and `gfv.version = version`, OR `version` MUST be exactly equal to the biggest `gfv.version` + 1 of all `GovernanceFrameworkVersion` entries owned by `subject`. `version` MUST be greater than `subject.active_version` (an ecosystem or a corporation). For the network, let `last` be the entry of `GlobalVariables.network_governance_framework_versions` with the highest `version`: `version` MUST equal `last.version` when `last.active_since` is null (a draft in preparation), or `last.version` + 1 otherwise; no lookup by owner is needed.
- `doc_language` (string(17)) (*mandatory*): MUST be a language tag ([BCP 47](https://www.rfc-editor.org/info/bcp47)) of at most 17 characters.
- `doc_url` (string(512)) (*mandatory*): MUST be a URI conforming to [[spec-norm:RFC3986]] with no fragment, of at most 512 characters, whose scheme is written `https` or `ipfs` in lower case and which, for `https`, has a non-empty host. It contains no space, nor any other character that RFC 3986 requires to be percent-encoded.
- `doc_digest_sri` (string) (*mandatory*): MUST be a digest in the form `<algorithm>-<value>` of the [integrity of related resources spec](https://www.w3.org/TR/vc-data-model-2.0/#integrity-of-related-resources): exactly one digest, with no option and no second digest, whose algorithm is `sha384` or `sha512` and whose value is the base64 encoding, with padding, of 48 bytes for `sha384` and of 64 bytes for `sha512`. Example: `sha384-GOp0dicJ4ufacOQxQfQojCyGoC7RJClOzqb23pJubmG2z3cqD/73j1+3kYNSrxUP`.

###### [MOD-GF-MSG-1-2-2] Add Governance Framework Document fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]]. When no `GovernanceFrameworkDocument` entry exists for this version and this language, the method creates one, and its [[ref: creation fee]], the [[ref: native denom]] value of `GlobalVariables.gf_document_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)), MUST be covered: [[FUND-CHECK-1]](#fund-check-1-debit) MUST pass for `co` with that amount or, when `network` is true, `GlobalVariables.council_account` MUST have an available balance of at least that amount; and, when that fee is greater than 0, the exchange rate entry of [[XRG]](#xrg-genesis-exchange-rate) MUST be enabled and not expired, else [[ref: transaction]] MUST abort: a [[ref: creation fee]] is not priced with a stale rate, any more than a mint is. A message that replaces an existing document creates no entry and pays no [[ref: creation fee]].

##### [MOD-GF-MSG-1-3] Add Governance Framework Document execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- if a `GovernanceFrameworkVersion` entry `gfv` matching `subject` and `version` does not exist, create and persist a new one:
  - `gfv.id`: auto-incremented uint64
  - `gfv.ecosystem_id`: `ecosystem_id` (null if subject is a Corporation or the network)
  - `gfv.corporation_id`: `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account; null if subject is an Ecosystem or the network)
  - `gfv.created`: current timestamp
  - `gfv.version`: `version`
  - `gfv.active_since`: null
  - for the network, append `gfv.id` to `GlobalVariables.network_governance_framework_versions`.

- if a `GovernanceFrameworkDocument` entry `gfd` exists with `gfd.gfv_id = gfv.id` and `gfd.language = doc_language`, compared as [GovernanceFrameworkDocument](#governanceframeworkdocument) states, update it:
  - `gfd.url`: `doc_url`
  - `gfd.digest_sri`: `doc_digest_sri`

- else, debit the [[ref: native denom]] value of `GlobalVariables.gf_document_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)) from `co` per [[FUND-CHECK-1]](#fund-check-1-debit), or from `GlobalVariables.council_account` when `network` is true, transfer it to the [[ref: distribution pool]] account, and create and persist a new `GovernanceFrameworkDocument` entry `gfd`:
  - `gfd.id`: auto-incremented uint64
  - `gfd.gfv_id`: `gfv.id`
  - `gfd.created`: current timestamp
  - `gfd.language`: `doc_language`
  - `gfd.url`: `doc_url`
  - `gfd.digest_sri`: `doc_digest_sri`

#### [MOD-GF-MSG-2] Increase Active Governance Framework Version

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal. For the [[ref: NGF]] (`network` true) it can only be executed through a [[ref: governance proposal]].

##### [MOD-GF-MSG-2-1] Increase Active Governance Framework Version parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)). When `network` is true, it is the [[ref: council account]].
- `ecosystem_id` (uint64) (*optional*): id of the target [[ref: ecosystem]]. If set, the `corporation` MUST be its controller. If not set, the target subject is the `corporation`'s own [[ref: CGF]].
- `network` (boolean) (*optional*): if true, the target subject is the [[ref: NGF]]: `ecosystem_id` and `corporation` MUST be absent, `signer` is the [[ref: council account]], and the message is executed through a [[ref: governance proposal]].
- `acceptance_grace` (duration) (*mandatory*): the grace period, from the activation, during which the parties bound by the framework that accepted a former version keep acting under it ([[GF-CHECK]](#gf-check-governance-framework-acceptance-checks)): the corporations of the network for the [[ref: NGF]], the corporations acting in the ecosystem for an [[ref: EGF]], the delegates of the corporation for a [[ref: CGF]]. MUST be at least `GlobalVariables.gf_acceptance_grace_min`; no maximum.

##### [MOD-GF-MSG-2-2] Increase Active Governance Framework Version precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-GF-MSG-2-2-1] Increase Active Governance Framework Version basic checks

- if a mandatory parameter is not present, method MUST abort. When `network` is true the message MUST be carried by a [[ref: governance proposal]]: `signer` MUST be `GlobalVariables.council_account`, else abort; the checks below on `corporation` and on the authorization of `signer` then do not apply.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- Define `subject` as:
  - if `network` is true: the [[ref: NGF]]; `ecosystem_id` MUST be absent.
  - if `ecosystem_id` is set: the `Ecosystem` entry with this id. The entry MUST exist and `subject.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account).
  - if `ecosystem_id` is not set: the `Corporation` entry `co` whose `co.policy_address` equals the message's `corporation` account. The entry MUST exist.
- Find a `GovernanceFrameworkVersion` entry `gfv` owned by `subject` (matching `gfv.ecosystem_id` or `gfv.corporation_id` as appropriate) whose `gfv.version` is equal to `subject.active_version` + 1. If none is found, transaction MUST abort. For the network, `gfv` is the entry of `GlobalVariables.network_governance_framework_versions` with the highest `version`; its `active_since` MUST be null, else abort.
- Find a `GovernanceFrameworkDocument` `gfd` for `gfd.gfv_id` = `gfv.id` and `gfd.language` = `subject.language`, compared as [GovernanceFrameworkDocument](#governanceframeworkdocument) states. If no document is found (and thus no document exists for the default language of this version for this subject), transaction MUST abort. For the network, at least one document MUST exist for `gfv`, whatever its language.
- `acceptance_grace` MUST be at least `GlobalVariables.gf_acceptance_grace_min`, else abort.

###### [MOD-GF-MSG-2-2-2] Increase Active Governance Framework Version fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]].

##### [MOD-GF-MSG-2-3] Increase Active Governance Framework Version execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- Load `subject` (`Ecosystem` or `Corporation` as identified above).
- For the network (`network` true): `gfv` is the entry of `GlobalVariables.network_governance_framework_versions` with the highest `version`; set `gfv.active_since` to the current timestamp and `GlobalVariables.ngf_acceptance_deadline` to the current timestamp + `acceptance_grace`, persist, and skip the steps below.
- Find a `GovernanceFrameworkVersion` entry `gfv` owned by `subject` whose `gfv.version` is equal to `subject.active_version` + 1.
- Update `subject.active_version` to `subject.active_version` + 1.
- Set `gfv.active_since` to current timestamp.
- Set `subject.acceptance_deadline` to the current timestamp + `acceptance_grace`: the corporations acting in the ecosystem, or the delegates of the corporation, that accepted a former version keep acting until then ([[GF-CHECK]](#gf-check-governance-framework-acceptance-checks)).
- Persist changes.

The method MUST emit an event carrying the subject (`ecosystem_id`, `corporation_id` or the network), `gfv.version`, `gfv.active_since` and the acceptance deadline, so that indexers list the parties that have not yet accepted the version in force.

#### [MOD-GF-MSG-3] Accept Governance Framework Version

- Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`.
- `corporation` CAN execute this method alone through a group proposal, which is how a corporation with no delegate authorized for this message re-accepts the [[ref: NGF]] once a grace period has ended.

It records the [[ref: governance framework acceptance]] by the corporation of the version in force of the [[ref: NGF]], or of the [[ref: EGF]] of an ecosystem ([[GF-CHECK-1]](#gf-check-1-network-governance-framework-acceptance), [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance)). A corporation never accepts a [[ref: CGF]]: its own binds it as its author, and those of other corporations bind their delegates ([[MOD-GF-MSG-4]](#mod-gf-msg-4-accept-corporation-governance-framework)). Only the version in force can be accepted: a draft is still editable.

##### [MOD-GF-MSG-3-1] Accept Governance Framework Version parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `ecosystem_id` (uint64) (*conditional*): id of the [[ref: ecosystem]] whose [[ref: EGF]] is accepted. MUST be absent when `network` is true, present otherwise.
- `network` (boolean) (*optional*): if true, the [[ref: NGF]] is accepted.
- `version` (int) (*mandatory*): the version accepted. MUST be the version in force.

##### [MOD-GF-MSG-3-2] Accept Governance Framework Version precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-GF-MSG-3-2-1] Accept Governance Framework Version basic checks

- if a mandatory parameter is not present, method MUST abort.
- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type. On either path, [[GF-CHECK-1]](#gf-check-1-network-governance-framework-acceptance) is not applied when `network` is true (this message is the one that satisfies it).
- exactly one of `ecosystem_id` and `network` MUST be given, else abort.
- if `network` is true: let `ngf` be the version in force of the [[ref: NGF]] (the last entry of `GlobalVariables.network_governance_framework_versions` whose `active_since` is set); `version` MUST equal `ngf.version`, else abort.
- else: an `Ecosystem` entry `e` with id `ecosystem_id` MUST exist, else abort; `e.corporation_id` MUST NOT equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), else abort: the controller of an ecosystem accepts nothing; `version` MUST equal `e.active_version`, else abort.

###### [MOD-GF-MSG-3-2-2] Accept Governance Framework Version fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]].

##### [MOD-GF-MSG-3-3] Accept Governance Framework Version execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- if `network` is true: set `co.accepted_ngf_version` to `version` and persist.
- else: load `EcosystemAcceptance` entry `acc` with key (`e.id`, `co.id`); if none exists, create it with `acc.ecosystem_id` = `e.id` and `acc.corporation_id` = `co.id`; set `acc.version` to `version` and `acc.accepted` to the current timestamp; persist.

The method MUST emit an event carrying `co.id`, `ecosystem_id` or the network, `version` and the current timestamp: the history of acceptances is not state, indexers serve it from these events, and the counterparties of acts that reach no transaction read it there ([[ref: VT spec]]).

#### [MOD-GF-MSG-4] Accept Corporation Governance Framework

The [[ref: delegate]] of a [DelegateAuthorization](#delegateauthorization) CAN execute this method. It records the [[ref: governance framework acceptance]] by the delegate of the version in force of the [[ref: CGF]] of the corporation that authorized it ([[GF-CHECK-2]](#gf-check-2-corporation-governance-framework-acceptance-by-a-delegate)). The message is signed by the delegate alone, outside [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks): it is the act that makes the authorization usable, so it cannot require it. The delegate pays the [[ref: network fees]], or the corporation does through a [FeeGrant](#feegrant) whose `msg_types` include `AcceptCorporationGovernanceFramework` ([MsgType](#msgtype) 31), which [[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization) adds to the allowance of every delegate it grants a fee limit, and which a [[ref: sponsor]] covering the corporation's fees pays like any other fee of its delegates ([Delegation Module](#delegation-module)); the message is not delegable.

##### [MOD-GF-MSG-4-1] Accept Corporation Governance Framework parameters

- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg. It MUST be the delegate itself, the account that holds the authorization.
- `corporation_id` (uint64) (*mandatory*): id of the [[ref: corporation]] whose [[ref: CGF]] is accepted.
- `version` (int) (*mandatory*): the version accepted. MUST be the version in force.

##### [MOD-GF-MSG-4-2] Accept Corporation Governance Framework precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-GF-MSG-4-2-1] Accept Corporation Governance Framework basic checks

- if a mandatory parameter is not present, method MUST abort.
- `signer` (account): (Signer) signature must be verified.
- a `Corporation` entry `co` with id `corporation_id` MUST exist, else abort.
- a `DelegateAuthorization` entry `dauthz` with key (`co.id`, `signer`) MUST exist, else abort: the corporation grants first ([[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization)), the delegate accepts, then uses the authorization. The expiration and the budget of `dauthz` are not checked here.
- `version` MUST equal `co.active_version`, else abort.

###### [MOD-GF-MSG-4-2-2] Accept Corporation Governance Framework fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]].

##### [MOD-GF-MSG-4-3] Accept Corporation Governance Framework execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- set `dauthz.accepted_cgf_version` to `version` and persist.

The method MUST emit an event carrying `co.id`, the delegate account `signer`, `version` and the current timestamp.

#### [MOD-GF-QRY-1] Get Governance Framework Version

Anyone CAN execute this method.

##### [MOD-GF-QRY-1-1] Get Governance Framework Version query parameters

- `id` (uint64) (*mandatory*): the id of the `GovernanceFrameworkVersion`.
- `preferred_language` (string(17)) (*optional*): if set, return only one document per version, selected as [[MOD-GF-QRY-1-3]](#mod-gf-qry-1-3-get-governance-framework-version-execution) does. If not set, return all documents of all languages.

##### [MOD-GF-QRY-1-2] Get Governance Framework Version query checks

If any of these checks fail, [[ref: query]] MUST fail.

- `id` (uint64) (*mandatory*): MUST be a valid uint64.

##### [MOD-GF-QRY-1-3] Get Governance Framework Version execution

Return the `GovernanceFrameworkVersion` entry with `id`, including its owning subject reference (`ecosystem_id`, `corporation_id`, or neither for a version of the [[ref: NGF]]) and its nested `GovernanceFrameworkDocument` entries. When `preferred_language` is set, one document per version is returned: the one in `preferred_language` when the version has one, else the one in the `language` of the owning subject (`Ecosystem.language`, `Corporation.language`), else, for a version of the [[ref: NGF]] or when neither exists, the earliest by `created`. Languages are compared as [GovernanceFrameworkDocument](#governanceframeworkdocument) states.

#### [MOD-GF-QRY-2] Get Ecosystem Acceptance

Anyone CAN execute this method.

##### [MOD-GF-QRY-2-1] Get Ecosystem Acceptance query parameters

- `ecosystem_id` (uint64) (*mandatory*): the id of the [[ref: ecosystem]].
- `corporation_id` (uint64) (*mandatory*): the id of the [[ref: corporation]].

##### [MOD-GF-QRY-2-2] Get Ecosystem Acceptance query checks

If any of these checks fail, [[ref: query]] MUST fail.

- `ecosystem_id` and `corporation_id` MUST be valid uint64.

##### [MOD-GF-QRY-2-3] Get Ecosystem Acceptance execution

Return the `EcosystemAcceptance` entry with key (`ecosystem_id`, `corporation_id`), or not found. The acceptance of the [[ref: NGF]] by a corporation is read on its `Corporation` entry ([[MOD-CO-QRY-1]](#mod-co-qry-1-get-corporation)), the acceptance of a [[ref: CGF]] by a delegate on its `DelegateAuthorization` entry.

> Note: listing, and the history of acceptances, would need an index or a scan of an unbounded entity, so they are indexer functions ([Indexes](#identifier-conventions)).

#### [MOD-GF-MSG-5] Update Module Parameters

Update Module Parameters.

Can only be executed through a [[ref: governance proposal]].

##### [MOD-GF-MSG-5-1] Update Module Parameters parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `params` (KeySet<String, String>): the parameters to update and their values.

##### [MOD-GF-MSG-5-2] Update Module Parameters precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-GF-MSG-5-2-1] Update Module Parameters basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `params`: size of `params` MUST be greater than 0. For each `param` <`key`, `value`>, `key` MUST be one of the Governance Framework parameters of [[GLO]](#glo-global-variables), else abort: a module changes its own groups only, and no message changes the immutable parameters nor the Network governance group ([GlobalVariables](#globalvariables)).
- `gf_acceptance_grace_min`, if updated, MUST be a duration > 0, else abort.
- `gf_document_creation_fee`, if updated, MUST be ≥ 0, else abort.

###### [MOD-GF-MSG-5-2-2] Update Module Parameters fee checks

provided transaction fees MUST be sufficient for execution

##### [MOD-GF-MSG-5-3] Update Module Parameters execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

for each parameter `param` <`key`, `value`> in `params`:

- update parameter set value = `value` where key = `key`.

#### [MOD-GF-QRY-3] List Module Parameters

Anyone CAN run this [[ref: query]].

##### [MOD-GF-QRY-3-1] List Module Parameters execution of the query

Return the list of the existing parameters and their values: the Governance Framework group of [GlobalVariables](#globalvariables), and its Network governance group, which no message changes and no other query returns (`vpr_id`, `council_account`, `network_governance_framework_versions`, `ngf_acceptance_deadline`). Return also `ngf_version`, the `version` of the [[ref: NGF]] version in force (the last entry of `network_governance_framework_versions` whose `active_since` is set): a client needs it to build [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation) and [[MOD-GF-MSG-3]](#mod-gf-msg-3-accept-governance-framework-version), and reads it here by key, without an indexer.

### [NGG] Genesis Network Governance Framework

At the first genesis of the chain, the genesis state MUST contain one `GovernanceFrameworkVersion` entry with neither `ecosystem_id` nor `corporation_id`, `version` 1 and `active_since` equal to the genesis time, at least one `GovernanceFrameworkDocument` for it, `GlobalVariables.network_governance_framework_versions` listing its id and `GlobalVariables.ngf_acceptance_deadline` null; every `Corporation` entry created at genesis has `accepted_ngf_version` 1: the [[ref: NGF]] is in force from the first block, like the [[ref: main fiat currency]], the [[ref: network gas price]] and the genesis exchange rate ([XRG](#xrg-genesis-exchange-rate)). A genesis produced by exporting the state of the chain carries the versions of the [[ref: NGF]] and their documents, `GlobalVariables.network_governance_framework_versions`, `GlobalVariables.ngf_acceptance_deadline` and the `accepted_ngf_version` of every corporation as exported. Later versions are prepared with [[MOD-GF-MSG-1]](#mod-gf-msg-1-add-governance-framework-document) and activated with [[MOD-GF-MSG-2]](#mod-gf-msg-2-increase-active-governance-framework-version) through [[ref: governance proposals]]; the version in force at any block is the last listed version whose `active_since` is not later than the block time.

### Credential Schema Module

#### [MOD-CS-MSG-1] Create Credential Schema

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

##### [MOD-CS-MSG-1-1] Create Credential Schema parameters

An [[ref: account]] that would like to create a [[ref: credential schema]] MUST call this method by specifying:

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `ecosystem_id` (uint64) (*mandatory*): id of the ecosystem.
- `json_schema` (string) (*mandatory*): the [[ref: JSON Schema]] of the credential.
- `issuer_grantor_accreditation_validity_period` (number) (*mandatory*): days, 0 meaning that the entries never expire.
- `verifier_grantor_accreditation_validity_period` (number) (*mandatory*): days, 0 meaning that the entries never expire.
- `issuer_accreditation_validity_period` (number) (*mandatory*): days, 0 meaning that the entries never expire.
- `verifier_accreditation_validity_period` (number) (*mandatory*): days, 0 meaning that the entries never expire.
- `holder_accreditation_validity_period` (number) (*mandatory*): days, 0 meaning that the entries never expire.
- `issuer_onboarding_mode` (IssuerOnboardingMode) (*mandatory*).
- `verifier_onboarding_mode` (VerifierOnboardingMode) (*mandatory*).
- `verifier_credential_schema_ids` (uint64[]) (*conditional*): MUST be provided, non-empty, iff `verifier_onboarding_mode` is CREDENTIAL.
- `holder_onboarding_mode` (HolderOnboardingMode) (*mandatory*).
- `subject_kind` (SubjectKind) (*mandatory*).
- `presentation_mode` (PresentationMode) (*conditional*): mandatory if `subject_kind` is SERVICE, MUST be absent otherwise.
- `credential_format` (CredentialFormat) (*mandatory*).
- `credential_anchoring` (CredentialAnchoring) (*conditional*): mandatory unless `credential_format` is ANONCREDS, where it is NO_DIGEST if absent.
- `presentation_validity_period` (duration) (*optional*): seconds, default to 0 (no reliance period).
- `pricing_asset_type` (PricingAssetType) (*mandatory*).
- `pricing_asset` (string) (*mandatory*).
- `digest_algorithm` (string) (*mandatory*): MUST be one of the lowercase tokens `sha384` or `sha512`, as defined in [W3C VTCs: Determining Credential Issuance Time](https://verana-labs.github.io/verifiable-trust-spec/#w3c-vtcs-determining-credential-issuance-time).

##### [MOD-CS-MSG-1-2] Create Credential Schema precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-CS-MSG-1-2-1] Create Credential Schema basic checks

- if a mandatory parameter is not present, method MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- `ecosystem_id` MUST represent an existing `Ecosystem` entry `ecosystem` and `ecosystem.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account).
- `json_schema` MUST be a valid [[ref: JSON Schema]], and size must not be greater than `GlobalVariables.credential_schema_schema_max_size`. `$id` of the [[ref: JSON Schema]], whatever was submitted, is set during execution to `vpr:verana:<vpr id>:cs:<id>`, from `GlobalVariables.vpr_id` and the auto-generated id of this `CredentialSchema`. It is never built from the chain id, and once stored it is never recomputed: the identifier of a schema is written into the credentials issued under it, and outlives a restart of the chain under another chain id. The following MUST hold for the form that is stored, with that `$id`; else abort:
  - it is a schema of JSON Schema draft 2020-12: its root carries the `$schema` keyword with the value `https://json-schema.org/draft/2020-12/schema`, and it is valid against the meta-schema of that draft. A schema written for another draft is refused; in draft 2020-12 the `id` keyword of the earliest drafts identifies nothing.
  - no JSON object of the document other than the root has a member named `$id` or `$schema` whose value is a string, at any depth and under any member name, whether draft 2020-12 defines it or not (`definitions`, `dependencies` and extension keywords included): the schema is one resource, known by the identifier the VPR gives it, and no part of it can claim another identifier, that of another credential schema of the VPR included.
  - every member named `$ref`, `$dynamicRef` or `$recursiveRef` whose value is a string starts with `#`, at any depth and under any member name: the VPR fetches nothing, and a credential schema is complete in one document.
  - every member named `pattern` whose value is a string, and every member name of an object that a member named `patternProperties` holds, is a regular expression within the limit that [[TR-3]](https://verana-labs.github.io/verifiable-trust-spec/#tr-trust-resolution) of the [[ref: VT spec]] sets, on its constructs and on its counted repetitions, at any depth and under any member name.
  - every member named `multipleOf` whose value is a number is an integer, at any depth and under any member name, the number being read as an IEEE 754 double-precision value, as JCS reads it.
  - no two JSON objects of the document give the same anchor name, each by a member named `$anchor` or `$dynamicAnchor` whose value is a string, at any depth and under any member name.
  - the rules above are read on the JSON document, not on what a validator takes for a keyword. A property of the credential named `$id`, `$schema`, `$ref`, `$anchor`, `pattern` or `multipleOf` has a schema as its value, never a string or a number, and stays allowed; data in `const`, `enum`, `default` or `examples` counts like the rest of the document.
  - the subschemas below are those of the document as draft 2020-12 defines them: its keywords build none inside a data value or under a member that draft 2020-12 does not define.
  - every member named `$ref`, `$dynamicRef` or `$recursiveRef` whose value is a string, at any depth and under any member name, names the root (`#`), a subschema by a JSON Pointer, or an anchor that the root or a subschema gives by `$anchor` or `$dynamicAnchor`. An anchor inside a data value, or under a member that draft 2020-12 does not define, is no target, while it still counts for the rule on one anchor name given twice.
  - no subschema reaches itself through `$ref`, `$dynamicRef` and the keywords that apply a subschema to the same value (`allOf`, `anyOf`, `oneOf`, `not`, `if`, `then`, `else`, `dependentSchemas`). A recursion through a property, an item or a property name is not such a loop.
  - neither the root nor a subschema has a member named `definitions`, `dependencies`, `$recursiveAnchor` or `$recursiveRef`, whatever its value: draft 2020-12 keeps them as deprecated and gives them no meaning. A property of the credential may bear one of these names.
- `issuer_grantor_accreditation_validity_period` must be between 0 (never expire) and `GlobalVariables.credential_schema_issuer_grantor_accreditation_validity_period_max_days` days.
- `verifier_grantor_accreditation_validity_period` must be between 0 (never expire) and `GlobalVariables.credential_schema_verifier_grantor_accreditation_validity_period_max_days` days.
- `issuer_accreditation_validity_period` must be between 0 (never expire) and `GlobalVariables.credential_schema_issuer_accreditation_validity_period_max_days` days.
- `verifier_accreditation_validity_period` must be between 0 (never expire) and `GlobalVariables.credential_schema_verifier_accreditation_validity_period_max_days` days.
- `holder_accreditation_validity_period` must be between 0 (never expire) and `GlobalVariables.credential_schema_holder_accreditation_validity_period_max_days` days.
- `issuer_onboarding_mode` (IssuerOnboardingMode) (*mandatory*). MUST be a valid IssuerOnboardingMode.
- `verifier_onboarding_mode` (VerifierOnboardingMode) (*mandatory*). MUST be a valid VerifierOnboardingMode.
- `verifier_credential_schema_ids` (uint64[]) (*conditional*): if `verifier_onboarding_mode` is CREDENTIAL, MUST be present and non-empty, and each id MUST refer to an existing, non-archived `CredentialSchema` entry whose `subject_kind` is SERVICE and whose `presentation_mode` is PUBLIC; if the mode is not CREDENTIAL, MUST be absent; else abort.
- `holder_onboarding_mode` (HolderOnboardingMode) (*mandatory*). MUST be a valid HolderOnboardingMode.
- `subject_kind` (SubjectKind) (*mandatory*). MUST be a valid SubjectKind.
- `presentation_mode` (PresentationMode) (*conditional*): if `subject_kind` is SERVICE, MUST be present and MUST be a valid PresentationMode; if `subject_kind` is PERSON, MUST be absent; else abort.
- if `subject_kind` is PERSON, `holder_onboarding_mode` MUST be NO_ONBOARDING_PROCESS (a natural person holds no `Accreditation` entry), else abort.
- `credential_format` (CredentialFormat) (*mandatory*). MUST be a valid CredentialFormat. If `presentation_mode` is PUBLIC, `credential_format` MUST be W3C_JSONLD (a published credential is a Linked Verifiable Presentation), else abort. If `credential_format` is MDOC, `subject_kind` MUST be PERSON, else abort.
- `credential_anchoring` (CredentialAnchoring) (*conditional*): if present, MUST be a valid CredentialAnchoring. MUST be NO_DIGEST or absent when `credential_format` is ANONCREDS, DIGEST or REVOCABLE_DIGEST when it is W3C_JSONLD, and present otherwise; else abort.
- `presentation_validity_period` (duration) (*optional*): if present, MUST be between 0 and `GlobalVariables.credential_schema_presentation_validity_period_max_days` × 86,400 seconds. If `presentation_mode` is PUBLIC, MUST be 0 or absent, else abort.
- `digest_algorithm` (string) (*mandatory*) MUST be one of the lowercase tokens `sha384` or `sha512`, as defined in [W3C VTCs: Determining Credential Issuance Time](https://verana-labs.github.io/verifiable-trust-spec/#w3c-vtcs-determining-credential-issuance-time).

- `pricing_asset_type` (PricingAssetType) (*mandatory*): used asset for pricing business fees. Can be COIN (a token available on the VPR chain) or FIAT (fees are settled off-chain; deposit-bound amounts and Verifiable User Agent rewards are settled on-chain in [[ref: native denom]]). [[ref: Trust units]] are not a pricing asset. Note that in all cases, deposit-bound amounts are always paid in [[ref: native denom]] and minted as [[ref: trust units]].
- `pricing_asset` (string) (*mandatory*): examples: COIN: `denom` `"uvna"`, `"ufoo"`, `"ibc/3A0F9C2E4E2A9B7D6F..."`, `"factory/verana1.../ueurv"`, FIAT: `"EUR"`, `"GBP"`,...

:::note
When `pricing_asset_type` is set to FIAT, `pricing_asset` MUST be an ISO-4217 currency code.
The number of decimals and minor unit semantics MUST follow the ISO-4217 standard for that currency.
FIAT amounts MUST be expressed in minor units and MUST NOT be represented as on-chain coins.
FIAT metadata SHOULD be pulled from a standard library. It MUST NOT be stored on chain.
:::

###### [MOD-CS-MSG-1-2-2] Create Credential Schema fee checks

Fee payer MUST have an available balance in its [[ref: account]], to cover the required [[ref: estimated transaction fees]], and [[FUND-CHECK-1]](#fund-check-1-debit) MUST pass for `co` with the [[ref: native denom]] value of `GlobalVariables.credential_schema_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)), the [[ref: creation fee]] of the schema. When that fee is greater than 0, the exchange rate entry of [[XRG]](#xrg-genesis-exchange-rate) MUST be enabled and not expired, else [[ref: transaction]] MUST abort: a [[ref: creation fee]] is not priced with a stale rate, any more than a mint is.

##### [MOD-CS-MSG-1-3] Create Credential Schema execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- debit the [[ref: native denom]] value of `GlobalVariables.credential_schema_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)) from `co` per [[FUND-CHECK-1]](#fund-check-1-debit) and transfer it to the [[ref: distribution pool]] account.
- create and persist a new `CredentialSchema` entry `cs`:

  - `cs.id`: auto-incremented uint64.
  - `cs.ecosystem_id`: id of the `Ecosystem` entry that will be the owner of `cs`.
  - `cs.json_schema`: `json_schema`, with its `$id` set to `vpr:verana:<vpr id>:cs:<cs.id>` (`GlobalVariables.vpr_id` and the generated `cs.id`, whatever `$id` was submitted), and then canonicalize it using the [JSON Canonicalization Scheme (JCS)](https://www.rfc-editor.org/rfc/rfc8785) as defined in RFC 8785. Schema MUST be saved canonized.
  - `cs.issuer_grantor_accreditation_validity_period`: `issuer_grantor_accreditation_validity_period`
  - `cs.verifier_grantor_accreditation_validity_period`: `verifier_grantor_accreditation_validity_period`
  - `cs.issuer_accreditation_validity_period`: `issuer_accreditation_validity_period`
  - `cs.verifier_accreditation_validity_period`: `verifier_accreditation_validity_period`
  - `cs.holder_accreditation_validity_period`: `holder_accreditation_validity_period`
  - `cs.issuer_onboarding_mode`: `issuer_onboarding_mode`
  - `cs.verifier_onboarding_mode`: `verifier_onboarding_mode`
  - `cs.verifier_credential_schema_ids`: `verifier_credential_schema_ids` (null unless the mode is CREDENTIAL)
  - `cs.holder_onboarding_mode`: `holder_onboarding_mode`
  - `cs.subject_kind`: `subject_kind`
  - `cs.presentation_mode`: `presentation_mode` (null if `subject_kind` is PERSON)
  - `cs.credential_format`: `credential_format`
  - `cs.credential_anchoring`: `credential_anchoring` if present, else NO_DIGEST (ANONCREDS)
  - `cs.presentation_validity_period`: `presentation_validity_period` (0 if absent)
  - `cs.created`: current timestamp
  - `cs.archived`: false
  - `cs.pricing_asset_type`: `pricing_asset_type`
  - `cs.pricing_asset`: `pricing_asset`
  - `cs.digest_algorithm`: `digest_algorithm`

:::note
If needed, depending on configuration mode, Ecosystem controller MAY need to create a ECOSYSTEM `Accreditation` so that onboarding processes can be run.
:::

#### [MOD-CS-MSG-2] Update Credential Schema

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

##### [MOD-CS-MSG-2-1] Update Credential Schema parameters

An [[ref: account]] that would like to update a [[ref: credential schema]] MUST call this method by specifying:

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `id` id of the credential schema (*mandatory*);
- `issuer_grantor_accreditation_validity_period` (number) (*mandatory*): days, 0 meaning that the entries never expire.
- `verifier_grantor_accreditation_validity_period` (number) (*mandatory*): days, 0 meaning that the entries never expire.
- `issuer_accreditation_validity_period` (number) (*mandatory*): days, 0 meaning that the entries never expire.
- `verifier_accreditation_validity_period` (number) (*mandatory*): days, 0 meaning that the entries never expire.
- `holder_accreditation_validity_period` (number) (*mandatory*): days, 0 meaning that the entries never expire.
- `presentation_validity_period` (duration) (*optional*): seconds; if absent, the attribute is unchanged.
- `verifier_credential_schema_ids` (uint64[]) (*optional*): the new list, replacing the current one; only when `cs.verifier_onboarding_mode` is CREDENTIAL; if absent, the attribute is unchanged.

other attributes (including `subject_kind`, `presentation_mode`, `credential_format` and `credential_anchoring`) are immutable and cannot be updated.

##### [MOD-CS-MSG-2-2] Update Credential Schema precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-CS-MSG-2-2-1] Update Credential Schema basic checks

- if a mandatory parameter is not present, method MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- `id` MUST represent an existing `CredentialSchema` entry `cs`.
- load `Ecosystem` `ecosystem` from `cs.ecosystem_id`. `ecosystem.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), else MUST abort.
- `issuer_grantor_accreditation_validity_period` MUST be between 0 (never expire) and `GlobalVariables.credential_schema_issuer_grantor_accreditation_validity_period_max_days` days.
- `verifier_grantor_accreditation_validity_period` MUST be between 0 (never expire) and `GlobalVariables.credential_schema_verifier_grantor_accreditation_validity_period_max_days` days.
- `issuer_accreditation_validity_period` MUST be between 0 (never expire) and `GlobalVariables.credential_schema_issuer_accreditation_validity_period_max_days` days.
- `verifier_accreditation_validity_period` MUST be between 0 (never expire) and `GlobalVariables.credential_schema_verifier_accreditation_validity_period_max_days` days.
- `holder_accreditation_validity_period` MUST be between 0 (never expire) and `GlobalVariables.credential_schema_holder_accreditation_validity_period_max_days` days.
- `presentation_validity_period`, if present, MUST be between 0 and `GlobalVariables.credential_schema_presentation_validity_period_max_days` × 86,400 seconds; if `cs.presentation_mode` is PUBLIC, it MUST be 0, else MUST abort.
- `verifier_credential_schema_ids`, if present, MUST be non-empty, `cs.verifier_onboarding_mode` MUST be CREDENTIAL, and each id MUST satisfy the checks of [[MOD-CS-MSG-1-2-1]](#mod-cs-msg-1-2-1-create-credential-schema-basic-checks); else MUST abort.

###### [MOD-CS-MSG-2-2-2] Update Credential Schema fee checks

Fee payer MUST have an available balance in its [[ref: account]] to cover the required [[ref: transaction fees]].

##### [MOD-CS-MSG-2-3] Update Credential Schema execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- update `CredentialSchema` entry `cs` with `cs.id` equal to `id`:

  - `cs.issuer_grantor_accreditation_validity_period`: `issuer_grantor_accreditation_validity_period`
  - `cs.verifier_grantor_accreditation_validity_period`: `verifier_grantor_accreditation_validity_period`
  - `cs.issuer_accreditation_validity_period`: `issuer_accreditation_validity_period`
  - `cs.verifier_accreditation_validity_period`: `verifier_accreditation_validity_period`
  - `cs.holder_accreditation_validity_period`: `holder_accreditation_validity_period`
  - `cs.presentation_validity_period`: `presentation_validity_period` if present, else unchanged
  - `cs.verifier_credential_schema_ids`: `verifier_credential_schema_ids` if present, else unchanged

The method MUST emit an event carrying `cs.id`, the value of each attribute above after the update, and the current timestamp: the update history of a schema, from which the `presentation_validity_period` in force at a given time is known, is read from these events ([[ref: VT spec]]).

#### [MOD-CS-MSG-3] Archive Credential Schema

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

##### [MOD-CS-MSG-3-1] Archive Credential Schema parameters

An [[ref: account]] that would like to archive or unarchive a [[ref: credential schema]] MUST call this method by specifying:

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `id` (uint64) (*mandatory*): id of the credential schema.
- `archive` (boolean) (*mandatory*), true means archive, false means unarchive.

##### [MOD-CS-MSG-3-2] Archive Credential Schema precondition checks

If any of these precondition checks fail, method MUST abort.

###### [MOD-CS-MSG-3-2-1] Archive Credential Schema basic checks

- if a mandatory parameter is not present, method MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- `id` MUST represent an existing `CredentialSchema` entry `cs`.
- load `Ecosystem` `ecosystem` from `cs.ecosystem_id`. `ecosystem.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), else MUST abort.
- `archive` (boolean) (*mandatory*) MUST be a boolean. 
  - If `archive` is true and `cs.archived` is true, MUST abort as Credential Schema is already archived.
  - If `archive` is false and `cs.archived` is false, MUST abort as Credential Schema is already not archived.

###### [MOD-CS-MSG-3-2-2] Archive Credential Schema fee checks

Fee payer MUST have an available balance in its [[ref: account]] to cover the required [[ref: transaction fees]].

##### [MOD-CS-MSG-3-3] Archive Credential Schema execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- update `CredentialSchema` entry `cs` with `cs.id` equal to `id`:

- set `cs.archived` to `archive` (the boolean message parameter).

#### [MOD-CS-MSG-4] Update Module Parameters

Update Module Parameters.

Can only be executed through a [[ref: governance proposal]].

##### [MOD-CS-MSG-4-1] Update Module Parameters parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `params` (KeySet<String, String>): the parameters to update and their values.

##### [MOD-CS-MSG-4-2] Update Module Parameters precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-CS-MSG-4-2-1] Update Module Parameters basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `params`: size of `params` MUST be greater than 0. For each `param` <`key`, `value`>, `key` MUST be one of the Credential Schema parameters of [[GLO]](#glo-global-variables), else abort: a module changes its own groups only, and no message changes the immutable parameters nor the Network governance group ([GlobalVariables](#globalvariables)).
- `credential_schema_schema_max_size` and every `credential_schema_*_max_days` value, if updated, MUST be > 0, else abort.
- `credential_schema_creation_fee`, if updated, MUST be ≥ 0, else abort.

###### [MOD-CS-MSG-4-2-2] Update Module Parameters fee checks

provided transaction fees MUST be sufficient for execution

##### [MOD-CS-MSG-4-3] Update Module Parameters execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

for each parameter `param` <`key`, `value`> in `params`:

- update parameter set value = `value` where key = `key`.

#### [MOD-CS-MSG-5] Void

#### [MOD-CS-MSG-6] Void

#### [MOD-CS-MSG-7] Void

> Note: the `SchemaAuthorizationPolicy` entity, its messages ([MOD-CS-MSG-5] to [MOD-CS-MSG-7]) and its queries ([MOD-CS-QRY-5], [MOD-CS-QRY-6]) are deferred to v6. In v5, accreditation criteria are published by the ecosystem governance framework, and the presentation validity period is the `presentation_validity_period` attribute of the `CredentialSchema` entry.

#### [MOD-CS-QRY-1] Void

#### [MOD-CS-QRY-2] Get Credential Schema

Anyone CAN execute this method.

##### [MOD-CS-QRY-2-1] Get Credential Schema parameters

- `id` of the [[ref: credential schema]] (*mandatory*);

##### [MOD-CS-QRY-2-2] Get Credential Schema checks

- `id` must be a uint64.

##### [MOD-CS-QRY-2-3] Get Credential Schema execution

return found entry (if any).

#### [MOD-CS-QRY-3] Render JSON Schema

Anyone CAN execute this method.

##### [MOD-CS-QRY-3-1] Render JSON Schema parameters

- `id` of the [[ref: credential schema]] (*mandatory*);

##### [MOD-CS-QRY-3-2] Render JSON Schema checks

- `id` must be a uint64.

##### [MOD-CS-QRY-3-3] Render JSON Schema execution

Render found entry (if any). In case value is returned by a REST API, content type MUST be set to "application/schema+json".

Schema MUST be rendered canonicalized, even if it was not created canonicalized using the [JSON Canonicalization Scheme (JCS)](https://www.rfc-editor.org/rfc/rfc8785) as defined in RFC 8785.

#### [MOD-CS-QRY-4] List Module Parameters

Anyone CAN run this [[ref: query]].

##### [MOD-CS-QRY-4-2] List Module Parameters parameters and query checks

##### [MOD-CS-QRY-4-3] List Module Parameters execution of the query

Return the list of the existing parameters and their values.

##### [MOD-CS-QRY-4-4] List Module Parameters API result example

```json
{
  "params": {
    "key1": "value1",
    "key2": "value2",
    ...
    ...
  }
}
```

#### [MOD-CS-QRY-5] Void

#### [MOD-CS-QRY-6] Void

### Accreditation Module

#### Accreditation Module Overview

*This section is non-normative.*

Accreditations are linked to a Credential Schema and representable as a tree.

```plantuml

@startuml
scale max 800 width
 
package "Example Credential Schema Accreditation Tree" as cs {

    object "Ecosystem A" as tr #3fbdb6 {
        role: ECOSYSTEM (Root)
        did:example:trA
    }
    object "Issuer Grantor B" as ig {
        role: ISSUER_GRANTOR
        did:example:igB
    }
    object "Issuer C" as issuer #7677ed  {
        role: ISSUER
        did:example:iC
    }
    object "Verifier Grantor D" as vg {
        role: VERIFIER_GRANTOR
        did:example:vgD
    }
    object "Verifier E" as verifier #00b0f0 {
        role: VERIFIER
        did:example:vE
    }
    object "Holder Z " as holder #FFB073 {
        role: HOLDER
    }
}



tr --> ig 
ig --> issuer

tr --> vg
vg --> verifier

issuer --> holder

@enduml

```

`ECOSYSTEM` Accreditations are created directly by the [[ref: credential schema]] owner. All other Accreditations are created by running an [[ref: onboarding process]], except under the `OPEN` and `CREDENTIAL` modes, where no entry is required at all:

- when `issuer_onboarding_mode` is `OPEN`, any service issues under its [VerifiableService](#verifiableservice) entry: its [ParticipationTrustDeposit](#participationtrustdeposit) for the schema is created by the first trust units minted on its payments ([[MOD-TD-MSG-1]](#mod-td-msg-1-mint-trust-units)) and holds what the ecosystem can slash; it can self-create an `ISSUER` entry ([[MOD-AC-MSG-14]](#mod-ac-msg-14-self-create-accreditation)) to declare the fees it charges;
- when `verifier_onboarding_mode` is `OPEN` or `CREDENTIAL`, any authorized service verifies under its `VerifiableService` entry likewise; it can self-create a `VERIFIER` entry.

Entries are not kept once they end: an expired or revoked entry is deleted. The deposit of its participation remains while it holds trust units, a slash count or an exclusion, and is deleted with its last entry otherwise ([ParticipationTrustDeposit](#participationtrustdeposit)).

An [[ref: onboarding process]] involves an [[ref: applicant]] (the [[ref: corporation]] of a given Accreditation entry) and a [[ref: validator]] Accreditation. It can require the applicant to pay `validation_fees` in addition to [[ref: transaction fees]].

An [[ref: onboarding process]] is run by [[ref: applicants]] that want to:

- be an [[ref: issuer]] of a specific [[ref: credential schema]];
- be a [[ref: verifier]] of a specific [[ref: credential schema]];
- be an [[ref: issuer grantor]] of a specific [[ref: credential schema]];
- be a [[ref: verifier grantor]] of a specific [[ref: credential schema]];
- obtain a `HOLDER` Accreditation entry from an [[ref: issuer]] of a specific [[ref: credential schema]] and be issued a verifiable credential of that schema (the `HOLDER` entry is the relationship the issuer validated, and bounds the credential's trust).

In all cases, the process is very similar. Example execution of an [[ref: onboarding process]]:

1. The [[ref: applicant]] starts an [[ref: onboarding process]] by running [[MOD-AC-MSG-1]](#mod-ac-msg-1-start-onboarding). The process can be subject to paying `validation_fees`, as defined in the [[ref: validator]]'s Accreditation entry.
2. The [[ref: applicant]] connects to the [[ref: validator]]'s [[ref: VS]] (identified by its [[ref: DID]]) and executes the validation steps required for the [[ref: onboarding process]] to conclude.
3. If the [[ref: applicant]] qualifies, the [[ref: validator]] runs [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding) to update the Accreditation entry; the [[ref: applicant]] is then granted the new `Accreditation` entries and/or issued a credential.

Once in the `VALIDATED` state, an Accreditation entry remains valid for a specific period (e.g., 365 days), configured in the [[ref: credential schema]].

:::note
Even when the Accreditation entry remains in the `VALIDATED` state for the configured period, the resulting `Accreditation` entry or issued credential can have a shorter expiration timestamp because the validated attribute(s) might expire earlier. In this case, the [[ref: applicant]] provides updated information to the [[ref: validator]] before attribute expiration in order to be issued an updated `Accreditation` entry and/or credential.
:::

If the `VALIDATED` state is set to expire, an [[ref: applicant]] that wishes to extend the expiration timestamp renews its [[ref: onboarding process]] (see [[MOD-AC-MSG-2]](#mod-ac-msg-2-renew-onboarding)).

At any time, the [[ref: applicant]] CAN cancel the [[ref: onboarding process]] (see [[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request)).

Some unexpected situations may arise, and the methods handle them. Examples:

- if the selected [[ref: validator]] Accreditation entry is revoked while the [[ref: applicant]] is in `PENDING` state: applicant CAN cancel the [[ref: onboarding process]] (see [[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request));
- if the selected [[ref: validator]] Accreditation entry is revoked while the [[ref: applicant]] is in `VALIDATED` state: the applicant's entry stays effective until its own `effective_until` but cannot be renewed, since renewal requires the same validator ([[MOD-AC-MSG-2]](#mod-ac-msg-2-renew-onboarding)); to keep its role, the applicant performs a new [[ref: onboarding process]] with another validator.

#### [MOD-AC-MSG-1] Start Onboarding

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

##### [MOD-AC-MSG-1-1] Start Onboarding parameters

An Applicant that would like to start an onboarding process MUST execute this method by specifying:

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `role` (AccreditationRole) (*mandatory*): (ISSUER_GRANTOR, VERIFIER_GRANTOR, ISSUER, VERIFIER, HOLDER): the Accreditation role that the applicant would like to get;
- `validator_accreditation_id` (uint64) (*mandatory*): the [[ref: validator]] accreditation (parent accreditation in the tree), chosen by the applicant; its entry MUST exist (an expired or revoked validator entry no longer does).
- `validation_fees` (number) (*optional*): Requested validation_fees for this accreditation (can be modified by validator).
- `issuance_fees` (number) (*optional*): Requested issuance_fees for this `Accreditation` entry (can be modified by validator).
- `verification_fees` (number) (*optional*): Requested verification_fees for this `Accreditation` entry (can be modified by validator).
- `vua_reward_rate` (decimal) (*optional*): for an `ISSUER` entry of a User Agent schema, the reward rate the vendor claims ([Accreditation](#accreditation)); absent means the global rate.
- `vs_id` (uint64) (*mandatory*): id of the `VerifiableService` entry of the [[ref: VS]] this `Accreditation` entry refers to, registered beforehand by [[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service) and owned by `corporation`.

Available compatible validator entries can be found by using an indexer and presented in a front-end so applicant can choose its validator.

##### [MOD-AC-MSG-1-2] Start Onboarding precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-1-2-1] Start Onboarding basic checks

if a mandatory parameter is not present, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance) MUST pass for `co` and the ecosystem of the `CredentialSchema` entry this message acts under (that of the `Accreditation` entry it loads, or of its `schema_id`).
- `role` (AccreditationRole) (*mandatory*) MUST be a valid AccreditationRole: ISSUER_GRANTOR, VERIFIER_GRANTOR, ISSUER, VERIFIER, HOLDER.
- `validator_accreditation_id` (uint64) (*mandatory*): see [MOD-AC-MSG-1-2-2](#mod-ac-msg-1-2-2-start-onboarding-role-and-mode-checks).
- `validation_fees` (number) (*optional*): Requested validation_fees for this `Accreditation` entry (can be modified by validator).
- `issuance_fees` (number) (*optional*): Requested issuance_fees for this `Accreditation` entry (can be modified by validator).
- `verification_fees` (number) (*optional*): Requested verification_fees for this `Accreditation` entry (can be modified by validator).
- `vua_reward_rate` (decimal) (*optional*): if given, `role` MUST be ISSUER and the value MUST be between 0 and `GlobalVariables.vua_reward_rate` inclusive, else abort.
- `vs_id` (uint64) (*mandatory*): a `VerifiableService` entry `vs` with this id MUST exist and `vs.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account); else method MUST abort ([VID ownership](#vid-ownership)).

:::note
A holder MAY directly connect to the DID VS of an issuer in order to get issued a credential. When the schema's `holder_onboarding_mode` is `ISSUER_ONBOARDING_PROCESS`, the onboarding process MUST have reached `VALIDATED` before the credential is issued: the Verifiable Trust specification requires an active `HOLDER` entry at issuance, and trust resolution requires it to stay recognized, as that specification defines the term (its window open, neither its participation nor its corporation excluded; a slash debt withdraws nothing). When it is `NO_ONBOARDING_PROCESS`, no `HOLDER` entry exists and the issuer applies its own checks.
:::

###### [MOD-AC-MSG-1-2-2] Start Onboarding role and mode checks

- Load `Accreditation` entry `validator_accreditation` from `validator_accreditation_id`. It MUST be a [[ref: active accreditation]] else transaction MUST abort. No [EcosystemBar](#ecosystembar) entry MAY exist for the ecosystem of its schema and `validator_accreditation.corporation_id`, unless that corporation controls the ecosystem, else abort: such a validator could not validate ([[BAR-CHECK-1]](#bar-check-1-ecosystem-bar)), and the applicant would escrow for nothing.
- Load `CredentialSchema` entry `cs` from `validator_accreditation.schema_id`. It MUST exist.

- if `role` (AccreditationRole) is equal to ISSUER:

  - if `cs.issuer_onboarding_mode` is equal to GRANTOR_ONBOARDING_PROCESS: `validator_accreditation.role` MUST be ISSUER_GRANTOR, else MUST abort.
  
  - else if `cs.issuer_onboarding_mode` is equal to ECOSYSTEM_ONBOARDING_PROCESS: `validator_accreditation.role` MUST be ECOSYSTEM, else MUST abort.

  - else MUST abort.

- else if `role` (AccreditationRole) is equal to ISSUER_GRANTOR:

  - if `cs.issuer_onboarding_mode` is equal to GRANTOR_ONBOARDING_PROCESS:  `validator_accreditation.role` MUST be ECOSYSTEM, else MUST abort.
  
  - else abort.

- else if `role` (AccreditationRole) is equal to VERIFIER:

  - if `cs.verifier_onboarding_mode` is equal to GRANTOR_ONBOARDING_PROCESS: `validator_accreditation.role` MUST be VERIFIER_GRANTOR, else MUST abort.
  
  - else if `cs.verifier_onboarding_mode` is equal to ECOSYSTEM_ONBOARDING_PROCESS: `validator_accreditation.role` MUST be ECOSYSTEM, else MUST abort.

  - else abort.

- else if `role` (AccreditationRole) is equal to VERIFIER_GRANTOR:

  - if `cs.verifier_onboarding_mode` is equal to GRANTOR_ONBOARDING_PROCESS: `validator_accreditation.role` MUST be ECOSYSTEM, else MUST abort.
  
  - else abort.

- else if `role` (AccreditationRole) is equal to HOLDER:

  - if `cs.holder_onboarding_mode` is equal to ISSUER_ONBOARDING_PROCESS: `validator_accreditation.role` MUST be ISSUER, else MUST abort.
  
  - else abort.


###### [MOD-AC-MSG-1-2-3] Start Onboarding fee checks

- Load `Accreditation` entry `validator_accreditation` from `validator_accreditation_id`.
- Load `CredentialSchema` entry `cs` from `validator_accreditation.schema_id`.

- Fee payer MUST have an available balance in its [[ref: account]], to cover the [[ref: estimated transaction fees]];

> If a conversion is needed below, use [Get Price](#mod-xr-qry-3-get-price) to convert amounts to [[ref: native denom]]:

- For trust fees:

if `(cs.pricing_asset_type, cs.pricing_asset)` is set to `(COIN, [[ref: native denom]])`:

- the [[ref: funding account]] of `corporation` MUST be able to cover the following trust fees ([[FUND-CHECK-1]](#fund-check-1-debit)).
  - the required `validation_fees_in_denom` = `validator_accreditation.validation_fees` in [[ref: native denom]].
  - the required `validation_trust_deposit_in_native_denom`: `validation_fees_in_denom` * `GlobalVariables.trust_deposit_rate`, rounded down, in [[ref: native denom]].

else if `(cs.pricing_asset_type, cs.pricing_asset)` is set to an arbitrary coin `(COIN, [[ref: denom]])`:

- the [[ref: funding account]] of `corporation` MUST be able to cover the following trust fees ([[FUND-CHECK-1]](#fund-check-1-debit)).
  - the required `validation_fees_in_denom` = `validator_accreditation.validation_fees` − (`validator_accreditation.validation_fees` × `GlobalVariables.trust_deposit_rate`, rounded down) in specified (cs.pricing_asset_type, cs.pricing_asset) — the portion paid to the validator's account. The deposit-bound portion of the fee is **not** paid in the pricing asset:
  - the required `validation_trust_deposit_in_native_denom`: getPrice(`cs.pricing_asset_type`, `cs.pricing_asset`, `COIN`, `[[ref: native denom]]`, `validator_accreditation.validation_fees`) * `GlobalVariables.trust_deposit_rate` * 2, rounded down, in [[ref: native denom]] (the validator's deposit-bound portion **plus** the applicant's surcharge, both minted as trust units at validation).

else if `(cs.pricing_asset_type, cs.pricing_asset)` is set to a fiat currency `(FIAT, <fiat_currency>)`:

- the [[ref: funding account]] of `corporation` MUST be able to cover the following trust fees ([[FUND-CHECK-1]](#fund-check-1-debit)).
  - the required `validation_fees_in_denom` = 0 in [[ref: native denom]] (fiat-priced fees are settled off-chain).
  - the required `validation_trust_deposit_in_native_denom`: getPrice(`cs.pricing_asset_type`, `cs.pricing_asset`, `COIN`, `[[ref: native denom]]`, `validator_accreditation.validation_fees`) * `GlobalVariables.trust_deposit_rate` * 2, rounded down, in [[ref: native denom]] (the validator's deposit-bound portion **plus** the applicant's surcharge). The off-chain settlement SHOULD be for `validation_fees` × (1 - `GlobalVariables.trust_deposit_rate`) so that the net economics match the on-chain pricing cases.

:::note
Deposit-bound amounts MUST always be paid in [[ref: native denom]]. While the onboarding process is PENDING, both the validation fees and the deposit-bound amount are **held in the escrow account**: no [[ref: trust units]] are minted and nothing is routed to the [[ref: distribution pool]] until validation (see [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding)); on cancellation the escrow is refunded as-is (see [[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request)).
:::

###### [MOD-AC-MSG-1-2-4] Start Onboarding overlap checks

An applicant `corporation` MUST NOT have two onboarding processes running at the same time for the same `vs_id` and `role` with the same validator. This does not prevent a `corporation` from running concurrent OPs with different validators for the same `vs_id` and `role`, nor concurrent OPs with the same validator for different identifiers. A completed (VALIDATED) onboarding process does not prevent starting a new one: overlapping *effectiveness* of the resulting `Accreditation` entries is prevented at validation time by [MOD-AC-MSG-3-2-4](#mod-ac-msg-3-2-4-validate-onboarding-overlap-checks).

Let `d` be `ParticipationTrustDeposit[(vs_id, validator_accreditation.schema_id, role)]`, if it exists, and `accreditations[]` the entries listed in `d.accreditation_ids` where:

- `p.validator_accreditation_id` = `validator_accreditation_id`,
- `p.onboarding_state` = PENDING.

if size of `accreditations[]` > 0, an onboarding process is already running in this context, so [[ref: transaction]] MUST abort.

Additionally, if any entry of `d.accreditation_ids` matches the same validator with `onboarding_state` = VALIDATED and `effective_until` = NULL, [[ref: transaction]] MUST abort: that entry never expires, so a successor entry could never pass [MOD-AC-MSG-3-2-4](#mod-ac-msg-3-2-4-validate-onboarding-overlap-checks); the validator's corporation MUST first set an `effective_until` on that entry ([Set Accreditation Effective Until](#mod-ac-msg-8-set-accreditation-effective-until)), or `corporation` MUST revoke it ([Revoke Accreditation](#mod-ac-msg-9-revoke-accreditation)).

Finally, the list is bounded: [[ref: transaction]] MUST abort if two entries of `d.accreditation_ids` already name `validator_accreditation_id` as their validator (under one validator entry, a participation holds its current entry and at most one successor; the two checks above do not ensure it, since a current entry and a validated successor whose `effective_from` is still in the future pass both), or if `d.accreditation_ids` already holds `GlobalVariables.accreditation_max_entries_per_participation` entries. Both counts take only the entries that are PENDING or whose `effective_until` is null or later than `now()`: an expired entry may await the end-of-block deletion, and counting it would make the result depend on the block.

> Note: the candidates are the current entries of the participation, listed on its deposit; no index of entries exists. `role` and `vs_id` are those of the key; all entries sharing a `validator_accreditation_id` share its `schema_id` by construction.

###### [MOD-AC-MSG-1-2-5] Start Onboarding barred checks

A [[ref: barred]] corporation MUST NOT start an onboarding process, nor may a corporation start one for a barred participation: a slash debt is repaid first ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)), an exclusion is lifted by the ecosystem controller ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)) or by network governance ([[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion)).

- `TrustDeposit[co.id]`, if it exists, MUST have `unrepaid_slash` = 0 and `excluded` false, else [[ref: transaction]] MUST abort: a [[ref: barred]] corporation repays its network debt first ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)) and waits for the exclusion to be lifted ([[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion)).
- the participation MUST NOT be barred: `ParticipationTrustDeposit[(vs_id, cs.id, role)]`, if it exists, MUST have `unrepaid_slash` = 0 and `excluded` false; else abort. The exclusion is the ecosystem's sanction on a participation and stands after repayment, until the ecosystem lifts it ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)); an expired or revoked entry alone does not prevent a new one. The other participations of the corporation in the ecosystem are checked by [[BAR-CHECK-1]](#bar-check-1-ecosystem-bar).

##### [MOD-AC-MSG-1-3] Start Onboarding execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- Load `Accreditation` entry `validator_accreditation` of the selected validator.

- calculate `validation_fees_in_denom` and `validation_trust_deposit_in_native_denom` as explained above in fee checks.
- debit `validation_fees_in_denom` + `validation_trust_deposit_in_native_denom` from `corporation` per [[FUND-CHECK-1]](#fund-check-1-debit) and send it to the [[ref: escrow account]], if greater than 0; the selected funding account is recorded in `applicant_accreditation.onboarding_funding_account` below (null if nothing was escrowed). No [[ref: trust units]] are minted at this stage (mint-at-validation, see [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding)).

- define `now`: current timestamp.

- create an persist a new `Accreditation` entry `applicant_accreditation`:

  - `applicant_accreditation.id`: auto-incremented uint64.
  - `applicant_accreditation.schema_id` = `validator_accreditation.schema_id`
  - `applicant_accreditation.role`: `role`.
  - `applicant_accreditation.vs_id`: `vs_id`.
  - `applicant_accreditation.created`: `now`
  - `applicant_accreditation.validation_fees`: `validation_fees` if given, else 0.
  - `applicant_accreditation.issuance_fees`: `issuance_fees` if given, else 0.
  - `applicant_accreditation.verification_fees`: `verification_fees` if given, else 0.
  - `applicant_accreditation.vua_reward_rate`: `vua_reward_rate` if given, else null.
  - `applicant_accreditation.validator_accreditation_id`: `validator_accreditation_id`.
  - `applicant_accreditation.onboarding_last_state_change`: `now`
  - `applicant_accreditation.onboarding_state`: PENDING.
  - `applicant_accreditation.onboarding_fees` (number): `validation_fees_in_denom`.
  - `applicant_accreditation.onboarding_deposit` (number): `validation_trust_deposit_in_native_denom` (held in escrow).
  - `applicant_accreditation.onboarding_funding_account`: the funding account selected above, or null if nothing was escrowed.
  - `applicant_accreditation.onboarding_summary_digest`: null.
  - `applicant_accreditation.issuance_fee_discount`: 0 (overwritten at first validation by [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding)).
  - `applicant_accreditation.verification_fee_discount`: 0 (overwritten at first validation by [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding)).

- register `applicant_accreditation.id` in `ParticipationTrustDeposit[(vs_id, applicant_accreditation.schema_id, role)].accreditation_ids`, creating the deposit with an empty ledger if it does not exist.

The method MUST emit an event carrying the new entry's `id`, `schema_id`, `role`, `validator_accreditation_id` and `vs_id`, so that indexers build the `Accreditation` tree of the schema without a query, and the `onboarding_fees` and `onboarding_deposit` escrowed with the `onboarding_funding_account`.

> Note: the account that will record exchanges for this entry is `VerifiableService[vs_id].vs_account`, and its authorization is the entry's `msg_types`: nothing is created here. It cannot be used in the context of `applicant_accreditation` until [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding) sets its `effective_from` ([[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) step 1).

#### Connecting to the VS of the Validator

*This section is non-normative, and provided for understanding only.*

This action must be initiated by the [[ref: applicant]].

During an onboarding process, if the associated `validator_accreditation` refers to a resolvable identifier (`VerifiableService[validator_accreditation.vs_id].vid`), the [[ref: applicant]] should establish a trusted channel with the validator's [[ref: VS]] (Verifiable Service), using a trusted channel protocol of the [[ref: VT spec]] such as [[ref: DIDComm]].

Upon connecting to the [[ref: VS]], the [[ref: applicant]] should be required by the [[ref: validator]] to complete one or more of the following tasks:

1. **Prove control** over the identifier of its `VerifiableService` entry: the trusted channel is bound to that identifier, which the validator checks against the entry, and no other proof is required.
2. **Provide requested information**, such as filling out forms, submitting documents, or other forms of disclosure as required by the validation [[ref: VS]].

The messages of this exchange are those of the onboarding process of the [[ref: VT spec]].

Once the [[ref: validator]] determines that the process is complete, they conclude the onboarding process by validating the applicant's pending `Accreditation` entry ([[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding)). The configuration they set on it usually includes:

- `validation_fees`  
- `issuance_fees`  
- `verification_fees`  
- `Accreditation` expiration

The [[ref: validator]] may compile a summary file of the onboarding process, documenting exchanged data, proofs, and decisions, and share it with the [[ref: applicant]] via the [[ref: VS]] connection or another secure channel.

For audit or governance purposes, the [[ref: validator]] should register a digest (e.g., hash or SRI) of this summary in `applicant_accreditation.onboarding_summary_digest`.

#### [MOD-AC-MSG-2] Renew Onboarding

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

- Requesting a renewal has no effect on `Accreditation` expiration or issued credentials.
- Renewal is only possible with the same validator.
- Renewal only applies to entries managed by an [[ref: onboarding process]]: root ([[MOD-AC-MSG-7]](#mod-ac-msg-7-create-root-accreditation)) and self-created ([[MOD-AC-MSG-14]](#mod-ac-msg-14-self-create-accreditation)) entries cannot renew; use [[MOD-AC-MSG-8]](#mod-ac-msg-8-set-accreditation-effective-until) to adjust their `effective_until`.
- If validator `Accreditation` is not valid anymore, applicant MUST perform a new onboarding process with another validator.
- Renewal does not allow changing the `Accreditation.validation_fees`, `Accreditation.issuance_fees`, `Accreditation.verification_fees` or `Accreditation.vua_reward_rate`. To change these values, applicant MUST start a new onboarding process.
- if the participation is [[ref: barred]] (`unrepaid_slash` > 0 or `excluded` on its deposit), method MUST fail; a revoked entry no longer exists.
- if `corporation` is [[ref: barred]] (a network debt or exclusion on its trust deposit), method MUST fail (see [MOD-AC-MSG-2-2-4](#mod-ac-msg-2-2-4-renew-onboarding-barred-checks)).

##### [MOD-AC-MSG-2-1] Renew Onboarding parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `id` (uint64) (*mandatory*): id of the `Accreditation` entry for which applicant would like to renew the onboarding process;

##### [MOD-AC-MSG-2-2] Renew Onboarding precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-2-2-1] Renew Onboarding basic checks

if a mandatory parameter is not present, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance) MUST pass for `co` and the ecosystem of the `CredentialSchema` entry this message acts under (that of the `Accreditation` entry it loads, or of its `schema_id`).
- `id` MUST be a valid uint64 and an `Accreditation` entry with the same id MUST exist (an expired or revoked entry no longer does).
- the `onboarding_state` of that entry MUST be VALIDATED: a renewal cannot be started while an onboarding process is PENDING (its escrow, and the account that funded it, would otherwise be overwritten).

###### [MOD-AC-MSG-2-2-2] Renew Onboarding role and mode checks

- Load `Accreditation` entry `applicant_accreditation`. `co.id` MUST equal `applicant_accreditation.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), else MUST abort. `applicant_accreditation` MUST be a [[ref: active accreditation]].
- Load `Accreditation` entry `validator_accreditation` from `applicant_accreditation.validator_accreditation_id`. It MUST exist (a validator whose entry expired or was revoked cannot renew its applicants), and be a [[ref: active accreditation]], else MUST abort. No [EcosystemBar](#ecosystembar) entry MAY exist for the ecosystem of its schema and `validator_accreditation.corporation_id`, unless that corporation controls the ecosystem, else abort ([[BAR-CHECK-1]](#bar-check-1-ecosystem-bar)).
- Load `CredentialSchema` entry `cs` from `validator_accreditation.schema_id`. It MUST exist.

- if `applicant_accreditation.role` (AccreditationRole) is equal to ISSUER:

  - if `cs.issuer_onboarding_mode` is equal to GRANTOR_ONBOARDING_PROCESS: `validator_accreditation.role` MUST be ISSUER_GRANTOR, else MUST abort.

  - else if `cs.issuer_onboarding_mode` is equal to ECOSYSTEM_ONBOARDING_PROCESS: `validator_accreditation.role` MUST be ECOSYSTEM, else MUST abort.

  - else MUST abort.

- else if `applicant_accreditation.role` (AccreditationRole) is equal to ISSUER_GRANTOR:

  - if `cs.issuer_onboarding_mode` is equal to GRANTOR_ONBOARDING_PROCESS:  `validator_accreditation.role` MUST be ECOSYSTEM, else MUST abort.

  - else abort.

- else if `applicant_accreditation.role` (AccreditationRole) is equal to VERIFIER:

  - if `cs.verifier_onboarding_mode` is equal to GRANTOR_ONBOARDING_PROCESS: `validator_accreditation.role` MUST be VERIFIER_GRANTOR, else MUST abort.

  - else if `cs.verifier_onboarding_mode` is equal to ECOSYSTEM_ONBOARDING_PROCESS: `validator_accreditation.role` MUST be ECOSYSTEM, else MUST abort.

  - else abort.

- else if `applicant_accreditation.role` (AccreditationRole) is equal to VERIFIER_GRANTOR:

  - if `cs.verifier_onboarding_mode` is equal to GRANTOR_ONBOARDING_PROCESS: `validator_accreditation.role` MUST be ECOSYSTEM, else MUST abort.

  - else abort.

- else if `applicant_accreditation.role` (AccreditationRole) is equal to HOLDER:

  - if `cs.holder_onboarding_mode` is equal to ISSUER_ONBOARDING_PROCESS: `validator_accreditation.role` MUST be ISSUER, else MUST abort.

  - else abort.

- else MUST abort.

> Note: these are the same mode/role compatibility checks as [MOD-AC-MSG-1-2-2](#mod-ac-msg-1-2-2-start-onboarding-role-and-mode-checks), with `role` read from `applicant_accreditation.role`. Because onboarding modes are immutable ([[MOD-CS-MSG-2]](#mod-cs-msg-2-update-credential-schema)), a self-created entry ([[MOD-AC-MSG-14]](#mod-ac-msg-14-self-create-accreditation)) can never renew: its mode is OPEN or CREDENTIAL, which always falls through to abort. Root ECOSYSTEM entries are blocked by the `validator_accreditation` existence check above (`validator_accreditation_id` is null).
- the participation MUST NOT be barred, as in [MOD-AC-MSG-1-2-5](#mod-ac-msg-1-2-5-start-onboarding-barred-checks).

###### [MOD-AC-MSG-2-2-3] Renew Onboarding fee checks

- Load `Accreditation` entry `validator_accreditation` from `applicant_accreditation.validator_accreditation_id`.
- Load `CredentialSchema` entry `cs` from `validator_accreditation.schema_id`.

- Fee payer MUST have an available balance in its [[ref: account]], to cover the [[ref: estimated transaction fees]];

> If a conversion is needed below, use [Get Price](#mod-xr-qry-3-get-price) to convert amounts to [[ref: native denom]]:

- For trust fees:

if `(cs.pricing_asset_type, cs.pricing_asset)` is set to `(COIN, [[ref: native denom]])`:

- the [[ref: funding account]] of `corporation` MUST be able to cover the following trust fees ([[FUND-CHECK-1]](#fund-check-1-debit)).
  - the required `validation_fees_in_denom` = `validator_accreditation.validation_fees` in [[ref: native denom]].
  - the required `validation_trust_deposit_in_native_denom`: `validation_fees_in_denom` * `GlobalVariables.trust_deposit_rate`, rounded down, in [[ref: native denom]].

else if `(cs.pricing_asset_type, cs.pricing_asset)` is set to an arbitrary coin `(COIN, [[ref: denom]])`:

- the [[ref: funding account]] of `corporation` MUST be able to cover the following trust fees ([[FUND-CHECK-1]](#fund-check-1-debit)).
  - the required `validation_fees_in_denom` = `validator_accreditation.validation_fees` − (`validator_accreditation.validation_fees` × `GlobalVariables.trust_deposit_rate`, rounded down) in specified (cs.pricing_asset_type, cs.pricing_asset) — the portion paid to the validator's account. The deposit-bound portion of the fee is **not** paid in the pricing asset:
  - the required `validation_trust_deposit_in_native_denom`: getPrice(`cs.pricing_asset_type`, `cs.pricing_asset`, `COIN`, `[[ref: native denom]]`, `validator_accreditation.validation_fees`) * `GlobalVariables.trust_deposit_rate` * 2, rounded down, in [[ref: native denom]] (the validator's deposit-bound portion **plus** the applicant's surcharge, both minted as trust units at validation).

else if `(cs.pricing_asset_type, cs.pricing_asset)` is set to a fiat currency `(FIAT, <fiat_currency>)`:

- the [[ref: funding account]] of `corporation` MUST be able to cover the following trust fees ([[FUND-CHECK-1]](#fund-check-1-debit)).
  - the required `validation_fees_in_denom` = 0 in [[ref: native denom]] (fiat-priced fees are settled off-chain).
  - the required `validation_trust_deposit_in_native_denom`: getPrice(`cs.pricing_asset_type`, `cs.pricing_asset`, `COIN`, `[[ref: native denom]]`, `validator_accreditation.validation_fees`) * `GlobalVariables.trust_deposit_rate` * 2, rounded down, in [[ref: native denom]] (the validator's deposit-bound portion **plus** the applicant's surcharge). The off-chain settlement SHOULD be for `validation_fees` × (1 - `GlobalVariables.trust_deposit_rate`) so that the net economics match the on-chain pricing cases.

:::note
Deposit-bound amounts MUST always be paid in [[ref: native denom]]. While the renewal onboarding process is PENDING, both the validation fees and the deposit-bound amount are **held in the escrow account**: no [[ref: trust units]] are minted and nothing is routed to the [[ref: distribution pool]] until validation; on cancellation the escrow is refunded as-is.
:::

###### [MOD-AC-MSG-2-2-4] Renew Onboarding barred checks

Same as [MOD-AC-MSG-1-2-5](#mod-ac-msg-1-2-5-start-onboarding-barred-checks), for the corporation and the participation of the entry being renewed:

- `TrustDeposit[co.id]`, if it exists, MUST have `unrepaid_slash` = 0 and `excluded` false, else [[ref: transaction]] MUST abort: a [[ref: barred]] corporation repays its network debt first ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)) and waits for the exclusion to be lifted ([[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion)).
- deposit(`applicant_accreditation`) MUST have `unrepaid_slash` = 0 and `excluded` false, else [[ref: transaction]] MUST abort.

##### [MOD-AC-MSG-2-3] Renew Onboarding execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- Load `Accreditation` entry `applicant_accreditation`. 
- Load `Accreditation` entry `validator_accreditation` from `applicant_accreditation.validator_accreditation_id`.

- calculate `validation_fees_in_denom` and `validation_trust_deposit_in_native_denom` as explained above in fee checks.
- debit `validation_fees_in_denom` + `validation_trust_deposit_in_native_denom` from `corporation` per [[FUND-CHECK-1]](#fund-check-1-debit) and send it to the [[ref: escrow account]], if greater than 0; the selected funding account is recorded in `applicant_accreditation.onboarding_funding_account` below (null if nothing was escrowed). No [[ref: trust units]] are minted at this stage (mint-at-validation, see [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding)).

- define `now`: current timestamp.

- update `Accreditation` entry:

  - `applicant_accreditation.onboarding_state`: PENDING.
  - `applicant_accreditation.onboarding_last_state_change`: current timestamp.
  - `applicant_accreditation.onboarding_fees` (number): `validation_fees_in_denom`.
  - `applicant_accreditation.onboarding_deposit` (number): `validation_trust_deposit_in_native_denom` (held in escrow; the participation's deposit is only incremented at validation time).
  - `applicant_accreditation.onboarding_funding_account`: the funding account selected above, or null if nothing was escrowed.

The method MUST emit an event carrying `applicant_accreditation.id`, the `onboarding_fees` and `onboarding_deposit` escrowed, the `onboarding_funding_account` and `now`.

#### [MOD-AC-MSG-3] Validate Onboarding

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and so can the VS account of the validator's entry. The `corporation` CAN also execute it alone through a group proposal.

##### [MOD-AC-MSG-3-1] Validate Onboarding parameters

An [[ref: account]] that would like to set a validation entry to VALIDATED MUST execute this method by specifying:

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, the [[ref: VS account]] that this method accepts, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `id` (uint64) (*mandatory*): id of the onboarding process;
- `effective_until` (timestamp) (*optional*): timestamp until when (exclusive) this `Accreditation` is effective, null if no time limit should be set for this `Accreditation` entry or if we want it to be aligned with the onboarding process expiration timestamp calculated by this method.
- `validation_fees` (number) (*mandatory*): Agreed validation_fees for this `Accreditation` entry. Can be set only the first time this method is called (cannot be set for renewals). Use 0 for no fees.
- `issuance_fees` (number) (*mandatory*): Agreed issuance_fees for this `Accreditation` entry. Can be set only the first time this method is called (cannot be set for renewals). Use 0 for no fees.
- `verification_fees` (number) (*mandatory*): Agreed verification_fees for this `Accreditation` entry. Can be set only the first time this method is called (cannot be set for renewals). Use 0 for no fees.
- `onboarding_summary_digest` (bytes, SRI form in the API) (*optional*): an optional digest, set by [[ref: validator]], of a summary of the information, proofs... provided by the [[ref: applicant]].
- `issuance_fee_discount`: (number) (*mandatory*): use 0 for no discount. Maximum 1 (100% discount). On an ISSUER entry, the discount of that issuer; on an ISSUER_GRANTOR entry, the highest discount it may give ([Accreditation](#accreditation)). Note: this should generally not be used because it reduces or void commission of all related ecosystem participants.
- `verification_fee_discount`: (number) (*mandatory*): use 0 for no discount. Maximum 1 (100% discount). On a VERIFIER entry, the discount of that verifier; on a VERIFIER_GRANTOR entry, the highest discount it may give ([Accreditation](#accreditation)). Note: this should generally not be used because it reduces or void commission of all related ecosystem participants.

##### [MOD-AC-MSG-3-2] Validate Onboarding precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-3-2-1] Validate Onboarding basic checks

if a mandatory parameter is not present, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified.
- `id` MUST be a valid uint64.
- Load `Accreditation` entry `applicant_accreditation` from `id`. If no entry found, abort.
- Load `Accreditation` entry `validator_accreditation` from `applicant_accreditation.validator_accreditation_id`.
- Authorization:

either (executed by any delegate of corporation):
[[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks) MUST pass for this (`corporation`, `signer`) tuple and `ValidateOnboarding` message.
[[AUTHZ-CHECK-2]](#authz-check-2-fee-grant-checks) MUST pass for this (`corporation`, `signer`) tuple and `ValidateOnboarding` message.
OR (executed by the VS account of the validator's entry, `VerifiableService[validator_accreditation.vs_id].vs_account`):
[[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) MUST pass for this (`corporation`, `signer`, `perm` = `validator_accreditation`, `vs` = `VerifiableService[validator_accreditation.vs_id]`) tuple.
[[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks) MUST pass for the same tuple.
OR (executed by the corporation itself through a group proposal; `signer` is the `corporation` account):
[[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`.
else MUST abort.

[[GF-CHECK-1]](#gf-check-1-network-governance-framework-acceptance) MUST pass for `co`, and [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance) for `co` and the ecosystem of the schema of `applicant_accreditation`.

- `applicant_accreditation.onboarding_state` MUST be equal to PENDING, else abort.
- if `applicant_accreditation.effective_from` is set (the process is a renewal), `applicant_accreditation.effective_until` MUST be null or later than `now()`, else abort: the window of the entry has ended, and a renewal validated now would show one unbroken window over a period in which the entry was not effective. The applicant withdraws its request ([[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request)), which refunds the escrow and deletes the entry, and starts a new onboarding process.
- `validation_fees` (number) (*mandatory*): MUST be zero or a positive integer. If `applicant_accreditation.effective_from` is not null (we are in renewal) `validation_fees` MUST be equal to `applicant_accreditation.validation_fees`, else abort.
- `issuance_fees` (number) (*mandatory*): MUST be zero or a positive integer.  If `applicant_accreditation.effective_from` is not null (we are in renewal) `issuance_fees` MUST be equal to `applicant_accreditation.issuance_fees`, else abort.
- `verification_fees` (number) (*mandatory*): MUST be zero or a positive integer.  If `applicant_accreditation.effective_from` is not null (we are in renewal) `verification_fees` MUST be equal to `applicant_accreditation.verification_fees`, else abort.
- `onboarding_summary_digest` (bytes, SRI form in the API) (*optional*): MUST be the digest of the summary computed with the `digest_algorithm` of the schema, given in SRI form (for example `sha384-GOp0dicJ4ufacOQxQfQojCyGoC7RJClOzqb23pJubmG2z3cqD/73j1+3kYNSrxUP`) and stored as the decoded bytes, 48 for `sha384` and 64 for `sha512`.

- Load `CredentialSchema` `cs` from `applicant_accreditation.schema_id`.
- Load `Accreditation` `validator_accreditation` from `applicant_accreditation.validator_accreditation_id`.

- `issuance_fee_discount` : (number) (*mandatory*):
  - if `applicant_accreditation.effective_from` is not null (renewal), then `issuance_fee_discount` must be equal to `applicant_accreditation.issuance_fee_discount` else MUST abort.
  - otherwise (first validation), the allowed range depends on `applicant_accreditation.role` (the onboarding mode of `cs` is implied by the existence of the onboarding process, see [[MOD-AC-MSG-1-2-2]](#mod-ac-msg-1-2-2-start-onboarding-role-and-mode-checks)):
    - if `applicant_accreditation.role` == ISSUER_GRANTOR: `issuance_fee_discount` MUST be between 0 (no discount) and 1 (100% discount) inclusive, else MUST abort.
    - if `applicant_accreditation.role` == ISSUER: `issuance_fee_discount` MUST be between 0 (no discount) and `max_discount` inclusive, else MUST abort, where `max_discount` is `validator_accreditation.issuance_fee_discount` if `cs.issuer_onboarding_mode` is GRANTOR_ONBOARDING_PROCESS (the validator is a ISSUER_GRANTOR) and 1 if it is ECOSYSTEM_ONBOARDING_PROCESS.
    - for any other role: `issuance_fee_discount` MUST be 0, else MUST abort.

- `verification_fee_discount` : (number) (*mandatory*):
  - if `applicant_accreditation.effective_from` is not null (renewal), then `verification_fee_discount` must be equal to `applicant_accreditation.verification_fee_discount` else MUST abort.
  - otherwise (first validation), the allowed range depends on `applicant_accreditation.role` (the onboarding mode of `cs` is implied by the existence of the onboarding process, see [[MOD-AC-MSG-1-2-2]](#mod-ac-msg-1-2-2-start-onboarding-role-and-mode-checks)):
    - if `applicant_accreditation.role` == VERIFIER_GRANTOR: `verification_fee_discount` MUST be between 0 (no discount) and 1 (100% discount) inclusive, else MUST abort.
    - if `applicant_accreditation.role` == VERIFIER: `verification_fee_discount` MUST be between 0 (no discount) and `max_discount` inclusive, else MUST abort, where `max_discount` is `validator_accreditation.verification_fee_discount` if `cs.verifier_onboarding_mode` is GRANTOR_ONBOARDING_PROCESS (the validator is a VERIFIER_GRANTOR) and 1 if it is ECOSYSTEM_ONBOARDING_PROCESS.
    - for any other role: `verification_fee_discount` MUST be 0, else MUST abort.

A HOLDER applicant, and any applicant whose `cs.issuer_onboarding_mode` (resp. `cs.verifier_onboarding_mode`) is OPEN, carries no issuance (resp. verification) discount: the mandatory parameter MUST be 0; a value of 0 MUST be accepted, and the method MUST NOT abort because of the schema's onboarding mode.

Calculation of `onboarding_exp`, the onboarding process expiration timestamp, required to verify provided `effective_until`:

- let's define `validity_period` = `cs.issuer_grantor_accreditation_validity_period` (if `applicant_accreditation.role` is ISSUER_GRANTOR), `cs.verifier_grantor_accreditation_validity_period` (if `applicant_accreditation.role` is VERIFIER_GRANTOR), `cs.issuer_accreditation_validity_period` (if `applicant_accreditation.role` is ISSUER), `cs.verifier_accreditation_validity_period` (if `applicant_accreditation.role` is VERIFIER), or `cs.holder_accreditation_validity_period` (if `applicant_accreditation.role` is HOLDER).

- if `validity_period` is null or 0 (never expire): `onboarding_exp` = NULL.
- else if `applicant_accreditation.onboarding_exp` is null, `onboarding_exp` =  timestamp of now() plus `validity_period`.
- else `onboarding_exp` =  `applicant_accreditation.onboarding_exp` plus `validity_period`

Now, let's verify `effective_until`:

- if `effective_until` is NULL, no issue.
- else if `applicant_accreditation.effective_until` is NULL, `effective_until` MUST be greater than the current timestamp AND, if `onboarding_exp` is not null, lower or equal to `onboarding_exp`.
- else `effective_until` MUST be greater than `applicant_accreditation.effective_until` AND, if `onboarding_exp` is not null, lower or equal to `onboarding_exp`.

###### [MOD-AC-MSG-3-2-2] Validate Onboarding validator checks

- load `validator_accreditation` from `applicant_accreditation.validator_accreditation_id`. `validator_accreditation` MUST be a [[ref: active accreditation]].
- `co.id` MUST equal `validator_accreditation.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account).
- neither deposit(`applicant_accreditation`) nor `TrustDeposit[applicant_accreditation.corporation_id]` MAY be [[ref: barred]] (`unrepaid_slash` > 0 or `excluded`), and no [EcosystemBar](#ecosystembar) entry MAY exist for the ecosystem of the schema and `applicant_accreditation.corporation_id` unless that corporation controls the ecosystem ([[BAR-CHECK-1]](#bar-check-1-ecosystem-bar)), else abort: a slashed participation or corporation is not validated until its debt is repaid and its exclusion lifted ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion), [[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion)).

If `validator_accreditation` is not a [[ref: active accreditation]] (expired, revoked, slashed...) then applicant MUST start a new onboarding process.

###### [MOD-AC-MSG-3-2-3] Validate Onboarding fee checks

- Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]], else [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-3-2-4] Validate Onboarding overlap checks

Two `Accreditation` entries of the same applicant (`corporation_id`, `vs_id`) MUST NOT be effective at the same time under the same `validator_accreditation_id` for the same `role`. That should not occur if [MOD-AC-MSG-1-2-4](#mod-ac-msg-1-2-4-start-onboarding-overlap-checks) is enforced, but better do the check anyway.

Let `accreditations[]` be the validated entries (`effective_from` set, whether or not their participation or corporation is [[ref: barred]]: a bar suspends an entry, it does not end it) listed in deposit(`applicant_accreditation`).`accreditation_ids` where:

- `p.id` is not equal to `applicant_accreditation.id`,
- `p.validator_accreditation_id` = `applicant_accreditation.validator_accreditation_id`.

for each `Accreditation` entry `p` from `accreditations[]`, [[ref: transaction]] MUST abort if:

- `p.effective_from` is not later than `now` and (`p.effective_until` is NULL or later than `now`): `p` is effective now, and the entry being validated becomes effective at `now`; OR
- `p.effective_from` is later than `now` and `p.effective_from` is lower than the `effective_until` this method will write (the parameter, else `onboarding_exp`; a null result never overlaps a future entry).

> Note: excluding `applicant_accreditation` itself is required: on a renewal, the entry being validated is itself effective and would otherwise always match. The candidates are the current entries of the same participation (same `vs_id`, `schema_id` and `role`), read from its deposit.

##### [MOD-AC-MSG-3-3] Validate Onboarding execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- Load `Accreditation` entry `applicant_accreditation` from `id`.
- Load `Accreditation` entry `validator_accreditation` from `applicant_accreditation.validator_accreditation_id`.
- define `now` timestamp of now().

Calculate `onboarding_exp`:

- Load `CredentialSchema` `cs` from `applicant_accreditation.schema_id`.
- let's define `validity_period` = `cs.issuer_grantor_accreditation_validity_period` (if `applicant_accreditation.role` is ISSUER_GRANTOR), `cs.verifier_grantor_accreditation_validity_period` (if `applicant_accreditation.role` is VERIFIER_GRANTOR), `cs.issuer_accreditation_validity_period` (if `applicant_accreditation.role` is ISSUER), `cs.verifier_accreditation_validity_period` (if `applicant_accreditation.role` is VERIFIER), or `cs.holder_accreditation_validity_period` (if `applicant_accreditation.role` is HOLDER).

- if `validity_period` is null or 0 (never expire): `onboarding_exp` = NULL.
- else if `applicant_accreditation.onboarding_exp` is null, `onboarding_exp` =  timestamp of now() plus `validity_period`.
- else `onboarding_exp` =  `applicant_accreditation.onboarding_exp` plus `validity_period`.

Change value of provided `effective_until` if needed, and abort if needed:

- if provided  `effective_until` is NULL:
  - change value of provided `effective_until` to `onboarding_exp`.

- else if `applicant_accreditation.effective_until` is NULL:
  - verify that provided `effective_until` is greater than `now` else MUST abort
  - if `onboarding_exp` is not null, verify that provided `effective_until` is lower or equal to `onboarding_exp` else MUST abort

- else:
  - `effective_until` MUST be greater than `applicant_accreditation.effective_until` else MUST abort
  - if `onboarding_exp` is not null, verify that provided `effective_until` is lower or equal to `onboarding_exp` else MUST abort.

Fees and Trust Deposits — settle the escrow (mint-at-validation):

- if `(cs.pricing_asset_type, cs.pricing_asset)` is `(COIN, [[ref: native denom]])`:
  - calculate `validator_deposit_bound` = `applicant_accreditation.onboarding_fees` × `GlobalVariables.trust_deposit_rate`, rounded down, and `applicant_deposit_bound` = `applicant_accreditation.onboarding_deposit`;
  - transfer `applicant_accreditation.onboarding_fees` − `validator_deposit_bound` from the escrow [[ref: account]] to the [[ref: funding account]] of the validator corporation `Corporation[validator_accreditation.corporation_id]` ([[FUND-CHECK-2]](#fund-check-2-credit)).
- else (pricing in an arbitrary COIN or in FIAT):
  - calculate `validator_deposit_bound` = `applicant_accreditation.onboarding_deposit` / 2, rounded down, and `applicant_deposit_bound` = `applicant_accreditation.onboarding_deposit` − `validator_deposit_bound` (the applicant escrowed both, see fee checks);
  - transfer the full amount `applicant_accreditation.onboarding_fees` in the pricing [[ref: denom]] from the escrow [[ref: account]] to the [[ref: funding account]] of the validator corporation `Corporation[validator_accreditation.corporation_id]` ([[FUND-CHECK-2]](#fund-check-2-credit)) (for COIN pricing this already equals the fee minus its deposit-bound portion, see fee checks; 0 if FIAT).
- if `validator_deposit_bound` > 0, use [[MOD-TD-MSG-1]](#mod-td-msg-1-mint-trust-units) Mint Trust Units with (`vs_id` = `validator_accreditation.vs_id`, `schema_id` = `cs.id`, `role` = `validator_accreditation.role`, `source_account` = escrow account, `amount` = `validator_deposit_bound`).
- if `applicant_deposit_bound` > 0, use [[MOD-TD-MSG-1]](#mod-td-msg-1-mint-trust-units) Mint Trust Units with (`vs_id` = `applicant_accreditation.vs_id`, `schema_id` = `cs.id`, `role` = `applicant_accreditation.role`, `source_account` = escrow account, `amount` = `applicant_deposit_bound`).

Update `Accreditation` `applicant_accreditation`:

- set `applicant_accreditation.onboarding_state` to VALIDATED.
- set `applicant_accreditation.onboarding_last_state_change` to `now`.
- set `applicant_accreditation.onboarding_fees` to 0;
- set `applicant_accreditation.onboarding_deposit` to 0;
- set `applicant_accreditation.onboarding_funding_account` to null;
- set `applicant_accreditation.onboarding_summary_digest` to `onboarding_summary_digest` when provided; otherwise keep its current value.
- set `applicant_accreditation.onboarding_exp` to `onboarding_exp`.
- set `applicant_accreditation.effective_until` to `effective_until`, and file the entry in the expiry queue accordingly ([Accreditation](#accreditation)).
- if `applicant_accreditation.effective_from` IS NULL (first time method is called for this entry, and thus we are not in a renewal):
  - set `applicant_accreditation.validation_fees` to `validation_fees`;
  - set `applicant_accreditation.issuance_fees` to `issuance_fees`;
  - set `applicant_accreditation.verification_fees` to `verification_fees`;
  - set `applicant_accreditation.effective_from` to `now`.
  - set `applicant_accreditation.issuance_fee_discount` to `issuance_fee_discount`.
  - set `applicant_accreditation.verification_fee_discount` to `verification_fee_discount`.

The method MUST emit an event carrying `applicant_accreditation.id`, the `effective_from`, `effective_until` and `onboarding_exp` of the entry after the update, the amounts transferred from the escrow, and `now`: the window of an entry is computed here, and it is what trust resolution reads once the entry is gone.

> Note: no VS Account Authorization step is needed: the applicant's VS account is `VerifiableService[applicant_accreditation.vs_id].vs_account`, whose `msg_types` become usable in the context of this entry as soon as `effective_from` is set ([[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) step 1).

#### [MOD-AC-MSG-4] Void

#### [MOD-AC-MSG-5] Void

#### [MOD-AC-MSG-6] Withdraw Onboarding Request

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

At any time, [[ref: applicant]] of an onboarding process may request cancellation of the process, provided state is PENDING. Upon method execution, the pending validation is cancelled and the escrowed [[ref: trust fees]] and deposit-bound amount are refunded. If `effective_from` is set (a renewal), `onboarding_state` is set back to VALIDATED; else the entry, never validated, is deleted.

##### [MOD-AC-MSG-6-1] Withdraw Onboarding Request parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `id` (uint64) (*mandatory*): id of the `Accreditation` entry;

##### [MOD-AC-MSG-6-2] Withdraw Onboarding Request precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-6-2-1] Withdraw Onboarding Request basic checks

if a mandatory parameter is not present, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance) is not applied: an applicant withdraws its request, and recovers its escrow, whatever the state of its acceptance of the ecosystem's framework.
- `id` MUST be a valid uint64.
- Load `Accreditation` entry `applicant_accreditation` with this id. It MUST exist.
- `co.id` MUST equal `applicant_accreditation.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account).
- `applicant_accreditation.onboarding_state` MUST be PENDING.

###### [MOD-AC-MSG-6-2-2] Withdraw Onboarding Request fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]], else [[ref: transaction]] MUST abort.

##### [MOD-AC-MSG-6-3] Withdraw Onboarding Request execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- Load `Accreditation` entry `applicant_accreditation` with `id`. It MUST exist.
- define `now`: current timestamp.

- if `applicant_accreditation.onboarding_fees` > 0:
  - transfer `applicant_accreditation.onboarding_fees` in proper [[ref: denom]] back from escrow [[ref: account]] to `applicant_accreditation.onboarding_funding_account`, the account that funded the escrow ([[FUND-CHECK-2]](#fund-check-2-credit)).
  - set `applicant_accreditation.onboarding_fees` to 0;

- if `applicant_accreditation.onboarding_deposit` > 0:
  - transfer `applicant_accreditation.onboarding_deposit` in [[ref: native denom]] back from the escrow [[ref: account]] to `applicant_accreditation.onboarding_funding_account` ([[FUND-CHECK-2]](#fund-check-2-credit)). No trust deposit adjustment is needed: nothing was minted while PENDING (mint-at-validation).
  - set `applicant_accreditation.onboarding_deposit` to 0.

- set `applicant_accreditation.onboarding_funding_account` to null.
- if `applicant_accreditation.effective_from` is null (validation never completed): delete the entry, removing its id from deposit(`applicant_accreditation`).`accreditation_ids` ([Accreditation](#accreditation)), then delete that deposit if it is now empty ([ParticipationTrustDeposit](#participationtrustdeposit)).
- else: set `applicant_accreditation.onboarding_state` to VALIDATED and `applicant_accreditation.onboarding_last_state_change` to `now`; if `applicant_accreditation.effective_until` is not null and not later than `now`, the entry has expired meanwhile: delete it likewise.

The method MUST emit an event carrying `id` and the outcome.

#### [MOD-AC-MSG-7] Create Root Accreditation

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

This method is used by controller authorities of Ecosystems. When they create a Credential Schema, they need to create (a) `Accreditation` entry(ies) of role ECOSYSTEM so that other participants can run onboarding processes (if schema mode is ECOSYSTEM) or self create their `Accreditation` entries (schema mode set to OPEN).

##### [MOD-AC-MSG-7-1] Create Root Accreditation parameters

An [[ref: account]] that would like to create an `Accreditation` entry MUST call this method by specifying:

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `schema_id` (uint64) (*mandatory*)
- `vs_id` (uint64) (*mandatory*): id of the `VerifiableService` entry of the [[ref: VS]] this `Accreditation` entry refers to, registered beforehand by [[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service) and owned by `corporation`.
- `effective_from` (timestamp) (*optional*): timestamp from which (inclusive) this `Accreditation` entry is effective. If present, MUST NOT be lower than the current block timestamp. If absent, the VPR MUST set it to the current block timestamp during execution.
- `effective_until` (timestamp) (*optional*): timestamp until when (exclusive) this `Accreditation` entry is effective, null if it doesn't expire. If not null, MUST be greater than `effective_from_r` (see [MOD-AC-MSG-7-2-1](#mod-ac-msg-7-2-1-create-root-accreditation-basic-checks)).
- `validation_fees` (number) (*mandatory*): price to pay by applicant to validator for running an onboarding process that uses this entry as validator, for a given validation period, in the denom specified in the credential schema. Default to 0. Note that validation fees apply only to the roles whose mode requires an onboarding process (an issuance mode other than OPEN, a verification mode other than OPEN and CREDENTIAL); for the other roles they have no effect.
- `issuance_fees` (number) (*mandatory*): price to pay by the issuer of a credential of this schema to the `corporation` of this entry when a credential is issued, in the denom specified in the credential schema. Default to 0.
- `verification_fees` (number) (*mandatory*): price to pay by the verifier of a credential of this schema to the `corporation` of this entry when a credential is verified, in the denom specified in the credential schema. Default to 0.

##### [MOD-AC-MSG-7-2] Create Root Accreditation precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-7-2-1] Create Root Accreditation basic checks

if a mandatory parameter is not present, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance) MUST pass for `co` and the ecosystem of the `CredentialSchema` entry this message acts under (that of the `Accreditation` entry it loads, or of its `schema_id`).
- `schema_id` MUST be a valid uint64 and a [[ref: credential schema]] entry with this id MUST exist.
- `vs_id` (uint64) (*mandatory*): a `VerifiableService` entry `vs` with this id MUST exist and `vs.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account); else method MUST abort ([VID ownership](#vid-ownership)).
- define `effective_from_r`: `effective_from` if present, else the current block timestamp.
- if `effective_from` is present, it MUST NOT be lower than the current block timestamp.
- `effective_until`, if not null, MUST be greater than `effective_from_r`.
- `validation_fees` (number) (*mandatory*): MUST be zero or a positive integer.
- `issuance_fees` (number) (*mandatory*): MUST be zero or a positive integer.
- `verification_fees` (number) (*mandatory*): MUST be zero or a positive integer.

###### [MOD-AC-MSG-7-2-2] Create Root Accreditation controller checks

To execute this method, all of the following rules MUST hold, else [[ref: transaction]] MUST abort.

- The related `CredentialSchema` entry is loaded with `schema_id`, and will be named `cs` in this section.
- The related `Ecosystem` entry `ecosystem` is loaded from `cs.ecosystem_id`.
- `co.id` MUST equal `ecosystem.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account).
- else MUST abort.

###### [MOD-AC-MSG-7-2-3] Create Root Accreditation fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] available.

###### [MOD-AC-MSG-7-2-4] Create Root Accreditation overlap checks

Two root ECOSYSTEM `Accreditation` entries MUST NOT be effective at the same time for the same `schema_id`. If `corporation` wishes to create a new `Accreditation` entry but the existing one never expires (or expires too far from now), `corporation` MUST use first the [Set Accreditation Effective Until](#mod-ac-msg-8-set-accreditation-effective-until) to set or adjust the `effective_until` value.

Let `accreditations[]` be the entries of `cs.root_accreditation_ids` (all validated at creation; a barred one is suspended, not ended, and counts).

> Note: unlike overlap checks from other methods, here we do not need to check for `validator_accreditation_id`, as for ECOSYSTEM-role `Accreditation` entries it is NULL, nor for `vs_id` or `corporation_id`: a root entry represents the ecosystem itself for the schema, and only the corporation controlling the ecosystem creates one. The candidates are read from the schema, not from an index of entries.

for each `Accreditation` entry `p` from `accreditations[]`, [[ref: transaction]] MUST abort if:

- (`effective_until` is NULL or `p.effective_from` is lower than `effective_until`), AND
- (`p.effective_until` is NULL or `p.effective_until` is greater than `effective_from_r`).

Finally, [[ref: transaction]] MUST abort if `cs.root_accreditation_ids` already holds two entries whose `effective_until` is null or later than `now()` (an expired entry may await the end-of-block deletion): a schema holds its current root entry and at most one successor.

###### [MOD-AC-MSG-7-2-5] Create Root Accreditation barred checks

- `TrustDeposit[co.id]`, if it exists, MUST have `unrepaid_slash` = 0 and `excluded` false, else [[ref: transaction]] MUST abort: a [[ref: barred]] corporation repays its network debt first ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)) and waits for the exclusion to be lifted ([[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion)).
- `ParticipationTrustDeposit[(vs_id, schema_id, ECOSYSTEM)]`, if it exists, MUST have `unrepaid_slash` = 0 and `excluded` false, else abort: a [[ref: barred]] participation creates no entry.

##### [MOD-AC-MSG-7-3] Create Root Accreditation execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp.

A new entry `Accreditation` `perm` MUST be created:

- `perm.id`: auto-incremented uint64.
- `perm.schema_id`: `schema_id`.
- `perm.role`: ECOSYSTEM.
- `perm.vs_id`: `vs_id`.
- `perm.created`: `now`
- `perm.effective_from`: `effective_from_r` (`effective_from` if provided, else `now`)
- `perm.effective_until`: `effective_until`, filed in the expiry queue when not null ([Accreditation](#accreditation))
- `perm.validation_fees`: `validation_fees`
- `perm.issuance_fees`: `issuance_fees`
- `perm.verification_fees`: `verification_fees`
- `perm.onboarding_state`: VALIDATED
- `perm.onboarding_last_state_change`: `now`
- `perm.onboarding_fees`: 0
- `perm.onboarding_deposit`: 0
- `perm.issuance_fee_discount`: 0
- `perm.verification_fee_discount`: 0

Then append `perm.id` to `cs.root_accreditation_ids`, and register it in `ParticipationTrustDeposit[(vs_id, schema_id, ECOSYSTEM)].accreditation_ids`, creating the deposit with an empty ledger if it does not exist.

The method MUST emit an event carrying the new entry's `id`, `schema_id`, `role`, `validator_accreditation_id` (null for a root entry) and `vs_id`, so that indexers build the `Accreditation` tree of the schema without a query.

> Note: an entry created by this method never runs an [[ref: onboarding process]]: `onboarding_state` is `VALIDATED` from creation, never takes the `PENDING` value, and the `onboarding_fees` and `onboarding_deposit` escrow fields stay at 0. The fee discounts are 0: [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding) negotiates them for the entries that run an onboarding process only.

#### [MOD-AC-MSG-8] Set Accreditation Effective Until

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

This method can be called:

- by the corporation that owns the `Accreditation` entry (i.e., `Corporation[accreditation.corporation_id]`), if the `Accreditation` entry has role ECOSYSTEM.
- by the corporation that owns the `Accreditation` entry (i.e., `Corporation[accreditation.corporation_id]`), if it is a self-created `Accreditation` entry (schema configuration is open).
- by the corporation of a validator `Accreditation`, if the `Accreditation` entry is managed by an OP.

##### [MOD-AC-MSG-8-1] Set Accreditation Effective Until parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `id` (uint64) (*mandatory*): id of the `Accreditation` entry;
- `effective_until` (timestamp) (*mandatory*): timestamp until when (exclusive) this `Accreditation` will be effective.

##### [MOD-AC-MSG-8-2] Set Accreditation Effective Until precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-8-2-1] Set Accreditation Effective Until basic checks

if a mandatory parameter is not present, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance) MUST pass for `co` and the ecosystem of the `CredentialSchema` entry this message acts under (that of the `Accreditation` entry it loads, or of its `schema_id`).
- `id` MUST be a valid uint64.
- Load `Accreditation` entry `applicant_accreditation` from `id`. If no entry found, abort.
- `applicant_accreditation.effective_from` MUST be set (a validated entry; its window may be current or future, and the entries of a barred participation or corporation may still be adjusted by their validator or by the ecosystem controller; the owner of a self-created entry is itself subject to [[BAR-CHECK-1]](#bar-check-1-ecosystem-bar) and, while barred, can only revoke it).
- `effective_until` MUST be greater than `applicant_accreditation.effective_from`, else abort.
- `effective_until` MUST be later than `now()`, else abort: an end in the past would close the window before acts already made under it. An entry is ended at once by revoking it ([[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation)).
- `applicant_accreditation.effective_until`, if not null, MUST be later than `now()`, else abort: a window that has ended is not reopened by this method.

> Note: This method can be used to both Extend or Reduce the `effective_until`, or set an `effective_until` if it was null.

###### [MOD-AC-MSG-8-2-2] Set Accreditation Effective Until advanced checks

1. ECOSYSTEM `Accreditation` entries

- if `applicant_accreditation.validator_accreditation_id` is null and `applicant_accreditation.role` is ECOSYSTEM, `co.id` MUST equal `applicant_accreditation.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account).

2. Self-created `Accreditation` entries: `applicant_accreditation.validator_accreditation_id` is set and the schema's mode for `applicant_accreditation.role` allows self-creation (`issuer_onboarding_mode` OPEN for an ISSUER, `verifier_onboarding_mode` OPEN or CREDENTIAL for a VERIFIER)

- let `t` be the later of `now()` and `applicant_accreditation.effective_from`, and `validator_accreditation` the root entry of the schema whose window contains `t` or, when none does (a gap between two roots), the root entry that starts next: the entry of `cs.root_accreditation_ids` whose `effective_from` is not later than `t` and whose `effective_until` is null or later than `t`, else the one whose `effective_from` is later than `t` (where `cs` is `CredentialSchema[applicant_accreditation.schema_id]`; the entry's `validator_accreditation_id` may name a root since replaced). For an entry that is effective, this is the root in force; for an entry self-created under a future root ([[MOD-AC-MSG-14]](#mod-ac-msg-14-self-create-accreditation)), it is that future root, not the root currently active, whose end precedes the entry's start. It MUST exist. `co.id` MUST equal `applicant_accreditation.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account). If `validator_accreditation.effective_until` is not null, `effective_until` MUST be lower or equal to it, else abort (the bound of [[MOD-AC-MSG-14-2-1]](#mod-ac-msg-14-2-1-self-create-accreditation-basic-checks), under that root).

3. `Accreditation` entries that ran an onboarding process: every other entry with a `validator_accreditation_id`

- if `applicant_accreditation.onboarding_exp` is not null, `effective_until` MUST be lower or equal to it, else MUST abort.
- load `validator_accreditation` from `applicant_accreditation.validator_accreditation_id`. `validator_accreditation` MUST be a [[ref: active accreditation]]. `co.id` MUST equal `validator_accreditation.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account).

###### [MOD-AC-MSG-8-2-3] Set Accreditation Effective Until fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]], else [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-8-2-4] Set Accreditation Effective Until overlap checks

Adjusting `effective_until` MUST NOT make this entry's effectiveness period overlap the period of a sibling entry of the same applicant (`corporation_id`, `vs_id`) with the same `schema_id`, `role` and `validator_accreditation_id`; for a root ECOSYSTEM entry the rule is that of [[MOD-AC-MSG-7-2-4]](#mod-ac-msg-7-2-4-create-root-accreditation-overlap-checks): no two root entries of the schema MAY be effective at the same time, whatever their `vs_id`.

Let `accreditations[]` be the validated entries (`effective_from` set, whether or not their participation or corporation is [[ref: barred]]: a bar suspends an entry, it does not end it) listed in deposit(`applicant_accreditation`).`accreditation_ids`, or in `CredentialSchema[applicant_accreditation.schema_id].root_accreditation_ids` when `applicant_accreditation.role` is ECOSYSTEM, where:

- `p.id` is not equal to `applicant_accreditation.id`,
- `p.validator_accreditation_id` = `applicant_accreditation.validator_accreditation_id` (both NULL for root ECOSYSTEM entries).

for each `Accreditation` entry `p` from `accreditations[]`, [[ref: transaction]] MUST abort if:

- `p.effective_from` is lower than `effective_until` (the new value being set), AND
- `p.effective_until` is NULL or `p.effective_until` is greater than `applicant_accreditation.effective_from`.

> Note: excluding `applicant_accreditation` itself is required, as the entry being adjusted would otherwise always match. The candidates are the current entries of the same participation, read from its deposit, or the root entries of the schema.

##### [MOD-AC-MSG-8-3] Set Accreditation Effective Until execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp.

- Load `Accreditation` entry `applicant_accreditation` from `id`.
- set `applicant_accreditation.effective_until` to `effective_until`, and file the entry in the expiry queue accordingly ([Accreditation](#accreditation)).
- emit an event carrying `applicant_accreditation.id`, the `effective_until` written and `now`.

#### [MOD-AC-MSG-9] Revoke Accreditation

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

This method can only be called:

- by an ancestor (`corporation` of a validator in the `Accreditation` branch until the root `Accreditation` entry (GRANTOR, ECOSYSTEM, OPEN schema mode)).
- by the grantee `corporation` (OPEN, GRANTOR, ECOSYSTEM schema mode).
- by the `Ecosystem` `corporation` (owner of the credential schema).

##### [MOD-AC-MSG-9-1] Revoke Accreditation parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `id` (uint64) (*mandatory*): id of the `Accreditation` entry;

##### [MOD-AC-MSG-9-2] Revoke Accreditation precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-9-2-1] Revoke Accreditation basic checks

if a mandatory parameter is not present, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance) MUST pass for `co` and the ecosystem of the `CredentialSchema` entry this message acts under (that of the `Accreditation` entry it loads), unless `co` owns the entry (Option #3 of the advanced checks): a corporation revokes its own entry, and so leaves the ecosystem, whatever the state of its acceptance.
- `id` MUST be a valid uint64.
- Load `Accreditation` entry `applicant_accreditation` from `id`. If no entry found, abort.
- `applicant_accreditation.effective_from` MUST be set, else abort: an entry under its initial onboarding process, never validated, is cancelled by its applicant ([[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request)), which refunds its escrow and deletes it; a validated entry can be revoked whatever its window (current or future), whether or not its participation is slashed, and whether or not a renewal is pending for it (the escrow of the renewal is then refunded, see execution).

###### [MOD-AC-MSG-9-2-2] Revoke Accreditation advanced checks

Either Option #1, #2 or #3 MUST return true, else abort.

*Option #1*: executed by a validator ancestor

if `applicant_accreditation.validator_accreditation_id` is defined:

- set `validator_accreditation` = `applicant_accreditation`
- while `validator_accreditation.validator_accreditation_id` is defined, 
  - load `validator_accreditation` from `validator_accreditation.validator_accreditation_id`; if it no longer exists, return false.
  - if `validator_accreditation` is a [[ref: active accreditation]] and `validator_accreditation.corporation_id` equals `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), => return true.
- end
- return false.

*Option #2*: executed by `Ecosystem` controller

- load `CredentialSchema` `cs` from `applicant_accreditation.schema_id`
- load `Ecosystem` `ecosystem` from `cs.ecosystem_id`
- if `co.id` equals `ecosystem.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), return true.
- else return false.

*Option #3*: executed by the corporation that owns `applicant_accreditation` (i.e., `co.id` equals `applicant_accreditation.corporation_id`): return true.

Example:

In the following `Accreditation` tree, the "Verifier E" `Accreditation` entry can be revoked:

- by "Verifier E", while its `Accreditation` entry exists;
- by "Verifier Grantor D", if the corresponding `Accreditation` entry is a [[ref: active accreditation]];
- by "Ecosystem A", if the corresponding root `Accreditation` entry is a [[ref: active accreditation]];
- by the `Ecosystem` object controller, obtained by resolving entry => credential schema => ecosystem.

```plantuml

@startuml
scale max 800 width
 
package "Example Credential Schema Accreditation Tree" as cs {

    object "Ecosystem A" as tr #3fbdb6 {
        role: ECOSYSTEM (Root)
        did:example:ecosystemA
    }
    object "Issuer Grantor B" as ig {
        role: ISSUER_GRANTOR
        did:example:igB
    }
    object "Issuer C" as issuer #7677ed  {
        role: ISSUER
        did:example:iC
    }
    object "Verifier Grantor D" as vg {
        role: VERIFIER_GRANTOR
        did:example:vgD
    }
    object "Verifier E" as verifier #00b0f0 {
        role: VERIFIER
        did:example:vE
    }

    object "Holder Z " as holder #FFB073 {
        role: HOLDER
    }
}



tr --> ig : creates schema accreditation
ig --> issuer : creates schema accreditation

tr --> vg : creates schema accreditation
vg --> verifier : creates schema accreditation

issuer --> holder: creates schema accreditation

@enduml

```

###### [MOD-AC-MSG-9-2-3] Revoke Accreditation fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]], else [[ref: transaction]] MUST abort.

##### [MOD-AC-MSG-9-3] Revoke Accreditation execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp.

- Load `Accreditation` entry `applicant_accreditation` from `id`.
- if `applicant_accreditation.onboarding_state` is PENDING (a renewal in progress): transfer `applicant_accreditation.onboarding_fees` (in its denom) and `applicant_accreditation.onboarding_deposit` (in [[ref: native denom]]) back from the escrow [[ref: account]] to `applicant_accreditation.onboarding_funding_account`, as [[MOD-AC-MSG-6-3]](#mod-ac-msg-6-3-withdraw-onboarding-request-execution) does: nothing was minted for them.
- delete `applicant_accreditation`, removing its id from deposit(`applicant_accreditation`).`accreditation_ids` and, for a root entry, from `CredentialSchema[applicant_accreditation.schema_id].root_accreditation_ids` ([Accreditation](#accreditation)); then delete that deposit if it is now empty ([ParticipationTrustDeposit](#participationtrustdeposit)).

The method MUST emit an event carrying `id`, `schema_id`, `role`, `vs_id` and `now`: the revocation is recorded by the transaction, the VPR keeps no revoked entry.

#### [MOD-AC-MSG-10] Record Credential Issuance

Only the `vs_account` of the issuer's [VerifiableService](#verifiableservice) entry (the entry referenced by the issuer's `ISSUER` `Accreditation` entry, or given directly by an issuer acting without an entry) CAN execute this method on behalf of a `corporation` (a VS Account Authorization; [[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization) excludes this message from DelegateAuthorizations). It records the issuance of one credential: it routes the issuance fees, anchors the credential digest and emits a [CredentialIssuance](#credentialissuance) event. The digest of a credential of a schema whose `credential_anchoring` is DIGEST or REVOCABLE_DIGEST is anchored through this transaction only: such an issuer MUST hold a VS Account Authorization for its VS account.

A Credential Issuance implies a `CredentialIssuance` transaction when the fees computed for it are greater than 0, or when the schema's `credential_anchoring` is DIGEST or REVOCABLE_DIGEST, since the digest is anchored through it; an issuance with zero fees under a NO_DIGEST schema needs no [[ref: exchange record]] and leaves no transaction (see [CredentialSchema](#credentialschema)).

The exchange between the issuer and the holder that leads to this transaction is defined by the [[ref: VT spec]], not by this specification: [[VT-PROTO-ISS]](https://verana-labs.github.io/verifiable-trust-spec/#vt-proto-iss-credential-issuance) defines its messages and their order, and [[CIT]](https://verana-labs.github.io/verifiable-trust-spec/#cit-credential-issued-to) the checks the holder makes on the transaction before it stores the credential. This method takes two of its parameters from that exchange:

- `exchange_id` is chosen by the holder, which sends it to the issuer when it accepts the offer.
- `vua_issuer_accreditation_id` is set by the issuer itself when the holder is a **Verifiable User Agent**: from the User Agent credential it verified at connection or, for the issuance of a User Agent credential itself, to its own `ISSUER` entry under the User Agent schema. The holder sends nothing for it, and the parameter is absent when the holder is a **Verifiable Service**.

The VPR stores no exchange: the transaction is the receipt ([CredentialIssuance](#credentialissuance)).

##### [MOD-AC-MSG-10-1] Record Credential Issuance parameters

An [[ref: account]] that would like to record a `CredentialIssuance` MUST send a Msg by specifying:

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks).
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg. It MUST be the [[ref: VS account]] of the issuer's `VerifiableService` entry (its `vs_account`): this method is reserved to VS accounts, and neither a delegate nor the `corporation` account can execute it.
- `exchange_id` (uuid) (*mandatory*): the exchange identifier agreed with the holder, in canonical textual form; a correlation key carried by the event ([CredentialIssuance](#credentialissuance)), not stored.
- `schema_id` (uint64) (*mandatory*): the id of the `CredentialSchema` entry of the credential.
- `issuer_accreditation_id` (uint64) (*conditional*): the id of the issuer's own `ISSUER` `Accreditation` entry for the schema. Exactly one of `issuer_accreditation_id` and `issuer_vs_id` MUST be provided.
- `issuer_vs_id` (uint64) (*conditional*): the issuer's own `VerifiableService` entry, when it holds no active `ISSUER` entry for the schema (the schema's `issuer_onboarding_mode` is OPEN); the issuer branch of the fees is then the schema's root ([[MOD-AC-QRY-4]](#mod-ac-qry-4-find-beneficiaries)). It is accepted under OPEN only: under an onboarding mode an issuer is authorized to issue only while it holds an entry, so an issuer whose entry has ended records no issuance until it is onboarded again. [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation) does accept the service entry of such an issuer: a presentation concerns a credential issued earlier, while the issuer was authorized, and the issuer takes no part in it.
- `vua_issuer_accreditation_id` (uint64) (*optional*): in an exchange with a Verifiable User Agent, the `ISSUER` entry, under the User Agent schema, of the issuer of the User Agent credential the VUA presented at connection, as identified by the issuer's own trust resolution of that credential, or the issuer's own `ISSUER` entry when the exchange issues the User Agent credential itself ([[ref: VT spec]]): the vendor that receives the Verifiable User Agent reward. Absent when the holder is a Verifiable Service.
- `credential_digest` (bytes, base64 in the API) (*conditional*): the credential digest defined by the Verifiable Trust specification for the container (the `digestJCS` of a W3C credential, the digest of the issuer-signed JWT of an SD-JWT credential, the digest of the `issuerAuth` of an mdoc credential), mandatory unless the schema's `credential_anchoring` is NO_DIGEST, absent then (its anchoring fixes the effective issuance time, see [Digest](#digest)).
- `credential_valid_until` (timestamp) (*conditional*): under a schema whose `credential_anchoring` is REVOCABLE_DIGEST, the expiry of the credential (`validUntil`, `exp` or `validityInfo.validUntil`, see the [[ref: VT spec]]), mandatory; absent otherwise. The `Digest` entry is kept until then ([Digests Module](#digests-module)).
- `max_trust_fees` (number) (*optional*): the most the corporation accepts as the total of the [[ref: trust fees]] of this exchange, the fees of its beneficiaries after discount, in the pricing asset of the schema (`cs.pricing_asset_type`, `cs.pricing_asset`), the unit in which every entry states its fees. When it is given and the total computed at execution is higher, the transaction aborts ([[MOD-AC-MSG-17-3]](#mod-ac-msg-17-3-settle-exchange-fees-fee-checks)): the fees are those of the entries active when the transaction executes, which an ecosystem can change after a service computed them (a root entry replaced, a successor entry of a validator that becomes effective). The comparison is made before any conversion, so a move of the exchange rate never aborts the transaction; the deposit-bound amounts and the Verifiable User Agent reward, which the network sets as rates of the fees, come on top of it. It does not concern the [[ref: network fee]] of the transaction.

##### [MOD-AC-MSG-10-2] Record Credential Issuance precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the VS Account Authorization of the signer ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)).
- `signer` (account): (Signer) signature must be verified.
- `exchange_id` MUST be a valid UUID.
- `max_trust_fees`, if provided, MUST be an integer greater than or equal to 0, else abort.
- `schema_id` MUST refer to an existing `CredentialSchema` entry `cs`, else abort.
- exactly one of `issuer_accreditation_id` and `issuer_vs_id` MUST be provided, else abort.

Issuer (the payer):

- if `issuer_accreditation_id` is provided: load `issuer_accreditation` from it (abort if not found); `issuer_accreditation.role` MUST be ISSUER and `issuer_accreditation.schema_id` MUST equal `schema_id`, and `issuer_accreditation` MUST be an [[ref: active accreditation]], else abort. Let `vs` = `VerifiableService[issuer_accreditation.vs_id]`.
- else (`issuer_vs_id` is provided): `vs` = `VerifiableService[issuer_vs_id]` MUST exist, else abort. `cs.issuer_onboarding_mode` MUST be OPEN, else abort. Let `d` be `ParticipationTrustDeposit[(vs.id, schema_id, ISSUER)]` if it exists: `d.accreditation_ids` MUST list no [[ref: active accreditation]] (the caller MUST reference it instead), and `d` MUST NOT be [[ref: barred]] (`d.unrepaid_slash` = 0 and `d.excluded` false), else abort: the exclusion is the ecosystem's sanction on a participation it did not onboard. `TrustDeposit[co.id]`, if it exists, MUST NOT be barred either (`unrepaid_slash` = 0 and `excluded` false), else abort. `issuer_accreditation` is null.
- `vs.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), and `vs.vs_account` MUST equal `signer`, else abort: the signer is the VS account of that entry.

[[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) MUST pass for this (`corporation`, `signer`, `issuer_accreditation`, `vs`) tuple (`issuer_accreditation` MAY be null).
[[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks) MUST pass for the same tuple.
[[GF-CHECK-1]](#gf-check-1-network-governance-framework-acceptance) MUST pass for `co`, and [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance) for `co` and `cs.ecosystem_id`: an issuer that has not accepted the [[ref: EGF]] in force records no issuance, so it anchors nothing.

Credential digest:

- if `cs.credential_anchoring` is DIGEST or REVOCABLE_DIGEST and `credential_digest` is absent, abort (the credential digest is anchored through this transaction); if it is NO_DIGEST and `credential_digest` is present, abort (no credential digest is anchored for this schema).
- if `cs.credential_anchoring` is REVOCABLE_DIGEST, `credential_valid_until` MUST be present and later than `now()`, else abort; otherwise `credential_valid_until` MUST be absent.
- if `cs.credential_anchoring` is REVOCABLE_DIGEST and a `Digest` entry `dg` with the value of `credential_digest` already exists: `dg.vs_id` MUST equal `vs.id` and `dg.schema_id` MUST equal `schema_id`, else abort (another corporation, or another entry of the issuer, anchored this digest first, or the issuer notarized it directly with [[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest): the entry would not be the credential's anchor and, for another corporation, would give it control of the revocation; the issuer re-issues the credential with changed content, as the Verifiable Trust specification requires). An identical anchoring is a re-send: [[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest) is then a no-op and the entry keeps its `created`.
- if `credential_digest` is present, its decoded length MUST be the output size of `cs.digest_algorithm` (48 bytes for `sha384`, 64 for `sha512`), else abort.

VUA issuer: the basic checks of [[MOD-AC-MSG-17-2]](#mod-ac-msg-17-2-settle-exchange-fees-basic-checks) MUST pass for `vua_issuer_accreditation_id`.

##### [MOD-AC-MSG-10-3] Record Credential Issuance fee checks

- Fee payer MUST have sufficient available balance for the required [[ref: estimated transaction fees]].
- The fee checks of [[MOD-AC-MSG-17-3]](#mod-ac-msg-17-3-settle-exchange-fees-fee-checks) MUST pass with the parameters of [[MOD-AC-MSG-17-1]](#mod-ac-msg-17-1-settle-exchange-fees-parameters): `corporation`, `cs`, `verification` = false, the issuer reference (`issuer_accreditation`, or the service entry `issuer_vs_id`), no verifier reference (`verifier_accreditation` is null), `payer_participation` = (`vs.id`, `schema_id`, ISSUER) and `vua_issuer_accreditation_id` as given.

##### [MOD-AC-MSG-10-4] Record Credential Issuance execution

If all precondition checks passed, method is executed.

- define `now`: current timestamp.
- run the execution of [[MOD-AC-MSG-17-4]](#mod-ac-msg-17-4-settle-exchange-fees-execution) with the parameters of the fee checks.
- emit a `CredentialIssuance` event ([CredentialIssuance](#credentialissuance)) carrying `exchange_id`, `schema_id`, `issuer_accreditation_id` or `issuer_vs_id` as given, `vua_issuer_accreditation_id`, `credential_digest` when present, `credential_valid_until` when given, and `now`. Nothing is written for the exchange.
- if `cs.credential_anchoring` is REVOCABLE_DIGEST, persist `credential_digest` by calling [[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest) on behalf of the `corporation`, passing `vs_id` = `vs.id`, `schema_id` = `schema_id` and `expires` = `credential_valid_until`: when the `Digest` entry is created by this transaction, its `created` timestamp is the effective issuance time (a pre-existing entry, necessarily anchored under the same entry and schema after the precondition checks, keeps its `created`, [[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest) being a no-op). Under DIGEST the credential digest is carried by the event only: the block time of the transaction is the effective issuance time, no `Digest` entry is created, and the VPR does not detect a second issuance of the same digest.

#### [MOD-AC-MSG-11] Update Accreditation Module Parameters

Update the Accreditation parameter of [[GLO]](#glo-global-variables): `accreditation_max_entries_per_participation`.

Can only be executed through a [[ref: governance proposal]].

##### [MOD-AC-MSG-11-1] Update Accreditation Module Parameters parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `params` (KeySet<String, String>): the parameters to update and their values.

##### [MOD-AC-MSG-11-2] Update Accreditation Module Parameters precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-11-2-1] Update Accreditation Module Parameters basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `params`: size of `params` MUST be greater than 0. For each `param` <`key`, `value`>, `key` MUST be one of the Accreditation parameters of [[GLO]](#glo-global-variables), else abort: a module changes its own groups only, and no message changes the immutable parameters nor the Network governance group ([GlobalVariables](#globalvariables)).
- `accreditation_max_entries_per_participation`, if updated, MUST be an integer from 2 to 64, else abort. A lower value applies to the entries created afterwards: no existing entry is removed, and a participation that holds more entries than the new value creates none until it is back under it.

###### [MOD-AC-MSG-11-2-2] Update Accreditation Module Parameters fee checks

provided transaction fees MUST be sufficient for execution

##### [MOD-AC-MSG-11-3] Update Accreditation Module Parameters execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

for each parameter `param` <`key`, `value`> in `params`:

- update parameter set value = `value` where key = `key`.

#### [MOD-AC-MSG-12] Slash Participation Trust Deposit

This method can only be called by either:

- a `corporation` ancestor validator of an entry of this participation;
- the `corporation` controller of the `Ecosystem` object, owner of the corresponding credential schema.

Either acts through an authorized [[ref: delegate]], or alone through a group proposal.

A slash is the ecosystem's sanction on a participation: it removes trust units, which the corporation owes back ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)), revokes validated entries of the participation (a renewal pending on one of them included), all of them when the ecosystem controller slashes and those of its own branch when a validator ancestor does, and, when the ecosystem so decides (`exclude`), excludes it until the ecosystem lifts it ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)). The participation is [[ref: barred]] while its debt is unrepaid or its exclusion stands, and while it is, its corporation cannot act in the ecosystem under any other participation either ([[BAR-CHECK-1]](#bar-check-1-ecosystem-bar)). The entries that the slash of a validator ancestor leaves, those validated under other validators, are suspended like every entry of a barred participation and resume when the debt is repaid: by a slash, a validator ends only the entries it could revoke ([[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation)). An ecosystem cannot slash while the corporation carries a network debt ([[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit)): the trust deposit then holds less than its parts say, and the network debt is repaid first.

##### [MOD-AC-MSG-12-1] Slash Participation Trust Deposit parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `vs_id` (uint64), `schema_id` (uint64), `role` (AccreditationRole) (*mandatory*): the participation to slash, that is the [ParticipationTrustDeposit](#participationtrustdeposit) `d` = `ParticipationTrustDeposit[(vs_id, schema_id, role)]`.
- `percent` (decimal) (*mandatory*): the fraction of the [[ref: trust units]] currently held by this participation (`d.tu`) to slash, greater than 0 and at most 1. The ecosystem governance framework defines the fractions of its sanction schedule; a corporation holding several participations in the ecosystem is slashed participation by participation, one message each, which lets the ecosystem target the ones that breached.
- `exclude` (boolean) (*mandatory*): the ecosystem's decision to exclude the participation in addition to the debt: true withdraws trust from everything the participation issued or validated before the slash ([[ref: VT spec]]) and bars it until the ecosystem lifts it ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)); false bars it until the debt is repaid only. A later slash with false does not clear an earlier exclusion. Only the ecosystem controller (Option #2 of the authority checks) MAY set it to true: exclusion is the ecosystem's decision ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)), and a validator ancestor, one grantor among several, slashes with `exclude` false.

##### [MOD-AC-MSG-12-2] Slash Participation Trust Deposit precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-12-2-1] Slash Participation Trust Deposit basic checks

if a mandatory parameter is not present, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- `vs_id` MUST name an existing `VerifiableService` entry, `schema_id` an existing `CredentialSchema` entry `cs`, and `d` MUST exist, else abort.
- `percent` MUST be greater than 0 and lower or equal to 1, and `d.tu` MUST be greater than 0, else MUST abort (an ecosystem can only slash trust units accumulated in the context of its own schema — never the rest of the corporation's deposit).
- `TrustDeposit[VerifiableService[vs_id].corporation_id]` MUST have `unrepaid_slash` = 0, else abort: the corporation repays its network debt first ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)).

:::note
A participation keeps its deposit after its entries expired or were revoked: it can still be slashed, by the ecosystem controller (Option #2), since no validator chain exists any more. An owner that revokes its own entries ([[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation), Option #3) brings this about itself: it ends the authority of its former validators over the participation, for a slash as for the revocation of the digests of the credentials it issued ([[MOD-DI-MSG-2]](#mod-di-msg-2-revoke-digest)). The ecosystem controller is then the recourse: it can slash the deposit, exclude the participation ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)) and revoke those digests.
:::

###### [MOD-AC-MSG-12-2-2] Slash Participation Trust Deposit authority checks

Either Option #1, or #2 MUST return true, else abort. If `exclude` is true, Option #2 MUST return true, else abort.

*Option #1*: executed by a validator ancestor. [[BAR-CHECK-1]](#bar-check-1-ecosystem-bar) MUST pass for `co` and the ecosystem of the schema, else this option returns false: a corporation that is itself barred in the ecosystem does not sanction others.

for each entry `applicant_accreditation` listed in `d.accreditation_ids` whose `effective_from` is set and whose `validator_accreditation_id` is defined (a pending entry gives the validator it chose no authority over the participation):

- set `validator_accreditation` = `applicant_accreditation`
- while `validator_accreditation.validator_accreditation_id` is defined, 
  - load `validator_accreditation` from `validator_accreditation.validator_accreditation_id`; if it no longer exists, stop this walk.
  - if `validator_accreditation` is a [[ref: active accreditation]] and `validator_accreditation.corporation_id` equals `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), => return true.
- end

return false.

*Option #2*: executed by `Ecosystem` controller

- `cs` is the `CredentialSchema` entry of the basic checks.
- load `Ecosystem` `ecosystem` from `cs.ecosystem_id`
- if `co.id` equals `ecosystem.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), return true.
- else return false.

###### [MOD-AC-MSG-12-2-3] Slash Participation Trust Deposit fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]], else [[ref: transaction]] MUST abort.

##### [MOD-AC-MSG-12-3] Slash Participation Trust Deposit execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp.

- calculate `tu_amount` = `d.tu` × `percent`, rounded down to the ledger precision ([Trust Unit Index](#trust-unit-index)): the amount of trust units removed; if it is 0, abort. With `percent` = 1, `tu_amount` equals `d.tu` exactly.
- calculate `slashed_fiat` = `d.fiat_cost` × `tu_amount` / `d.tu`, rounded down to the ledger precision — the debt in [[ref: main fiat currency]], equal to the pro-rata **mint-time cost basis** of the slashed trust units (what was originally paid for them, not their decayed value: trust scores decay, **liabilities do not**).

use [[MOD-TD-MSG-7]](#mod-td-msg-7-record-ecosystem-slash) Record Ecosystem Slash with (`vs_id`, `schema_id`, `role`, `tu_amount`, `fiat_amount` = `slashed_fiat`, `exclude`), which records the debt on `d`, increments `d.slash_count` and sets `d.excluded` when `exclude` is true. The method MUST emit an event carrying the deposit key (`vs_id`, `schema_id`, `role`), the `corporation_id` of the deposit, `tu_amount`, `slashed_fiat`, `exclude` and `now`.

- delete validated entries of the participation, each exactly as [[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation) does (the escrow of a pending renewal refunded to `p.onboarding_funding_account`, the id removed from `d.accreditation_ids`, one event each):
  - if Option #2 of the authority checks returned true (the ecosystem controller slashes): every entry `p` listed in `d.accreditation_ids` whose `effective_from` is set;
  - else (a validator ancestor slashes): among those entries, only the entries of its branch, that is every entry `p` from which the walk of Option #1 reaches an [[ref: active accreditation]] of `co`. The entries validated under other validators stay: they are suspended while the participation is barred and resume when its debt is repaid.
- An entry under its initial onboarding process (`effective_from` null) stays until its applicant cancels it ([[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request)); it cannot be validated while the participation is barred.


#### [MOD-AC-MSG-13] Set Participation Exclusion

Any authorized [[ref: delegate]] CAN execute this method on behalf of the `corporation` controlling the `Ecosystem` of the schema, and that `corporation` CAN execute it alone through a group proposal.

This method sets or lifts the exclusion of a [[ref: participation]] (`ParticipationTrustDeposit.excluded`). With `excluded` true, the ecosystem withdraws trust from the participation without slashing it: the participation is [[ref: barred]], its corporation can no longer act in the ecosystem under any other participation ([[BAR-CHECK-1]](#bar-check-1-ecosystem-bar)), its entries stay in state but are not active, and everything it issued or validated resolves as untrusted while the exclusion stands ([[ref: VT spec]]); a slash ([[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)) sets the same flag while also taking trust units and deleting the validated entries. With `excluded` false, it lifts an exclusion set by a slash or by this method: the participation may again create entries and run entry-less exchanges under the schema, and the entries it still holds resume within their windows. A slash itself is not undone: the trust units stay slashed until repaid ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)), the participation stays barred while that debt is open, `slash_count` keeps its value, and the entries a slash deleted are not restored; the party onboards or self-creates anew.

##### [MOD-AC-MSG-13-1] Set Participation Exclusion parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `vs_id` (uint64), `schema_id` (uint64), `role` (AccreditationRole) (*mandatory*): the participation, that is the [ParticipationTrustDeposit](#participationtrustdeposit) `d` = `ParticipationTrustDeposit[(vs_id, schema_id, role)]`.
- `excluded` (boolean) (*mandatory*): the new value of the flag.

##### [MOD-AC-MSG-13-2] Set Participation Exclusion precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-13-2-1] Set Participation Exclusion basic checks

if a mandatory parameter is not present, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- `vs_id` MUST name an existing `VerifiableService` entry and `schema_id` an existing `CredentialSchema` entry `cs`, else abort. If `d` exists, `d.excluded` MUST differ from `excluded`, else abort (nothing to change); if `d` does not exist, `excluded` MUST be true, else abort.

###### [MOD-AC-MSG-13-2-2] Set Participation Exclusion controller checks

- load `Ecosystem` `ecosystem` from `cs.ecosystem_id`; `co.id` MUST equal `ecosystem.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), else abort.

###### [MOD-AC-MSG-13-2-3] Set Participation Exclusion fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]], else [[ref: transaction]] MUST abort.

##### [MOD-AC-MSG-13-3] Set Participation Exclusion execution

If all precondition checks passed, [[ref: transaction]] is executed.

- if `d` does not exist, create it with an empty ledger (`tu`, `fiat_cost`, `unrepaid_slash`, `unrepaid_fiat` and `slash_count` at 0, `excluded` false, no entries).
- set `d.excluded` to `excluded`.
- apply [[BAR-CHECK-2]](#bar-check-2-maintenance) to `d`.
- if `excluded` is false and `d` is now empty (`accreditation_ids` empty, `tu` = 0, `unrepaid_slash` = 0 and `slash_count` = 0), delete `d`.

The method MUST emit an event carrying `vs_id`, `schema_id`, `role`, `excluded` and the current timestamp.

#### [MOD-AC-MSG-14] Self Create Accreditation

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

This simple `Accreditation`-creation method can be used to self-create an ISSUER (resp. VERIFIER) `Accreditation` entry if issuance mode (resp. verification mode) is set to `OPEN` (resp. `OPEN` or `CREDENTIAL`) for a given schema. Such an entry is **optional**: under these modes a service issues or verifies under its [VerifiableService](#verifiableservice) entry alone ([[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance), [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation)), and the [ParticipationTrustDeposit](#participationtrustdeposit) of its participation, created by its first mint, holds what the [[ref: ecosystem governance authority]] can slash. An issuer self-creates an entry to declare the `verification_fees` and `validation_fees` it charges; either party may self-create one to bound its participation with a window.

:::note
Even if a schema is OPEN, candidate MUST make sure they comply with the EGF else their `Accreditation` entry may be revoked by the [[ref: ecosystem governance authority]] and their deposit slashed; a slashed participation cannot act under the schema while it is [[ref: barred]].
:::

##### [MOD-AC-MSG-14-1] Self Create Accreditation parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `role` (AccreditationRole) (*mandatory*): ISSUER or VERIFIER.
- `validator_accreditation_id` (uint64) (*mandatory*): MUST be an ECOSYSTEM [[ref: active accreditation]] or [[ref: future accreditation]].
- `vs_id` (uint64) (*mandatory*): id of the `VerifiableService` entry of the [[ref: VS]] this `Accreditation` entry refers to, registered beforehand by [[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service) and owned by `corporation`.
- `effective_from` (timestamp) (*optional*): timestamp from which (inclusive) this `Accreditation` entry is effective. If present, MUST NOT be lower than the current block timestamp. If absent, the VPR MUST set it to the current block timestamp during execution.
- `effective_until` (timestamp) (*optional*): timestamp until when (exclusive) this `Accreditation` entry is effective, null if it doesn't expire. If not null, MUST be greater than `effective_from_r` (see [MOD-AC-MSG-14-2-1](#mod-ac-msg-14-2-1-self-create-accreditation-basic-checks)).
- `verification_fees` (number) (*optional*): price to pay by the verifier of a credential of this schema to the `corporation` of this ISSUER entry when a credential is verified, in the denom specified in the credential schema. Default to 0.
- `validation_fees` (number) (*optional*): price to pay by the holder of a credential of this schema to the issuer when executing an onboarding process to obtain a credential, in the denom specified in the credential schema. Default to 0.

##### [MOD-AC-MSG-14-2] Self Create Accreditation precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-14-2-1] Self Create Accreditation basic checks

if a mandatory parameter is not present, [[ref: transaction]] MUST abort.

Load `Accreditation` `validator_accreditation` from `validator_accreditation_id`.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance) MUST pass for `co` and the ecosystem of the `CredentialSchema` entry this message acts under (that of the `Accreditation` entry it loads, or of its `schema_id`).
- `role` (AccreditationRole) (*mandatory*): MUST be ISSUER or VERIFIER, else abort.
- `validator_accreditation_id` (uint64) (*mandatory*): `validator_accreditation` MUST be an ECOSYSTEM [[ref: active accreditation]] or [[ref: future accreditation]].
- `vs_id` (uint64) (*mandatory*): a `VerifiableService` entry `vs` with this id MUST exist and `vs.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account); else method MUST abort ([VID ownership](#vid-ownership)).
- define `effective_from_r`: `effective_from` if present, else the current block timestamp.
- if `effective_from` is present, it MUST NOT be lower than the current block timestamp.
- `effective_from_r` MUST be greater or equal to `validator_accreditation.effective_from` AND, if `validator_accreditation.effective_until` is not null, MUST be lower than `validator_accreditation.effective_until`. Note that when `effective_from` is absent and `validator_accreditation` is a [[ref: future accreditation]], this check aborts: the caller MUST pass an explicit `effective_from` greater or equal to `validator_accreditation.effective_from`.
- `effective_until`:
  - if null, `validator_accreditation.effective_until` MUST be NULL
  - else if not null, must be greater than `effective_from_r` AND if `validator_accreditation.effective_until` is not null, MUST be lower or equal to `validator_accreditation.effective_until`
- `verification_fees` (number) (*optional*): If specified, MUST be zero or a positive integer, and MUST be 0 when `role` is VERIFIER.
- `validation_fees` (number) (*optional*): If specified, MUST be zero or a positive integer, and MUST be 0 when `role` is VERIFIER.

###### [MOD-AC-MSG-14-2-2] Self Create Accreditation mode checks

To execute this method, all of the following rules MUST hold, else [[ref: transaction]] MUST abort.

- The related `CredentialSchema` entry is loaded with `validator_accreditation.schema_id`, and will be named `cs` in this section.
- if `role` is equal to ISSUER: if `cs.issuer_onboarding_mode` is not equal to OPEN, MUST abort.
- if `role` is equal to VERIFIER: if `cs.verifier_onboarding_mode` is neither OPEN nor CREDENTIAL, MUST abort.
- the participation MUST NOT be barred: `ParticipationTrustDeposit[(vs_id, cs.id, role)]`, if it exists, MUST have `unrepaid_slash` = 0 and `excluded` false; else abort. The exclusion is the ecosystem's sanction on a participation and stands after repayment, until the ecosystem lifts it ([[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion)); an expired or revoked entry alone does not prevent a new one. The other participations of the corporation in the ecosystem are checked by [[BAR-CHECK-1]](#bar-check-1-ecosystem-bar).

###### [MOD-AC-MSG-14-2-3] Self Create Accreditation fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] available.

###### [MOD-AC-MSG-14-2-4] Self Create Accreditation overlap checks

Two `Accreditation` entries of the same applicant (`corporation_id`, `vs_id`) MUST NOT be effective at the same time under the same `validator_accreditation_id` for the same `role`. If `corporation` wishes to create a new `Accreditation` entry but the existing one never expires (or expires too far from now), `corporation` MUST use first the [Set Accreditation Effective Until](#mod-ac-msg-8-set-accreditation-effective-until) to set or adjust the `effective_until` value.

Let `accreditations[]` be the validated entries (`effective_from` set, barred or not) listed in `ParticipationTrustDeposit[(vs_id, cs.id, role)].accreditation_ids`, if that deposit exists, where:

- `p.validator_accreditation_id` = `validator_accreditation_id`.

for each `Accreditation` entry `p` from `accreditations[]`, [[ref: transaction]] MUST abort if:

- (`effective_until` is NULL or `p.effective_from` is lower than `effective_until`), AND
- (`p.effective_until` is NULL or `p.effective_until` is greater than `effective_from_r`).

Finally, the list is bounded: [[ref: transaction]] MUST abort if two entries listed in that deposit already name `validator_accreditation_id` as their validator (under one root entry, a participation holds its current entry and at most one successor), or if the deposit already lists `GlobalVariables.accreditation_max_entries_per_participation` entries. Both counts take only the entries that are PENDING or whose `effective_until` is null or later than `now()`: an expired entry may await the end-of-block deletion, and counting it would make the result depend on the block.

> Note: the candidates are the current entries of the participation, read from its deposit.

###### [MOD-AC-MSG-14-2-5] Self Create Accreditation barred checks

Same as [MOD-AC-MSG-1-2-5](#mod-ac-msg-1-2-5-start-onboarding-barred-checks):

- `TrustDeposit[co.id]`, if it exists, MUST have `unrepaid_slash` = 0 and `excluded` false, else [[ref: transaction]] MUST abort: a [[ref: barred]] corporation repays its network debt first ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)) and waits for the exclusion to be lifted ([[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion)).

##### [MOD-AC-MSG-14-3] Self Create Accreditation execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp.
- Load `Accreditation` `validator_accreditation` from `validator_accreditation_id`.

A new entry `Accreditation` `perm` MUST be created:

- `perm.id`: auto-incremented uint64.
- `perm.validator_accreditation_id`: `validator_accreditation_id`
- `perm.schema_id`: `validator_accreditation.schema_id`
- `perm.role`: `role`.
- `perm.vs_id`: `vs_id`.
- `perm.created`: `now`
- `perm.effective_from`: `effective_from_r` (`effective_from` if provided, else `now`)
- `perm.effective_until`: `effective_until`, filed in the expiry queue when not null ([Accreditation](#accreditation))
- `perm.validation_fees`: `validation_fees` if specified and `role` is ISSUER, else 0.
- `perm.issuance_fees`: 0
- `perm.verification_fees`: `verification_fees` if specified and `role` is ISSUER, else 0.
- `perm.vua_reward_rate`: null (the global rate applies, [[MOD-AC-MSG-17]](#mod-ac-msg-17-settle-exchange-fees)).
- `perm.onboarding_state`: VALIDATED
- `perm.onboarding_last_state_change`: `now`
- `perm.onboarding_fees`: 0
- `perm.onboarding_deposit`: 0
- `perm.issuance_fee_discount`: 0
- `perm.verification_fee_discount`: 0

Then register `perm.id` in `ParticipationTrustDeposit[(vs_id, cs.id, role)].accreditation_ids`, creating the deposit with an empty ledger if it does not exist.

The method MUST emit an event carrying the new entry's `id`, `schema_id`, `role`, `validator_accreditation_id` and `vs_id`, so that indexers build the `Accreditation` tree of the schema without a query.

> Note: an entry created by this method never runs an [[ref: onboarding process]]: `onboarding_state` is `VALIDATED` from creation, never takes the `PENDING` value, and the `onboarding_fees` and `onboarding_deposit` escrow fields stay at 0. The fee discounts are 0: [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding) negotiates them for the entries that run an onboarding process only.

#### [MOD-AC-MSG-15] Trigger Resolver

This method CAN be executed, for a `VerifiableService` entry `vs` identified directly by `vs_id`:

- by the `vs_account` of `vs`, acting on behalf of `Corporation[vs.corporation_id]` under the entry's `msg_types`; or
- by any [[ref: delegate]] authorized by `Corporation[vs.corporation_id]` for this message type, or by that corporation alone through a group proposal.

and, for an `Accreditation` entry `perm` identified by `id`:

- by the `vs_account` of `VerifiableService[perm.vs_id]`, acting on behalf of `Corporation[perm.corporation_id]`; or
- by any ancestor validator of `perm` in the `Accreditation` tree (from the direct parent up to the root `Accreditation` entry). For an ancestor validator `v`, the method CAN be executed by the `vs_account` of `VerifiableService[v.vs_id]`, or by any [[ref: delegate]] authorized by `Corporation[v.corporation_id]` for this message type. The corporation of an ancestor validator CAN also execute it alone through a group proposal.

This method is intended to be used by external services (such as the Verana indexer) to be notified that a trust resolution must be performed for the identifier of `vs`, or of the `VerifiableService` entry referenced by `perm`. Typical use cases include:

- a service has been registered, or has published new credentials in its DID Document, and holds no `Accreditation` entry yet: the VS asks for trust to be (re-)evaluated by `vs_id`;
- a new [[ref: verifiable service]] has been onboarded and its credentials are now present in the DID Document, so trust can be (re-)evaluated;
- an issuer has re-issued or changed a credential of a holder: the issuer (the validator of the corresponding HOLDER `Accreditation` entry) asks for the holder's trust to be re-evaluated by `id`, while that entry exists. A revocation needs no trigger: the revoking transaction ([[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation), [[MOD-DI-MSG-2]](#mod-di-msg-2-revoke-digest)) is itself the notification;
- an issuer is no longer operating: a parent issuer grantor or root ecosystem `Accreditation` entry triggers a re-evaluation.

The method does not modify the [[ref: VPR]] state; it only emits an event that off-chain components MAY consume.

##### [MOD-AC-MSG-15-1] Trigger Resolver parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, the [[ref: VS account]] that this method accepts, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `vs_id` (uint64) (*conditional*): id of the `VerifiableService` entry for which a trust resolution must be triggered. Exactly one of `vs_id` and `id` MUST be provided.
- `id` (uint64) (*conditional*): id of the `Accreditation` entry for which a trust resolution must be triggered.

##### [MOD-AC-MSG-15-2] Trigger Resolver precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-AC-MSG-15-2-1] Trigger Resolver basic checks

if a mandatory parameter is not present, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified.
- exactly one of `vs_id` and `id` MUST be provided, else abort.
- if `vs_id` is provided: it MUST be a valid uint64, and a `VerifiableService` entry `vs` with this id MUST exist, else abort.
- if `id` is provided: it MUST be a valid uint64; load `Accreditation` entry `perm` from `id` (abort if no entry found); `perm` MUST be an [[ref: active accreditation]], else abort.

###### [MOD-AC-MSG-15-2-2] Trigger Resolver authorization checks

At least one of the authorization paths below MUST pass, else [[ref: transaction]] MUST abort. Neither [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance) nor [[BAR-CHECK-1]](#bar-check-1-ecosystem-bar) is run, in the `vs_id` form or in the `id` form: a corporation that has not accepted the governance framework of the ecosystem, or that is barred in it, can still ask for a new trust resolution. [[GF-CHECK-1]](#gf-check-1-network-governance-framework-acceptance) applies, as on every message that carries a `corporation` account.

*Path 1 — vs_account of the target entry*

- Let `vs` be the given entry (`vs_id` form) or `VerifiableService[perm.vs_id]` (`id` form).
- `co.id` MUST equal `vs.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account).
- [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) MUST pass for this (`corporation`, `signer`, `perm` or null, `vs`) tuple.
- [[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks) MUST pass for the same tuple.

*Path 2 — delegate of the owner, or the owner itself (`vs_id` form only)*

- `co.id` MUST equal `vs.corporation_id`.
- [[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks) MUST pass for this (`corporation`, `signer`) tuple and message `TriggerResolver`, and [[AUTHZ-CHECK-2]](#authz-check-2-fee-grant-checks) MUST pass for the same tuple and message; or the corporation executes the message itself through a group proposal (`signer` is the `corporation` account).

*Path 3 — ancestor validator in the `Accreditation` tree (`id` form only)*

The target `perm` itself is excluded from this walk; only its ancestors (from the direct parent up to the root) are considered. Walk the tree:

- set `v` = `perm`.
- while `v.validator_accreditation_id` is defined and != `perm.id` :
  - load `v` from `v.validator_accreditation_id`; if it no longer exists, stop: Path 3 fails.
  - if `v` is not a [[ref: active accreditation]], continue with the next iteration.
  - if `co.id` != `v.corporation_id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), continue with the next iteration.
  - if the corporation executes the message itself through a group proposal (`signer` is the `corporation` account), authorization is granted => match.
  - else if [AUTHZ-CHECK-1](#authz-check-1-delegate-authorization-checks) pass for this (`corporation`, `signer`) tuple and message `TriggerResolver` AND [AUTHZ-CHECK-2](#authz-check-2-fee-grant-checks) pass for this (`corporation`, `signer`) tuple and message `TriggerResolver`, then authorization is granted => match.
  - else if `signer` equals `VerifiableService[v.vs_id].vs_account` and [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) and [[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks) pass for (`corporation`, `signer`, `v`, `VerifiableService[v.vs_id]`), authorization is granted => match.

If the walk terminates without a match, Path 3 fails.

###### [MOD-AC-MSG-15-2-3] Trigger Resolver fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]], else [[ref: transaction]] MUST abort.

##### [MOD-AC-MSG-15-3] Trigger Resolver execution

If all precondition checks passed, [[ref: transaction]] is executed.

This method does not modify the state of the [[ref: VPR]]. It MUST emit an event signaling that a trust resolution has been triggered. The event MUST include at least:

- `vs_id`: the id of the `VerifiableService` entry concerned (`vs_id`, or `perm.vs_id`);
- `vid`: its current identifier string, `VerifiableService[vs_id].vid`;
- `accreditation_id`: equal to `id` when the `id` form was used, absent otherwise.

> Note: the `corporation` and the `signer` of the message, the fee payer, the block height and timestamp, and the full Msg payload are already observable from the transaction itself. Indexers MAY use the `VerifiableService` entry and, when present, the `Accreditation` entry to resolve the owner `corporation`, the `vs_account` and the ancestor chain without duplicating them in the event payload.

#### [MOD-AC-MSG-16] Record Credential Presentation

Only the `vs_account` of the verifier's [VerifiableService](#verifiableservice) entry (the entry referenced by the verifier's `VERIFIER` `Accreditation` entry, or given directly by a verifier acting without an entry) CAN execute this method on behalf of a `corporation` (a VS Account Authorization; [[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization) excludes this message from DelegateAuthorizations). It records the presentation of one credential to the verifier, before the holder presents it: it routes the verification fees, dates the presentation, carries its digest when there is one, and emits a [CredentialPresentation](#credentialpresentation) event. The record is the verifier's receipt for the presentation: it does not state that the verifier accepted what the holder then presented.

A Credential Presentation implies a `CredentialPresentation` transaction when the fees computed for it are greater than 0, when the schema's `presentation_validity_period` is greater than 0 or when the verifier anchors the presentation digest; a presentation with zero fees and no digest to anchor needs no [[ref: exchange record]] and leaves no transaction (see [CredentialSchema](#credentialschema)).

The exchange between the verifier and the holder that leads to this transaction is defined by the [[ref: VT spec]], not by this specification: [[VT-PRES-VS]](https://verana-labs.github.io/verifiable-trust-spec/#vt-pres-vs-credential-presentation) defines its messages and their order (the verifier's request, the holder's answer, the verifier's presentation request and, for an anchored presentation, the holder's presentation digest) and the checks the holder makes on the transaction before it presents, and [[VT-DECL-RECORD]](https://verana-labs.github.io/verifiable-trust-spec/#vt-decl-record-exchange-records) when the holder requires an [[ref: exchange record]]. This method takes the following parameters from that exchange:

- `exchange_id` is chosen by the holder, one per credential it will present, and sent in its answer.
- The [[ref: issuer reference]] (`issuer_accreditation_id` or `issuer_vs_id`) and the [[ref: verifier reference]] (`verifier_accreditation_id` or `verifier_vs_id`) are sent by neither party: each party derives them through its indexer, from the issuer DID of the credential and from the verifier's identifier, as this method applies them. The issuer reference is the `ISSUER` `Accreditation` entry the credential's digest was anchored under while that entry exists, else an [[ref: effective entry]] of the issuer, of role `ISSUER`, for the schema, else the `vs_id` of the issuer's service entry (for a credential of a schema whose `credential_anchoring` is NO_DIGEST, an effective `ISSUER` entry of the issuer, else its service entry); the VPR refuses the service-entry form while the issuer holds an active entry, so that the issuer's branch is paid. The verifier reference is the verifier's active `VERIFIER` entry for the schema, else its service entry. A Verifiable User Agent that verifies has no service entry: it records no `CredentialPresentation`, and the holder computes its fees with [[MOD-AC-QRY-4]](#mod-ac-qry-4-find-beneficiaries) without a verifier reference.
- `presentation_digest` is the digest of the presentation the holder is about to send, hashed with the `digest_algorithm` of the schema. The holder computes it once it has received the verifier's presentation request, which names what is disclosed, sends the verifier the digest only, and presents after it has checked the transaction. This method requires it when the schema's `presentation_validity_period`, evaluated at the block, is greater than 0; otherwise the verifier decides whether a digest is anchored.
- `vua_issuer_accreditation_id` is set by the verifier itself when the holder is a **Verifiable User Agent**, from the User Agent credential it verified at connection. The holder sends nothing for it, and the parameter is absent when the holder is a **Verifiable Service**.

The VPR stores no exchange: the transaction is the receipt ([CredentialPresentation](#credentialpresentation)).

##### [MOD-AC-MSG-16-1] Record Credential Presentation parameters

An [[ref: account]] that would like to record a `CredentialPresentation` MUST send a Msg by specifying:

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks).
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg. It MUST be the [[ref: VS account]] of the verifier's `VerifiableService` entry (its `vs_account`): this method is reserved to VS accounts, and neither a delegate nor the `corporation` account can execute it.
- `exchange_id` (uuid) (*mandatory*): the exchange identifier agreed with the holder, in canonical textual form; a correlation key carried by the event ([CredentialPresentation](#credentialpresentation)), not stored.
- `schema_id` (uint64) (*mandatory*): the id of the `CredentialSchema` entry of the credential.
- `verifier_accreditation_id` (uint64) (*conditional*): the id of the verifier's own `VERIFIER` `Accreditation` entry for the schema. Exactly one of `verifier_accreditation_id` and `verifier_vs_id` MUST be provided.
- `verifier_vs_id` (uint64) (*conditional*): the verifier's own `VerifiableService` entry, when it holds no active `VERIFIER` entry for the schema (the schema's `verifier_onboarding_mode` is OPEN or CREDENTIAL).
- `issuer_accreditation_id` (uint64) (*conditional*): the id of the `ISSUER` `Accreditation` entry of the issuer of the credential: the entry the credential was anchored under, or an [[ref: effective entry]] of the issuer. It names the issuer branch that receives verification fees; the issuer takes no part in this transaction. Exactly one of `issuer_accreditation_id` and `issuer_vs_id` MUST be provided.
- `issuer_vs_id` (uint64) (*conditional*): the `VerifiableService` entry of the issuer, when the issuer holds no active `ISSUER` entry for the schema (an issuer acting under OPEN, or whose accreditation has since ended); the issuer branch of the fees is then the schema's root ([[MOD-AC-QRY-4]](#mod-ac-qry-4-find-beneficiaries)). This is the consequence of keeping current state only: an entry that ended is deleted with the fees it declared and the validator it named, so the credentials of an issuer that left stay presentable, and neither that issuer nor the grantor that onboarded it is paid for them. An issuer that holds another effective `ISSUER` entry for the schema, under the same validator or under another one, is referenced by that entry and keeps being paid, along the branch of that entry.
- `vua_issuer_accreditation_id` (uint64) (*optional*): in an exchange with a Verifiable User Agent, the `ISSUER` entry, under the User Agent schema, of the issuer of the User Agent credential the VUA presented at connection, as identified by the verifier's own trust resolution of that credential ([[ref: VT spec]]): the vendor that receives the Verifiable User Agent reward. Absent when the holder is a Verifiable Service.
- `presentation_digest` (bytes, base64 in the API) (*conditional*): the presentation digest sent by the holder (see above): mandatory when `cs.presentation_validity_period` > 0 (see precondition checks), otherwise present when the verifier decided to anchor it.
- `max_trust_fees` (number) (*optional*): the most the corporation accepts as the total of the [[ref: trust fees]] of this exchange, the fees of its beneficiaries after discount, in the pricing asset of the schema (`cs.pricing_asset_type`, `cs.pricing_asset`), the unit in which every entry states its fees. When it is given and the total computed at execution is higher, the transaction aborts ([[MOD-AC-MSG-17-3]](#mod-ac-msg-17-3-settle-exchange-fees-fee-checks)): the fees are those of the entries active when the transaction executes, which an ecosystem can change after a service computed them (a root entry replaced, a successor entry of a validator that becomes effective). The comparison is made before any conversion, so a move of the exchange rate never aborts the transaction; the deposit-bound amounts and the Verifiable User Agent reward, which the network sets as rates of the fees, come on top of it. It does not concern the [[ref: network fee]] of the transaction.

##### [MOD-AC-MSG-16-2] Record Credential Presentation precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the VS Account Authorization of the signer ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)).
- `signer` (account): (Signer) signature must be verified.
- `exchange_id` MUST be a valid UUID.
- `max_trust_fees`, if provided, MUST be an integer greater than or equal to 0, else abort.
- `schema_id` MUST refer to an existing `CredentialSchema` entry `cs`, else abort.
- exactly one of `verifier_accreditation_id` and `verifier_vs_id` MUST be provided, and exactly one of `issuer_accreditation_id` and `issuer_vs_id`; else abort.

Verifier (the payer):

- if `verifier_accreditation_id` is provided: load `verifier_accreditation` from it (abort if not found); `verifier_accreditation.role` MUST be VERIFIER and `verifier_accreditation.schema_id` MUST equal `schema_id`, and `verifier_accreditation` MUST be an [[ref: active accreditation]], else abort. Let `vs` = `VerifiableService[verifier_accreditation.vs_id]`.
- else (`verifier_vs_id` is provided): `vs` = `VerifiableService[verifier_vs_id]` MUST exist, else abort. `cs.verifier_onboarding_mode` MUST be OPEN or CREDENTIAL, else abort. Let `d` be `ParticipationTrustDeposit[(vs.id, schema_id, VERIFIER)]` if it exists: `d.accreditation_ids` MUST list no [[ref: active accreditation]] (the caller MUST reference it instead), and `d` MUST NOT be [[ref: barred]] (`d.unrepaid_slash` = 0 and `d.excluded` false), else abort: the exclusion is the ecosystem's sanction on a participation it did not onboard. `TrustDeposit[co.id]`, if it exists, MUST NOT be barred either (`unrepaid_slash` = 0 and `excluded` false), else abort. `verifier_accreditation` is null.
- `vs.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), and `vs.vs_account` MUST equal `signer`, else abort: the signer is the VS account of that entry.

[[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) MUST pass for this (`corporation`, `signer`, `verifier_accreditation`, `vs`) tuple (`verifier_accreditation` MAY be null).
[[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks) MUST pass for the same tuple.
[[GF-CHECK-1]](#gf-check-1-network-governance-framework-acceptance) MUST pass for `co`, and [[GF-CHECK-3]](#gf-check-3-ecosystem-governance-framework-acceptance) for `co` and `cs.ecosystem_id`: a verifier that has not accepted the [[ref: EGF]] in force records no presentation, so it obtains no receipt.

Issuer reference (a fee beneficiary):

- if `issuer_accreditation_id` is provided: load `issuer_accreditation` from it (abort if not found); `issuer_accreditation.role` MUST be ISSUER and `issuer_accreditation.schema_id` MUST equal `schema_id`, else abort; `issuer_accreditation.effective_from` MUST be non-null and not later than `now()` (the entry has been validated and became effective), else abort. No other state is required of it: the validity of the credential is established by trust resolution at its issuance time, and the barred filter of [[MOD-AC-QRY-4]](#mod-ac-qry-4-find-beneficiaries) decides whether the issuer branch is paid.
- else (`issuer_vs_id` is provided): `VerifiableService[issuer_vs_id]` MUST exist, else abort; let `d_i` be `ParticipationTrustDeposit[(issuer_vs_id, schema_id, ISSUER)]` if it exists: `d_i.accreditation_ids` MUST list no [[ref: active accreditation]], else abort (the caller MUST reference it, so that the issuer's branch is paid). `issuer_accreditation` stays null: the issuer branch is the schema's root.

> Note: the checks on `signer` and `corporation_id` apply to the verifier only. The issuer reference generally belongs to another [[ref: corporation]]: it is referenced so that the issuer branch receives its verification fees, and is checked for role, schema and prior validation only. An issuer whose entry has since expired or been revoked holds none, and is referenced by its service entry. A `CredentialPresentation` never anchors a credential: only a [CredentialIssuance](#credentialissuance), recorded by the issuer itself, does.

Presentation digest:

- if `cs.presentation_validity_period` > 0 and `presentation_digest` is absent, abort: the ecosystem requires a dated receipt of every presentation of a credential of this schema.
- if `presentation_digest` is present, its decoded length MUST be the output size of `cs.digest_algorithm` (48 bytes for `sha384`, 64 for `sha512`), else abort.

VUA issuer: the basic checks of [[MOD-AC-MSG-17-2]](#mod-ac-msg-17-2-settle-exchange-fees-basic-checks) MUST pass for `vua_issuer_accreditation_id`.

##### [MOD-AC-MSG-16-3] Record Credential Presentation fee checks

- Fee payer MUST have sufficient available balance for the required [[ref: estimated transaction fees]].
- The fee checks of [[MOD-AC-MSG-17-3]](#mod-ac-msg-17-3-settle-exchange-fees-fee-checks) MUST pass with the parameters of [[MOD-AC-MSG-17-1]](#mod-ac-msg-17-1-settle-exchange-fees-parameters): `corporation`, `cs`, `verification` = true, the issuer reference (`issuer_accreditation`, or the service entry `issuer_vs_id`), the verifier reference (`verifier_accreditation`, or the service entry `verifier_vs_id`), `payer_participation` = (`vs.id`, `schema_id`, VERIFIER) and `vua_issuer_accreditation_id` as given.

##### [MOD-AC-MSG-16-4] Record Credential Presentation execution

If all precondition checks passed, method is executed.

- define `now`: current timestamp.
- run the execution of [[MOD-AC-MSG-17-4]](#mod-ac-msg-17-4-settle-exchange-fees-execution) with the parameters of the fee checks.
- emit a `CredentialPresentation` event ([CredentialPresentation](#credentialpresentation)) carrying `exchange_id`, `schema_id`, `verifier_accreditation_id` or `verifier_vs_id` as given, `issuer_accreditation_id` or `issuer_vs_id` as given, `vua_issuer_accreditation_id`, `presentation_digest` when present, and `now`. Nothing is written for the exchange: the presentation digest is carried by the event only, and the block time of the transaction is the effective presentation time, from which the reliance period of the presentation runs when `cs.presentation_validity_period` is greater than 0.

#### [MOD-AC-MSG-17] Settle Exchange Fees

This method can only be called directly by the following methods, with no signer check:

- [Record Credential Issuance](#mod-ac-msg-10-record-credential-issuance)
- [Record Credential Presentation](#mod-ac-msg-16-record-credential-presentation)

It computes the [[ref: trust fees]] of one credential exchange, checks that the payer can fund them, distributes them to the beneficiaries with the matching [[ref: trust units]], and pays the Verifiable User Agent reward. The procedure is the same for an issuance and for a presentation: only the set of beneficiaries, the fee attribute read on each of them, the discount and the participation of the payer differ. The method acts as part of its calling message: the funding account is resolved once, with the type of the calling message ([[FUND-CHECK-1]](#fund-check-1-debit)), a sponsor's `remaining_spend` is decremented once, and the amounts debited are the consumed amount of the calling message for [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) step 6.

##### [MOD-AC-MSG-17-1] Settle Exchange Fees parameters

The calling method provides:

- `corporation`, and the `Corporation` entry `co` resolved from it: the corporation that pays.
- `cs`: the `CredentialSchema` entry of the credential, `schema_id` being its id.
- `verification` (boolean): false for a Credential Issuance, true for a Credential Presentation.
- the issuer reference: `issuer_accreditation`, or null with the service entry `issuer_vs_id` when the issuer is referenced without an entry.
- the verifier reference, in a Credential Presentation: `verifier_accreditation`, or null with the service entry `verifier_vs_id` when the verifier acts without an entry. None in a Credential Issuance: `verifier_accreditation` is null.
- `payer_participation`: the deposit key of the participation that pays, (`vs.id`, `schema_id`, ISSUER) in a Credential Issuance and (`vs.id`, `schema_id`, VERIFIER) in a Credential Presentation.
- `vua_issuer_accreditation_id` (uint64) (*optional*): as given to the calling method.
- `max_trust_fees` (number) (*optional*): as given to the calling method.

##### [MOD-AC-MSG-17-2] Settle Exchange Fees basic checks

The calling method runs these checks with its precondition checks. If any fails, its [[ref: transaction]] MUST abort.

- if `vua_issuer_accreditation_id` is set: load `vua_issuer_accreditation` from `vua_issuer_accreditation_id`; if `vua_issuer_accreditation.role` is not ISSUER, abort; if `vua_issuer_accreditation.effective_from` is null or later than `now()`, abort (a validated entry whose window has opened; whether it is barred decides the reward, see execution). Define `vua_rate` = min(`vua_issuer_accreditation.vua_reward_rate`, `GlobalVariables.vua_reward_rate`) when the entry sets a rate, else `GlobalVariables.vua_reward_rate`.

:::warning
The VPR cannot check that the schema of `vua_issuer_accreditation` is a User Agent schema. The payer derives the entry from the User Agent credential it verified at connection and pays the reward itself, so it has no reason to name another entry; and the User Agent, which checks the exchange transaction before completing the exchange, refuses to proceed unless `vua_issuer_accreditation_id` is its vendor's entry ([[ref: VT spec]]).
:::

##### [MOD-AC-MSG-17-3] Settle Exchange Fees fee checks

The calling method runs these checks with its fee checks.

For trust fees, the funding account of the payer, the `corporation` of the calling message ([[FUND-CHECK-1]](#fund-check-1-debit)), MUST cover the totals computed below. Each total is the sum, over the beneficiaries, of the per-beneficiary amounts of [[MOD-AC-MSG-17-4]](#mod-ac-msg-17-4-settle-exchange-fees-execution) step 1, each rounded per share, so that the balance checked is the balance transferred; the formulas below state the totals in compact form.

**Step 1: Calculate total beneficiary fees in credential schema pricing asset**

Use "Find Beneficiaries" ([[MOD-AC-QRY-4]](#mod-ac-qry-4-find-beneficiaries)) with `schema_id`, the issuer and verifier references (entry or service entry) and `verification`, to get the set of beneficiary `Accreditation` entries `found_accreditation_set` (in a Credential Presentation the issuer entry, when the issuer holds one, and the ancestors of both branches; in a Credential Issuance the ancestors of the issuer branch only; a party without an entry sits directly under the schema's root ECOSYSTEM entry; filtered as defined there).

- define `issuer_discount` = `issuer_accreditation.issuance_fee_discount` if `issuer_accreditation` is not null, else 0; define `verifier_discount` = `verifier_accreditation.verification_fee_discount` if `verifier_accreditation` is not null, else 0.

- define `total_beneficiary_fees` = 0

If **Credential Issuance** (`verification` is false):

- for each `perm` in `found_accreditation_set`:
  - `total_beneficiary_fees` = `total_beneficiary_fees` + `perm.issuance_fees` × (1 - `issuer_discount`)

If **Credential Presentation** (`verification` is true):

- for each `perm` in `found_accreditation_set`:
  - `total_beneficiary_fees` = `total_beneficiary_fees` + `perm.verification_fees` × (1 - `verifier_discount`)

> Note: `total_beneficiary_fees` is expressed in the credential schema pricing asset `(cs.pricing_asset_type, cs.pricing_asset)`.

If `max_trust_fees` is given and `total_beneficiary_fees`, the sum of the discounted fees of the beneficiaries each rounded as in [[MOD-AC-MSG-17-4]](#mod-ac-msg-17-4-settle-exchange-fees-execution) step 1, is greater than `max_trust_fees`, abort: the exchange costs more than the corporation accepted for it.

**Step 2: Calculate amounts payer must have available**

Based on the credential schema pricing configuration, calculate the total amounts the payer (the `corporation` account of the calling message) must have available.

Define the following variables:

| Variable | Description |
|----------|-------------|
| `total_fees_in_pricing_asset` | Total fees to be distributed to beneficiaries (in pricing asset) |
| `total_fees_in_native_denom` | Total fees converted to [[ref: native denom]] (if needed) |
| `total_payer_trust_deposit` | Deposit-bound amount minted to the payer's trust deposit |
| `total_payees_trust_deposit` | Deposit-bound amounts the payer funds for the payees' trust deposits |
| `total_payees_fees_to_account` | Fees to be transferred to payees' accounts |
| `total_vua_reward` | Reward for the Verifiable User Agent (in [[ref: native denom]]) |

Initialize:

- `total_fees_in_pricing_asset` = `total_beneficiary_fees`
- `total_fees_in_native_denom` = 0
- `total_payer_trust_deposit` = 0
- `total_payees_trust_deposit` = 0
- `total_payees_fees_to_account` = 0
- `total_vua_reward` = 0

> If a conversion is needed below, use [Get Price](#mod-xr-qry-3-get-price) to convert amounts.

---

**Case A: `(cs.pricing_asset_type, cs.pricing_asset)` = `(COIN, [[ref: native denom]])`**

Pricing is in native token. No conversion needed.

Calculate:

- `total_fees_in_native_denom` = `total_fees_in_pricing_asset`
- `total_payer_trust_deposit` = `total_fees_in_native_denom` × `GlobalVariables.trust_deposit_rate`, rounded down
- `total_payees_trust_deposit` = `total_payer_trust_deposit`
- `total_payees_fees_to_account` = `total_fees_in_native_denom` − `total_payer_trust_deposit`

if `vua_issuer_accreditation_id` is set:

- `total_vua_reward` = `total_fees_in_native_denom` × `vua_rate`, rounded down, or 0 when `vua_issuer_accreditation` is [[ref: barred]] (no reward is paid then, [[MOD-AC-MSG-17-4]](#mod-ac-msg-17-4-settle-exchange-fees-execution) step 2)

Required balance check:

- the [[ref: funding account]] of `corporation` MUST cover `total_fees_in_native_denom` + `total_payer_trust_deposit` + `total_vua_reward` in [[ref: native denom]] ([[FUND-CHECK-1]](#fund-check-1-debit)).

---

**Case B: `(cs.pricing_asset_type, cs.pricing_asset)` = `(COIN, <arbitrary_denom>)`**

Pricing is in an arbitrary on-chain coin (e.g., USDC). Fees to payees are paid in that coin; deposits and the VUA reward are converted to native denom.

Calculate:

- `total_fees_in_native_denom` = getPrice(`COIN`, `<arbitrary_denom>`, `COIN`, `[[ref: native denom]]`, `total_fees_in_pricing_asset`)
- `total_payer_trust_deposit` = `total_fees_in_native_denom` × `GlobalVariables.trust_deposit_rate`, rounded down
- `total_payees_trust_deposit` = `total_payer_trust_deposit`
- `total_payees_fees_to_account` = `total_fees_in_pricing_asset` − (`total_fees_in_pricing_asset` × `GlobalVariables.trust_deposit_rate`, rounded down)

if `vua_issuer_accreditation_id` is set:

- `total_vua_reward` = `total_fees_in_native_denom` × `vua_rate`, rounded down, or 0 when `vua_issuer_accreditation` is [[ref: barred]] (no reward is paid then, [[MOD-AC-MSG-17-4]](#mod-ac-msg-17-4-settle-exchange-fees-execution) step 2)

Required balance check:

- the [[ref: funding account]] of `corporation` MUST cover `total_payer_trust_deposit` + `total_payees_trust_deposit` + `total_vua_reward` in [[ref: native denom]] ([[FUND-CHECK-1]](#fund-check-1-debit)).
- AND the [[ref: funding account]] of `corporation` MUST cover `total_payees_fees_to_account` in `<arbitrary_denom>` ([[FUND-CHECK-1]](#fund-check-1-debit)).

---

**Case C: `(cs.pricing_asset_type, cs.pricing_asset)` = `(FIAT, <fiat_denom>)`**

Pricing is in fiat currency (e.g., USD). Fiat fees are settled off-chain; only deposits and the VUA reward are paid on-chain in native denom.

Calculate:

- `total_fees_in_native_denom` = getPrice(`FIAT`, `<fiat_denom>`, `COIN`, `[[ref: native denom]]`, `total_fees_in_pricing_asset`)
- `total_payer_trust_deposit` = `total_fees_in_native_denom` × `GlobalVariables.trust_deposit_rate`, rounded down
- `total_payees_trust_deposit` = `total_payer_trust_deposit`
- `total_payees_fees_to_account` = 0 (FIAT payments are managed off-chain)

if `vua_issuer_accreditation_id` is set:

- `total_vua_reward` = `total_fees_in_native_denom` × `vua_rate`, rounded down, or 0 when `vua_issuer_accreditation` is [[ref: barred]] (no reward is paid then, [[MOD-AC-MSG-17-4]](#mod-ac-msg-17-4-settle-exchange-fees-execution) step 2)

Required balance check:

- the [[ref: funding account]] of `corporation` MUST cover `total_payer_trust_deposit` + `total_payees_trust_deposit` + `total_vua_reward` in [[ref: native denom]] ([[FUND-CHECK-1]](#fund-check-1-debit)).

---

:::warning
- Deposit-bound amounts MUST always be paid in [[ref: native denom]] (trust units are minted from native denom only).
- Every amount this method debits from `corporation` is taken from its [[ref: funding account]] ([[FUND-CHECK-1]](#fund-check-1-debit), for the type of the calling message), and every amount it credits to the corporation of a payee or of the VUA issuer goes to that corporation's funding account ([[FUND-CHECK-2]](#fund-check-2-credit)). Trust units are minted to the corporations themselves, whoever paid.
- When paying with COIN ≠ [[ref: native denom]] or with FIAT, the payer pays the deposit-bound amounts on behalf of payees (since payees receive non-native assets that cannot be deposit-bound), and pays correspondingly less in the pricing asset: net economics match the native-denom case. For FIAT pricing, the off-chain settlement SHOULD likewise be for the fee minus its deposit-bound portion.
:::

##### [MOD-AC-MSG-17-4] Settle Exchange Fees execution

- use "Find Beneficiaries" to build `found_accreditation_set`, as in the fee checks; `vua_issuer_accreditation` and `vua_rate` are those of the basic checks, `issuer_discount` and `verifier_discount` those of the fee checks.

> Note: All funds are transferred from the funding account of the `corporation` of the calling message, resolved once for that message per [[FUND-CHECK-1]](#fund-check-1-debit). The steps below describe what each recipient must receive. An implementation MAY batch or reorder the transfers only if every resulting balance, the [[ref: trust units]] of every deposit included, is the one these steps give.

---

**Step 1: Process fee distribution to each beneficiary**

Initialize the accumulators of the VUA reward and of the payer's deposit-bound amount:

- `accumulated_vua_reward` = 0
- `accumulated_payer_trust_deposit` = 0

Determine the fee attribute and the applicable discount:

- If **Credential Issuance** (`verification` is false):
  - `fee_field` = `issuance_fees`
  - `discount` = `issuer_discount`

- Else, **Credential Presentation** (`verification` is true):
  - `fee_field` = `verification_fees`
  - `discount` = `verifier_discount`

**For each beneficiary `Accreditation` `perm` in `found_accreditation_set`:**

Set `vua_reward_portion` = 0 for this beneficiary. If `perm.[fee_field]` > 0:

1. Calculate the discounted fee for this beneficiary:
   - `beneficiary_fee_in_pricing_asset` = `perm.[fee_field]` × (1 - `discount`)

2. Calculate amounts based on pricing configuration (same logic as fee checks):

   **Case A: `(cs.pricing_asset_type, cs.pricing_asset)` = `(COIN, [[ref: native denom]])`**
   
   - `fee_in_native_denom` = `beneficiary_fee_in_pricing_asset`
   - `payer_trust_deposit` = `fee_in_native_denom` × `GlobalVariables.trust_deposit_rate`, rounded down
   - `payee_trust_deposit` = `payer_trust_deposit`
   - `payee_fees_to_account` = `fee_in_native_denom` − `payee_trust_deposit`

  if `vua_issuer_accreditation_id` is set:
    - `vua_reward_portion` = `fee_in_native_denom` × `vua_rate`, rounded down

  
   **Case B: `(cs.pricing_asset_type, cs.pricing_asset)` = `(COIN, <arbitrary_denom>)`**
   
   - `fee_in_native_denom` = getPrice(`COIN`, `<arbitrary_denom>`, `COIN`, `[[ref: native denom]]`, `beneficiary_fee_in_pricing_asset`)
   - `payer_trust_deposit` = `fee_in_native_denom` × `GlobalVariables.trust_deposit_rate`, rounded down
   - `payee_trust_deposit` = `payer_trust_deposit`
   - `payee_fees_to_account` = `beneficiary_fee_in_pricing_asset` − (`beneficiary_fee_in_pricing_asset` × `GlobalVariables.trust_deposit_rate`, rounded down) *(in `<arbitrary_denom>`)*

  if `vua_issuer_accreditation_id` is set:
    - `vua_reward_portion` = `fee_in_native_denom` × `vua_rate`, rounded down


   **Case C: `(cs.pricing_asset_type, cs.pricing_asset)` = `(FIAT, <fiat_denom>)`**
   
   - `fee_in_native_denom` = getPrice(`FIAT`, `<fiat_denom>`, `COIN`, `[[ref: native denom]]`, `beneficiary_fee_in_pricing_asset`)
   - `payer_trust_deposit` = `fee_in_native_denom` × `GlobalVariables.trust_deposit_rate`, rounded down
   - `payee_trust_deposit` = `payer_trust_deposit`
   - `payee_fees_to_account` = 0 *(FIAT payments are managed off-chain)*

  if `vua_issuer_accreditation_id` is set:
    - `vua_reward_portion` = `fee_in_native_denom` × `vua_rate`, rounded down

3. Execute transfers and mints for this beneficiary:

   - If `payee_fees_to_account` > 0: transfer `payee_fees_to_account` to the [[ref: funding account]] of `Corporation[perm.corporation_id]` ([[FUND-CHECK-2]](#fund-check-2-credit)) (in the appropriate denom).
   - if `payee_trust_deposit` > 0, use [[MOD-TD-MSG-1]](#mod-td-msg-1-mint-trust-units) Mint Trust Units with (`vs_id` = `perm.vs_id`, `schema_id` = `perm.schema_id`, `role` = `perm.role`, `source_account` = the payer's [[ref: funding account]] ([[FUND-CHECK-1]](#fund-check-1-debit)), `amount` = `payee_trust_deposit`).

4. Accumulate the VUA reward and the payer's deposit-bound amount:

   - `accumulated_vua_reward` = `accumulated_vua_reward` + `vua_reward_portion`
   - `accumulated_payer_trust_deposit` = `accumulated_payer_trust_deposit` + `payer_trust_deposit`

---

**Step 2: Process the VUA reward**

After processing all beneficiaries, pay the accumulated reward to the VUA issuer.

**Verifiable User Agent Reward:**

If `vua_issuer_accreditation_id` is set AND `accumulated_vua_reward` > 0 AND `vua_issuer_accreditation` is not [[ref: barred]] (neither its participation's deposit nor its corporation's trust deposit carries a slash debt or an exclusion; otherwise the reward is not paid, no deposit is funded, and the exchange goes through):

- `vua_trust_deposit` = `accumulated_vua_reward` × `GlobalVariables.trust_deposit_rate`, rounded down
- `vua_fees_to_account` = `accumulated_vua_reward` - `vua_trust_deposit`
- Transfer `vua_fees_to_account` to the [[ref: funding account]] of `Corporation[vua_issuer_accreditation.corporation_id]` ([[FUND-CHECK-2]](#fund-check-2-credit)) in [[ref: native denom]].
- if `vua_trust_deposit` > 0, use [[MOD-TD-MSG-1]](#mod-td-msg-1-mint-trust-units) Mint Trust Units with (`vs_id` = `vua_issuer_accreditation.vs_id`, `schema_id` = `vua_issuer_accreditation.schema_id`, `role` = `vua_issuer_accreditation.role`, `source_account` = the payer's [[ref: funding account]] ([[FUND-CHECK-1]](#fund-check-1-debit)), `amount` = `vua_trust_deposit`).

---

**Step 3: Mint the payer's trust units**

The deposit-bound amounts of the payer all go to one deposit, that of `payer_participation`: they are minted once, on their sum, with a single rounding.

- if `accumulated_payer_trust_deposit` > 0, use [[MOD-TD-MSG-1]](#mod-td-msg-1-mint-trust-units) Mint Trust Units with ((`vs_id`, `schema_id`, `role`) = `payer_participation`, `source_account` = the payer's [[ref: funding account]] ([[FUND-CHECK-1]](#fund-check-1-debit)), `amount` = `accumulated_payer_trust_deposit`).

#### [MOD-AC-QRY-1] List Accreditations

Anyone CAN execute this method.

Returns the current `Accreditation` entries of a `VerifiableService` entry: the deposits whose key starts with `vs_id` are a key-prefix scan, and their `accreditation_ids` are the entries. Any other listing, by schema, by validator, by corporation, by state or by time, is an indexer function ([Indexes](#identifier-conventions)).

##### [MOD-AC-QRY-1-1] List Accreditations parameters

- `vs_id` (uint64) (*mandatory*): the `VerifiableService` entry the `Accreditation` entries refer to (to search by identifier string, resolve it first with [[MOD-VS-QRY-1]](#mod-vs-qry-1-get-verifiable-service)).
- `schema_id` (uint64) (*optional*): keep only the entries of this schema.
- `role` (AccreditationRole) (*optional*): keep only the entries of this role.
- `only_valid` (boolean) (*optional*): if true, keep only [[ref: active accreditations]] (pending and future entries otherwise included).
- `response_max_size` (small number) (*optional*): limit to `response_max_size` results. Must be min 1, max 1,024. Default to 64.

##### [MOD-AC-QRY-1-2] List Accreditations checks

If any of these checks fail, [[ref: query]] MUST fail.

- `vs_id` MUST be provided.
- `response_max_size` must be between 1 and 1,024. Default to 64 if unspecified.

##### [MOD-AC-QRY-1-3] List Accreditations execution

Return the entries of `vs_id` that pass the filters, ordered by `id`, or an empty list if nothing found.

#### [MOD-AC-QRY-2] Get Accreditation

Anyone CAN execute this method.

##### [MOD-AC-QRY-2-1] Get Accreditation parameters

- `id` of the [[ref: credential schema accreditation]] (*mandatory*);

##### [MOD-AC-QRY-2-2] Get Accreditation checks

- `id` must be a uint64.

##### [MOD-AC-QRY-2-3] Get Accreditation execution

return found entry (if any).

#### [MOD-AC-QRY-3] Void

Obsoleted by [MOD-AC-QRY-1].

#### [MOD-AC-QRY-4] Find Beneficiaries

Anyone can execute this method.

To calculate the fees required for paying the beneficiaries, it is needed to recurse all involved entries until the root of the `Accreditation` tree (the ecosystem entry), starting from the 2 branches `issuer_accreditation` and `verifier_accreditation`, either branch being reduced to the schema's root entry when the party is referenced by its service entry (no active `Accreditation` entry: OPEN or CREDENTIAL mode, or an accreditation that has ended). As both branches may have common ancestors, we can create a Set (unordered collection with no duplicates), and recurse over the 2 branches, adding found entries. In a Credential Issuance (`verification` is false), `issuer_accreditation` is never added to the set. In a Credential Presentation (`verification` is true), `issuer_accreditation`, if not null, is added to the set unless it is barred; `verifier_accreditation` itself is never added to the set.

Example 1: `verification` is false: it's a credential issuance, schema configured to have Issuer Grantors.

```plantuml

@startuml
scale max 800 width
object "ECOSYSTEM executor ancestor entry" as tr #3fbdb6 {
  add me to found_accreditation_set
}
object "ISSUER_GRANTOR executor ancestor entry" as ig #3fbdb6 {
  add me to found_accreditation_set
}
object "ISSUER executor entry" as i #7677ed {
  don't add me to found_accreditation_set
}

ig --> tr
i --> ig 
@enduml

```

Example 2: `verification` is false: it's a credential issuance. Schema configured to NOT have Issuer Grantors.

```plantuml

@startuml
scale max 800 width
object "ECOSYSTEM executor ancestor entry" as tr #3fbdb6 {
  add me to found_accreditation_set
}
object "ISSUER executor entry" as i #7677ed {
  don't add me to found_accreditation_set
}


i --> tr
@enduml

```

Example 3: `verification` is true: it's a Credential Presentation. Schema configured to have Verifier and Issuer Grantors.

```plantuml

@startuml
scale max 800 width
object "ECOSYSTEM beneficiary ancestor entry" as tr #3fbdb6 {
  add me to found_accreditation_set
}
object "ISSUER_GRANTOR beneficiary ancestor entry" as ig #3fbdb6 {
  add me to found_accreditation_set
}
object "ISSUER beneficiary entry" as i #3fbdb6 {
  add me to found_accreditation_set
}

object "VERIFIER_GRANTOR executor ancestor entry" as vg #3fbdb6 {
  add me to found_accreditation_set
}
object "VERIFIER executor entry" as v #7677ed {
  don't add me to found_accreditation_set
}

ig --> tr
i --> ig 
vg --> tr
v --> vg 

@enduml

```

##### [MOD-AC-QRY-4-1] Find Beneficiaries parameters

- `schema_id` (uint64) (*mandatory*): id of the `CredentialSchema` entry.
- `verification` (boolean) (*mandatory*): true for a Credential Presentation, false for a Credential Issuance.
- `issuer_accreditation_id` (uint64) (*conditional*): id of the issuer `Accreditation` entry. Exactly one of `issuer_accreditation_id` and `issuer_vs_id` MUST be provided.
- `issuer_vs_id` (uint64) (*conditional*): the issuer's service entry, when the issuer holds no active entry: its branch is the root.
- `verifier_accreditation_id` (uint64) (*conditional*): id of the verifier `Accreditation` entry; in a Credential Presentation, at most one of `verifier_accreditation_id` and `verifier_vs_id` is provided, none meaning a verifier without a service entry (a Verifiable User Agent, [[ref: VT spec]]); none in a Credential Issuance.
- `verifier_vs_id` (uint64) (*conditional*): the verifier's service entry, when the verifier holds no active entry: its branch is the root.

##### [MOD-AC-QRY-4-2] Find Beneficiaries checks

- `schema_id` MUST refer to an existing `CredentialSchema` entry; if `issuer_accreditation_id` (resp. `verifier_accreditation_id`) is specified, the entry's `schema_id` MUST equal `schema_id`; the reference forms MUST be as stated above.
- if `issuer_accreditation_id` is specified, load `issuer_accreditation` from `issuer_accreditation_id`; the `Accreditation` entry MUST exist. Its state does not matter: a future entry (validated, window not yet open) still identifies the branch to pay (see the barred rule below); [[MOD-AC-MSG-16-2]](#mod-ac-msg-16-2-record-credential-presentation-precondition-checks) applies its own, stricter, check.
- if `verifier_accreditation_id` is specified, load `verifier_accreditation` from `verifier_accreditation_id`, Accreditation MUST exist and MUST be a [[ref: active accreditation]].

##### [MOD-AC-QRY-4-3] Find Beneficiaries execution

An `Accreditation` entry `p` is **barred** when its participation or its corporation is [[ref: barred]]: a slash debt or an exclusion on deposit(`p`) or on `TrustDeposit[p.corporation_id]`, the condition the definition of [[ref: active accreditation]] reads. Such entries are not added to the set: a barred party receives no fees.


Algorithm. Barred `Accreditation` entries are not added to the set; an expired or revoked entry no longer exists, and a walk that reaches a missing validator stops there.

- create Set `found_accreditation_set`.

- define `current_accreditation` as null.

- load the optional `issuer_accreditation` and `verifier_accreditation` as specified in basic checks above.
- define `root`: the active root entry of `schema_id`, the entry of `CredentialSchema[schema_id].root_accreditation_ids` that is an [[ref: active accreditation]]; null if none is.

Issuer branch:

- if `issuer_accreditation` is not null: set `current_accreditation` = `issuer_accreditation`; while `current_accreditation.validator_accreditation_id` is not null: `current_accreditation` = load(`current_accreditation.validator_accreditation_id`), stopping if it no longer exists; unless `current_accreditation` is barred (see above), add it to `found_accreditation_set`.
- else (the issuer is referenced by its service entry): unless `root` is null or barred, add `root` to `found_accreditation_set`.

Additionally, if `verification` is true:

- if `issuer_accreditation` is not null and not barred (see above), add `issuer_accreditation` to `found_accreditation_set` (an issuer without an entry has no fee terms and receives nothing).
- if `verifier_accreditation` is not null: set `current_accreditation` = `verifier_accreditation`; while `current_accreditation.validator_accreditation_id` is not null: `current_accreditation` = load(`current_accreditation.validator_accreditation_id`), stopping if it no longer exists; unless `current_accreditation` is barred, add it to `found_accreditation_set`.
- else (the verifier is referenced by its service entry, or has none): unless `root` is null or barred, add `root` to `found_accreditation_set`.

In every case, unless `root` is null or barred, add `root` to `found_accreditation_set`: the ecosystem is a beneficiary of every exchange. A walk that stops at a deleted validator (a replaced root entry included) pays the ancestors it reached and the current root.

return `found_accreditation_set`.

:::note
A party acting under an OPEN or CREDENTIAL mode, with a self-created entry or none, sits directly under the root: it pays the ecosystem's fees and nothing to any grantor.
:::

#### [MOD-AC-QRY-5] Void

> Note: exchange records are not stored ([CredentialIssuance](#credentialissuance), [CredentialPresentation](#credentialpresentation)); indexers serve them from the events.

#### [MOD-AC-QRY-6] List Accreditation Module Parameters

##### [MOD-AC-QRY-6-2] List Accreditation Module Parameters parameters and query checks

##### [MOD-AC-QRY-6-3] List Accreditation Module Parameters execution of the query

Return the list of the existing parameters and their values.

##### [MOD-AC-QRY-6-4] List Accreditation Module Parameters API result example

```json
{
  "params": {
    "key1": "value1",
    "key2": "value2",
    ...
    ...
  }
}
```

#### Validation Examples

##### Getting a Credential from an Authorized Issuer

*This section is non-normative.*

Example of an Applicant that would like to get issued a credential (HOLDER):

```plantuml
scale max 800 width
actor "Applicant" as Applicant 
actor "Validator" as CE
participant "Verifiable Public Registry" as VPR #3fbdb6
autonumber "<font color='#7677ed'><b>(run start method)"
Applicant --> VPR #3fbdb6: Start Onboarding with the chosen validator and vs_id (trust fees escrowed).
autonumber "<font color='#7677ed'><b>(end start method)"
Applicant <-- VPR: `Accreditation` entry created (PENDING)
autonumber stop
autonumber "<font color='#7677ed'><b>(connects to the validator VS)"
Applicant --> CE: share id of Accreditation
autonumber stop
note over Applicant, CE #EEEEEE: the trusted channel is bound to the applicant's DID:\nthat binding is the proof of control, no signature is asked
note over Applicant, CE #EEEEEE: (*optional*) repeat the following until tasks completed
Applicant <-- CE: Form fill-ins, request proof documents
Applicant --> CE: fill-in forms, provides requested documents...
note over Applicant, CE #EEEEEE: tasks completed
autonumber "<font color='#7677ed'><b>(run validated method)"
CE --> VPR #3fbdb6: Validate Onboarding: escrow settled, trust units minted.
autonumber stop
CE --> VPR #3fbdb6: Record Credential Issuance under the exchange_id agreed with the applicant\n(credential digest anchored before delivery, exchange checked by the applicant through its indexer).
CE --> Applicant #3fbdb6: Issue Credential.
autonumber stop
```

##### Obtaining an ISSUER Accreditation Entry for a Credential Schema

*This section is non-normative.*

```plantuml
scale max 800 width
actor "Applicant\n(issuer candidate)\nAccount" as ApplicantAccount 
actor "Applicant\n(issuer candidate)\nVS Browser" as ApplicantVS 

actor "Validator\n(issuer grantor)\nVS" as ValidatorVS
actor "Validator\n(issuer grantor)\nAccount" as ValidatorAccount

participant "Verifiable Public Registry" as VPR #3fbdb6

ApplicantAccount --> VPR: Start Onboarding
VPR <-- VPR: create `Accreditation` entry.
ApplicantAccount <-- VPR: `Accreditation` entry created (PENDING)\nunder the chosen ISSUER_GRANTOR validator entry.
ApplicantVS --> ValidatorVS: connect to validator VS DID found in VerifiableService[validator_accreditation.vs_id].vid\nby establishing a trusted channel bound to the applicant's identifier
ApplicantVS <-- ValidatorVS: trusted channel established.
ApplicantVS --> ValidatorVS: I want to proceed with accreditation.id=...
ValidatorVS --> ValidatorVS: load the entry with id=..., verify its validator_accreditation_id refers to me\nand that the identifier of the applicant's service entry is the one the channel authenticated
ApplicantVS <-- ValidatorVS: you control the applicant's identifier, I trust you.
note over ApplicantVS, ValidatorVS #EEEEEE: (*optional*) repeat the following until tasks completed
ApplicantVS <-- ValidatorVS: Are you a legitimate issuer?\nProve it, by filling forms, sending documents...
ApplicantVS --> ValidatorVS: perform requested tasks...
note over ApplicantVS, ValidatorVS #EEEEEE: tasks completed
ApplicantVS <-- ValidatorVS: You are a legitimate issuer. I'll now validate your ISSUER `Accreditation` entry.
ValidatorAccount --> VPR #3fbdb6: Validate Onboarding.
VPR --> ValidatorAccount: Receive trust fees.
ApplicantVS <-- ValidatorVS: notify `Accreditation` entry validated for your service entry.\nIt can now issue credentials of this schema.
```

### Trust Deposit Module

#### Trust Deposit Module Overview

*This section is non-normative.*

Concept: the [[ref: trust deposit]] holds the [[ref: trust units]] (TU) of a [[ref: corporation]] and is the basis of its trust score. Trust units are minted when deposit-bound [[ref: native denom]] amounts are spent: the module computes the trust units equivalent at the current [[ref: trust unit peg value]], credits them to the corporation's deposit (per-ecosystem attribution is derivable from its `ParticipationTrustDeposit` entries), and routes the full [[ref: native denom]] amount to the [[ref: distribution pool]]. Alongside each `tu` balance, the module tracks its cumulative [[ref: main fiat currency]] **cost basis** (`fiat_cost`): slashing liabilities are denominated at mint-time cost, not at decayed value. **No [[ref: native denom]] is retained by this module**: trust units are not collateralized, non-transferable and non-convertible. The [[ref: native denom]] spent can come from a [[ref: sponsor]] ([[FUND-CHECK]](#fund-check-funding-account-resolution)): trust units are always credited to the corporation that performed the trust operation, never to the account that paid.

Because the [[ref: trust unit peg value]] declines each [[ref: epoch]], a deposit that is not fed by new paid activity loses fiat value at exactly `tu_decay_rate` ("trust decay"): trust is a subscription. Decay is implemented through the single global index — there are **no per-account updates**: a deposit's fiat value at time `T` is `td.tu × tu_peg_value(T)`, and relative rankings compare raw `td.tu` directly (the common factor cancels).

Trust deposits generate **no yield**: the fee-funded yield of the [[ref: VPR]] accrues to [[ref: bonded tokens]] through the [Distribution Module](#distribution-module) mechanism, not to trust deposit holders.

#### Trust Unit Index

The module maintains a single global index, the [[ref: trust unit peg value]] `tu_peg_value(t)`, expressed in [[ref: main fiat currency]] per trust unit:

- The index, the pending `tu_decay_rate`, the epoch origin and the last closed epoch are genesis state ([[TUG]](#tug-genesis-trust-unit-index)). At the first genesis of the chain `tu_peg_value` is `GlobalVariables.tu_peg_value_genesis`, no decay change is pending, the epoch origin `epoch_origin` is the genesis time and no epoch is closed; a genesis produced by exporting a running chain (a restart after a halt, an upgrade by export and import) carries the exported values, so that neither the index nor the epoch grid moves.
- Epochs are counted from the epoch origin: epoch `n` covers the block timestamps from `epoch_origin + n × epoch_length` (inclusive) to `epoch_origin + (n+1) × epoch_length` (exclusive). The **boundary block** of epoch `n` is the first block whose timestamp falls in epoch `n+1` or later. In that block, after its transactions have executed, the following MUST be performed for epoch `n`, in this order: (1) compute each validator's signed-block ratio over epoch `n` from the commit signatures the module counted during the epoch ([[DIST-1]](#dist-1-epoch-payout-order)); (2) pay out the [[ref: distribution pool]] per [[DIST-1]](#dist-1-epoch-payout-order), or skip the payout and carry the pool forward when no valid exchange rate is available; (3) update the index: `tu_peg_value = tu_peg_value × (1 - GlobalVariables.tu_decay_rate)`; (4) apply any change of `tu_decay_rate` enacted during epoch `n` (the pending value stored by [[MOD-TD-MSG-4]](#mod-td-msg-4-update-module-parameters)), so that it first affects the decline performed at the boundary of epoch `n+1`; (5) recompute `network_gas_price_native` for epoch `n+1` per [[NET-FEE-1]](#net-fee-1-network-gas-price). The transactions of the boundary block therefore mint at the peg value of epoch `n` and pay fees at the gas price of epoch `n`.
- The module keeps the number of the **last closed epoch** in state (none at the first genesis; an exported genesis carries it). In every block, after its transactions have executed, while the epoch following the last closed epoch has ended (its end timestamp is at or before the block timestamp), the module processes the boundary of that epoch with the five steps above and advances the last closed epoch. A block normally processes one boundary. A block produced after the chain missed `k` boundaries processes them **in sequence**, each with the five steps: decay follows wall-clock time, and a `tu_decay_rate` change enacted before the halt is applied at step (4) of the first missed boundary and governs the declines that follow.
- The index never pauses: a stale exchange rate skips the payout (step 2), never the decline (step 3). An epoch during which no block was produced has no signed blocks: its payout is skipped and the pool carries over, since the budgets compensate validators for running the network.
- `tu_decay_rate` MUST satisfy 0 ≤ `tu_decay_rate` ≤ 0.01, at genesis and on every update ([[MOD-TD-MSG-4]](#mod-td-msg-4-update-module-parameters)). The index half-life in epochs is ln 2 / −ln(1 − `tu_decay_rate`); the default 0.001 with a one-day epoch gives about 693 days.
- A governance change of `tu_decay_rate` is **prospective only**: it is applied at step (4) of the next boundary and first affects the decline that follows. The index path already elapsed MUST NOT be recomputed: past mints, scores, and fiat-fixed slash debts are unaffected; only the future decline steepens or flattens.
- The price of one trust unit in [[ref: native denom]] is derived from the oracle: `price_tu_in_native_denom(t) = tu_peg_value(t) / P(t)`, where `P(t)` is the current price of one base unit of [[ref: native denom]] in minor units of the [[ref: main fiat currency]], derived from the genesis exchange rate entry `xr` of [[XRG]](#xrg-genesis-exchange-rate) (base (FIAT, `main_fiat_currency`), quote (COIN, native denom): `xr.rate` base units of native denom per minor unit of fiat, scaled by `xr.rate_scale`): `P(t)` = 10^`xr.rate_scale` / `xr.rate`, computed at the ledger precision. It is not obtained through [Get Price](#mod-xr-qry-3-get-price), which converts whole amounts in the stored direction and rounds them down to base units (the price of one base unit of native denom would round to 0). If `xr` is disabled or expired, minting and repayment operations MUST abort.
- **Ledger precision.** `tu_peg_value`, every `tu` and `fiat_cost` balance, and every amount derived from them (minted, slashed, restored) are decimals with exactly 18 fractional digits: the **ledger precision**. Every operation that produces such an amount rounds down to the ledger precision; an amount that rounds to 0 is 0. A fraction of a trust unit is an ordinary balance (at the genesis peg, a deposit-bound amount worth 0.15 units of [[ref: main fiat currency]], 15 minor units of a two-decimal currency, mints 0.15 trust units) and is slashed like any other. Implementations MUST use 128-bit or arbitrary-precision decimal arithmetic: raw balances grow as the index declines (~×1.44/year at the default `tu_decay_rate`). A redenomination MAY be performed at a chain upgrade.
- **Native denom and pricing-coin amounts.** Amounts in [[ref: native denom]] or in a pricing coin are integers of base units. An amount a method derives by a multiplication, a division or a conversion (a deposit-bound portion, a Verifiable User Agent reward, a half of an escrowed deposit) is rounded down to an integer; when an amount is split into parts, every part but the last is rounded down and the last part takes the remainder, so that the parts sum to the whole: in [[MOD-AC-MSG-3-3]](#mod-ac-msg-3-3-validate-onboarding-execution) the validator's half of the escrowed deposit is rounded down and the applicant's half takes the remainder; in [[MOD-AC-MSG-17-4]](#mod-ac-msg-17-4-settle-exchange-fees-execution) the deposit-bound portion of a share is rounded down and the part transferred to the payee takes the remainder.

#### [MOD-TD-MSG-1] Mint Trust Units

This method credits [[ref: trust units]] to the [[ref: trust deposit]] of a specific [[ref: corporation]] in exchange for a deposit-bound [[ref: native denom]] amount, and routes that amount to the [[ref: distribution pool]].

Only the modules that require trust deposit manipulation CAN call this method (it is not directly executable by an [[ref: account]]). Callers MUST only invoke it for amounts that are **final**: escrowed amounts of PENDING onboarding processes MUST NOT be minted (they are minted at validation time, or refunded on cancellation — see [[MOD-AC-MSG-3]](#mod-ac-msg-3-validate-onboarding) and [[MOD-AC-MSG-6]](#mod-ac-msg-6-withdraw-onboarding-request)).

##### [MOD-TD-MSG-1-1] Mint Trust Units method parameters

- `vs_id` (uint64), `schema_id` (uint64), `role` (AccreditationRole) (*mandatory*): the participation the mint is attributed to, that is the [ParticipationTrustDeposit](#participationtrustdeposit) `ParticipationTrustDeposit[(vs_id, schema_id, role)]`, created with an empty ledger (`slash_count` 0, `excluded` false) and no entries when it does not exist (a party acting under an OPEN or CREDENTIAL mode without an entry). The [[ref: trust deposit]] credited is that of the corporation that owns `vs_id`: the method takes no corporation as a parameter.
- `source_account` (account) (*mandatory*): account funding the mint (the payer's [[ref: funding account]], or the escrow account at validation time).
- `amount` (number) (*mandatory*): deposit-bound amount, in [[ref: native denom]].

##### [MOD-TD-MSG-1-2] Mint Trust Units precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-TD-MSG-1-2-1] Mint Trust Units basic checks

- if a mandatory parameter is not present, [[ref: transaction]] MUST abort.
- `amount` MUST be strictly positive.
- `VerifiableService[vs_id]` MUST exist, else [[ref: transaction]] MUST abort. Let `corporation_id` be its `corporation_id`: the method derives the corporation from the participation, so that a mint cannot be credited to another corporation than the owner of the service entry.
- neither `TrustDeposit[corporation_id]` (if it exists) nor `ParticipationTrustDeposit[(vs_id, schema_id, role)]` (if it exists) MAY be [[ref: barred]] (`unrepaid_slash` > 0 or `excluded`), else [[ref: transaction]] MUST abort: no trust units are minted to a barred participation or corporation.
- the exchange rate entry of [[XRG]](#xrg-genesis-exchange-rate) MUST be enabled and not expired ([Trust Unit Index](#trust-unit-index)), else [[ref: transaction]] MUST abort.

###### [MOD-TD-MSG-1-2-2] Mint Trust Units fee checks

- `source_account` MUST have `amount` in its [[ref: account]], else [[ref: transaction]] MUST abort.

##### [MOD-TD-MSG-1-3] Mint Trust Units execution of the method

If all precondition checks passed, method is executed in a [[ref: transaction]].

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- if a `TrustDeposit` entry `td` whose `td.corporation_id` equals `corporation_id` does not exist, create entry `td`:
  - set `td.corporation_id` to `corporation_id`;
  - set `td.tu`, `td.fiat_cost`, `td.unrepaid_slash`, `td.unrepaid_fiat` and `td.slash_count` to 0 and `td.excluded` to false;
- calculate `minted_fiat` = `amount` × `P(now)`, at the ledger precision — the [[ref: main fiat currency]] cost of this mint, in minor units.
- calculate `minted_tu` = `minted_fiat` / `tu_peg_value(now)`, rounded down to the ledger precision ([Trust Unit Index](#trust-unit-index)) (equivalently `amount` / `price_tu_in_native_denom(now)`).
- set `td.tu` to `td.tu` + `minted_tu`; set `td.fiat_cost` to `td.fiat_cost` + `minted_fiat`.
- let `d` be `ParticipationTrustDeposit[(vs_id, schema_id, role)]`, created with `tu`, `fiat_cost`, `unrepaid_slash`, `unrepaid_fiat` and `slash_count` at 0, `excluded` false and an empty `accreditation_ids` if it does not exist; set `d.tu` to `d.tu` + `minted_tu`; set `d.fiat_cost` to `d.fiat_cost` + `minted_fiat`.
- transfer `amount` from `source_account` to the [[ref: distribution pool]] account.
- emit an event carrying `corporation_id`, the participation key (`vs_id`, `schema_id`, `role`), `amount`, `minted_tu`, `minted_fiat` and the `tu_peg_value` applied: the method is a module call, and no message carries these values.
- return `minted_tu` and `minted_fiat` to the calling module.

:::note
There is no negative adjustment path: trust units are never un-minted. Refunds only exist at the escrow level, **before** minting (Option: mint-at-validation). Trust units only decrease through slashing.
:::

#### [MOD-TD-MSG-2] Void

#### [MOD-TD-MSG-3] Void

#### [MOD-TD-MSG-4] Update Module Parameters

Update Module Parameters.

Can only be executed through a [[ref: governance proposal]].

##### [MOD-TD-MSG-4-1] Update Module Parameters parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `params` (KeySet<String, String>): the parameters to update and their values.

##### [MOD-TD-MSG-4-2] Update Module Parameters precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-TD-MSG-4-2-1] Update Module Parameters basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `params`: size of `params` MUST be greater than 0. For each `param` <`key`, `value`>, `key` MUST be one of the Trust Deposit and Trust Unit Index, Native denom and Network fees parameters of [[GLO]](#glo-global-variables), else abort: a module changes its own groups only, and no message changes the immutable parameters nor the Network governance group ([GlobalVariables](#globalvariables)).
- `tu_peg_value_genesis`, `main_fiat_currency`, `epoch_length` and `vna_total_supply`, immutable, MUST be refused ([GlobalVariables](#globalvariables)): the index only moves through decay, and the other three would re-denominate or re-index everything.
- `network_gas_price` and `max_gas_per_msg_type`, if updated, take effect as stated by [[NET-FEE-1]](#net-fee-1-network-gas-price) and [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions).
- ranges, else abort: `trust_deposit_rate` and `vua_reward_rate` in [0, 1]; `tu_decay_rate` in [0, 0.01] (at 0.01 per epoch the index half-life is about 69 epochs; above it the index would round to 0 at the ledger precision within a few hundred epochs, and every mint would then divide by zero); `network_gas_price` > 0; every value of `max_gas_per_msg_type` > 0.
- an update of `tu_decay_rate` MUST be applied prospectively, at step (4) of the next epoch boundary (see [Trust Unit Index](#trust-unit-index)).

###### [MOD-TD-MSG-4-2-2] Update Module Parameters fee checks

provided transaction fees MUST be sufficient for execution

##### [MOD-TD-MSG-4-3] Update Module Parameters execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

for each parameter `param` <`key`, `value`> in `params`:

- update parameter set value = `value` where key = `key`.

A new value of `tu_decay_rate` is not written to `GlobalVariables.tu_decay_rate` by this method: it is stored as the module's pending rate and written at step (4) of the next epoch boundary ([Trust Unit Index](#trust-unit-index)), so that the decline of step (3) never reads an unapplied value.

#### [MOD-TD-MSG-5] Slash Trust Deposit

This method is used by the network governance authority to **globally slash** the trust deposit of a [[ref: corporation]], under the rules of the [[ref: NGF]].

This method can only be called by a [[ref: governance proposal]]. Slashing removes [[ref: trust units]] from the corporation's [[ref: trust deposit]] and records a debt denominated in [[ref: main fiat currency]], equal to their **mint-time cost basis** — what was originally paid for them, not their decayed value: reputation decays, **liabilities do not** (misbehavior against the network costs the same whether the deposit was funded yesterday or a year ago). A slashed corporation MUST repay the debt ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)) in order to continue to use the services provided by the VPR: while the debt is unrepaid the corporation is [[ref: barred]], none of its entries is active and no trust units can be minted to its deposit. Network governance MAY also exclude the corporation (`exclude`): it then stays barred after repayment until the exclusion is lifted ([[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion)), and everything it issued or validated resolves as untrusted while the exclusion stands ([[ref: VT spec]]).

The parts of the trust deposit, the [ParticipationTrustDeposit](#participationtrustdeposit) entries, are not touched: a network slash takes a fraction of what the trust deposit currently holds, after any ecosystem slash, and the corporation repays it in one payment. For ecosystem slash, see [Slash Participation Trust Deposit](#mod-ac-msg-12-slash-participation-trust-deposit).

##### [MOD-TD-MSG-5-1] Slash Trust Deposit method parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `corporation_id` (uint64) (*mandatory*): id of the corporation we want to slash.
- `percent` (decimal) (*mandatory*): the fraction of the corporation's [[ref: trust deposit]] to slash, greater than 0 and at most 1.
- `exclude` (boolean) (*mandatory*): the network's decision to exclude the corporation in addition to the debt: true withdraws trust from everything the corporation issued or validated ([[ref: VT spec]]) and bars it until network governance lifts it ([[MOD-TD-MSG-8]](#mod-td-msg-8-set-corporation-exclusion)); false bars it until the debt is repaid only. A later slash with false does not clear an earlier exclusion.

##### [MOD-TD-MSG-5-2] Slash Trust Deposit precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-TD-MSG-5-2-1] Slash Trust Deposit basic checks

if any of these conditions is not satisfied, [[ref: transaction]] MUST abort.

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `percent` MUST be greater than 0 and lower or equal to 1.
- `TrustDeposit` entry `td` whose `td.corporation_id` equals the supplied `corporation_id` MUST exist, and `td.tu` MUST be greater than 0.

###### [MOD-TD-MSG-5-2-2] Slash Trust Deposit fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]], else [[ref: transaction]] MUST abort.

##### [MOD-TD-MSG-5-3] Slash Trust Deposit execution of the method

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp.
- load the `TrustDeposit` entry `td` whose `td.corporation_id` equals the supplied `corporation_id`.
- calculate `tu_amount` = `td.tu` × `percent`, rounded down to the ledger precision ([Trust Unit Index](#trust-unit-index)): the amount of trust units removed; if it is 0, abort. With `percent` = 1, `tu_amount` equals `td.tu` exactly.
- calculate `fiat_amount` = `td.fiat_cost` × `tu_amount` / `td.tu`, rounded down to the ledger precision: the mint-time cost basis of the removed units; with `percent` = 1, `fiat_amount` equals `td.fiat_cost` exactly.
- set `td.tu` to `td.tu` - `tu_amount`; set `td.fiat_cost` to `td.fiat_cost` - `fiat_amount`.
- set `td.unrepaid_slash` to `td.unrepaid_slash` + `tu_amount`; set `td.unrepaid_fiat` to `td.unrepaid_fiat` + `fiat_amount`; set `td.slash_count` to `td.slash_count` + 1; if `exclude` is true, set `td.excluded` to true. The `ParticipationTrustDeposit` entries of the corporation are not touched.
- emit an event carrying `corporation_id`, `tu_amount`, `fiat_amount`, `exclude` and `now`.


:::note
Nothing is burned here: [[ref: trust units]] are not a token. The economic penalty is the loss of trust score plus the cost-basis repayment debt — which, because the peg only declines, is always at least (and typically more than) the slashed units' current value.
:::

#### [MOD-TD-MSG-6] Repay Slash

- Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`.
- `corporation` CAN execute this method alone through a group proposal, so that a corporation can always repay, whatever its delegates and their spend limits.

It repays a slash debt: the debt of one of the corporation's participations (an ecosystem slash, [[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)) or its network debt ([[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit)). Repayment is made in [[ref: native denom]] worth the debt's mint-time cost basis (`unrepaid_fiat`) at current rates, routed to the [[ref: distribution pool]]; the slashed trust units and their cost basis are restored to the [ParticipationTrustDeposit](#participationtrustdeposit) entry, or to the [TrustDeposit](#trustdeposit) for a network debt, and the debt is cleared; the slash count and any exclusion stay. No trust units are minted. A debt is repaid in full in one message, successive unrepaid slashes having accumulated into it; partial repayment (installments) is a candidate for a later version.

##### [MOD-TD-MSG-6-1] Repay Slash method parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `vs_id` (uint64), `schema_id` (uint64), `role` (AccreditationRole) (*conditional*): the participation whose debt is repaid, `ParticipationTrustDeposit[(vs_id, schema_id, role)]`; all three present, or none to repay the corporation's network debt.

##### [MOD-TD-MSG-6-2] Repay Slash precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-TD-MSG-6-2-1] Repay Slash basic checks

if any of these conditions is not satisfied, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`, and no delegate spend limit applies, the corporation spending its own funds; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- if `vs_id` is given: `d` = `ParticipationTrustDeposit[(vs_id, schema_id, role)]` MUST exist, `VerifiableService[vs_id].corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), and `d.unrepaid_slash` MUST be greater than 0; else: `td` = `TrustDeposit[co.id]` MUST exist, with `td.unrepaid_slash` greater than 0. Let `debt_tu` and `debt_fiat` be the `unrepaid_slash` and `unrepaid_fiat` of that entry.
- the exchange rate entry of [[XRG]](#xrg-genesis-exchange-rate) MUST be enabled and not expired ([Trust Unit Index](#trust-unit-index)).

###### [MOD-TD-MSG-6-2-2] Repay Slash fee checks

- Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]];
- calculate `repay_amount` = `debt_fiat` / `P(now)`, rounded up to an integer number of [[ref: native denom]] base units, where `P(now)` is the price defined in [Trust Unit Index](#trust-unit-index). The [[ref: funding account]] of `co` MUST cover `repay_amount` ([[FUND-CHECK-1]](#fund-check-1-debit)), else [[ref: transaction]] MUST abort. On the delegate path `repay_amount` is the consumed amount of the message, counted against the delegate's spend limit ([[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks) step 3).

##### [MOD-TD-MSG-6-3] Repay Slash execution of the method

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp.
- calculate `repay_amount` as in fee checks.
- if `repay_amount` is greater than 0, debit it from `co` per [[FUND-CHECK-1]](#fund-check-1-debit) and transfer it to the [[ref: distribution pool]] account. It is 0 only for a debt whose cost basis is 0: the message is still needed to clear the debt, and transfers nothing.
- if `vs_id` is given: set `d.tu` to `d.tu` + `debt_tu`; set `d.fiat_cost` to `d.fiat_cost` + `debt_fiat`; set `d.unrepaid_slash` and `d.unrepaid_fiat` to 0; for the `TrustDeposit` entry `td` of `co`: set `td.tu` to `td.tu` + `debt_tu`; set `td.fiat_cost` to `td.fiat_cost` + `debt_fiat`.
- else: set `td.tu` to `td.tu` + `debt_tu`; set `td.fiat_cost` to `td.fiat_cost` + `debt_fiat`; set `td.unrepaid_slash` and `td.unrepaid_fiat` to 0.
- if `vs_id` is given, apply [[BAR-CHECK-2]](#bar-check-2-maintenance) to `d`: the participation leaves the list of its corporation unless it is excluded.
- emit an event carrying `co.id`, the participation key when given, `debt_tu`, `debt_fiat` and `now`.

#### [MOD-TD-MSG-7] Record Ecosystem Slash

Removes [[ref: trust units]] slashed by [[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit) from the corporation's [[ref: trust deposit]] and records the debt, and the exclusion when decided, on the participation's [ParticipationTrustDeposit](#participationtrustdeposit). This method can only be called by the accreditation module.

:::warning
Make sure to **properly protect access to the execution of this method** else it may lead to very destructive actions.
:::

##### [MOD-TD-MSG-7-1] Record Ecosystem Slash method parameters

- `vs_id` (uint64), `schema_id` (uint64), `role` (AccreditationRole) (*mandatory*): the slashed participation, `ParticipationTrustDeposit[(vs_id, schema_id, role)]`. The [[ref: trust deposit]] debited is that of the corporation that owns `vs_id`: the method takes no corporation as a parameter.
- `tu_amount` (decimal) (*mandatory*): amount of [[ref: trust units]] removed.
- `fiat_amount` (decimal) (*mandatory*): cost basis of the removed trust units, in [[ref: main fiat currency]], as computed by the caller.
- `exclude` (boolean) (*mandatory*): whether the participation is excluded as well ([[MOD-AC-MSG-12]](#mod-ac-msg-12-slash-participation-trust-deposit)).

##### [MOD-TD-MSG-7-2] Record Ecosystem Slash precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-TD-MSG-7-2-1] Record Ecosystem Slash basic checks

if any of these conditions is not satisfied, [[ref: transaction]] MUST abort.

- `VerifiableService[vs_id]` MUST exist. Let `corporation_id` be its `corporation_id`: the method derives the corporation from the participation, so that the trust units cannot be taken from another corporation than the owner of the service entry.
- `tu_amount` must be > 0 and `fiat_amount` must be ≥ 0. `fiat_amount` is 0 when the cost basis of the removed trust units rounds to 0: the debt is then recorded with `unrepaid_fiat` = 0, the participation is barred all the same (`unrepaid_slash` > 0), and [[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash) clears it with no transfer.
- `TrustDeposit` entry `td` whose `td.corporation_id` equals `corporation_id` MUST exist, with `td.tu` ≥ `tu_amount`, `td.fiat_cost` ≥ `fiat_amount` and `td.unrepaid_slash` = 0 (no open network debt).
- the deposit `d` = `ParticipationTrustDeposit[(vs_id, schema_id, role)]` MUST exist, with `d.tu` ≥ `tu_amount` and `d.fiat_cost` ≥ `fiat_amount`.

###### [MOD-TD-MSG-7-2-2] Record Ecosystem Slash fee checks

Fee payer running the [[ref: transaction]] MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]] else [[ref: transaction]] MUST abort.

##### [MOD-TD-MSG-7-3] Record Ecosystem Slash execution of the method

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp.
- set `td.tu` to `td.tu` - `tu_amount`; set `td.fiat_cost` to `td.fiat_cost` - `fiat_amount`.
- set `d.tu` to `d.tu` - `tu_amount`; set `d.fiat_cost` to `d.fiat_cost` - `fiat_amount`; set `d.unrepaid_slash` to `d.unrepaid_slash` + `tu_amount`; set `d.unrepaid_fiat` to `d.unrepaid_fiat` + `fiat_amount`; set `d.slash_count` to `d.slash_count` + 1; if `exclude` is true, set `d.excluded` to true.
- apply [[BAR-CHECK-2]](#bar-check-2-maintenance) to `d`: the participation is now barred.

The method emits no event of its own: the event of the calling method ([[MOD-AC-MSG-12-3]](#mod-ac-msg-12-3-slash-participation-trust-deposit-execution)) carries the deposit key, the trust units removed, the debt and the exclusion.

#### [MOD-TD-MSG-8] Set Corporation Exclusion

This method can only be called by a [[ref: governance proposal]]. It sets or lifts the exclusion of a [[ref: corporation]] (`TrustDeposit.excluded`). With `excluded` true, the network withdraws trust from the corporation without slashing it: the corporation is [[ref: barred]], none of its entries is active, and everything it issued or validated resolves as untrusted while the exclusion stands ([[ref: VT spec]]); a network slash ([[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit)) sets the same flag while also taking trust units. With `excluded` false, it lifts an exclusion set by a slash or by this method: the network's decision that the corporation may take part again. A slash itself is not undone: the corporation stays barred while its debt is unrepaid ([[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash)), and `slash_count` keeps its value.

##### [MOD-TD-MSG-8-1] Set Corporation Exclusion method parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `corporation_id` (uint64) (*mandatory*): id of the corporation.
- `excluded` (boolean) (*mandatory*): the new value of the flag.

##### [MOD-TD-MSG-8-2] Set Corporation Exclusion precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-TD-MSG-8-2-1] Set Corporation Exclusion basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `Corporation[corporation_id]` MUST exist, else abort. If the `TrustDeposit` entry `td` whose `td.corporation_id` equals `corporation_id` exists, `td.excluded` MUST differ from `excluded`, else abort (nothing to change); if it does not exist, `excluded` MUST be true, else abort.

###### [MOD-TD-MSG-8-2-2] Set Corporation Exclusion fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]], else [[ref: transaction]] MUST abort.

##### [MOD-TD-MSG-8-3] Set Corporation Exclusion execution of the method

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- if `td` does not exist, create it with `tu`, `fiat_cost`, `unrepaid_slash`, `unrepaid_fiat` and `slash_count` at 0 and `excluded` false.
- set `td.excluded` to `excluded`.

The method MUST emit an event carrying `corporation_id`, `excluded` and the current timestamp.

#### [MOD-TD-QRY-1] Get Trust Deposit

Any [[ref: account]] CAN run this [[ref: query]]. As this method does not modify data, it does not require a [[ref: transaction]].

##### [MOD-TD-QRY-1-1] Get Trust Deposit query parameters

- `corporation_id` (uint64) (*mandatory*): id of the [[ref: corporation]] for which we want to get the [[ref: trust deposit]] value.

##### [MOD-TD-QRY-1-2] Get Trust Deposit query checks

If any of these checks fail, [[ref: query]] MUST fail.

- `corporation_id` must be a valid uint64.

##### [MOD-TD-QRY-1-3] Get Trust Deposit execution of the query

Return the `TrustDeposit` entry whose `corporation_id` equals the supplied `corporation_id`, if any, together with the current `tu_peg_value` (so consumers can derive the fiat score `tu × tu_peg_value`). If no entry exists, return not found.

#### [MOD-TD-QRY-2] List Module Parameters

Anyone CAN run this [[ref: query]].

##### [MOD-TD-QRY-2-2] List Module Parameters parameters and query checks

##### [MOD-TD-QRY-2-3] List Module Parameters execution of the query

Return the list of the existing parameters and their values.

##### [MOD-TD-QRY-2-4] List Module Parameters API result example

```json
{
  "params": {
    "key1": "value1",
    "key2": "value2",
    ...
    ...
  }
}
```

#### [MOD-TD-QRY-3] Get Network Gas Price

Anyone CAN run this [[ref: query]]. Clients use it to compute the fee of a transaction ([[NET-FEE-2]](#net-fee-2-required-fee)).

##### [MOD-TD-QRY-3-1] Get Network Gas Price parameters

None.

##### [MOD-TD-QRY-3-3] Get Network Gas Price execution of the query

Return:

- `network_gas_price` (decimal): `GlobalVariables.network_gas_price`, in [[ref: main fiat currency]] per unit of gas;
- `network_gas_price_native` (decimal): the price of one unit of gas in [[ref: native denom]] base units for the current [[ref: epoch]] ([[NET-FEE-1]](#net-fee-1-network-gas-price));
- `epoch` (number): the current epoch number, and `epoch_ends` (timestamp): the start of the next epoch, after which `network_gas_price_native` may change;
- `max_gas_per_msg_type` (map<string, number>): `GlobalVariables.max_gas_per_msg_type`.

#### [MOD-TD-QRY-4] Get Participation Trust Deposit

Any [[ref: account]] CAN run this [[ref: query]].

##### [MOD-TD-QRY-4-1] Get Participation Trust Deposit query parameters

- `vs_id` (uint64), `schema_id` (uint64), `role` (AccreditationRole) (*mandatory*): the participation; the corporation of the deposit is the owner of `vs_id`.

##### [MOD-TD-QRY-4-2] Get Participation Trust Deposit query checks

- `vs_id` and `schema_id` MUST be valid uint64, `role` a valid AccreditationRole.

##### [MOD-TD-QRY-4-3] Get Participation Trust Deposit execution of the query

Return the [ParticipationTrustDeposit](#participationtrustdeposit) entry `ParticipationTrustDeposit[(vs_id, schema_id, role)]`, if any, with the current `tu_peg_value`. If no entry exists, return not found.

#### [MOD-TD-QRY-5] Get Ecosystem Bar

Any [[ref: account]] CAN run this [[ref: query]].

##### [MOD-TD-QRY-5-1] Get Ecosystem Bar query parameters

- `ecosystem_id` (uint64) (*mandatory*) and `corporation_id` (uint64) (*mandatory*): the key of the entry.

##### [MOD-TD-QRY-5-2] Get Ecosystem Bar query checks

- `ecosystem_id` and `corporation_id` MUST be valid uint64.

##### [MOD-TD-QRY-5-3] Get Ecosystem Bar execution of the query

Return the [EcosystemBar](#ecosystembar) entry `EcosystemBar[(ecosystem_id, corporation_id)]`, or not found: the corporation then has no barred participation in the ecosystem. The keys it lists are those to pass to [[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash) or to have lifted by [[MOD-AC-MSG-13]](#mod-ac-msg-13-set-participation-exclusion).

### Network Fees

#### Network Fees Overview

*This section is non-normative.*

Every [[ref: transaction]] pays [[ref: network fees]] in [[ref: native denom]], and all of them flow into the [[ref: distribution pool]]. The VPR is a council-run proof-of-authority network whose validators are paid budgets from that pool ([[DIST-1]](#dist-1-epoch-payout-order)): validators do not compete on fees, so there is neither a fee market nor a validator-local price. The price of gas is a network parameter expressed in the [[ref: main fiat currency]] and converted into [[ref: native denom]] once per [[ref: epoch]]. Three consequences follow. The cost of a message is constant in fiat for a whole epoch and identical for every validator and every block, which lets corporations and their sponsors budget in fiat. The fee a transaction carries is a **maximum**: the network deducts the required fee and never the declared excess, so a client can sign generously and pay exactly. And because the price is fixed, the only lever left to the payer of a fee is the gas limit, which is why fee-granted transactions are capped per message type.

#### [NET-FEE-1] Network Gas Price

- `GlobalVariables.network_gas_price` is the price of one unit of gas in [[ref: main fiat currency]].
- The module maintains the derived state `network_gas_price_native`, the price of one unit of gas in [[ref: native denom]] base units for the current [[ref: epoch]], computed as `network_gas_price × rate / 10^rate_scale` from the `ExchangeRate` entry with base (FIAT, `main_fiat_currency`) and quote (COIN, [[ref: native denom]]) required by [[XRG]](#xrg-genesis-exchange-rate). Implementations MUST use 128-bit or arbitrary-precision decimal arithmetic: the price of one unit of gas is a small fraction of one base unit.
- At the first genesis of the chain, `network_gas_price_native` MUST be computed from the genesis values of `network_gas_price` and of that `ExchangeRate` entry. A genesis produced by exporting the state of a running chain MUST carry the exported `network_gas_price_native` unchanged, with the epoch state of [[TUG]](#tug-genesis-trust-unit-index): recomputing it would change the price inside an epoch and escape the clamp below. The genesis state MUST therefore define `GlobalVariables.main_fiat_currency`, `GlobalVariables.network_gas_price` and the exchange rate between the main fiat currency and the native denom: without them no transaction fee can be computed and no transaction can be executed.
- In the boundary block of each epoch, as step (5) of the boundary sequence defined in [Trust Unit Index](#trust-unit-index), `network_gas_price_native` MUST be recomputed for the next epoch. If no enabled, non-expired exchange rate is available at that moment, the last stored rate MUST be used even if expired: unlike minting and repayment, fee computation never aborts for lack of a rate, so that the chain, and the exchange-rate update transaction itself, keep working.
- The recomputed `network_gas_price_native` MUST NOT exceed twice, nor fall below half of, the value of the ending epoch: a larger move is clamped to that bound and reaches its target over successive boundaries. The clamp is a second guard behind the oracle's `max_deviation_bps`: a wrong push (a unit mistake, for instance) can at worst double the price of gas for one epoch, which keeps the corrective push and the council's votes affordable. It does not apply to the first computation at genesis.
- Within an epoch `network_gas_price_native` MUST NOT change. A governance change of `network_gas_price` takes effect at the next boundary.
- The current values are returned by [[MOD-TD-QRY-3]](#mod-td-qry-3-get-network-gas-price).

#### [NET-FEE-2] Required Fee

- The required fee of a transaction is `required_fee` = `gas_limit × network_gas_price_native`, rounded up to an integer number of [[ref: native denom]] base units. Network fees MUST be paid in [[ref: native denom]] only.
- A transaction whose declared fee is lower than `required_fee` MUST be refused at mempool admission by every validator. Validators MUST NOT apply a local minimum gas price, whether higher or lower: the [[ref: network gas price]] is the only price.
- **Every transaction of a block pays its fee.** A transaction from which `required_fee` is not deducted when it executes in its block, for any reason, MUST NOT be included in a block, and validators MUST reject a block that contains one. The reasons include a declared fee lower than `required_fee` (the price rose at an [[ref: epoch]] boundary after the transaction was admitted, for instance), a fee payer whose balance no longer covers the fee, an allowance or a sponsor that no longer accepts the draw, the gas cap of [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions), and any check that refuses the transaction before its fee is taken. Admission to the mempool does not settle it: an earlier transaction of the same block can empty the account, the allowance or the sponsor that a later one counts on, so the transactions of a block are checked in their order, with the effects of the earlier ones. Such a transaction is left out, with nothing deducted and no record on the ledger, and its sender submits it again. The fee checks that each method states (the fee payer covers the [[ref: estimated transaction fees]]) are this rule: a transaction that fails them is not in a block.
- The declared fee is a **maximum**. The amount deducted from the fee payer MUST be `required_fee`; the declared excess MUST NOT be deducted. The fee payer is the transaction's signer, or the fee `granter` it names when the corresponding allowance accepts the draw ([[AUTHZ-CHECK-2]](#authz-check-2-fee-grant-checks), [[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks)), or that granter's sponsor under the sponsored-fees rule of the [Delegation Module](#delegation-module).
- The fee is deducted before execution. A transaction whose messages fail after that still pays `required_fee`, and it is a valid transaction of its block. Gas declared but not used is not refunded; a refund of unused gas for successful transactions MAY be introduced in a later version.
- The whole fee is routed to the [[ref: distribution pool]].

> Realization: the standard fee decorator deducts the fee returned by its fee checker; a VPR fee checker returns `required_fee` after verifying that the declared fee covers it, in both admission and execution modes. Simulation is unaffected. The rule on blocks is realized where a validator builds a proposal and where it votes on one (`PrepareProposal` and `ProcessProposal` in the Cosmos SDK): the candidate transactions are run in order, messages included, and one whose fee is not deducted is left out of the proposal, or makes the proposal rejected. This replaces the validator-local minimum-gas-prices configuration, which MUST be ignored. Changing the fee checker is consensus-breaking and ships with a chain upgrade.

#### [NET-FEE-3] Gas Cap for Fee-Granted Transactions

When the account paying the fee is not the transaction's signer (whatever the granter: a delegate fee grant per [[AUTHZ-CHECK-2]](#authz-check-2-fee-grant-checks), the VS account allowance per [[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks), a sponsorship, or any other `x/feegrant` allowance, between ordinary accounts included), the transaction's `gas_limit` MUST NOT exceed the sum, over the messages it carries, of `GlobalVariables.max_gas_per_msg_type[type URL of the message]`, a message type absent from the map counting as 0. Otherwise the fee draw MUST be refused, with nothing deducted: the transaction is refused at admission and is not included in a block ([[NET-FEE-2]](#net-fee-2-required-fee)). Transactions paid by their own signer are not subject to this cap.

A change of `max_gas_per_msg_type` by [[ref: governance proposal]] applies to the transactions admitted after the proposal executes. The sponsorship allowance of [[MOD-DE-MSG-10]](#mod-de-msg-10-grant-sponsorship) keeps the key set of the map as it was when the allowance was granted: a message type added later is sponsored only after a re-grant.

> Rationale: with a fixed network gas price, the gas limit is the only part of the fee a grantee controls. The cap bounds what any grantee can draw from a corporation's account to `max_gas × network_gas_price_native` per message, whatever caps the corporation set or forgot to set on its own grants, which protects it from a misconfigured front end or a compromised delegate or VS account key. The per-period budgets of the fee grants bound the volume; this rule bounds the unit.

#### Client guidance

*This section is non-normative.*

A client estimates gas by simulation, applies its usual gas adjustment, reads `network_gas_price_native` through [[MOD-TD-QRY-3]](#mod-td-qry-3-get-network-gas-price) and signs `fee = gas_limit × network_gas_price_native`. Within an epoch the required fee does not move. A transaction signed just before a boundary and not yet in a block when the price rises is left out of every block, with nothing deducted and no failed transaction on the ledger: the client sees that it was not included and submits it again; a client can sign with a small margin to avoid even that, since the excess is never deducted, and the exchange-rate authorization bounds how far the rate can move within an epoch. Wallets should display the signed fee as a maximum. A fee-granted client keeps `gas_limit` under the sum of the caps of [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions) for the messages it batches.

### Distribution Module

#### Distribution Overview

*This section is non-normative.*

All deposit-bound [[ref: native denom]] (see [[MOD-TD-MSG-1]](#mod-td-msg-1-mint-trust-units)) and all [[ref: network fees]] (see [Network Fees](#network-fees)) flow into a single [[ref: distribution pool]]. At each [[ref: epoch]] boundary the pool is paid out in a fixed order — budgets first, then a capped yield, then **the residual is burned**. Structural sell pressure is therefore **bounded by construction** (operating budgets plus a capped yield), while the burn is the elastic residual that grows automatically with adoption. Because budgets and the burn are fiat-denominated, the burn is **self-damping** (price up → fewer tokens burned) and **countercyclical** (price down → more tokens burned).

#### [DIST-1] Epoch payout order

In the boundary block of each [[ref: epoch]], at step (2) of the boundary sequence defined in [Trust Unit Index](#trust-unit-index), the [[ref: distribution pool]] balance MUST be paid out in the following order. Epochs during which no block was produced are not paid: the pool carries over. Fiat-denominated amounts are converted to [[ref: native denom]] at the current oracle rate ([Get Price](#mod-xr-qry-3-get-price)); if no valid rate is available, the payout of that epoch is skipped: its budgets are not paid later, the pool carries over, and the next boundary pays one epoch's budgets as usual.

1. **Validators** — each validator node of the set receives `validator_node_budget` (in [[ref: main fiat currency]], oracle-converted), **docked by uptime**. The KPI is the node's signed-block ratio over the elapsed epoch, objective and oracle-free: the number of blocks of the epoch whose last commit carries the validator's signature (a precommit for the block or a nil precommit, as x/slashing counts them: only an absent signature is a block not signed), counted by the module block by block (not read from the sliding window of x/slashing), divided by the number of blocks of the epoch during which the validator was a member of the validator set as the council decided it ([GOV-2](#network-governance)). The blocks during which a member is out of the active set because it is jailed, for downtime or otherwise, count in that number as blocks it did not sign: being jailed does not shorten the period a validator is measured over. A validator that the council added or removed during the epoch is measured over the blocks of its membership, and its budget is pro-rated to that share of the epoch; one that was a member for no block receives nothing. The payment goes to the validator's operator account.
   - ratio ≥ `validator_target_uptime`: full payment;
   - `validator_min_uptime` ≤ ratio < `validator_target_uptime`: linear pro-ration between zero and full payment;
   - ratio < `validator_min_uptime`: zero.
   Docked amounts remain in the pool (they join the burn residual). Persistent under-performance escalates to the council's governance processes (term review) — separate from payment docking.

   The ratio measures the participation of a validator in the blocks that were produced. It does not measure the availability of the network: a halt produces no block and counts against nobody, whichever validators caused it. It relies on the proposer of each block including the precommits it received: a proposer that leaves some out lowers the ratio of the validators concerned, which shows when their absences are compared proposer by proposer. And since a nil precommit counts as a signature, a validator that votes nil on every block is paid. Halts, such proposers and such voters are matters for the council's term review, not for payment docking.
2. **Council treasury** — `council_budget` (oracle-converted), paid to `GlobalVariables.council_account`.
3. **Foundation treasury** — `foundation_budget` (oracle-converted), paid to `GlobalVariables.foundation_account`.
4. **Bonded token holders** — a **capped, fee-funded, pro-rata** yield: it accrues only to [[ref: native denom]] bonded through the bonding mechanism of [[DIST-2]](#dist-2-bonding) (subject to `unbonding_period`), pro-rata to each holder's time-weighted bonded amount over the closed epoch (as tracked by a stake-seconds accumulator, so that bonding just before the boundary earns nothing), and hard-capped: a holder's cap for the epoch is its time-weighted bonded amount × `vna_holder_max_yield_rate` × `epoch_length` / 365 days (linear pro-rata of the yearly rate, no compounding, no oracle needed). Per epoch, the payout equals min(pool remainder after budgets, sum of per-holder caps), distributed pro-rata to those amounts; the excess joins the residual. This item applies only while `GlobalVariables.bonding_enabled` is true; otherwise it is skipped and the remainder is burned.
5. **Residual → burned.** Whatever remains after 1–4 MUST be burned. Burn is not a parameter: it is the automatic pool residual.

The [[ref: native denom]] supply is `GlobalVariables.vna_total_supply` at the first genesis of the chain: a first genesis whose native denom balances do not sum to it is invalid, and so is an exported genesis whose balances sum to more. Native denom MUST NOT be minted after network launch; the supply is strictly non-increasing.

The [[ref: distribution pool]] account exists from genesis and holds [[ref: native denom]] only: a transfer of any other denom to it MUST be refused, since nothing would ever pay it out or burn it. A direct transfer of native denom to it is accepted and is pool balance like any other, paid out and burned at the next boundary.

If the pool balance is insufficient to cover items 1–3 (bootstrap phase), the available balance MUST be distributed in order (validators first) and the shortfall is covered off-protocol by treasuries or vesting grants — **never by token emission**.

Treasuries are expected to publish sale policies (e.g. TWAP-based) that spread their sales over time rather than selling each payout at once.

#### [DIST-2] Bonding

Bonding is available only while `GlobalVariables.bonding_enabled` is true. It uses staking-style reward accounting (O(1) distribution accumulator, yield follows time-in-bond, exit behind `unbonding_period`), but **bonding MUST NOT alter consensus power or governance power**: it is therefore not a plain delegation to the validators through the standard staking module, whose delegations carry voting power, but a dedicated bonding mechanism reusing the accumulator. The network remains council-run Proof-of-Authority, one seat per member corporation, weighted as the [[ref: NGF]] decides; bonded tokens are reward accounting only. Validators are ordinary holders too: they MAY bond their own tokens and earn the capped yield on top of the node budget, under exactly the same rules and cap as everyone else.

:::todo
**Open design question**: the bonding mechanism (a dedicated bonding module reusing the distribution accumulator, or staking hooks that leave validator power unchanged) is intentionally left open at this stage and will be specified before `bonding_enabled` can be set to true.
:::

:::note
**Pending legal review**: distribution of fee revenue to passive bonded holders is dividend-like and strengthens a securities analysis of the token. The cap, the fee funding (no emission), and the bonding requirement mitigate but do not settle this. `bonding_enabled` MUST NOT be set to true before legal counsel has reviewed it.
:::

#### [MOD-DS-MSG-1] Update Module Parameters

Update the Distribution parameters of [[GLO]](#glo-global-variables): `validator_node_budget`, `validator_target_uptime`, `validator_min_uptime`, `council_budget`, `foundation_budget`, `foundation_account`, `vna_holder_max_yield_rate`, `unbonding_period` and `bonding_enabled`.

Can only be executed through a [[ref: governance proposal]].

##### [MOD-DS-MSG-1-1] Update Module Parameters parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `params` (KeySet<String, String>): the parameters to update and their values.

##### [MOD-DS-MSG-1-2] Update Module Parameters precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-DS-MSG-1-2-1] Update Module Parameters basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `params`: size of `params` MUST be greater than 0. For each `param` <`key`, `value`>, `key` MUST be one of the Distribution parameters listed above, else abort.
- `validator_node_budget`, `council_budget` and `foundation_budget`, if updated, MUST be ≥ 0, in [[ref: main fiat currency]].
- `validator_target_uptime` and `validator_min_uptime`: the resulting values MUST satisfy 0 ≤ `validator_min_uptime` ≤ `validator_target_uptime` ≤ 1, else abort.
- `foundation_account`, if updated, MUST be a valid account that can receive [[ref: native denom]] and spend it: it MUST NOT be the [[ref: distribution pool]] account, nor an account of a module of the chain from which no message can move funds. Paid to the pool, the foundation budget would never leave it; paid to such a module account, it would be locked.
- `vna_holder_max_yield_rate`, if updated, MUST be ≥ 0.
- `unbonding_period`, if updated, MUST be a duration greater than 0.
- `bonding_enabled`, if updated, MUST be a boolean. It MUST NOT be set to true before the bonding mechanism of [[DIST-2]](#dist-2-bonding) is specified and the legal review recorded there is completed: this is a condition on the [[ref: governance proposal]], which the protocol cannot verify.

###### [MOD-DS-MSG-1-2-2] Update Module Parameters fee checks

provided transaction fees MUST be sufficient for execution

##### [MOD-DS-MSG-1-3] Update Module Parameters execution

If all precondition checks passed, [[ref: transaction]] is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

for each parameter `param` <`key`, `value`> in `params`:

- update parameter set value = `value` where key = `key`.

The values in force in a boundary block apply to the payout performed in that block ([[DIST-1]](#dist-1-epoch-payout-order)): a change made during an epoch first affects the payout of that epoch.

### Delegation Module

**Transaction-fee payment on behalf of a corporation (fee grants):** When a `corporation` pays the transaction fees for a grantee (a `delegate` per [[AUTHZ-CHECK-2]](#authz-check-2-fee-grant-checks), or a `vs_account` per [[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks)), fee payment is handled via the Cosmos SDK `x/feegrant` module; the VPR keeps no fee ledger of its own, and its only additions to fee processing are the fee checker of [[NET-FEE-2]](#net-fee-2-required-fee), the gas cap of [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions) and the sponsored-fees decorator below. Implementations MUST realize each on-chain `FeeGrant` as an `x/feegrant` allowance granted by the corporation's `policy_address` (the granter) to the `grantee`: an `AllowedMsgAllowance` (whose `allowed_messages` is the `FeeGrant.msg_types`) wrapping a `PeriodicAllowance` when both a `spend_limit` and a `period` are set — the delegate path of [[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization), and always the `vs_account` path, whose allowance is capped at the sum of the `fee_spend_limit` of the entries the account is the VS account of, per `GlobalVariables.vs_account_fee_period` (see [[MOD-DE-MSG-5-5]](#mod-de-msg-5-5-adjust-vs-account-fee-allowance)) — otherwise a `BasicAllowance`. The allowance is created (or updated) when the `FeeGrant` is granted ([[MOD-DE-MSG-1]](#mod-de-msg-1-grant-fee-allowance)) and removed when it is revoked ([[MOD-DE-MSG-2]](#mod-de-msg-2-revoke-fee-allowance)). A grantee elects corporation-paid fees by setting the transaction fee's `granter` field (the `--fee-granter`) to the corporation's `policy_address`; `x/feegrant` then validates the draw and enforces the `spend_limit`, the periodic reset, and the message-type filter, while the auth fee ante handler performs the actual debit from the corporation's account. Every fee-granted transaction is additionally subject to the per-message gas cap of [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions), and the amount debited is the required fee of [[NET-FEE-2]](#net-fee-2-required-fee) (gas limit × network gas price), never the declared excess.

Mapping of the auto-renewing `FeeGrant.expiration`: when `period` is set, the cycle boundary maps to the allowance's `period_reset` (the allowance carries NO absolute `x/feegrant` expiration, so it auto-renews until revoked, matching `FeeGrant.expiration`); when `period` is unset, `FeeGrant.expiration` maps to the allowance's absolute expiration. If multiple periods elapse with no activity, the `period_reset` skips ahead per the `x/feegrant` `PeriodicAllowance` rule rather than accumulating each skipped period. Accordingly, `FeeGrant.remaining_spend` MAY be sourced from the underlying allowance's running balance (it tracks the fees the allowance has paid) rather than persisted and decremented as a separate field; the normative requirement is the balance's behaviour (initialize at the limit, decrement per fee payment, reset at the end of each cycle), not its physical storage. It is queryable via the standard `x/feegrant` allowance query. On the `vs_account` path, per-entry `fee_spend_limit` values are **summands** of the account allowance's per-period limit; there is no separate VPR-side fee ledger ([[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks)). Design rule: **cycling that gates fee payment lives in `x/feegrant` (fee-processing side); the VPR side hard-gates operations only.**

Authority and scope: the `x/feegrant` allowance is created and revoked by the VPR Delegation module **on the corporation's behalf** — from within [[MOD-DE-MSG-1]](#mod-de-msg-1-grant-fee-allowance) / [[MOD-DE-MSG-2]](#mod-de-msg-2-revoke-fee-allowance), which are module calls invoked only after the corporation has authorized the enclosing operation (e.g. the group proposal that authorizes [[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization)); no separate `MsgGrantAllowance` is submitted. Corporation-paid fees apply to delegable transactions signed by a delegate or a VS account, which sets `fee_granter` to the corporation's `policy_address`; operations executed through the corporation's group (`MsgSubmitProposal` → `MsgVote` → `MsgExec`) are paid by the proposer or by the policy account directly and never through a `FeeGrant` entry; a corporation MAY nonetheless grant plain `x/feegrant` allowances from its `policy_address` to its member accounts through its own group proposals, outside this module, which the two rules below and [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions) cover like any other allowance of a `policy_address`. Because the allowance is an `AllowedMsgAllowance`, **every** message in a fee-granted transaction MUST be in `FeeGrant.msg_types`, or the fee draw is rejected.

**A corporation pays only for its own messages:** when the fee `granter` named by a transaction is the `policy_address` of a `Corporation` `co`, whatever the allowance that would pay (the allowance of a `FeeGrant` of this module, that of a VS account, a plain allowance granted to a member account), every message of the transaction MUST act for `co`. Otherwise the fee draw MUST be refused, before any allowance is consumed, and the transaction is not included in a block ([[NET-FEE-2]](#net-fee-2-required-fee)). A message acts for `co` when it is:

- a VPR message whose `corporation` field is `co.policy_address`, or [[MOD-GF-MSG-4]](#mod-gf-msg-4-accept-corporation-governance-framework) Accept Corporation Governance Framework whose `corporation_id` is `co.id`; or
- a message of the group module that targets the group of `co`, its group policy or a proposal of that policy (`MsgSubmitProposal`, `MsgVote`, `MsgExec`, `MsgWithdrawProposal`, `MsgLeaveGroup`).

A message that acts for another corporation or for none does not qualify: a VPR message that names another `corporation`, [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation) Create Corporation, a message that creates a group, a proposal or a vote in another group, a message of any other module. The messages carried by a proposal are not examined: they are executed by the policy account of the group that voted them. An allowance filters by message type only; this rule is what binds the payer to the corporation the messages act for, so that a delegate of two corporations cannot make one pay for the other, and that neither a corporation nor, through it, its sponsor pays for what a member does in another group. Realization: the fee-deduction decorator of the sponsored-fees rule below, which resolves `co` from the fee `granter`; the check runs whether or not `co` has a sponsor.

**Sponsored fees:** when the fee `granter` named by a transaction is the `policy_address` of a `Corporation` `co` whose active sponsor `sp` ([[FUND-CHECK]](#fund-check-funding-account-resolution)) has `covers_fees` true, the fee-deduction step MUST proceed in this order: (1) the corporation's own allowance to the signer MUST accept the draw as above, and the network bounds MUST hold (the fee to deduct is the required fee of [[NET-FEE-2]](#net-fee-2-required-fee); the gas cap of [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions) applies, since the payer is not the signer); (2) `sp.policy_address` MUST have a spendable balance of at least that fee, checked **before** anything is consumed, so that a sponsor that cannot pay is not charged against its `fee_spend_limit`; (3) the sponsor's allowance granted by `sp.policy_address` to `co.policy_address` ([[MOD-DE-MSG-10]](#mod-de-msg-10-grant-sponsorship)) is consumed; (4) the fee is debited from `sp.policy_address`. If step 2 or 3 fails, the fee is debited from `co.policy_address` as above, and, if that account cannot pay, the transaction is not included in a block ([[NET-FEE-2]](#net-fee-2-required-fee)). Both allowances are consumed on a sponsored payment: the corporation's own caps and message filters stay in force, and the stricter of the two caps wins. A transaction whose handler aborts after the sponsor paid is not refunded, exactly as for a corporation-paid fee: the network bounds and the sponsor's periodic budget bound that exposure. Realization: a VPR-specific fee-deduction decorator replacing the standard one in the ante handler, which resolves `co` from the fee `granter` (the lookup of [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)); a rejected transaction leaves no state change, so neither allowance is consumed on rejection. Nothing else in fee processing changes, and no allowance of the sponsored corporation is rewritten when its sponsor changes. Transactions executed through the corporation's group are covered the same way when the group has granted plain allowances from its `policy_address` to its member accounts.

#### [MOD-DE-MSG-1] Grant Fee Allowance

This method can only be called directly by the following methods:

- [Grant Delegate Authorization](#mod-de-msg-3-grant-delegate-authorization)
- the VS Account Authorization feegrant subroutine [[MOD-DE-MSG-5-5]](#mod-de-msg-5-5-adjust-vs-account-fee-allowance) (invoked by [[MOD-DE-MSG-5]](#mod-de-msg-5-set-vs-account-authorization), [[MOD-DE-MSG-6]](#mod-de-msg-6-revoke-vs-account-authorization))

##### [MOD-DE-MSG-1-1] Grant Fee Allowance method parameters

- `grantor_corporation_id` (uint64) (*mandatory*): id of the corporation that grants the fees.
- `grantee` (account) (*mandatory*): the account that receives the fee grant from `grantor_corporation_id`.
- `msg_types` ([MsgType](#msgtype)[]) (*mandatory*): the type of messages for which we want to grant the fee allowance.
- `expiration` (timestamp) (*optional*): when the grant expires.
- `spend_limit` (DenomAmount[]) (*optional*): maximum spendable
- `period` (duration) (*optional*): can be combined with `spend_limit`

##### [MOD-DE-MSG-1-2] Grant Fee Allowance basic checks

if any of these conditions is not satisfied, [[ref: transaction]] MUST abort.

- `msg_types` ([MsgType](#msgtype)[]) (*mandatory*): MUST be a list of **VPR delegable messages only**, plus `AcceptCorporationGovernanceFramework`, the one non-delegable value a fee allowance may cover ([[MOD-GF-MSG-4]](#mod-gf-msg-4-accept-corporation-governance-framework), added by [[MOD-DE-MSG-3]](#mod-de-msg-3-grant-delegate-authorization)).
- `expiration` (timestamp): if specified, MUST be in the future
- `spend_limit` (DenomAmount[]) if specified, MUST be a list of valid DenomAmounts
- `period` (duration): if specified MUST be a valid period.
- `grantee` MUST NOT be the `policy_address` of `Corporation[grantor_corporation_id]`, else abort: x/feegrant does not accept an allowance whose granter and grantee are the same account, and one that existed could never be revoked. Every caller inherits this check.
- if an `x/feegrant` allowance granted by the corporation's `policy_address` to `grantee` exists and is not this module's, abort: the slot is held by an allowance this module did not create (one the corporation granted directly, or a sponsorship's), and the module never overwrites it. The allowance is not this module's when no `FeeGrant` entry exists for (`grantor_corporation_id`, `grantee`), or when the entry has ended by expiry (`period` unset and `expiration` not later than `now()`) while the allowance itself has not expired: the module's own allowance carried the expiration of the entry. Every caller inherits this check.
- if `period` is specified, `expiration` MUST also be specified.

##### [MOD-DE-MSG-1-3] Grant Fee Allowance fee checks

- Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]];

##### [MOD-DE-MSG-1-4] Grant Fee Allowance execution of the method

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

Create (or update if it already exist) FeeGrant `feegrant`:

- set `feegrant.grantor_corporation_id` to `grantor_corporation_id`
- set `feegrant.grantee` to `grantee`
- set `feegrant.msg_types` to `msg_types`
- set `feegrant.expiration` to `expiration`
- set `feegrant.spend_limit` to `spend_limit`
- set `feegrant.remaining_spend` to `spend_limit` if it is set, else null
- set `feegrant.period` to `period` if `spend_limit` is set, else null

Additionally, realize the on-chain allowance (see the [Delegation Module](#delegation-module) note): create the `x/feegrant` allowance granted by the corporation's `policy_address` (resolved from `grantor_corporation_id`) to `grantee`, replacing the module's own allowance when one is still in the slot, as an `AllowedMsgAllowance` over `msg_types` wrapping:

- a `PeriodicAllowance` (`period`; per-period limit `period_spend_limit = spend_limit`; initial `period_can_spend = spend_limit`; first `period_reset = expiration`; no absolute expiration, so it auto-renews until revoked) when both `spend_limit` and `period` are set; or
- a `BasicAllowance` (`spend_limit` when set, otherwise unlimited; `expiration` when set) otherwise.

> Note: `x/feegrant` deletes a `BasicAllowance` by itself when it expires or when its limit is spent, and the `FeeGrant` entry stays. An entry may therefore exist with no allowance: the allowance is then created again, never updated. When an allowance was spent, not expired, the module cannot tell whether an allowance found later in the slot is its own: it treats it as its own, which only concerns an allowance the same corporation granted to the same grantee.

#### [MOD-DE-MSG-2] Revoke Fee Allowance

This method can only be called directly by the following methods:

- [Grant Delegate Authorization](#mod-de-msg-3-grant-delegate-authorization)
- [Revoke Delegate Authorization](#mod-de-msg-4-revoke-delegate-authorization)
- the VS Account Authorization feegrant subroutine [[MOD-DE-MSG-5-5]](#mod-de-msg-5-5-adjust-vs-account-fee-allowance) (invoked by [[MOD-DE-MSG-5]](#mod-de-msg-5-set-vs-account-authorization), [[MOD-DE-MSG-6]](#mod-de-msg-6-revoke-vs-account-authorization))

##### [MOD-DE-MSG-2-1] Revoke Fee Allowance method parameters

- `grantor_corporation_id` (uint64) (*mandatory*): id of the corporation that originally granted the fees.
- `grantee` (account) (*mandatory*): the grantee we want to revoke.

##### [MOD-DE-MSG-2-2] Revoke Fee Allowance basic checks

MUST abort if one of these conditions fails:

- `grantor_corporation_id` (uint64) (*mandatory*): MUST be specified.
- `grantee` (account) (*mandatory*): MUST be specified.

##### [MOD-DE-MSG-2-3] Revoke Fee Allowance fee checks

- Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]];

##### [MOD-DE-MSG-2-4] Revoke Fee Allowance execution of the method

If FeeGrant entry for this (`grantor_corporation_id`, `grantee`) exist, delete it, else do nothing.

In the same [[ref: transaction]], when a `FeeGrant` entry was deleted, also revoke the corresponding `x/feegrant` allowance granted by the corporation's `policy_address` (resolved from `grantor_corporation_id`) to `grantee`, if one exists and is this module's ([[MOD-DE-MSG-1-2]](#mod-de-msg-1-2-grant-fee-allowance-basic-checks)) (see the [Delegation Module](#delegation-module) note): `x/feegrant` has already removed an allowance that expired or was spent, and revoking an entry whose allowance is gone deletes the entry and nothing else. When no `FeeGrant` entry existed, no allowance is touched: an allowance with no `FeeGrant` entry is not this module's (one the corporation granted directly, or a sponsorship's).

#### [MOD-DE-MSG-3] Grant Delegate Authorization

- Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`.
- `corporation` CAN execute this method alone through a group proposal

##### [MOD-DE-MSG-3-1] Grant Delegate Authorization method parameters

- `corporation` (account) (*mandatory*): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `grantee` (account) (*mandatory*): the account that receives the authorization from `corporation`.
- `msg_types` ([MsgType](#msgtype)[]) (*mandatory*): the type of messages `grantee` is authorized to execute on behalf of `corporation`.
- `expiration` (timestamp) (*optional*): when the authorization expires, or the end of its first cycle when `authz_spend_limit_period` is set ([DelegateAuthorization](#delegateauthorization)); the fee allowance, when one is granted, receives the same `expiration`, as the end of its first cycle when `feegrant_spend_limit_period` is set, else as its absolute end ([FeeGrant](#feegrant)).
- `authz_spend_limit` (DenomAmount[]) (*optional*): maximum spendable
- `authz_spend_limit_period` (duration) (*optional*): can be combined with `authz_spend_limit`
- `feegrant_spend_limit` (DenomAmount[]) (*optional*): when present, the corporation also pays the network fees of `grantee` for these message types, through a fee allowance ([FeeGrant](#feegrant)) capped at this amount; absent means no fee allowance.
- `feegrant_spend_limit_period` (duration) (*optional*): can be combined with `feegrant_spend_limit`

##### [MOD-DE-MSG-3-2] Grant Delegate Authorization basic checks

if any of these conditions is not satisfied, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- `msg_types` ([MsgType](#msgtype)[]) (*mandatory*): MUST be a list of **VPR delegable messages only**, excepted `RecordCredentialIssuance`, `RecordCredentialPresentation` and `AcceptCorporationGovernanceFramework`, which are not allowed.
- `expiration` (timestamp): if specified, MUST be in the future
- `authz_spend_limit` (DenomAmount[]) if specified, MUST be a list of valid DenomAmounts
- `authz_spend_limit_period` (duration): if specified MUST be a valid period. Ignored if `authz_spend_limit` is not set.
- `feegrant_spend_limit` (DenomAmount[]) if specified, MUST be a non-empty list of valid DenomAmounts.
- `feegrant_spend_limit_period` (duration): if specified MUST be a valid period. Ignored if `feegrant_spend_limit` is not set.
- if `authz_spend_limit_period` or `feegrant_spend_limit_period` is specified, `expiration` MUST also be specified.
- if `feegrant_spend_limit_period` is specified, `authz_spend_limit` and `authz_spend_limit_period` MUST also be specified (an `authz_spend_limit_period` without `authz_spend_limit` is ignored and the authorization does not cycle): a fee allowance never cycles under an authorization that expires, so that it cannot outlive it.

- `grantee` MUST NOT be the `vs_account` of any `VerifiableService` entry of the corporation (index of entries by VS account); else abort.
- `grantee` MUST NOT be `co.policy_address` (where `co` is the `Corporation` entry resolved from the message's `corporation` account), with or without a fee grant, else abort: a corporation needs no authorization to itself, and x/feegrant does not accept an allowance whose granter and grantee are the same account, and one that existed could never be revoked.
- `grantee` MUST NOT be `signer`, else abort: a delegate does not grant an authorization to itself, to widen or to extend its own. The protection is limited: a delegate that holds `GrantDelegateAuthorization` can still grant to another account, so a corporation that wants no such power delegates that message type to nobody.
- `grantee` MUST NOT be the `policy_address` of a corporation sponsored by `co` (a `Sponsorship` entry keyed (`co.id`, that corporation's `id`) exists, [[MOD-DE-MSG-10]](#mod-de-msg-10-grant-sponsorship)), else abort: its fee allowance and the sponsorship's would share the one (granter, grantee) slot of x/feegrant.

::: warning
A **Delegate Authorization** CAN be granted ONLY IF no **VS Account Authorization** exists for the same (`co.id`, `grantee`) pair, that is, if `grantee` is not the `vs_account` of any `VerifiableService` entry of the corporation. **Delegate Authorization** and **VS Account Authorization** are mutually exclusive for a given grantee.
:::

##### [MOD-DE-MSG-3-3] Grant Delegate Authorization fee checks

- Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]];

##### [MOD-DE-MSG-3-4] Grant Delegate Authorization execution of the method

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

Look up an existing `DelegateAuthorization` `authz` whose `authz.corporation_id` equals `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account) AND `authz.delegate` equals `grantee`.

If no such entry exists, create it with `authz.accepted_cgf_version` null; otherwise reuse it, keeping `authz.accepted_cgf_version`: a re-grant to a delegate that accepted the [[ref: CGF]] version in force needs no new acceptance, and the authorization stays unusable until the delegate accepts ([[GF-CHECK-2]](#gf-check-2-corporation-governance-framework-acceptance-by-a-delegate)).

Then set / overwrite the following fields on `authz`:

- set `authz.corporation_id` to `co.id`
- set `authz.delegate` to `grantee`
- set `authz.msg_types` to `msg_types`
- set `authz.expiration` to `expiration`
- set `authz.spend_limit` to `authz_spend_limit`
- set `authz.remaining_spend` to `authz_spend_limit` if it is set, else null
- set `authz.period` to `authz_spend_limit_period` if `authz_spend_limit` is set, else null

if `feegrant_spend_limit` is absent:

- call Revoke Fee Allowance (`co.id`, `grantee`).

else:

- grant Fee Allowance (`co.id`, `grantee`, `msg_types` plus `AcceptCorporationGovernanceFramework`, `expiration`, `feegrant_spend_limit`, `feegrant_spend_limit_period`): the allowance also pays the delegate's acceptance of the corporation's [[ref: CGF]] ([[MOD-GF-MSG-4]](#mod-gf-msg-4-accept-corporation-governance-framework)), without which the authorization cannot be used.

#### [MOD-DE-MSG-4] Revoke Delegate Authorization

- Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`.
- `corporation` CAN execute this method alone through a group proposal

##### [MOD-DE-MSG-4-1] Revoke Delegate Authorization method parameters

- `corporation` (account) (*mandatory*): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `grantee` (account) (*mandatory*): the account whose authorization is revoked.

##### [MOD-DE-MSG-4-2] Revoke Delegate Authorization basic checks

MUST abort if one of these conditions fails:

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- A `DelegateAuthorization` entry MUST exist for this (`co.id`, `grantee`) (where `co` is the `Corporation` entry resolved from the message's `corporation` account by [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)).

##### [MOD-DE-MSG-4-3] Revoke Delegate Authorization fee checks

- Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]];

##### [MOD-DE-MSG-4-4] Revoke Delegate Authorization execution of the method

- Delete the `DelegateAuthorization` entry for this (`co.id`, `grantee`).
- revoke Fee Allowance (`co.id`, `grantee`).

#### [MOD-DE-MSG-5] Set VS Account Authorization

This method can only be called directly by the following methods, with no signer check:

- [Register Verifiable Service](#mod-vs-msg-1-register-verifiable-service)
- [Create Corporation](#mod-co-msg-1-create-corporation)
- [Update Verifiable Service](#mod-vs-msg-2-update-verifiable-service)

It applies a VS account configuration to a `VerifiableService` entry, incrementally: it writes `vs_account`, `msg_types`, `period` and `fee_spend_limit`, keeps the balance of the [VsAccountBudget](#vsaccountbudget) when the spend limit is unchanged, and adjusts the on-chain `FeeGrant` only by what changed, on the former account when the account changes. Called with unchanged values, it writes the entry and nothing else.

All authorization configuration is provided by the caller, which has already checked that `VerifiableService[vs_id]` is owned by `corporation_id`. `vs_account` is the account to set: it MAY differ from the entry's current one ([[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service)).

##### [MOD-DE-MSG-5-1] Set VS Account Authorization method parameters

- `corporation_id` (uint64) (*mandatory*): id of the corporation delegating the authorization.
- `vs_account` (account) (*mandatory*): the account receiving the authorization; becomes the entry's `vs_account`.
- `vs_id` (uint64) (*mandatory*): id of the `VerifiableService` entry.
- `msg_types` ([MsgType](#msgtype)[]) (*mandatory*): the message types to authorize.
- `spend_limit` (DenomAmount[]) (*optional*): the operation budget, creating a [VsAccountBudget](#vsaccountbudget).
- `period` (duration) (*optional*): the operation-budget cycle; requires `spend_limit`.
- `fee_spend_limit` (DenomAmount[]) (*optional*): the contribution; empty when the corporation does not pay the VS account's fees.

##### [MOD-DE-MSG-5-2] Set VS Account Authorization basic checks

If any of these conditions is not satisfied, [[ref: transaction]] MUST abort.

- `corporation_id` and `vs_account` MUST NOT be null.
- `vs_account` MUST NOT be the `policy_address` of `Corporation[corporation_id]`, else abort: the corporation acts for itself through its own account, and x/feegrant does not accept an allowance whose granter and grantee are the same account, and one that existed could never be revoked ([[MOD-DE-MSG-1-2]](#mod-de-msg-1-2-grant-fee-allowance-basic-checks)).
- `vs_account` MUST NOT be the `policy_address` of a corporation sponsored by `Corporation[corporation_id]` (a `Sponsorship` entry keyed (`corporation_id`, that corporation's `id`) exists), else abort: its fee allowance and the sponsorship's would share the one (granter, grantee) slot of x/feegrant.
- `msg_types` MUST be non-empty and MUST contain only the permitted values of `VerifiableService.msg_types` ([VerifiableService](#verifiableservice)).
- if `fee_spend_limit` is set, every amount MUST be strictly positive (the fee allowance is never unlimited nor zero).
- if `period` is set, `spend_limit` MUST be set.
- No `DelegateAuthorization` `dauthz` where `dauthz.corporation_id` = `corporation_id` and `dauthz.delegate` = `vs_account` MUST exist.
- No `VerifiableService` entry owned by a corporation other than `corporation_id` MAY have `vs_account` as its `vs_account` (implementations keep an index of entries by VS account). In other words, a VS account cannot serve several corporations.

::: warning
A **VS Account Authorization** CAN be set ONLY IF no **DelegateAuthorization** exists for the same `(corporation, vs_account)` pair. **VS Account Authorization** and **Delegate Authorization** are mutually exclusive for a given grantee.
:::

##### [MOD-DE-MSG-5-3] Set VS Account Authorization fee checks

- Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]].

##### [MOD-DE-MSG-5-4] Set VS Account Authorization execution of the method

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- Define `vs` = `VerifiableService[vs_id]`, `current_vs_account` = `vs.vs_account` and `current_contribution` = `vs.fee_spend_limit` (empty when not set); `fee_spend_limit` is the new contribution (empty when not set).
- Fee allowance. If `current_vs_account` is not null and differs from `vs_account`: if `current_contribution` is not empty, call **[Adjust VS Account Fee Allowance](#mod-de-msg-5-5-adjust-vs-account-fee-allowance)** for (`corporation_id`, `current_vs_account`, −`current_contribution`); if `fee_spend_limit` is not empty, call it for (`corporation_id`, `vs_account`, +`fee_spend_limit`). Otherwise, if `fee_spend_limit` differs from `current_contribution`, call it once for (`corporation_id`, `vs_account`, `fee_spend_limit` − `current_contribution`), per denom. Otherwise the allowance is not touched.
- Operation budget. Let `budget` = the [VsAccountBudget](#vsaccountbudget) of `vs_id`, if any. If `spend_limit` is not set: delete `budget` if it exists. Else if `budget` does not exist: create it with `spend_limit` := `spend_limit`, `remaining_spend` := `spend_limit`, `expiration` := `now() + period` if `period` is set, else null. Else if `budget.spend_limit` differs from `spend_limit`: set `budget.spend_limit` := `spend_limit`, `budget.remaining_spend` := `spend_limit` and `budget.expiration` := `now() + period` if `period` is set, else null (the corporation re-budgeted, the balance restarts). Else if `period` differs from `vs.period`: set `budget.expiration` := `now() + period` if `period` is set, else null, keeping `budget.remaining_spend`. Otherwise `budget` is not touched.
- Set `vs.vs_account` := `vs_account`, `vs.msg_types` := `msg_types`, `vs.period` := `period`, `vs.fee_spend_limit` := `fee_spend_limit`.

##### [MOD-DE-MSG-5-5] Adjust VS Account Fee Allowance

This is a shared subroutine taking a `corporation_id`, a `vs_account` and a signed contribution `delta` (DenomAmount[]): the per-denom difference a change of configuration makes to the contribution of an entry: the whole `fee_spend_limit` when it is set or cleared, the difference between the new and the old values when it changes, possibly of mixed signs across denoms ([[MOD-DE-MSG-5]](#mod-de-msg-5-set-vs-account-authorization), [[MOD-DE-MSG-6]](#mod-de-msg-6-revoke-vs-account-authorization), invoked before the entry is written). It maintains the `x/feegrant` allowance that realizes [[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks) for (`corporation_id`, `vs_account`). The VPR keeps no aggregate of its own: the running total is the `spend_limit` of the [FeeGrant](#feegrant) entry of (`corporation_id`, `vs_account`).

- load the `FeeGrant` entry `fg` of (`corporation_id`, `vs_account`); define `total` = `fg.spend_limit` if `fg` exists, else empty; set `total` := `total` + `delta`, per denom, dropping a denom whose amount reaches zero. `total` MUST NOT contain a negative amount; abort otherwise.
- if `total` is empty: call [Revoke Fee Allowance](#mod-de-msg-2-revoke-fee-allowance)(`corporation_id`, `vs_account`) (no-op when none exists).
- else: call [Grant Fee Allowance](#mod-de-msg-1-grant-fee-allowance)(`corporation_id`, `vs_account`, every [MsgType](#msgtype) value, `now() + GlobalVariables.vs_account_fee_period`, `total`, `GlobalVariables.vs_account_fee_period`).

The resulting allowance is an `AllowedMsgAllowance` over every `MsgType` value, wrapping a `PeriodicAllowance` with `period = GlobalVariables.vs_account_fee_period` and a per-period limit equal to `total`. Which messages the account may execute, and in the context of which entries, is decided by the entries' configuration at execution ([[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks), [[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks) step 1): the allowance only pays the fees, and a transaction that fails those checks has still consumed its fee, within the period limit (see the ordering caveat of [[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks)).

The `PeriodicAllowance` resets itself during fee deduction, so no VPR action is needed at fee-cycle boundaries. Re-granting mid-cycle resets the running `period_can_spend`: any change of a contribution refreshes the current period's fee budget early — **accepted slack**, bounded by one period's budget per mutation, and mutations are corporation-controlled.

> Note: a mutation costs one `FeeGrant` read and one write, whatever the number of entries the account is the VS account of: there is no aggregate entity and no scan. Because the configuration is bound to the `VerifiableService` entry and not to `Accreditation` entries, no entry expiry can silently change the total. Whether a given `Accreditation` entry may be used is decided at use time by [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) step 1.

#### [MOD-DE-MSG-6] Revoke VS Account Authorization

This method can only be called directly by the following methods, with no signer check:

- [Update Verifiable Service](#mod-vs-msg-2-update-verifiable-service) (when the message clears the VS account, or names it without a configuration)

It clears the VS account configuration of the `VerifiableService` entry `vs_id` (`msg_types`, `period`, `fee_spend_limit`), deletes its [VsAccountBudget](#vsaccountbudget) if any and, when the configuration contributed to it, adjusts the on-chain `FeeGrant` of the entry's `vs_account` by subtracting the contribution.

##### [MOD-DE-MSG-6-1] Revoke VS Account Authorization method parameters

- `vs_id` (uint64) (*mandatory*): id of the `VerifiableService` entry whose VS account configuration is cleared.

##### [MOD-DE-MSG-6-2] Revoke VS Account Authorization basic checks

- `vs_id` MUST be a valid uint64.

> Note: an empty `msg_types` is NOT an error. The method is a no-op in that case (the entry never had a VS Account Authorization, or it was already revoked).

##### [MOD-DE-MSG-6-3] Revoke VS Account Authorization fee checks

- Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]].

##### [MOD-DE-MSG-6-4] Revoke VS Account Authorization execution of the method

- Define `vs` = `VerifiableService[vs_id]`. If `vs.msg_types` is empty, EXIT (no-op).
- Define `vs_account` = `vs.vs_account`: the configuration applies to the entry's current VS account, and the caller clears it when the VS account is cleared ([[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service)); a change of account with a new configuration goes through [[MOD-DE-MSG-5]](#mod-de-msg-5-set-vs-account-authorization), which moves the allowance itself.
- If `vs.fee_spend_limit` is not empty, call **[Adjust VS Account Fee Allowance](#mod-de-msg-5-5-adjust-vs-account-fee-allowance)** for (`vs.corporation_id`, `vs_account`, −`vs.fee_spend_limit`).
- Delete the [VsAccountBudget](#vsaccountbudget) of `vs_id` if it exists; set `vs.msg_types` := [], `vs.period` := null, `vs.fee_spend_limit` := null.

#### [MOD-DE-MSG-7] Void

#### [MOD-DE-MSG-8] Void

#### [MOD-DE-MSG-9] Void

#### [MOD-DE-MSG-10] Grant Sponsorship

This method is **not delegable**: the corporation (the [[ref: sponsor]]) executes it alone through a corporation proposal, since it commits the corporation's funds to be spent by another corporation's delegates and VS accounts, outside any delegate spend limit.

The sponsor declares the budget it is willing to pay for another corporation. The sponsorship takes effect only once the sponsored corporation elects it with [[MOD-CO-MSG-4]](#mod-co-msg-4-set-sponsor). A `Sponsorship` entry is **create-only**: an existing (`sponsor`, `sponsored`) pair can only be re-granted with terms that are at least as generous (raise-only update, see the execution); any reduction requires [[MOD-DE-MSG-11]](#mod-de-msg-11-revoke-sponsorship), which clears the sponsored corporation's election, followed by a fresh grant and a fresh election.

##### [MOD-DE-MSG-10-1] Grant Sponsorship method parameters

- `signer` (account) (*mandatory*): (Signer) the `policy_address` of the sponsor corporation, whose group policy account executes this message through a passed proposal. This message carries no `corporation` field: the corporation is its only possible signer.
- `sponsored_corporation_id` (uint64) (*mandatory*): id of the `Corporation` to sponsor.
- `msg_types` ([MsgType](#msgtype)[]) (*optional*): covered paying message types (see [Sponsorship](#sponsorship)); all of them when absent.
- `spend_limit` (DenomAmount[]) (*optional*): maximum operation funds paid per cycle.
- `period` (duration) (*optional*): cycle length for `spend_limit`.
- `expiration` (timestamp) (*optional*): end of the sponsorship, or end of the first cycle when `period` is set.
- `covers_fees` (boolean) (*mandatory*): whether the sponsor also pays the [[ref: network fees]] of the sponsored corporation, within the network bounds of [[NET-FEE-2]](#net-fee-2-required-fee) and [[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions).
- `fee_spend_limit` (DenomAmount[]) (*optional*): maximum network fees paid per `period` (or in total when `period` is unset). Ignored if `covers_fees` is false.

##### [MOD-DE-MSG-10-2] Grant Sponsorship basic checks

if any of these conditions is not satisfied, [[ref: transaction]] MUST abort.

- `signer` (account): (Signer) the message is executed by the corporation's group policy account; [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `signer`.
- let `co` be the `Corporation` entry resolved from the message's `signer` account (the sponsor).
- `sponsored_corporation_id`: a `Corporation` entry MUST exist with this `id`, and it MUST differ from `co.id`.
- the `policy_address` of that corporation MUST NOT be the `grantee` of a `FeeGrant` of `co` that has not ended by expiry (an entry whose `period` is unset and whose `expiration` is not later than `now()` has ended and blocks nothing, as for [[MOD-DE-MSG-1]](#mod-de-msg-1-grant-fee-allowance)), nor the `vs_account` of a `VerifiableService` entry of `co`, nor, when no `Sponsorship` entry exists for (`co.id`, `sponsored_corporation_id`) or the existing one has `covers_fees` false, the grantee of any `x/feegrant` allowance granted by `co.policy_address`, else abort: the sponsorship allowance and another allowance would share the one (granter, grantee) slot of x/feegrant (when the existing sponsorship covers fees, the allowance in the slot is its own, and the re-grant replaces it).
- if a `Sponsorship` entry `s` already exists with `s.sponsor_corporation_id` = `co.id` and `s.sponsored_corporation_id` = `sponsored_corporation_id`, the new terms MUST be at least as generous as the current ones, else abort with an error indicating that the sponsorship must be revoked first: `period` MUST be unchanged; `msg_types` MUST be absent or a superset of `s.msg_types` (absent counts as all); `spend_limit` MUST be absent or, for every denom of `s.spend_limit`, at least `s.spend_limit` (an absent `s.spend_limit` cannot be set); `expiration` MUST be null or later than `s.expiration` (a null `s.expiration` cannot be set); `covers_fees` MUST NOT change from true to false; when `s.covers_fees` is true, `fee_spend_limit` MUST be absent or at least `s.fee_spend_limit` per denom (an absent `s.fee_spend_limit` cannot be set); when it is false, any `fee_spend_limit` is accepted with `covers_fees` true.
- `msg_types`, if specified: MUST be a non-empty list of message types among those of [[MOD-AC-MSG-1]](#mod-ac-msg-1-start-onboarding), [[MOD-AC-MSG-2]](#mod-ac-msg-2-renew-onboarding), [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance), [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation), [[MOD-TD-MSG-6]](#mod-td-msg-6-repay-slash), [[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service), [[MOD-ES-MSG-1]](#mod-es-msg-1-create-ecosystem), [[MOD-CS-MSG-1]](#mod-cs-msg-1-create-credential-schema), [[MOD-GF-MSG-1]](#mod-gf-msg-1-add-governance-framework-document), [[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest) and [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service) (the list of the [Sponsorship](#sponsorship) entity).
- `spend_limit`, if specified: MUST be a list of valid DenomAmounts.
- `period`, if specified: MUST be a valid duration, and `spend_limit` and `expiration` MUST also be specified.
- `expiration`, if specified: MUST be in the future.
- `fee_spend_limit`, if specified: MUST be a list of valid DenomAmounts.

##### [MOD-DE-MSG-10-3] Grant Sponsorship fee checks

- Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]];

##### [MOD-DE-MSG-10-4] Grant Sponsorship execution of the method

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp.
- if a `Sponsorship` entry `s` exists with `s.sponsor_corporation_id` = `co.id` and `s.sponsored_corporation_id` = `sponsored_corporation_id`, update it in place (raise-only, see basic checks; the election of the sponsored corporation, if any, is kept, since no term became less favourable to it); else create it with `s.sponsor_corporation_id` = `co.id`, `s.sponsored_corporation_id` = `sponsored_corporation_id` and `s.created` = `now`. In both cases set:
  - `s.msg_types`: `msg_types`;
  - `s.spend_limit`: `spend_limit`; `s.remaining_spend`: on creation, `spend_limit` if set, else absent; on update, `s.remaining_spend` + (`spend_limit` − `s.spend_limit`) per denom when both are set, `spend_limit` when `s.spend_limit` was absent, the `spend_limit` amount for a denom absent from `s.spend_limit`, absent when `spend_limit` is absent;
  - `s.period`: `period`; `s.expiration`: `expiration`;
  - `s.covers_fees`: `covers_fees`; `s.fee_spend_limit`: `fee_spend_limit` if `covers_fees` is true, else absent;
- realize the fee coverage. Let `sponsored` be the `Corporation` entry of `sponsored_corporation_id`. If `covers_fees` is true, create (or replace) the on-chain `x/feegrant` allowance granted by `co.policy_address` to `sponsored.policy_address`: an `AllowedMsgAllowance` whose message filter is the set of message types listed in `GlobalVariables.max_gas_per_msg_type` ([[NET-FEE-3]](#net-fee-3-gas-cap-for-fee-granted-transactions)), wrapping a `PeriodicAllowance` (`period`, per-period limit `fee_spend_limit`, first `period_reset` = `expiration`, no absolute expiration) when both `fee_spend_limit` and `period` are set, else a `BasicAllowance` (`fee_spend_limit` when set, otherwise unlimited; `expiration` when set and `period` unset). If `covers_fees` is false, revoke that allowance if one exists.

> Note: the allowance is consumed by the sponsored-fees rule of the [Delegation Module](#delegation-module) note: the sponsored corporation's `policy_address` remains the fee `granter` named by the transaction, its own `FeeGrant` is checked first, the network bounds apply, and the sponsor's allowance is checked on top. Granting a sponsorship rewrites nothing owned by the sponsored corporation.

#### [MOD-DE-MSG-11] Revoke Sponsorship

- Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation` (the [[ref: sponsor]]).
- `corporation` CAN execute this method alone through a group proposal.

##### [MOD-DE-MSG-11-1] Revoke Sponsorship method parameters

- `corporation` (account) (*mandatory*): the `policy_address` of the sponsor corporation; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `sponsored_corporation_id` (uint64) (*mandatory*): id of the sponsored `Corporation`.

##### [MOD-DE-MSG-11-2] Revoke Sponsorship basic checks

if any of these conditions is not satisfied, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- let `co` be the `Corporation` entry resolved from the message's `corporation` account (the sponsor).
- a `Sponsorship` entry `s` MUST exist with `s.sponsor_corporation_id` = `co.id` and `s.sponsored_corporation_id` = `sponsored_corporation_id`.

##### [MOD-DE-MSG-11-3] Revoke Sponsorship fee checks

- Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]];

##### [MOD-DE-MSG-11-4] Revoke Sponsorship execution of the method

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp.
- delete `s`.
- let `sponsored` be the `Corporation` entry of `sponsored_corporation_id`: revoke the on-chain `x/feegrant` allowance granted by `co.policy_address` to `sponsored.policy_address`, if one exists.
- if `sponsored.sponsor_corporation_id` = `co.id`: set `sponsored.sponsor_corporation_id` to null.

> Note: revocation is immediate: the next fund movement of the sponsored corporation falls back to its own `policy_address` ([[FUND-CHECK-1]](#fund-check-1-debit)) and its next fee deduction to its own `FeeGrant`. Escrows already funded by the sponsor keep it as refund target (`Accreditation.onboarding_funding_account`). Open slash debts of the sponsored corporation are its own and remain open. Revocation is the only way to reduce the terms of a sponsorship: after it, a new grant needs a new election by the sponsored corporation.

#### [MOD-DE-MSG-12] Update Module Parameters

Update the Delegation parameters of [[GLO]](#glo-global-variables): `vs_account_fee_period`.

Can only be executed through a [[ref: governance proposal]].

##### [MOD-DE-MSG-12-1] Update Module Parameters parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `params` (KeySet<String, String>): the parameters to update and their values.

##### [MOD-DE-MSG-12-2] Update Module Parameters precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-DE-MSG-12-2-1] Update Module Parameters basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `params`: size of `params` MUST be greater than 0. For each `param` <`key`, `value`>, `key` MUST be one of the Delegation parameters of [[GLO]](#glo-global-variables), else abort: a module changes its own groups only, and no message changes the immutable parameters nor the Network governance group ([GlobalVariables](#globalvariables)).
- `vs_account_fee_period`, if updated, MUST be a duration > 0, else abort. The new value applies to the allowances granted or adjusted afterwards ([[MOD-DE-MSG-5-5]](#mod-de-msg-5-5-adjust-vs-account-fee-allowance)): the allowance of a VS account keeps the period it was granted with until the fee contribution of one of its entries next changes, so allowances with the former period and with the new one coexist meanwhile, each a cap over its own period. The amounts are not rescaled: a contribution set for the former period applies as it is to the new one, so a corporation reviews the contributions of its entries after a change of the period.

###### [MOD-DE-MSG-12-2-2] Update Module Parameters fee checks

provided transaction fees MUST be sufficient for execution.

##### [MOD-DE-MSG-12-3] Update Module Parameters execution

for each parameter `param` <`key`, `value`> in `params`:

- update parameter set value = `value` where key = `key`.

#### [MOD-DE-QRY-1] List Delegate Authorizations

Anyone CAN execute this method.

##### [MOD-DE-QRY-1-1] List Delegate Authorizations parameters

- `corporation_id` (uint64) (*mandatory*): the corporation whose authorizations are listed (key prefix).
- `response_max_size` (small number) (*optional*): limit to `response_max_size` results. Must be min 1, max 1,024. Default to 64.

##### [MOD-DE-QRY-1-2] List Delegate Authorizations checks

Basic type check arg SHOULD be applied.

If any of these checks fail, [[ref: query]] MUST fail.

- `response_max_size` must be between 1 and 1,024. Default to 64 if unspecified.

##### [MOD-DE-QRY-1-3] List Delegate Authorizations execution

Return a list of `DelegateAuthorization` entries matching the filter criteria, or an empty list if nothing found.

#### [MOD-DE-QRY-2] Void

#### [MOD-DE-QRY-3] Get Delegate Authorization

Anyone CAN execute this method.

##### [MOD-DE-QRY-3-1] Get Delegate Authorization parameters

- `corporation_id` (uint64) (*mandatory*) and `delegate` (account) (*mandatory*): the key of the `DelegateAuthorization` entry to retrieve.

##### [MOD-DE-QRY-3-2] Get Delegate Authorization checks

If any of these checks fail, [[ref: query]] MUST fail.

- if a mandatory parameter is not present, [[ref: query]] MUST fail.
- a `DelegateAuthorization` entry MUST exist for (`corporation_id`, `delegate`).

##### [MOD-DE-QRY-3-3] Get Delegate Authorization execution

Return the `DelegateAuthorization` entry of (`corporation_id`, `delegate`).

#### [MOD-DE-QRY-4] Void

#### [MOD-DE-QRY-5] Get Sponsorship

Anyone CAN execute this method.

##### [MOD-DE-QRY-5-1] Get Sponsorship parameters

- `sponsor_corporation_id` (uint64) (*mandatory*) and `sponsored_corporation_id` (uint64) (*mandatory*): the key of the `Sponsorship` entry to retrieve.

##### [MOD-DE-QRY-5-2] Get Sponsorship checks

If any of these checks fail, [[ref: query]] MUST fail.

- if a mandatory parameter is not present, [[ref: query]] MUST fail.
- a `Sponsorship` entry MUST exist for (`sponsor_corporation_id`, `sponsored_corporation_id`).

##### [MOD-DE-QRY-5-3] Get Sponsorship execution

Return the `Sponsorship` entry of (`sponsor_corporation_id`, `sponsored_corporation_id`).

#### [MOD-DE-QRY-6] List Sponsorships

Anyone CAN execute this method.

##### [MOD-DE-QRY-6-1] List Sponsorships parameters

- `sponsor_corporation_id` (uint64) (*mandatory*): the sponsor whose sponsorships are listed (key prefix). The sponsor elected by a corporation is read on the corporation entry (`sponsor_corporation_id`); listing by sponsored corporation is an indexer function.
- `response_max_size` (small number) (*optional*): limit to `response_max_size` results. Must be min 1, max 1,024. Default to 64.

##### [MOD-DE-QRY-6-2] List Sponsorships checks

Basic type check arg SHOULD be applied.

If any of these checks fail, [[ref: query]] MUST fail.

- `response_max_size` must be between 1 and 1,024. Default to 64 if unspecified.

##### [MOD-DE-QRY-6-3] List Sponsorships execution

Return a list of `Sponsorship` entries matching the filter criteria, or an empty list if nothing found. Each returned entry MUST carry a derived boolean `active`, true if, and only if, the sponsored corporation's `sponsor_corporation_id` equals the entry's `sponsor_corporation_id` and the entry is not expired, that is the full test of [[FUND-CHECK]](#fund-check-funding-account-resolution).

#### [MOD-DE-QRY-7] List Module Parameters

Anyone CAN execute this method.

##### [MOD-DE-QRY-7-3] List Module Parameters execution

Return the module parameters: `vs_account_fee_period`.

### Digests Module

The Digests module keeps the [Digest](#digest) entries: the credential digests of schemas whose `credential_anchoring` is REVOCABLE_DIGEST, created by the issuance transaction ([[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance)) so that the credential can be revoked ([[MOD-DI-MSG-2]](#mod-di-msg-2-revoke-digest)), and the notarizations of [[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest). An entry lives until its `expires`: at the end of every block, the module deletes the entries whose `expires` is not null and not later than the block time (implementations keep an expiry queue, bucketed by time, written when the entry is created). A credential digest therefore exists exactly while the credential it anchors can be valid, revoked ones included, as a tombstone that stops the identical credential from being re-anchored; after expiry the credential is rejected on its own expiry and its anchoring remains in the transaction history.

#### [MOD-DI-MSG-1] Store Digest

- An authorized account CAN execute this method on behalf of a `corporation`, in the context of one of the corporation's [VerifiableService](#verifiableservice) entries: a delegate of the corporation under a DelegateAuthorization, or the VS account of that entry under a VS Account Authorization whose entry's `msg_types` include `StoreDigest`. The `corporation` CAN also execute it alone through a group proposal.
- This method can be called directly by [Record Credential Issuance](#mod-ac-msg-10-record-credential-issuance) ([[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance)), with no checks.

The VS of an issuer does not call this method itself: it anchors the digest of a credential it issues through the issuance transaction ([[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance), `credential_digest` parameter), which it runs even when no fees are due, so that the anchoring entry of the digest is recorded; the entry is written only under a schema whose `credential_anchoring` is REVOCABLE_DIGEST. Called directly, this method anchors a digest for the owner's other needs (a dated proof of the existence of a document, a retention record): such a digest has no anchoring context of a credential.

##### [MOD-DI-MSG-1-1] Store Digest method parameters

- `corporation` (account) (*mandatory*): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, the [[ref: VS account]] that this method accepts, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `vs_id` (uint64) (*mandatory*): the `VerifiableService` entry under which the digest is anchored; MUST be owned by `corporation`.
- `digest` (bytes, base64 in the API) (*mandatory*): digest to store.
- `expires` (timestamp) (*optional*): block time after which the entry is deleted ([Digests Module](#digests-module)); null keeps it indefinitely.

Module-call inputs, set only when the method is called by [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance) and MUST be absent on a direct Msg: `schema_id` (the schema of the issuance); `vs_id` is then the issuer's service entry, `expires` the credential's expiry, and the authorization checks below are those of the issuance message.

##### [MOD-DI-MSG-1-2] Store Digest precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-DI-MSG-1-2-1] Store Digest basic checks

if any of these conditions is not satisfied, [[ref: transaction]] MUST abort.

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified.
- `vs_id` (uint64): a `VerifiableService` entry `vs` with this id MUST exist and `vs.corporation_id` MUST equal `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account by [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), else abort.
- Authorization: either [[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks) and [[AUTHZ-CHECK-2]](#authz-check-2-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and `StoreDigest`; or [[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) and [[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks) MUST pass for the (`corporation`, `signer`, null, `vs`) tuple; or the corporation executes the message itself through a group proposal (`signer` is the `corporation` account) and [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else abort.
- if `digest` is not present, abort.
- if `digest` decodes to neither 48 nor 64 bytes, abort.
- if `expires` is present, it MUST be later than `now()`, else abort.

###### [MOD-DI-MSG-1-2-2] Store Digest fee checks

- Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]];
- on a direct Msg that creates the entry (no `Digest` entry with this `digest` exists yet), [[FUND-CHECK-1]](#fund-check-1-debit) MUST pass for `co` with the [[ref: native denom]] value of `GlobalVariables.digest_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)), the [[ref: creation fee]] of the digest. When that fee is greater than 0, the exchange rate entry of [[XRG]](#xrg-genesis-exchange-rate) MUST be enabled and not expired, else [[ref: transaction]] MUST abort: a [[ref: creation fee]] is not priced with a stale rate, any more than a mint is. A digest stored for an issuance, when the method is called by [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance), pays no creation fee.

##### [MOD-DI-MSG-1-3] Store Digest execution of the method

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp.
- if a `Digest` entry `d` already exists with `d.digest` = `digest`, the method is a no-op (idempotent): execution returns success without modifying state (the existing entry keeps its `vs_id`, `schema_id` and `expires`, even if its owner differs from `co.id`).
- else, on a direct Msg, debit the [[ref: native denom]] value of `GlobalVariables.digest_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)) from `co` per [[FUND-CHECK-1]](#fund-check-1-debit) and transfer it to the [[ref: distribution pool]] account; then, on a direct Msg or a module call, create `Digest` entry `d`:
  - set `d.digest` to `digest`.
  - set `d.vs_id` to `vs_id`.
  - set `d.schema_id` to `schema_id` when called by [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance), null on a direct Msg.
  - set `d.created` to `now`.
  - set `d.revoked` to null.
  - set `d.expires` to `expires` (the `credential_valid_until` of the issuance when called by [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance)), null when absent, and file the entry in the expiry queue when not null.
  - on a direct Msg, emit an event carrying `digest`, `vs_id`, `expires` and `now`; when called by [[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance), the `CredentialIssuance` event of the caller identifies them (`vs_id` through the issuer reference), and the earliest such event for a digest is its anchoring.

#### [MOD-DI-MSG-2] Revoke Digest

This method revokes a digest. It can be executed on behalf of:

- the `corporation` that owns the `Digest` entry (the corporation of the anchoring `VerifiableService` entry `d.vs_id`): by any of its delegates under a DelegateAuthorization, or by the VS account of the anchoring `VerifiableService` entry `d.vs_id` under a VS Account Authorization whose entry's `msg_types` include `RevokeDigest` (giving no `accreditation_id`), whether or not the issuer still holds an `ISSUER` entry: revoking a credential is always open to the corporation that owns the anchoring entry, the issuer;
- the `corporation` of an **ancestor** of a current `ISSUER` entry of the issuer's participation (an entry listed in `ParticipationTrustDeposit[(d.vs_id, d.schema_id, ISSUER)].accreditation_ids`, and a validator in its branch up to the root ECOSYSTEM entry), while that ancestor is an [[ref: active accreditation]]: by any of its delegates under a DelegateAuthorization, or by the VS account of that ancestor entry under a VS Account Authorization whose entry's `msg_types` include `RevokeDigest`;
- the `corporation` controlling the `Ecosystem` of `d.schema_id`, by any of its delegates under a DelegateAuthorization, whatever the state of the tree (as for [[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation)).

Wherever a delegate of a corporation can execute this method, that corporation can also execute it alone through a group proposal.

Revoking a digest is the on-chain revocation mechanism for an individual credential whose issuance was anchored through its issuance transaction ([[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance)); revoking the holder's `HOLDER` `Accreditation` entry ([[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation)) withdraws trust from every credential of that relationship instead. The authority structure mirrors [[MOD-AC-MSG-9]](#mod-ac-msg-9-revoke-accreditation): the issuer, its grantors and the ecosystem can revoke, and the ecosystem governance framework bounds the use of the ancestor path. The grantors are those of the issuer's entries at the time of the revocation, not those of the entry the credential was issued under, which the `Digest` entry does not record: a validator under which the issuer onboards later can revoke the credentials the issuer issued before, and a validator whose branch the issuer has left can no longer revoke those issued under it. The ecosystem controller can in every case. Trust resolution of a credential of a REVOCABLE_DIGEST schema whose `Digest` entry, written by its issuance transaction under the issuer's entry, carries a non-null `revoked` timestamp MUST consider the credential revoked as of that timestamp, whichever of these parties set it; an entry stored directly, or anchored under another entry, is not the credential's anchor and is disregarded ([[ref: VT spec]]). Revocation is irreversible.

Since any corporation may store any digest and the first to store it owns it, the Verifiable Trust specification requires the issuer of a credential of a schema whose `credential_anchoring` is DIGEST or REVOCABLE_DIGEST to anchor its digest through the issuance transaction before delivering the credential, so that no party that receives the credential can anchor its digest first and hold the right to revoke it. The issuance transaction itself is not covered: the digest is public as soon as that transaction is submitted, in the pending transaction and, when it fails, on the ledger, and another corporation can store it before the issuer does or before it retries. Under REVOCABLE_DIGEST the issuance transaction then aborts ([[MOD-AC-MSG-10-2]](#mod-ac-msg-10-2-record-credential-issuance-precondition-checks)), and it aborts for as long as that entry exists, for ever when the entry has no expiry; under DIGEST, where nothing is written, such an entry anchors nothing and trust resolution disregards it. An issuer whose issuance transaction did not succeed, for this reason or for any other, SHOULD therefore change the content of the credential before it sends the transaction again (a new `id`, for instance, as the [[ref: VT spec]] gives), so that the digest is a new one. Nothing is lost by it: the credential has not been delivered.

##### [MOD-DI-MSG-2-1] Revoke Digest method parameters

- `corporation` (account) (*mandatory*): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, the [[ref: VS account]] that this method accepts, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `accreditation_id` (uint64) (*optional*): the `Accreditation` entry in whose context a `vs_account` executes this message: a current `ISSUER` entry of the issuer's participation, or one of its ancestors (VS Account Authorization path). Absent when the delegate acts under a DelegateAuthorization, or when the VS account acts in the context of `d.vs_id` alone.
- `digest` (bytes, base64 in the API) (*mandatory*): digest to revoke.

##### [MOD-DI-MSG-2-2] Revoke Digest precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-DI-MSG-2-2-1] Revoke Digest basic checks

- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified.
- if `digest` is not present, abort.
- if `digest` decodes to neither 48 nor 64 bytes, abort.
- a `Digest` entry `d` with `d.digest` = `digest` MUST exist, else abort.
- `d.expires` MUST be null or later than `now()`, else abort (the credential it anchored has expired and the entry is about to be swept).
- [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass: `co` is the `Corporation` entry whose `policy_address` is the message's `corporation` account.
- define `authority_set`: the empty set if `d.schema_id` is null or no `ParticipationTrustDeposit[(d.vs_id, d.schema_id, ISSUER)]` exists; else the entries listed in its `accreditation_ids` whose `effective_from` is set (a pending entry confers nothing on the validator it chose) and every ancestor reached from them by following `validator_accreditation_id` until null or a missing entry, keeping only the entries that are [[ref: active accreditations]] (a slashed participation confers no authority; an expired or revoked entry no longer exists).
- Authorization:

either (executed by a delegate under a DelegateAuthorization; `accreditation_id` absent):
- `co.id` (where `co` is the `Corporation` entry resolved from the message's `corporation` account) MUST equal `VerifiableService[d.vs_id].corporation_id`, or equal the `corporation_id` of an entry of `authority_set`, or, when `d.schema_id` is not null, equal `Ecosystem[cs.ecosystem_id].corporation_id` where `cs` is `CredentialSchema[d.schema_id]`, else abort.
[[AUTHZ-CHECK-1]](#authz-check-1-delegate-authorization-checks) MUST pass for this (`corporation`, `signer`) tuple and `RevokeDigest` message.
[[AUTHZ-CHECK-2]](#authz-check-2-fee-grant-checks) MUST pass for this (`corporation`, `signer`) tuple and `RevokeDigest` message.
OR (executed by a VS account under a VS Account Authorization):
- if `accreditation_id` is present: `Accreditation[accreditation_id]` MUST be an entry of `authority_set`, else abort; define it as `context_accreditation`, and `context_vs` = `VerifiableService[context_accreditation.vs_id]`. `context_accreditation.corporation_id` MUST equal `co.id`, else abort. Else (`accreditation_id` absent): `VerifiableService[d.vs_id].corporation_id` MUST equal `co.id`, else abort; define `context_accreditation` as null and `context_vs` = `VerifiableService[d.vs_id]`.
[[AUTHZ-CHECK-3]](#authz-check-3-vs-account-authorization-checks) MUST pass for this (`corporation`, `signer`, `context_accreditation`, `context_vs`) tuple.
[[AUTHZ-CHECK-4]](#authz-check-4-vs-account-fee-grant-checks) MUST pass for the same tuple.
OR (executed by the corporation itself through a group proposal; `signer` is the `corporation` account, `accreditation_id` absent):
- the condition on `co.id` of the delegate path MUST hold, else abort.
[[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`.
else MUST abort.

> Note: a digest stored directly with [[MOD-DI-MSG-1]](#mod-di-msg-1-store-digest) has no anchoring context of a credential (`d.schema_id` is null): only the owner corporation can revoke it, through its delegates or the VS account of `d.vs_id`. Such a digest is not a valid anchor of a Verifiable Trust credential, whose digest is anchored through the issuance transaction; it serves other uses. Under an OPEN schema the issuer's entry, when it holds one, sits directly under the root: its digests are revocable by the issuer's delegates or VS account and by the ecosystem controlling the schema.

###### [MOD-DI-MSG-2-2-2] Revoke Digest fee checks

- Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]];

##### [MOD-DI-MSG-2-3] Revoke Digest execution of the method

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp.
- if `d.revoked` is not null, the method is a no-op (idempotent): execution returns success without modifying state.
- else set `d.revoked` to `now`, and emit an event carrying `d.digest`, `d.vs_id`, `d.schema_id`, the `accreditation_id` in whose context the message was executed, if any, and `now`.

#### [MOD-DI-MSG-3] Update Module Parameters

Update the Digests parameters of [[GLO]](#glo-global-variables): `digest_creation_fee`.

Can only be executed through a [[ref: governance proposal]].

##### [MOD-DI-MSG-3-1] Update Module Parameters parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `params` (KeySet<String, String>): the parameters to update and their values.

##### [MOD-DI-MSG-3-2] Update Module Parameters precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-DI-MSG-3-2-1] Update Module Parameters basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `params`: size of `params` MUST be greater than 0. For each `param` <`key`, `value`>, `key` MUST be one of the Digests parameters of [[GLO]](#glo-global-variables), else abort: a module changes its own groups only, and no message changes the immutable parameters nor the Network governance group ([GlobalVariables](#globalvariables)).
- `digest_creation_fee`, if updated, MUST be ≥ 0, else abort.

###### [MOD-DI-MSG-3-2-2] Update Module Parameters fee checks

provided transaction fees MUST be sufficient for execution.

##### [MOD-DI-MSG-3-3] Update Module Parameters execution

for each parameter `param` <`key`, `value`> in `params`:

- update parameter set value = `value` where key = `key`.

#### [MOD-DI-QRY-1] Get Digest

Anyone CAN execute this method.

##### [MOD-DI-QRY-1-1] Get Digest parameters

- `digest` (bytes, base64 in the API) (*mandatory*): the digest to look up.

##### [MOD-DI-QRY-1-2] Get Digest checks

If any of these checks fail, [[ref: query]] MUST fail.

- `digest` MUST not be empty.

##### [MOD-DI-QRY-1-3] Get Digest execution

If all checks passed, [[ref: query]] is executed.

Return found `Digest` entry (if any) matching `digest`.

##### [MOD-DI-QRY-1-4] Get Digest API result example

```json
{
  "digest": {
    "digest": "GOp0dicJ4ufacOQxQfQojCyGoC7RJClOzqb23pJubmG2z3cqD/73j1+3kYNSrxUP",
    "vs_id": 77,
    "schema_id": 3,
    "created": "2025-01-14T19:40:37.967Z",
    "revoked": null,
    "expires": "2026-01-14T19:40:37.967Z"
  }
}
```

#### [MOD-DI-QRY-2] List Module Parameters

Anyone CAN execute this method.

##### [MOD-DI-QRY-2-3] List Module Parameters execution

Return the module parameters: `digest_creation_fee`.

### Exchange Rate Module

Exchange rates MAY be defined for multiple fiat currencies and coins (multi-fiat pricing is supported). A valid, non-expired rate between the [[ref: native denom]] and the [[ref: main fiat currency]] is REQUIRED for protocol-level operations (trust unit minting, distribution payouts, slash repayment): while it is expired, those operations MUST halt until a fresh rate is pushed. The genesis state provides the first such rate ([[XRG]](#xrg-genesis-exchange-rate)).

#### [MOD-XR-MSG-1] Create Exchange Rate

The **Create Exchange Rate** method allows creating an `ExchangeRate` entry for a given `(base_asset_type, base_asset, quote_asset_type, quote_asset)` pair.

- Only a [[ref: governance proposal]] CAN execute this method.

##### [MOD-XR-MSG-1-1] Create Exchange Rate method parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `base_asset_type` (PricingAssetType) (*mandatory*)  
- `base_asset` (string) (*mandatory*)  
- `quote_asset_type` (PricingAssetType) (*mandatory*)  
- `quote_asset` (string) (*mandatory*)  
- `rate` (uint64) (*mandatory*)
- `rate_scale` (uint32) (*mandatory*)  
- `validity_duration` (duration) (*mandatory*)

##### [MOD-XR-MSG-1-2] Create Exchange Rate precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-XR-MSG-1-2-1] Create Exchange Rate basic checks

If any of the following conditions is not satisfied, [[ref: transaction]] MUST abort.

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- if a mandatory parameter is not present, method MUST abort.
- **Asset type validity**
  - `base_asset_type` MUST be a valid `PricingAssetType` value.
  - `quote_asset_type` MUST be a valid `PricingAssetType` value.

- **Asset identifier basic validity**
  - `base_asset` MUST be non-empty.
  - `quote_asset` MUST be non-empty.
  
- **Asset type / identifier consistency**
  - If `base_asset_type = COIN`:
    - `base_asset` MUST be a valid Cosmos-SDK denom string.
    - `base_asset` MUST correspond to an asset that exists on-chain (i.e., denom is recognized by the chain and can be held in balances).
    - If `base_asset` starts with `ibc/`, a denom trace for this denom MUST exist in the IBC transfer module store.
    - If `base_asset` starts with `factory/`, the denom MUST be a valid tokenfactory denom and the corresponding token MUST exist.
  - If `quote_asset_type = COIN`:
    - `quote_asset` MUST be a valid Cosmos-SDK denom string.
    - `quote_asset` MUST correspond to an asset that exists on-chain.
    - If `quote_asset` starts with `ibc/`, a denom trace for this denom MUST exist in the IBC transfer module store.
    - If `quote_asset` starts with `factory/`, the denom MUST be a valid tokenfactory denom and the corresponding token MUST exist.

  - If `base_asset_type = FIAT`:
    - `base_asset` MUST be a valid ISO-4217 currency code.
  - If `quote_asset_type = FIAT`:
    - `quote_asset` MUST be a valid ISO-4217 currency code.

- **Pair validity**
  - The pair `(base_asset_type, base_asset, quote_asset_type, quote_asset)` MUST NOT be identical on both sides (base and quote MUST NOT represent the same asset).
  - The pair `(base_asset_type, base_asset, quote_asset_type, quote_asset)` MUST be unique in storage. If an entry already exists, execution MUST abort.

- **Rate validity**
  - `rate` MUST be at least 10000: `rate_scale` is chosen so that the stored number has at least five digits. A rate moves by whole units of the stored number, and on a smaller number a step of one unit is larger than a circuit breaker allows ([[MOD-XR-MSG-4]](#mod-xr-msg-4-grant-exchange-rate-authorization)).
  - `rate_scale` MUST be at most 18 (the ledger precision).

- **validity_duration**
  - `validity_duration` MUST be greater or equal to `1 minute`.
  
###### [MOD-XR-MSG-1-2-2] Create Exchange Rate fee checks

Fee payer MUST have sufficient [[ref: estimated transaction fees]].

##### [MOD-XR-MSG-1-3] Create Exchange Rate execution of the method

Create `ExchangeRate` entry `xr`:

- `xr.id` = auto generated id
- `xr.base_asset_type` = `base_asset_type`
- `xr.base_asset` = `base_asset`
- `xr.quote_asset_type` = `quote_asset_type`
- `xr.quote_asset` = `quote_asset`
- `xr.rate` = `rate`
- `xr.rate_scale` = `rate_scale`
- `xr.anchor_rate` = `rate`
- `xr.anchor_epoch` = the number of the [[ref: epoch]] the block timestamp falls in ([Trust Unit Index](#trust-unit-index))
- `xr.validity_duration` = `validity_duration`
- `xr.expires` = block timestamp + `validity_duration`
- `xr.state` = false
- `xr.updated` = block timestamp

#### [MOD-XR-MSG-2] Update Exchange Rate

The **Update Exchange Rate** method allows a feeder authorized by network governance (via an `ExchangeRateAuthorization`) to push a fresh `rate` for a given `ExchangeRate` entry.

- Only the `feeder` designated in an `ExchangeRateAuthorization` matching the target `ExchangeRate` CAN execute this method.
- `rate` MUST be the time-weighted average of the feeder's source price over `GlobalVariables.twap_window` or, before the native denom is listed on a market, the reference price declared by the governance framework ([[XRG]](#xrg-genesis-exchange-rate)).

##### [MOD-XR-MSG-2-1] Update Exchange Rate method parameters

- `signer` (account) (*mandatory*): (Signer) the account pushing the new rate. It MUST be a feeder: the `feeder` of an `ExchangeRateAuthorization` for the target `ExchangeRate`.
- `id` (uint64) (*mandatory*): id of the target `ExchangeRate` entry.
- `rate` (uint64) (*mandatory*): the new fixed-point integer rate value.
- `rate_scale` (uint32) (*mandatory*): the number of decimal digits in which the feeder expresses `rate`. It names the scale and changes nothing: a rate is rescaled only by [[MOD-XR-MSG-7]](#mod-xr-msg-7-rescale-exchange-rate).

##### [MOD-XR-MSG-2-2] Update Exchange Rate precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-XR-MSG-2-2-1] Update Exchange Rate basic checks

If any of the following conditions is not satisfied, [[ref: transaction]] MUST abort.

- if a mandatory parameter is not present, method MUST abort.
- `signer` (account): (Signer) signature must be verified.
- `id` MUST refer to an existing `ExchangeRate` entry `xr` with `xr.state` = true.
- `rate` MUST be strictly greater than 0.
- `rate_scale` MUST equal `xr.rate_scale`, else abort: a feeder that has not seen a rescale of the entry ([[MOD-XR-MSG-7]](#mod-xr-msg-7-rescale-exchange-rate)) would otherwise push a rate wrong by a power of ten.
- **Authorization**:
  - An `ExchangeRateAuthorization` `xrauthz` MUST exist where `xrauthz.xr_id` = `id` and `xrauthz.feeder` = `signer`.
  - `xrauthz.expiration` MUST be in the future (`now() < xrauthz.expiration`).
  - If `xrauthz.min_interval` is set, then `now() - xr.updated` MUST be greater than or equal to `xrauthz.min_interval`.
  - Circuit breaker. Let `e` be the number of the [[ref: epoch]] the block time falls in ([Trust Unit Index](#trust-unit-index)), and `anchor` the rate at the start of that epoch: `xr.anchor_rate` if `xr.anchor_epoch` = `e`, else `xr.rate` (no update was made yet in this epoch). If `xrauthz.max_deviation_bps` is set, then both `rate * 10000` ≤ `anchor * (10000 + xrauthz.max_deviation_bps)` and `anchor * 10000` ≤ `rate * (10000 + xrauthz.max_deviation_bps)` MUST hold (i.e., the new `rate` is at most (1 + `xrauthz.max_deviation_bps` / 10000) times the rate at the start of the epoch and at least that rate divided by the same factor, whatever the updates already made in the epoch). Both values share the same `xr.rate_scale`: the check on `rate_scale` above ensures it for the rate pushed, and `MOD-XR-MSG-2` does not update the scale. The products of this check MUST be computed exactly, without overflow: for a large `rate` they do not fit in 64 bits. When `anchor` × `xrauthz.max_deviation_bps` is lower than 10000, a step of one unit already exceeds the bound and no update is accepted: the entry is then rescaled ([[MOD-XR-MSG-7]](#mod-xr-msg-7-rescale-exchange-rate)).

###### [MOD-XR-MSG-2-2-2] Update Exchange Rate fee checks

Fee payer MUST have sufficient [[ref: estimated transaction fees]].

##### [MOD-XR-MSG-2-3] Update Exchange Rate execution of the method

Load `ExchangeRate` `xr`. Let `e` be the number of the [[ref: epoch]] the block time falls in.

- if `xr.anchor_epoch` differs from `e`: set `xr.anchor_rate` = `xr.rate` (the rate this update replaces, which was the rate at the start of epoch `e`) and `xr.anchor_epoch` = `e`
- `xr.rate` = `rate`
- `xr.expires` = block time + `xr.validity_duration`
- `xr.updated` = block time

#### [MOD-XR-MSG-3] Set Exchange Rate State

The **Set Exchange Rate State** method allows an authorized actor to enable or disable an exchange rate.

##### [MOD-XR-MSG-3-1] Set Exchange Rate State method parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `id` (uint64) (*mandatory*): id of the exchange rate.
- `state` (boolean) (*mandatory*): true to set enabled, false to set disabled.

##### [MOD-XR-MSG-3-2] Set Exchange Rate State precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-XR-MSG-3-2-1] Set Exchange Rate State basic checks

If any of the following conditions is not satisfied, [[ref: transaction]] MUST abort.

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- if a mandatory parameter is not present, method MUST abort.
- **Authorization**
  - Only a [[ref: governance proposal]] can enable or disable an exchange rate.
- `id` MUST refer to an existing `ExchangeRate` entry.

###### [MOD-XR-MSG-3-2-2] Set Exchange Rate State fee checks

Fee payer MUST have sufficient [[ref: estimated transaction fees]].

##### [MOD-XR-MSG-3-3] Set Exchange Rate State execution of the method

Load `ExchangeRate` `xr`.

- set `xr.state` to `state`.

#### [MOD-XR-MSG-4] Grant Exchange Rate Authorization

The **Grant Exchange Rate Authorization** method creates (or updates) an `ExchangeRateAuthorization` record designating a network-level feeder allowed to push fresh rates for a given `ExchangeRate` via [[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate).

- Only a [[ref: governance proposal]] CAN execute this method.

##### [MOD-XR-MSG-4-1] Grant Exchange Rate Authorization method parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `xr_id` (uint64) (*mandatory*): id of the target `ExchangeRate`.
- `feeder` (account) (*mandatory*): the account receiving the authorization.
- `expiration` (timestamp) (*mandatory*): authorization end-of-life.
- `min_interval` (duration) (*conditional*): minimum time between two successive [[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate) calls on the entry (measured on `xr.updated`); mandatory when `xr_id` is the [[XRG]](#xrg-genesis-exchange-rate) entry.
- `max_deviation_bps` (uint32) (*conditional*): maximum move of the rate within an [[ref: epoch]], in basis points: up or down by the factor (1 + `max_deviation_bps` / 10000) from its value at the start of the epoch; mandatory when `xr_id` is the [[XRG]](#xrg-genesis-exchange-rate) entry.

##### [MOD-XR-MSG-4-2] Grant Exchange Rate Authorization precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-XR-MSG-4-2-1] Grant Exchange Rate Authorization basic checks

If any of the following conditions is not satisfied, [[ref: transaction]] MUST abort.

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- if a mandatory parameter is not present, method MUST abort.
- **Authorization**
  - Only a [[ref: governance proposal]] can grant an `ExchangeRateAuthorization`.
- `xr_id` MUST refer to an existing `ExchangeRate` entry.
- `feeder` MUST be a valid account.
- `expiration` MUST be in the future.
- `min_interval`, if specified, MUST be a valid, strictly positive duration; it MUST be specified when `xr_id` is the [[XRG]](#xrg-genesis-exchange-rate) entry.
- `max_deviation_bps`, if specified, MUST be strictly greater than `0` and less than or equal to `10000`; it MUST be specified when `xr_id` is the [[XRG]](#xrg-genesis-exchange-rate) entry.
- if `max_deviation_bps` is specified, `xr.rate` × `max_deviation_bps` MUST be at least 10000, else abort: under that bound the rate could not move by one unit. The entry is rescaled first ([[MOD-XR-MSG-7]](#mod-xr-msg-7-rescale-exchange-rate)).

###### [MOD-XR-MSG-4-2-2] Grant Exchange Rate Authorization fee checks

Fee payer MUST have sufficient [[ref: estimated transaction fees]].

##### [MOD-XR-MSG-4-3] Grant Exchange Rate Authorization execution of the method

Create (or update if it already exists) `ExchangeRateAuthorization` `xrauthz` keyed by (`xr_id`, `feeder`):

- `xrauthz.xr_id` = `xr_id`
- `xrauthz.feeder` = `feeder`
- `xrauthz.expiration` = `expiration`
- `xrauthz.min_interval` = `min_interval` (if provided, else unset)
- `xrauthz.max_deviation_bps` = `max_deviation_bps` (if provided, else unset)

#### [MOD-XR-MSG-5] Revoke Exchange Rate Authorization

The **Revoke Exchange Rate Authorization** method deletes an existing `ExchangeRateAuthorization` record, immediately preventing the designated feeder from executing further [[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate) calls on the target `ExchangeRate`.

- Only a [[ref: governance proposal]] CAN execute this method.

##### [MOD-XR-MSG-5-1] Revoke Exchange Rate Authorization method parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `xr_id` (uint64) (*mandatory*): id of the target `ExchangeRate`.
- `feeder` (account) (*mandatory*): the account whose authorization is revoked.

##### [MOD-XR-MSG-5-2] Revoke Exchange Rate Authorization precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-XR-MSG-5-2-1] Revoke Exchange Rate Authorization basic checks

If any of the following conditions is not satisfied, [[ref: transaction]] MUST abort.

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- if a mandatory parameter is not present, method MUST abort.
- **Authorization**
  - Only a [[ref: governance proposal]] can revoke an `ExchangeRateAuthorization`.
- An `ExchangeRateAuthorization` entry MUST exist for (`xr_id`, `feeder`).

###### [MOD-XR-MSG-5-2-2] Revoke Exchange Rate Authorization fee checks

Fee payer MUST have sufficient [[ref: estimated transaction fees]].

##### [MOD-XR-MSG-5-3] Revoke Exchange Rate Authorization execution of the method

- Delete `ExchangeRateAuthorization` entry for (`xr_id`, `feeder`).

#### [MOD-XR-MSG-7] Rescale Exchange Rate

The **Rescale Exchange Rate** method changes the number of decimal digits of an `ExchangeRate` entry and scales the stored numbers accordingly, so that the value of the rate is unchanged. It is the remedy when a price has moved so far from the one the entry was created at that the stored number no longer suits it: too small, it moves in steps larger than a circuit breaker allows; too large, it no longer fits its field.

- Only a [[ref: governance proposal]] CAN execute this method.

##### [MOD-XR-MSG-7-1] Rescale Exchange Rate method parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `id` (uint64) (*mandatory*): id of the exchange rate.
- `rate_scale` (uint32) (*mandatory*): the new number of decimal digits.

##### [MOD-XR-MSG-7-2] Rescale Exchange Rate precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-XR-MSG-7-2-1] Rescale Exchange Rate basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- if a mandatory parameter is not present, method MUST abort.
- `id` MUST refer to an existing `ExchangeRate` entry `xr`.
- `rate_scale` MUST be at most 18 and MUST differ from `xr.rate_scale`.
- let `d` = `rate_scale` − `xr.rate_scale`. If `d` is positive, `xr.rate` × 10^`d` and `xr.anchor_rate` × 10^`d` MUST fit in a uint64, else abort. If `d` is negative, `xr.rate` / 10^(−`d`) and `xr.anchor_rate` / 10^(−`d`), each rounded down, MUST be at least 10000, else abort: the digits dropped are those the rate no longer needs.

###### [MOD-XR-MSG-7-2-2] Rescale Exchange Rate fee checks

Fee payer MUST have sufficient [[ref: estimated transaction fees]].

##### [MOD-XR-MSG-7-3] Rescale Exchange Rate execution of the method

Load `ExchangeRate` `xr`.

- if `d` is positive: set `xr.rate` = `xr.rate` × 10^`d` and `xr.anchor_rate` = `xr.anchor_rate` × 10^`d`; else set `xr.rate` = `xr.rate` / 10^(−`d`) and `xr.anchor_rate` = `xr.anchor_rate` / 10^(−`d`), each rounded down.
- set `xr.rate_scale` = `rate_scale`.

`xr.updated`, `xr.expires`, `xr.anchor_epoch` and `xr.state` are unchanged: the method changes how the rate is written, not the rate, and the circuit breaker of the following updates works on the scaled numbers. The method MUST emit an event carrying `xr.id`, the former and the new `rate_scale`, `xr.rate` and `xr.anchor_rate`.

#### [MOD-XR-QRY-1] Get Exchange Rate

Any [[ref: account]] CAN run this [[ref: query]].

##### [MOD-XR-QRY-1-1] Get Exchange Rate query parameters

- `state` (boolean) (*optional*): to force state, enabled or disabled.
- `expires` (timestamp) (*optional*): only return entries whose `xr.expires` is strictly greater than `expires` (i.e., entries still valid at this timestamp).

AND:

(

- `id` (uint64) (*mandatory*): the id of the exchange rate to get

OR:

- `base_asset_type` (PricingAssetType) (*mandatory*)  
- `base_asset` (string) (*mandatory*)  
- `quote_asset_type` (PricingAssetType) (*mandatory*)  
- `quote_asset` (string) (*mandatory*)  
)

##### [MOD-XR-QRY-1-2] Get Exchange Rate query checks

If any of these checks fail, [[ref: query]] MUST fail.

- `id` (uint64) (*mandatory*): MUST exist,

OR

an ExchangeRate entry with `base_asset_type`, `base_asset`, `quote_asset_type`, `quote_asset` MUST exist.

##### [MOD-XR-QRY-1-3] Get Exchange Rate execution of the query

If found, returns the ExchangeRate entry, unless `state` is given and differs from `xr.state`, or `expires` is given and `xr.expires` is not strictly greater than it: then, and when no entry is found, return not found.

#### [MOD-XR-QRY-2] Void

> Note: listing is an indexer function ([Indexes](#identifier-conventions)).

#### [MOD-XR-QRY-3] Get Price

Anyone CAN run this [[ref: query]], through module call or using the API.

##### Get Price Example

```text
base_asset_type  = FIAT
base_asset       = "USD"
quote_asset_type = COIN
quote_asset      = "uvna"
rate             = R
rate_scale       = S
```

If a valid `ExchangeRate` entry exists with:

- `base_asset_type = FIAT`
- `base_asset = "USD"`
- `quote_asset_type = COIN`
- `quote_asset = "uvna"`

then the price of **`amount` (in cents, the minor unit of USD) expressed in uvna** MUST be computed using the following formula:

```text
price_uvna = floor(amount * rate / 10^rate_scale)
```

Where:

- `rate` and `rate_scale` are the values stored in the corresponding `ExchangeRate` entry.
- `price_uvna` is expressed in **micro-denominated VNA units (`uvna`)**.
- Rounding MUST always be performed **downwards**.

If the corresponding `ExchangeRate` entry is expired, disabled or missing, the conversion MUST fail, except for an `amount` of 0, which converts to 0 in any asset, and for identical base and quote assets, which need no `ExchangeRate` entry.

##### [MOD-XR-QRY-3-1] Get Price parameters

- `base_asset_type` (PricingAssetType) (*mandatory*): type of the base asset.
- `base_asset` (string) (*mandatory*): identifier of the base asset (a [[ref: denom]] for COIN, an ISO-4217 code for FIAT).
- `quote_asset_type` (PricingAssetType) (*mandatory*): type of the quote asset.
- `quote_asset` (string) (*mandatory*): identifier of the quote asset (a [[ref: denom]] for COIN, an ISO-4217 code for FIAT).
- `amount` (number) (*mandatory*): amount in base-asset units to convert into quote-asset units.

##### [MOD-XR-QRY-3-2] Get Price query checks

If the corresponding `ExchangeRate` entry is expired, disabled or missing, the conversion MUST fail and an error is returned — unless `amount` is 0 or the base and quote assets are identical (see execution).

##### [MOD-XR-QRY-3-3] Get Price execution of the query

- if `amount` is 0: `price` = 0, whatever the assets and whether or not an `ExchangeRate` entry exists (a zero fee or deposit on a FIAT-priced schema MUST NOT require an exchange rate).
- if (base_asset_type, base_asset) == (quote_asset_type, quote_asset): `price` = `amount`.
- else load (base_asset_type, base_asset, quote_asset_type, quote_asset).
  - if entry doesn't exist or is not active or expired, abort and generate an error.
  - else return `price` = floor(amount * rate / 10^rate_scale)

::: warning

- Conversions use base units only: the ISO-4217 minor unit for FIAT, the base denomination for COIN.
- Integer arithmetic MUST be used, and the product `amount × rate` MUST be computed exactly, without overflow, before the division: for a large `rate` it does not fit in 64 bits, while the result does.
- `quote_amount = floor(base_amount × rate / 10^rate_scale)`.
- Expired rates MUST NOT be used.

:::

#### [MOD-XR-MSG-6] Update Module Parameters

Update Module Parameters.

Can only be executed through a [[ref: governance proposal]].

##### [MOD-XR-MSG-6-1] Update Module Parameters parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `params` (KeySet<String, String>): the parameters to update and their values.

##### [MOD-XR-MSG-6-2] Update Module Parameters precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-XR-MSG-6-2-1] Update Module Parameters basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `params`: size of `params` MUST be greater than 0. For each `param` <`key`, `value`>, `key` MUST be one of the Exchange Rate parameters of [[GLO]](#glo-global-variables), else abort: a module changes its own groups only, and no message changes the immutable parameters nor the Network governance group ([GlobalVariables](#globalvariables)).
- `twap_window` MUST be a strictly positive duration.

###### [MOD-XR-MSG-6-2-2] Update Module Parameters fee checks

provided transaction fees MUST be sufficient for execution

##### [MOD-XR-MSG-6-3] Update Module Parameters execution

If all precondition checks passed, [[ref: transaction]] is executed.

for each parameter `param` <`key`, `value`> in `params`:

- update parameter set value = `value` where key = `key`.

#### [MOD-XR-QRY-4] List Module Parameters

Anyone CAN run this [[ref: query]].

##### [MOD-XR-QRY-4-3] List Module Parameters execution of the query

Return the list of the existing parameters and their values.

### Verifiable Service Module

The Verifiable Service module keeps the [VerifiableService](#verifiableservice) entries: the registration of every [[ref: VID]] known to the VPR, its owner [[ref: corporation]], its VS account and that account's configuration. All other entities that bind an identifier reference these entries by `vs_id` (see [VID ownership](#vid-ownership)). The identifier of a corporation MAY be registered by [[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation) in the same transaction as the corporation; every other identifier is registered here.

#### [MOD-VS-MSG-1] Register Verifiable Service

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal.

##### [MOD-VS-MSG-1-1] Register Verifiable Service parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `vid` (string) (*mandatory*): the [[ref: VID]] to register.
- `vs_account` (account) (*optional*): the account that the service identified by `vid` signs with. Null when no software acts for the identifier, which is the common case for the identifier of a legal entity or of an ecosystem, or for a validator that works through corporation delegates: such an entry holds its `Accreditation` entries but cannot record exchanges ([[MOD-AC-MSG-10]](#mod-ac-msg-10-record-credential-issuance) and [[MOD-AC-MSG-16]](#mod-ac-msg-16-record-credential-presentation) are reserved to a VS account), so it neither issues nor verifies through the VPR.

The following VS Account Authorization parameters are **optional** and collectively define the initial VS account configuration of the registered entry: its `msg_types`, `period` and `fee_spend_limit`, and its operation budget ([VsAccountBudget](#vsaccountbudget)) when `vs_account_spend_limit` is given. Presence of `vs_account_msg_types` is the trigger for the whole group, budget included, and implies that `vs_account` is provided: no configuration, and no budget, can be set without an account to apply it to. If `vs_account_msg_types` is not provided, no other parameter of the group MAY be, `msg_types` stays empty and the entry has no VS Account Authorization until [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service) sets one.

- `vs_account_msg_types[]` ([MsgType](#msgtype)[]) (*optional*): list of VPR delegable message types `vs_account` is authorized to execute on behalf of `corporation` in the context of the entry, among `RecordCredentialIssuance`, `RecordCredentialPresentation`, `ValidateOnboarding`, `StoreDigest`, `RevokeDigest` and `TriggerResolver`. If provided, `vs_account` MUST be specified.
- `vs_account_spend_limit` (DenomAmount[]) (*optional*): maximum amount of funds `vs_account` is allowed to spend in the context of the entry as a direct consequence of executing authorized messages.
- `vs_account_fee_spend_limit` (DenomAmount[]) (*optional*): the entry's contribution to the fee allowance of `vs_account`, per `GlobalVariables.vs_account_fee_period` (see [VerifiableService](#verifiableservice)). When provided, the corporation pays the VS account's transaction fees and every amount MUST be strictly positive.
- `vs_account_period` (duration) (*optional*): operation-budget cycle length for `vs_account_spend_limit` (requires it to be provided). Does not apply to fees.

##### [MOD-VS-MSG-1-2] Register Verifiable Service precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-VS-MSG-1-2-1] Register Verifiable Service basic checks

- if a mandatory parameter is not present, method MUST abort.
- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- `vid` (string) (*mandatory*): MUST have the form of an identifier ([VerifiableService](#verifiableservice), `vid`): in this version, a DID of at most 512 characters, not a DID URL; else abort.
- `vid` MUST be neither the `vid` nor the `reserved_vid` of any existing `VerifiableService` entry; else method MUST abort ([VID ownership](#vid-ownership)).
- `TrustDeposit[co.id]`, if it exists, MUST have `unrepaid_slash` = 0 and `excluded` false, else abort: a [[ref: barred]] corporation registers no service entry.
- VS Account Authorization parameters: if any of `vs_account_*` parameters is provided, `vs_account_msg_types` MUST also be provided and `vs_account` MUST NOT be null, else abort. If `vs_account_msg_types` is provided, it MUST be a non-empty list of the permitted message types of `VerifiableService.msg_types`; if `vs_account_fee_spend_limit` is provided, every amount MUST be strictly positive; if `vs_account_period` is provided, `vs_account_spend_limit` MUST be provided.
- if `vs_account` is provided: it MUST NOT be `co.policy_address` ([[MOD-DE-MSG-5-2]](#mod-de-msg-5-2-set-vs-account-authorization-basic-checks)), no `DelegateAuthorization` `dauthz` where `dauthz.corporation_id` = `co.id` and `dauthz.delegate` = `vs_account` MUST exist, and no `VerifiableService` entry owned by another corporation MAY have `vs_account` as its `vs_account` (a VS account cannot serve several corporations, see [[MOD-DE-MSG-5-2]](#mod-de-msg-5-2-set-vs-account-authorization-basic-checks)).

###### [MOD-VS-MSG-1-2-2] Register Verifiable Service fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]], and [[FUND-CHECK-1]](#fund-check-1-debit) MUST pass for `co` with the [[ref: native denom]] value of `GlobalVariables.vs_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)), the [[ref: creation fee]] of the entry. When that fee is greater than 0, the exchange rate entry of [[XRG]](#xrg-genesis-exchange-rate) MUST be enabled and not expired, else [[ref: transaction]] MUST abort: a [[ref: creation fee]] is not priced with a stale rate, any more than a mint is.

##### [MOD-VS-MSG-1-3] Register Verifiable Service execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- debit the [[ref: native denom]] value of `GlobalVariables.vs_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)) from `co` per [[FUND-CHECK-1]](#fund-check-1-debit) and transfer it to the [[ref: distribution pool]] account.
- create and persist a new `VerifiableService` entry `vs`:

- `vs.id`: auto-incremented uint64
- `vs.corporation_id`: `co.id`
- `vs.vid`: `vid`
- `vs.reserved_vid`: null
- `vs.vs_account`: `vs_account`
- `vs.created`: current timestamp

If `vs_account_msg_types` is provided, set the entry's VS account configuration by calling [[MOD-DE-MSG-5]](#mod-de-msg-5-set-vs-account-authorization) Set VS Account Authorization with:

- `corporation_id`: `co.id`
- `vs_account`: `vs_account`
- `vs_id`: `vs.id`
- `msg_types`: `vs_account_msg_types`
- `spend_limit`: `vs_account_spend_limit`
- `period`: `vs_account_period`
- `fee_spend_limit`: `vs_account_fee_spend_limit`

The method MUST emit an event carrying `vs.id`, `vs.vid` and `co.id`, so that indexers learn the identifier without a query.

> Note: registration is a declaration. The VPR never resolves `vid` and never verifies that `corporation` controls the identifier; trust in a registered service comes from the credentials its DID Document presents, verified by the [[ref: VT spec]] trust resolution. The [[ref: creation fee]] prices the entry and is not refunded; a registration that violates the governance framework is sanctioned on the corporation's trust deposit ([[MOD-TD-MSG-5]](#mod-td-msg-5-slash-trust-deposit)).

> Note: a delegate that executes this method, or [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service), chooses the VS account of the entry and its configuration, operation budget included. The `spend_limit` of the delegate's own authorization counts only what these two methods debit, the [[ref: creation fee]] of an entry or of a reserved identifier: it does not bound what the VS account then spends for the corporation, which is bounded by the `vs_account_spend_limit` the delegate gave, and by nothing when it gave none. Revoking the delegate's authorization ([[MOD-DE-MSG-4]](#mod-de-msg-4-revoke-delegate-authorization)) leaves the entries it configured, and their VS accounts, as they are. A corporation that wants no such power in the hands of a delegate grants these two message types to nobody and configures its VS accounts through group proposals. A registration or a reservation left open for a vote shows the string for the whole voting period. It SHOULD be sent in one transaction: by a delegate, or by a proposal that its proposers pass and execute at once (`EXEC_TRY`, under a policy with no minimum execution period).

#### [MOD-VS-MSG-2] Update Verifiable Service

Any authorized [[ref: delegate]] CAN execute this method on behalf of a `corporation`, and the `corporation` CAN execute it alone through a group proposal. It sets, replaces or clears the VS account of an entry together with its configuration. It also sets, replaces or clears the reserved identifier of the entry, the identifier a rotation will give it ([[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier)). A message that names neither the VS account nor its configuration leaves them as they are, and a message that names no reserved identifier leaves that one as it is: nothing is cleared by omission.

##### [MOD-VS-MSG-2-1] Update Verifiable Service parameters

- `corporation` (account): the `policy_address` of the corporation on whose behalf this message is executed; a field, not a signer, authenticated by [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) or, on the group-proposal path, as the executing policy account.
- `signer` (account) (*mandatory*): (Signer) the account that signs this Msg: a [[ref: delegate]] authorized by the `corporation`, or the `corporation` account itself when its group executes the Msg through a passed proposal ([Delegable Module Messages](#delegable-module-messages)).
- `vs_id` (uint64) (*mandatory*): id of the `VerifiableService` entry to update.
- `vs_account` (account) (*optional*): the new VS account, or the current one when only the configuration changes. An absent value, in a message that gives no VS Account Authorization parameter either, leaves the VS account, its configuration and its budget as they are: an update that only sets or releases the reserved identifier never clears them by omission.
- the VS Account Authorization parameters of [[MOD-VS-MSG-1-1]](#mod-vs-msg-1-1-register-verifiable-service-parameters), with the same semantics: presence of `vs_account_msg_types` triggers the whole group, budget included, and implies that `vs_account` is provided; the configuration is then applied incrementally by [[MOD-DE-MSG-5]](#mod-de-msg-5-set-vs-account-authorization), unchanged values leaving the budget balance and the fee allowance untouched. If `vs_account_msg_types` is not provided, no other parameter of the group MAY be. When `vs_account` is then provided, the configuration and budget are cleared, and the entry keeps or takes that account, authorized for nothing. When `vs_account` is not provided either, nothing of the VS account changes.
- `clear_vs_account` (bool) (*optional*): when true, clears the VS account together with its configuration and budget: the entry keeps its `Accreditation` entries, but no exchange can be recorded for it until one is set again. It is not given together with `vs_account` nor with a VS Account Authorization parameter.
- `reserved_vid` (string) (*optional*): the reserved identifier to set. A string that differs from the current one replaces it. An absent value leaves the reserved identifier as it is: an update that only changes the VS account never frees it by omission. A string that is new to the entry pays `GlobalVariables.vs_creation_fee`, the price of holding an identifier.
- `release_reserved_vid` (bool) (*optional*): when true, clears the reserved identifier and frees the string for any other entry. It is not given together with `reserved_vid`.

##### [MOD-VS-MSG-2-2] Update Verifiable Service precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-VS-MSG-2-2-1] Update Verifiable Service basic checks

- if a mandatory parameter is not present, method MUST abort.
- `corporation` (account): MUST be the `policy_address` of a registered corporation ([[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check)), authenticated by the `signer`'s authorization ([[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks)) or, on the group-proposal path, as the executing policy account.
- `signer` (account): (Signer) signature must be verified. If `signer` is the `corporation` account (group-proposal path), [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `corporation`; else [[AUTHZ-CHECK]](#authz-check-common-authorization-and-fee-grant-checks) MUST pass for this (`corporation`, `signer`) pair and this message type.
- `vs_id` (uint64) (*mandatory*): a `VerifiableService` entry `vs` with this id MUST exist and `vs.corporation_id` MUST equal `co.id`; else abort.
- the VS Account Authorization parameters MUST satisfy the checks of [[MOD-VS-MSG-1-2-1]](#mod-vs-msg-1-2-1-register-verifiable-service-basic-checks), including the policy-address and mutual-exclusion checks on `vs_account` when it is provided.
- `clear_vs_account`, if true: `vs_account` and every VS Account Authorization parameter MUST be absent, else abort.
- `release_reserved_vid`, if true: `reserved_vid` MUST be absent, else abort.
- `reserved_vid`, if provided and different from `vs.reserved_vid`: MUST have the form of an identifier ([VerifiableService](#verifiableservice), `vid`), MUST differ from `vs.vid`, and MUST be neither the `vid` nor the `reserved_vid` of any existing `VerifiableService` entry, of this corporation or of another; else abort ([VID ownership](#vid-ownership)). A [[ref: barred]] corporation MAY reserve an identifier: unlike [[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service), this method has no bar test, so that a barred corporation can still rotate away from a compromised identifier ([[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier)).

###### [MOD-VS-MSG-2-2-2] Update Verifiable Service fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]]. When `reserved_vid` is provided and differs from `vs.reserved_vid`, [[FUND-CHECK-1]](#fund-check-1-debit) MUST pass for `co` with the [[ref: native denom]] value of `GlobalVariables.vs_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)), the [[ref: creation fee]] of the identifier it reserves and, when that fee is greater than 0, the exchange rate entry of [[XRG]](#xrg-genesis-exchange-rate) MUST be enabled and not expired, else [[ref: transaction]] MUST abort: a [[ref: creation fee]] is not priced with a stale rate, any more than a mint is.

##### [MOD-VS-MSG-2-3] Update Verifiable Service execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- if `clear_vs_account` is true: call [[MOD-DE-MSG-6]](#mod-de-msg-6-revoke-vs-account-authorization) Revoke VS Account Authorization with `vs_id` (no-op if the entry has no VS account configuration), then set `vs.vs_account` := null.
- else if `vs_account` is provided and `vs_account_msg_types` is not: call [[MOD-DE-MSG-6]](#mod-de-msg-6-revoke-vs-account-authorization) Revoke VS Account Authorization with `vs_id` (the same no-op), then set `vs.vs_account` := `vs_account`.
- else if `vs_account_msg_types` is not provided: the message names nothing of the VS account, and `vs.vs_account`, the VS account configuration of the entry and its [VsAccountBudget](#vsaccountbudget) are unchanged.
- else: call [[MOD-DE-MSG-5]](#mod-de-msg-5-set-vs-account-authorization) Set VS Account Authorization with `vs_account` and the parameters, exactly as in [[MOD-VS-MSG-1-3]](#mod-vs-msg-1-3-register-verifiable-service-execution): it changes the account if it differs, keeps the budget balance when the spend limit is unchanged, and adjusts the fee allowance only by the difference. An update that changes nothing writes the entry and nothing else.
- if `reserved_vid` is provided and differs from `vs.reserved_vid`: debit the [[ref: native denom]] value of `GlobalVariables.vs_creation_fee` at the rate of the block ([[MOD-XR-QRY-3]](#mod-xr-qry-3-get-price)) from `co` per [[FUND-CHECK-1]](#fund-check-1-debit), transfer it to the [[ref: distribution pool]] account, and set `vs.reserved_vid` := `reserved_vid`. If `release_reserved_vid` is true: set `vs.reserved_vid` := null. In both cases the method MUST then emit an event carrying `vs.id`, the former `reserved_vid` and the new one. Otherwise `vs.reserved_vid` is unchanged.

A message that gives none of the optional parameters names nothing to change: it is accepted and changes nothing, as an update with unchanged values is.

> Note: exchanges are recorded for the entry, not for the account ([CredentialIssuance](#credentialissuance), [CredentialPresentation](#credentialpresentation)): an exchange begun under the former VS account is continued by the new one (its transactions are correlated by the `exchange_id`), and the former account can no longer act for this entry.

> Note: this method debits nothing unless it sets a reserved identifier, so the `spend_limit` of a delegate does not limit the VS account configuration it gives; what a delegate can commit the corporation to through it is described in the note that closes [[MOD-VS-MSG-1]](#mod-vs-msg-1-register-verifiable-service).

#### [MOD-VS-MSG-3] Rotate Verifiable Identifier

This method is **not delegable**: the corporation executes it alone through a corporation proposal. It replaces the identifier string of an entry, the identifier through which relying parties trust-resolve the corporation's service: every accreditation of the entry moves to the new identifier with no re-validation, and the trust of relying parties moves to new keys. A delegate may change which account signs for an identifier and may reserve the identifier a rotation will use ([[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service)); only the corporation may change the identifier. The new identifier is not introduced by the proposal: it is the entry's `reserved_vid`, placed there beforehand, and the rotation swaps the two. The proposal names it all the same, so that the group votes for one identifier and gets that one; since the string is already held by the entry, nothing the proposal shows while it is open can be registered by another corporation. Every `Corporation`, `Ecosystem` and `Accreditation` entry that references the entry, every accreditation, fee term, deposit and VS account configuration, is unaffected: they reference `vs_id`, never the string. A corporation that needs a fast rotation (a `transition` of 0 after a key compromise) sets the decision policy of its group accordingly.

##### [MOD-VS-MSG-3-1] Rotate Verifiable Identifier parameters

- `signer` (account) (*mandatory*): (Signer) the `policy_address` of the corporation, whose group policy account executes this message through a passed proposal. This message carries no `corporation` field: the corporation is its only possible signer.
- `vs_id` (uint64) (*mandatory*): id of the `VerifiableService` entry whose identifier is rotated.
- `vid` (string) (*mandatory*): the new identifier string. It MUST be the `reserved_vid` of the entry.
- `transition` (duration) (*optional*): length of the transition window during which the former string remains acceptable to trust resolution for credentials issued under it as defined by the [[ref: VT spec]]. Defaults to `GlobalVariables.vid_rotation_max_transition`; 0 ends the former string at once, for instance after a key compromise. The window is carried by the event of this method and applied by indexers; the VPR does not store it.

##### [MOD-VS-MSG-3-2] Rotate Verifiable Identifier precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-VS-MSG-3-2-1] Rotate Verifiable Identifier basic checks

- if a mandatory parameter is not present, method MUST abort.
- `signer` (account): (Signer) signature must be verified: the message is executed by the corporation's group policy account.
- [[AUTHZ-CHECK-5]](#authz-check-5-corporation-registration-check) MUST pass for `signer`; let `co` be the `Corporation` entry it resolves.
- `vs_id` (uint64) (*mandatory*): a `VerifiableService` entry `vs` with this id MUST exist and `vs.corporation_id` MUST equal `co.id`; else abort.
- `vid` (string) (*mandatory*): `vs.reserved_vid` MUST be set and `vid` MUST equal it, else abort: an entry rotates only to the identifier it reserved ([[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service)), whose form and uniqueness were checked when it was reserved. A reserved identifier replaced after the vote makes the proposal fail, and a failed proposal is final ([GOV-3](#network-governance)).
- `transition` (duration) (*optional*): if provided, MUST be between 0 and `GlobalVariables.vid_rotation_max_transition` (inclusive).

###### [MOD-VS-MSG-3-2-2] Rotate Verifiable Identifier fee checks

Fee payer MUST have the required [[ref: estimated transaction fees]] in its [[ref: account]].

##### [MOD-VS-MSG-3-3] Rotate Verifiable Identifier execution

If all precondition checks passed, method is executed.

Method execution MUST perform the following tasks in a [[ref: transaction]], and rollback if any error occurs.

- define `now`: current timestamp; define `transition_r`: `transition` if provided, else `GlobalVariables.vid_rotation_max_transition`; define `former`: `vs.vid`.
- set `vs.vid` = `vid` and `vs.reserved_vid` = `former`: the two strings are swapped, and no fee is due.

The method MUST emit an event carrying `vs.id`, `former`, `vid` and `transition_until` = `now` + `transition_r`. This event is the only record of the former string: indexers MUST keep it, MUST re-evaluate trust for the entry under the new string and MUST treat `former` as rotated, valid evidence only until `transition_until` and, for credentials of anchored schemas, only for those issued before `now` (a credential of a NO_DIGEST schema, which has no provable issuance time, matches it while the window is open), as specified by the [[ref: VT spec]]. The former string stays with the entry as its `reserved_vid`: no other entry can register it while the corporation keeps it there, and the corporation can rotate back to it with a new proposal. The corporation releases it by clearing or replacing the reserved identifier ([[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service)), and SHOULD NOT do so before `transition_until`; a released string MAY be registered by another entry at once, and while the window of the former holder is open, trust resolution keeps matching the string to the former holder.

> Note: the VPR does not re-validate anything at rotation. The ecosystems that accredited the service validated an organization, not a string; an [[ref: ecosystem governance authority]] whose framework binds accreditation to a particular identifier (a method, a domain) learns the rotation from the event and keeps its usual remedy, revocation of the `Accreditation` entry. Credentials that carry the former string, as issuer or as subject, are re-issued by their issuers during the transition window, and the former DID Document SHOULD stay resolvable until then so that proofs made with its keys still verify.

> Note: there is no message to remove a `VerifiableService` entry. Once registered, an entry is permanent: the credential digests anchored under it, the exchanges run in its context and the `Accreditation` entries bound to it, while they exist, reference its `id`, and trust resolution resolves the issuer of a credential through that link to the entry's identifier for as long as the credential may be evaluated, which the registry cannot know. A wrong identifier string is corrected by reserving the right one and rotating to it ([[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier)), with a transition of 0 when nothing was issued under it; an identifier that is no longer operated, or that its owner no longer needs, has its VS account cleared by [[MOD-VS-MSG-2]](#mod-vs-msg-2-update-verifiable-service) (`clear_vs_account`) and stays registered to its owner. The [[ref: creation fee]] is never refunded.

#### [MOD-VS-MSG-4] Update Module Parameters

Update the Verifiable Service parameters of [[GLO]](#glo-global-variables): `vs_creation_fee`, `vid_rotation_max_transition`, `vs_max_published_credentials` and `vs_max_document_size`.

Can only be executed through a [[ref: governance proposal]].

##### [MOD-VS-MSG-4-1] Update Module Parameters parameters

- `signer` (account) (*mandatory*): (Signer) the [[ref: council account]] (`GlobalVariables.council_account`): this method is executed only through a [[ref: governance proposal]].
- `params` (KeySet<String, String>): the parameters to update and their values.

##### [MOD-VS-MSG-4-2] Update Module Parameters precondition checks

If any of these precondition checks fail, [[ref: transaction]] MUST abort.

###### [MOD-VS-MSG-4-2-1] Update Module Parameters basic checks

- `signer` MUST be `GlobalVariables.council_account`, else abort.
- `params`: size of `params` MUST be greater than 0. For each `param` <`key`, `value`>, `key` MUST be one of the Verifiable Service parameters of [[GLO]](#glo-global-variables), else abort: a module changes its own groups only, and no message changes the immutable parameters nor the Network governance group ([GlobalVariables](#globalvariables)).
- `vs_creation_fee`, if updated, MUST be ≥ 0, and `vid_rotation_max_transition` MUST be a duration > 0, else abort.
- `vs_max_published_credentials`, if updated, MUST be an integer ≥ 0, and `vs_max_document_size` MUST be an integer > 0, else abort.

###### [MOD-VS-MSG-4-2-2] Update Module Parameters fee checks

provided transaction fees MUST be sufficient for execution.

##### [MOD-VS-MSG-4-3] Update Module Parameters execution

for each parameter `param` <`key`, `value`> in `params`:

- update parameter set value = `value` where key = `key`.

#### [MOD-VS-QRY-1] Get Verifiable Service

Anyone CAN execute this method.

##### [MOD-VS-QRY-1-1] Get Verifiable Service query parameters

- `id` (uint64) (*conditional*): the id of the `VerifiableService` entry.
- `vid` (string) (*conditional*): an identifier string; matches the entry whose current `vid` is the string; a reserved identifier matches nothing. Exactly one of `id` and `vid` MUST be provided.

##### [MOD-VS-QRY-1-2] Get Verifiable Service query checks

If any of these checks fail, [[ref: query]] MUST fail.

- exactly one of `id` and `vid` MUST be provided.

##### [MOD-VS-QRY-1-3] Get Verifiable Service execution

Return the matching `VerifiableService` entry with, if any, its [VsAccountBudget](#vsaccountbudget), or an error if none is found. Former identifier strings are not resolvable through this query: they are served by indexers from the rotation events ([[MOD-VS-MSG-3]](#mod-vs-msg-3-rotate-verifiable-identifier)).

#### [MOD-VS-QRY-2] List Verifiable Services

Anyone CAN execute this method.

##### [MOD-VS-QRY-2-1] List Verifiable Services query parameters

- `vs_account` (account) (*mandatory*): the VS account whose entries are listed, served by the index the one-corporation rule requires ([[MOD-DE-MSG-5-2]](#mod-de-msg-5-2-set-vs-account-authorization-basic-checks)). Listing every entry, or listing by corporation or by time, is an indexer function: service entries grow without bound, and no query scans them.
- `response_max_size` (small number) (*optional*): default to 64. Max 1,024.

##### [MOD-VS-QRY-2-2] List Verifiable Services query checks

If any of these checks fail, [[ref: query]] MUST fail.

- `vs_account` MUST be provided.
- `response_max_size` must be between 1 and 1,024. Default to 64 if unspecified.

##### [MOD-VS-QRY-2-3] List Verifiable Services execution

Return the `VerifiableService` entries whose `vs_account` is the given account, ordered by `id`, or an empty list if nothing found.

#### [MOD-VS-QRY-3] List Module Parameters

Anyone CAN execute this method.

##### [MOD-VS-QRY-3-3] List Module Parameters execution

Return the module parameters: `vs_creation_fee`, `vid_rotation_max_transition`, `vs_max_published_credentials` and `vs_max_document_size`.


## Initial Data Requirements

A network of this version starts from a genesis built for it. This specification defines no migration from the state of a chain that runs an earlier version: such a network is started anew. What a genesis produced by exporting the state of a chain of this version carries is stated in [[NGG]](#ngg-genesis-network-governance-framework), [[GLO]](#glo-global-variables), [[TUG]](#tug-genesis-trust-unit-index), [[XRG]](#xrg-genesis-exchange-rate), [[GCO]](#gco-genesis-council) and [[NET-FEE-1]](#net-fee-1-network-gas-price), and the limit on its supply in [[DIST-1]](#dist-1-epoch-payout-order). Two rules bind the time of such a genesis. Its genesis time MUST NOT be earlier than the time of the last block of the exported state, which the genesis state carries ([[TUG]](#tug-genesis-trust-unit-index)), else the genesis is invalid: the first block would run before the dates the state holds, and what had expired would be valid again for that block. And an `x/feegrant` allowance or an `x/authz` authorization whose expiration is at or before that genesis time MUST NOT be carried into it, with whatever the implementation keeps about it, exactly as if the chain had run until then; the `FeeGrant` or `Sponsorship` entry that an allowance realized is carried, ended by expiry. Such a genesis MAY take another chain id; it carries `GlobalVariables.vpr_id`, every stored `json_schema` and every entry with its id unchanged: an entry never changes id, whatever the chain id. Every `json_schema` that a genesis state holds MUST satisfy the rules that [[MOD-CS-MSG-1-2-1]](#mod-cs-msg-1-2-1-create-credential-schema-basic-checks) sets for the form that is stored, and MUST be in that form, with its `$id` set and canonicalized with JCS as [[MOD-CS-MSG-1-3]](#mod-cs-msg-1-3-create-credential-schema-execution) saves it, else the genesis is invalid.

### [GLO] Global Variables

Global variables CAN only be changed by the [[ref: governance authority]] through proposals, except the immutable ones ([GlobalVariables](#globalvariables)).

Default values MUST be set at VPR initialization (genesis). Below you'll find some possible values. These values will have to be defined in the [[ref: governance framework]]. They are those of the first genesis of the chain: a genesis produced by exporting the state of the chain carries its global variables as exported. Every [[ref: creation fee]] MUST be present in the genesis state with a value greater than or equal to 0; the entries a genesis state contains pay none.

**Corporation:**

- `corporation_creation_fee` (number) (*mandatory*): in [[ref: main fiat currency]]; to be defined in the governance framework.

**Ecosystem:**

- `ecosystem_creation_fee` (number) (*mandatory*): in [[ref: main fiat currency]]; to be defined in the governance framework.

**Credential Schema:**

- `credential_schema_creation_fee` (number) (*mandatory*): in [[ref: main fiat currency]]; to be defined in the governance framework.
- `credential_schema_schema_max_size` (number) (*mandatory*): 8192.
- `credential_schema_issuer_grantor_accreditation_validity_period_max_days` (number) (*mandatory*): 3650.
- `credential_schema_verifier_grantor_accreditation_validity_period_max_days` (number) (*mandatory*): 3650.
- `credential_schema_issuer_accreditation_validity_period_max_days` (number) (*mandatory*): 3650.
- `credential_schema_verifier_accreditation_validity_period_max_days` (number) (*mandatory*): 3650.
- `credential_schema_holder_accreditation_validity_period_max_days` (number) (*mandatory*): 3650.
- `credential_schema_presentation_validity_period_max_days` (number) (*mandatory*): 3650.

**Accreditation:**

- `accreditation_max_entries_per_participation` (number) (*mandatory*): 8 (a value from 2 to 64).

**Trust Deposit and Trust Unit Index:**

- `trust_deposit_rate`(number) (*mandatory*): 0.05.
- `main_fiat_currency` (string) (*mandatory*): to be defined in the genesis state (ISO-4217 code); immutable.
- `tu_peg_value_genesis` (decimal) (*mandatory*): 10^e, the number of minor units in one unit of the main fiat currency (100 for USD or EUR), so that one trust unit equals one unit of main fiat currency at genesis.
- `tu_decay_rate` (decimal) (*mandatory*): 0.001 (0.1% per epoch; ≈ 23-month index half-life with a 1-day epoch).
- `epoch_length` (duration) (*mandatory*): 1 day; immutable.
- `vua_reward_rate` (number) (*mandatory*): 0.05.

**Distribution:**

- `validator_node_budget` (decimal) (*mandatory*): to be defined in the governance framework, in [[ref: main fiat currency]].
- `validator_target_uptime` (decimal) (*mandatory*): 0.99.
- `validator_min_uptime` (decimal) (*mandatory*): 0.90.
- `council_budget` (decimal) (*mandatory*): to be defined in the governance framework, in [[ref: main fiat currency]].
- `foundation_budget` (decimal) (*mandatory*): to be defined in the governance framework, in [[ref: main fiat currency]].
- `foundation_account` (account) (*mandatory*): to be defined in the genesis state, under the same rule as an update ([[MOD-DS-MSG-1]](#mod-ds-msg-1-update-module-parameters)): neither the distribution pool account nor a module account that cannot spend.
- `vna_holder_max_yield_rate` (decimal) (*mandatory*): to be defined in the governance framework.
- `unbonding_period` (duration) (*mandatory*): 28 days.
- `bonding_enabled` (boolean) (*mandatory*): false.

**Native denom:**

- `vna_total_supply` (number) (*mandatory*): 1,000,000,000 VNA (10^15 uvna).

**Exchange Rate:**

- `twap_window` (duration) (*mandatory*): to be defined in the governance framework.

**Delegation:**

- `vs_account_fee_period` (duration) (*mandatory*): 1 day.

**Digests:**

- `digest_creation_fee` (number) (*mandatory*): in [[ref: main fiat currency]]; to be defined in the governance framework.

**Verifiable Service:**

- `vs_creation_fee` (number) (*mandatory*): in [[ref: main fiat currency]]; to be defined in the governance framework, low enough for an integrator to register the identifiers of every service it hosts.
- `vid_rotation_max_transition` (duration) (*mandatory*): 180 days.
- `vs_max_published_credentials` (number) (*mandatory*): 16.
- `vs_max_document_size` (number) (*mandatory*): 1,048,576 bytes.

**Network fees:**

- `network_gas_price` (decimal) (*mandatory*): to be defined in the governance framework, in [[ref: main fiat currency]] per unit of gas.
- `max_gas_per_msg_type` (map<string, number>) (*mandatory*): to be set at genesis from the measured gas profile of each message type, with a margin for state-dependent messages (exchanges with many beneficiaries, large schemas, VS account allowance adjustments, group executions).

**Network governance:**

- `vpr_id` (string(32)) (*mandatory*): the chain id of the first genesis with its trailing `-<n>` removed ([GlobalVariables](#globalvariables); `vna-mainnet` for `vna-mainnet-1`); immutable, and carried unchanged by a genesis produced by exporting the state of the chain, whatever chain id that genesis takes.
- `council_account` (account) (*mandatory*): the policy account of the genesis council group ([GCO](#gco-genesis-council)).
- `network_governance_framework_versions` (uint64[]) (*mandatory*): the id of the genesis version ([[NGG]](#ngg-genesis-network-governance-framework)).
- `ngf_acceptance_deadline` (timestamp) (*optional*): null.

**Governance Framework:**

- `gf_acceptance_grace_min` (duration) (*mandatory*): 30 days (2,592,000 seconds); to be confirmed in the governance framework.
- `gf_document_creation_fee` (number) (*mandatory*): in [[ref: main fiat currency]]; to be defined in the governance framework.

### [TUG] Genesis Trust Unit Index

The genesis state of the trust deposit module MUST contain `tu_peg_value`, the pending `tu_decay_rate` (null when none), the epoch origin `epoch_origin` and the number of the last closed epoch (null when none) and, in a genesis produced by exporting a chain, the time of the last block of the exported state. At the first genesis of the chain, `tu_peg_value` equals `GlobalVariables.tu_peg_value_genesis`, nothing is pending, `epoch_origin` is the genesis time and no epoch is closed. A genesis produced by exporting the state of a running chain MUST carry the exported values unchanged: the index keeps declining along wall-clock time from where it was, and the epoch boundaries stay where they were, whatever the time of the new genesis. Re-initializing `tu_peg_value` from `tu_peg_value_genesis` on such a restart would reset the index, inflating the fiat score of every deposit to the genesis peg and pricing new mints at it. The same holds for `network_gas_price_native`: computed at the first genesis, carried unchanged by an exported one ([[NET-FEE-1]](#net-fee-1-network-gas-price)).

### [XRG] Genesis Exchange Rate

The genesis state MUST contain one `ExchangeRate` entry with base (FIAT, `main_fiat_currency`) and quote (COIN, [[ref: native denom]]), its `rate` being the number of base units of native denom per minor unit of the main fiat currency, scaled by `rate_scale`. At the first genesis of the chain the entry has `state` = true, a valid, non-expired `rate`, `anchor_rate` equal to `rate` and `anchor_epoch` 0, and the genesis state contains one `ExchangeRateAuthorization` designating the launch feeder for that entry, with `min_interval` and `max_deviation_bps` set, `rate` × `max_deviation_bps` at least 10000, and an `expiration` later than the genesis time. A genesis produced by exporting the state of the chain carries the entry and its authorizations as exported. Without this entry no transaction fee can be computed and no transaction can be executed ([[NET-FEE-1]](#net-fee-1-network-gas-price)); while the entry is disabled or its rate expired, no [[ref: trust unit]] can be minted, no slash debt repaid, and nothing whose [[ref: creation fee]] is greater than 0 created (a corporation, a verifiable service entry, an ecosystem, a credential schema, a governance framework document, a digest stored directly: the fee is priced at the rate of the block), until governance enables it ([[MOD-XR-MSG-3]](#mod-xr-msg-3-set-exchange-rate-state)) and a feeder pushes a rate ([[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate)). Before the native denom is listed on a market, the [[ref: governance framework]] declares the reference price that the feeder pushes (typically the last sale price); the time-weighted-average rule of [[MOD-XR-MSG-2]](#mod-xr-msg-2-update-exchange-rate) applies once a market exists.

### [GCO] Genesis Council

The genesis state MUST contain the [[ref: council]] group and its decision policy, and `GlobalVariables.council_account` MUST be its group policy account and the admin of both the group and the policy ([GOV-1](#network-governance), [GOV-5](#network-governance)). At the first genesis of the chain, the group MUST have at least three member corporations created at genesis, and each `Corporation` entry created at genesis MUST be complete: its own group and group policy (the policy account being its `policy_address`), one `VerifiableService` entry it owns, referenced by its `vs_id`, one `GovernanceFrameworkVersion` of its [[ref: CGF]] with `version` 1, `active_since` the genesis time and at least one document, and `accepted_ngf_version` 1 ([[NGG]](#ngg-genesis-network-governance-framework)). A genesis produced by exporting the state of the chain carries the council and every corporation as exported: the council has the members it has decided on ([GOV-4](#network-governance)), and a corporation without an identifier keeps `vs_id` null ([[MOD-CO-MSG-1]](#mod-co-msg-1-create-corporation)). Without a council no network-level decision can be taken: no parameter change, no sanction, no new framework version, no upgrade.

## References

### Normative References

[[spec-norm]]
