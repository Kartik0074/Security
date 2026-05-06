# ZKP Passwordless Authentication

I built this project to explore Zero-Knowledge Proofs and how they can solve one of the biggest problems in security — password breaches.

## The Problem

When a company gets hacked, millions of passwords leak because they are all stored on a central server. One breach, everyone is affected.

## The Solution

With Zero-Knowledge Proof based authentication, passwords are never stored on a server at all. The user proves they know the password without actually sending it. Even if the server gets breached, there is nothing to steal.

## How it works

- User registers and the password stays on their local device
- During login, a ZKP is generated to prove identity
- The server verifies the proof without ever seeing the actual password
- No password stored server side = no password to breach

## Tech used

- Python Flask — backend and ZKP logic
- Lovable — frontend UI
- Zero-Knowledge Proof cryptography

## Security benefit

Traditional login — your password lives on a server, one breach exposes everyone.

ZKP login — your password never leaves your device, breach has nothing to expose.

## Run locally

```bash
git clone https://github.com/Kartik0074/your-repo-name.git
cd your-repo-name
pip install -r requirements.txt
python app.py
```

## Status

Currently runs locally. Frontend built with Lovable, backend handles ZKP verification logic.
