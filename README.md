# Contacts DB

A private, password-protected contacts browser. The database is encrypted (AES-256-GCM) and can only be read with the correct password. Even though this repo is public, the contents of the database are useless ciphertext without the password.

## How it works

1. Visit the GitHub Pages URL
2. Enter the password
3. The browser downloads ~220 MB of encrypted chunks, decrypts them locally, and loads the database into DuckDB-WASM
4. All queries run in your browser — nothing leaves your machine

## Tech

- **DuckDB-WASM** for the in-browser SQL engine
- **AES-256-GCM** + PBKDF2-SHA256 (250K iterations) for encryption
- Plain HTML/CSS/JS, no build step

## File layout

```
/
├── index.html              # the app
├── db/
│   ├── manifest.json       # salt, IV, chunk metadata
│   └── chunk_000.bin..N    # encrypted database chunks (45 MB each)
└── duckdb-wasm/            # bundled WASM engine
```
