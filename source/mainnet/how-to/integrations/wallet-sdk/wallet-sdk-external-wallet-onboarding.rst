.. _wallet-sdk-external-wallet-onboarding:

============================================
Onboard users from external identity wallets
============================================

.. admonition:: At a glance

   This guide explains how to test **1-click external-wallet onboarding** on Concordium using existing identity wallets such as an **EUDI Wallet** (PID SD-JWT VC) or **Google Wallet** (mDL over OpenID4VP). It covers both the **native account issuance** handoff pattern on a local P10 stack and the **derived Web3 ID (CIS-4) zero-knowledge credential** path that can be tested today without waiting on production identity provider approval.

.. note::

   The examples linked in this guide are **pre-release reference fixtures** intended for Local Stack and Testnet integration testing. Production native identity issuance from external wallets requires an approved identity provider integration and relying-party registration for each wallet profile.

Overview of the two onboarding paths
====================================

Integrators targeting frictionless onboarding for users who already hold a national-authority digital identity wallet can evaluate two complementary paths:

1. **Native Concordium account creation (signed evidence handoff)**:
   A user-controlled signer generates a standard ``IdentityRequestV1``, obtains a single verified external-wallet presentation, and passes a short-lived Ed25519 handoff assertion to the identity provider. The identity provider returns a standard Concordium identity object, and the signer deploys an ordinary account credential (zero sender fee).
2. **Derived Web3 ID credential with CIS-4 status (pre-production IDP bridge)**:
   Where a use case needs selective-disclosure zero-knowledge proofs (for example age or EU/US residency checks) before production native IDP issuance is live, an issuer verifies the external wallet presentation once, binds a fresh holder key, and issues a Concordium Web3 ID credential anchored in a CIS-4 registry. Native account ownership and CIS-8004 Agent Registry minting remain separate native-account operations.

Signed handoff boundaries
=========================

To prevent signer substitution, replay, or cross-network attacks during native external-wallet onboarding, every handoff assertion MUST bind:

- **Genesis hash** of the target Concordium network.
- **Pre-identity request digest** (canonical SHA-256 over the serialized ``IdentityRequestV1``).
- **Intended signer public key** controlled by the user's local or origin-isolated browser signer.
- **Relying-party origin**, **evidence profile**, and a **single-use nonce** with short expiry.

Eligibility-only profiles (such as an anonymous age-over-18 check) MUST NOT authorize native Concordium identity issuance.

Reference examples and reproduction
===================================

All reference implementations below are self-contained and runnable from a clean clone:

- **Local Stack opt-in external wallet bridge (CC-2)**:
  `Concordium/concordium-local-stack#13 <https://github.com/Concordium/concordium-local-stack/pull/13>`_ adds an opt-in ``--profile external-wallet-verifier`` Docker Compose profile exposing RFC 9901 SD-JWT VC and synthetic OpenID4VP mDL verification on port ``7022`` alongside the standard P10 ``identity-provider-service``. Default ``docker compose up`` behavior is unchanged.
- **JavaScript SDK 1-click onboarding example (CC-1)**:
  `Concordium/concordium-node-sdk-js#730 <https://github.com/Concordium/concordium-node-sdk-js/pull/730>`_ demonstrates building ``IdentityRequestV1``, binding the signed handoff assertion to the intended signer key, deploying the account credential, and independently verifying finalized account readback.
- **Derived Web3 ID + CIS-4 example (CC-5)**:
  `Concordium/concordium-dapp-examples#258 <https://github.com/Concordium/concordium-dapp-examples/pull/258>`_ demonstrates issuing a derived Web3 ID credential from EUDI PID or Google Wallet mDL evidence with CIS-4 revocation and an independent predicate verifier.

Quick local verification
------------------------

Start the opt-in Local Stack bridge (or run its zero-dependency unit tests directly):

.. code-block:: console

   docker compose --profile external-wallet-verifier up --detach
   node --test external-wallet-verifier/test/handoff.test.mjs

Run the SDK deterministic signer-binding checks without a live node:

.. code-block:: console

   yarn run-example ./external-wallet-onboarding/onboarding.ts --fixture-only

Run the independent derived Web3 ID (CIS-4) verification suite:

.. code-block:: console

   node --test external-wallet-web3id/test/web3id.test.mjs

Account readiness, recovery limits, and conformance
===================================================

Account deployment, identity-proof readiness, and recovery have distinct operational boundaries:

- **Finalized readback**: Always wait for credential deployment finalization and verify account existence via ``getAccountInfo`` before treating an account as usable.
- **Retained-factor seedless restore (rCuK)**: On the current protocol, seed-phrase-free restore requires a user-retained recovery factor combined with an independent trustee and on-chain policy epoch commitment. See the reference example in `Concordium/concordium-dapp-examples#259 <https://github.com/Concordium/concordium-dapp-examples/pull/259>`_.
- **Total-loss same-account recovery limits**: Current protocol rules reject removing credential index ``0`` (``RemoveFirstCredential``) and require the credential being updated to sign ``UpdateCredentialKeys`` (``CredentialHolderDidNotSign``). See the conformance runner in `Concordium/concordium-node-sdk-js#731 <https://github.com/Concordium/concordium-node-sdk-js/pull/731>`_ and the draft **Origin-ID Native Recovery Authority RFC** in `Concordium/concordium-update-proposals#95 <https://github.com/Concordium/concordium-update-proposals/pull/95>`_.
- **Dependent grant invalidation**: Whenever account credentials or keys change, recompute a canonical account-authority fingerprint over finalized credential state and require explicit owner reauthorization for dependent delegated grants.
