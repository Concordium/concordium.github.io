.. include:: ../../../variables.rst
.. _integrating-identity-layer:

=================================
Integrating Concordium's ID layer
=================================

.. admonition:: At a glance

   This guide explains the two approaches for integrating Concordium's identity layer into your wallet: direct integration with an identity provider, or offloading identity management to the Concordium ID App. No implementation prerequisites are needed to read this page. After reading this, you will be able to make an informed architectural decision on which integration path is right for your project.

Every account on Concordium is backed by a verified identity, requiring a balance between compliance and on-chain privacy. The process begins with an off-chain :term:`Identity Provider (IDP)<Identity Provider>` who issues a sensitive :term:`identity object` to the user. This object is the cryptographic root of the user's on-chain presence.

Your wallet's role is to facilitate the use of this identity object to create public on-chain accounts, ensuring privacy by anchoring the user's identity without exposing personal data. This guide outlines the two primary integration paths for managing the identity creation process and its associated data.


.. _option-1-direct-idp:

Option 1: direct ID provider integration
========================================

In this model, your wallet integrates directly with an IDP's API. You can select from a list of :ref:`pre-approved IDPs<key-participants>` already integrated with the network, or you can bring your own preferred provider. If you bring your own, the IDP must work with the Concordium team to complete an onboarding process and become a recognized issuer on the network. Once an IDP is chosen, your application manages the entire verification flow, from generating cryptographic requests to receiving the final identity object.

**Advantage:** You maintain complete control over the entire user journey, allowing for a seamless and fully branded in-app experience.

**Consideration:** This approach requires more development overhead and means your wallet assumes full responsibility for the secure storage and lifecycle management of the user's sensitive identity object.

**Developer Tools:** The :ref:`Concordium SDK<wallet-sdk>` is designed for this path. It provides all the necessary functions to generate keys, create identity requests, and construct on-chain transactions. Alternatively, you can use the the :ref:`Concordium Client CLI<concordium-client>` or interact with the node directly.


.. _option-2-id-app:

Option 2: integration via the Concordium ID App
===============================================

This approach offloads the entire identity lifecycle to the dedicated Concordium ID App. Your wallet uses the WalletConnect protocol to securely connect with the ID App, which manages and stores the identity object. Your wallet simply requests the necessary commitments for account creation, without ever taking custody of the private credential itself.

How account creation works
--------------------------

The ID App holds the identity. Your wallet holds the account keys. An account is created in four steps:

#. **Your wallet provides the account key pair.** The private key never leaves your wallet and is never shared with the ID App.

#. **Your wallet sends the account public key to the ID App** over WalletConnect, as an account creation request.

#. **The ID App builds the account creation payload.** After the user approves the request, the ID App uses the identity object to build an unsigned credential deployment transaction for that public key. It returns the transaction to your wallet together with the new account address.

#. **Your wallet signs and submits.** Your wallet signs the credential deployment transaction with the account private key and submits it to the chain. Creating an account costs no transaction fee.

The account key does not have to come from a seed phrase. Your wallet can use its existing key management, so the key can be held in a hardware security module (HSM) or by a custody provider's multi-party computation (MPC) signer. In that case only the public key is passed to the ID App, and the custody system signs the credential deployment transaction.

The ID App can also hold a :ref:`company identity<company-identities>`, so the same flow applies when the account belongs to a legal entity.

**Advantage:** This method simplifies integration and removes the significant security burden of storing and managing the user's private identity object.

**Consideration:** The user is temporarily directed outside of your wallet's UI to the Concordium ID App to complete the process.

**Developer Tools:** The TypeScript-based `Concordium ID App SDK <https://www.npmjs.com/package/@concordium/id-app-sdk>`_ (``@concordium/id-app-sdk``) manages the communication and secure data transfer between your wallet and the Concordium ID App. It provides the functions to build the account creation request, sign the returned credential deployment transaction and submit it. The integration guide is included in the package and published in the `SDK repository <https://github.com/Concordium/id-app-sdk/blob/main/docs/Concordium-IDApp-SDK-v1.2-Integration-Guide.pdf>`_.

Making your decision
====================

Choosing between these two options is a key architectural decision. The choice involves balancing the level of control you want over the user experience against the development and maintenance resources required.

To help you make an informed choice, we recommend reviewing our :ref:`detailed guide on Concordium's identity layer<reference-identity>`. For a practical example, you can explore the source code of `Concordium Wallet <https://github.com/Concordium/cryptox-android>`_, an open-source reference wallet, which provides a complete implementation of :ref:`option 1<option-1-direct-idp>`.



