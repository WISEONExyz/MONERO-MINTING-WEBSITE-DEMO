# PowerShell Setup Guide (SNTS Monero Mint)

This guide sets up the project on Windows PowerShell.

## 1. Prerequisites

Required:
- Node.js (includes `npm`)
- PostgreSQL (server + `psql`)

Optional:
- Monero CLI (`monero-wallet-rpc`) only if you use `MONERO_VERIFY_MODE=wallet_rpc`

## 2. Verify Tools

Run:

```powershell
node -v
npm -v
psql --version
```

If `psql` is not in PATH:

```powershell
& "C:\Program Files\PostgreSQL\16\bin\psql.exe" --version
```

## 3. Install Project Dependencies

From the project root (`MONERO NFT`):

```powershell
npm install
```

Verify app dependencies:

```powershell
npm ls dotenv express helmet pg --depth=0
```

## 4. Configure Environment

Create/edit `.env` in project root:

```env
PORT=3000
NODE_ENV=development
DATABASE_URL=postgres://postgres:YOUR_DB_PASSWORD@localhost:5432/monero_mint
ADMIN_API_KEY=REPLACE_WITH_LONG_RANDOM_VALUE
ADMIN_LOGIN_PASSWORD=REPLACE_WITH_LONG_RANDOM_VALUE
PLATFORM_SIGNING_KEY=REPLACE_WITH_LONG_RANDOM_VALUE
ADMIN_SESSION_SECRET=REPLACE_WITH_LONG_RANDOM_VALUE
COLLECTOR_SESSION_SECRET=REPLACE_WITH_LONG_RANDOM_VALUE
DEFAULT_MINT_AMOUNT_XMR=0.15
MONERO_NETWORK=mainnet
MONERO_VERIFY_MODE=manual
LOCKED_CONTENT_CID=ipfs://YOUR_CID
```

If your DB password has special characters (example `$`), URL-encode it in `DATABASE_URL`.

## 5. Create Database and Apply Schema

```powershell
# Create DB (safe if first time)
& "C:\Program Files\PostgreSQL\16\bin\psql.exe" -U postgres -c "CREATE DATABASE monero_mint;"

# Apply schema
& "C:\Program Files\PostgreSQL\16\bin\psql.exe" -U postgres -d monero_mint -f .\sql\schema.sql

# Verify tables
& "C:\Program Files\PostgreSQL\16\bin\psql.exe" -U postgres -d monero_mint -c "\dt"
```

## 6. Start the App

```powershell
npm run dev
```

Expected server log:

```text
Server running on http://localhost:3000
```

## 7. Verify App Health

In a new PowerShell window:

```powershell
Invoke-WebRequest -UseBasicParsing http://localhost:3000/health | Select-Object -ExpandProperty Content
```

Expected:

```json
{"ok":true,"verifyMode":"manual"}
```

(`verifyMode` may show `wallet_rpc` if configured.)

## 8. Quick Troubleshooting

### `psql` not recognized
- Use full path command:
  `& "C:\Program Files\PostgreSQL\16\bin\psql.exe" ...`

### `password authentication failed for user "postgres"`
- Fix DB password in `.env` `DATABASE_URL`
- Re-test:
  ```powershell
  & "C:\Program Files\PostgreSQL\16\bin\psql.exe" -U postgres -d monero_mint -W -c "select 1;"
  ```

### `relation "... does not exist"`
- Schema not applied (or wrong DB)
- Re-run step 5 using the same DB as `.env`

### App starts but pages break
- Check server logs first
- Then test health endpoint (`/health`)

## 9. Optional: Wallet RPC Mode

Only needed if you want automatic on-chain payment verification.

Set:

```env
MONERO_VERIFY_MODE=wallet_rpc
MONERO_WALLET_RPC_URL=http://127.0.0.1:18083/json_rpc
MONERO_WALLET_RPC_USER=your_rpc_user
MONERO_WALLET_RPC_PASS=your_rpc_password
MONERO_WALLET_RPC_ACCOUNT_INDEX=0
MONERO_MIN_CONFIRMATIONS=10
```

If you stay in manual review mode, keep:

```env
MONERO_VERIFY_MODE=manual
```
