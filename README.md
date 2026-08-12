# Node Messenger

**Anonymous. Encrypted. Post-Quantum Ready.**

Node Messenger is a secure messaging app and encrypted vault designed for people who need private, anonymous, censorship-resistant communication.

Unlike traditional messengers, Node Messenger uses no servers, no accounts, no phone numbers, and no cloud services. All communication flows directly between devices using the Tor network, protecting users from surveillance, metadata collection, and IP exposure.

With hybrid post-quantum cryptography on **every message** (Mode 3-Full: per-frame ML-KEM-768 encapsulation mixed into the body AEAD key), post-compromise security via the Triple Ratchet, hardware-backed vault protection, and advanced anti-forensics features, Node Messenger provides strong security even against sophisticated adversaries - including "harvest now, decrypt later" attacks by future quantum adversaries.

## Package

- Application ID / namespace: `com.phireox.node`
- App name: **Node Messenger**

## Rebrand note

This repository contains the complete rebrand of the original Zerion project to Node Messenger, including:
- All package names changed to `com.phireox.node`
- Module folders renamed from `zerion-*` to `node-*`
- Class names, resources, imports, docs, and user-facing strings updated
- App display name set to "Node Messenger"

Full source is available as a downloadable archive (see releases or contact for the complete tree).

## Build

This is an Android multi-module Gradle project. See original documentation for build instructions (requires Android SDK, NDK, etc.).

## License

See LICENSE.txt (original project license).
