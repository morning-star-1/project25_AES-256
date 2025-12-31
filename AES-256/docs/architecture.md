# Architecture

## Overview
- Single HTML page with inline JavaScript
- Uses Web Crypto for PBKDF2 and AES-GCM

## Data flow
User input -> key derivation -> encrypt/decrypt -> DOM update

## Key decisions
- Client-side crypto for demo simplicity
- No data leaves the browser
