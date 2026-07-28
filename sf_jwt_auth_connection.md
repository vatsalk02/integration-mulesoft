# Salesforce OAuth JWT Bearer Flow — Setup Guide for MuleSoft

This guide walks through setting up the OAuth 2.0 JWT Bearer flow between a Mule application and Salesforce, from scratch — certificate generation, Connected App / External Client App configuration, integration user setup, and the Anypoint Studio connector configuration. It ends with a troubleshooting FAQ covering the most common errors encountered during setup.

## Why JWT Bearer Flow?

Unlike the Authorization Code grant, JWT Bearer is a **server-to-server** flow — no browser redirect, no interactive login, no PKCE requirement. It's the standard pattern for backend integrations where a Mule app needs to authenticate as a fixed identity without human involvement each time a token is needed. Salesforce authenticates the request based on a digitally signed assertion rather than a shared secret in transit.

## Prerequisites
- A Salesforce org where you can create Connected Apps (a free Developer Edition org is highly recommended — trial orgs are restrictive and usually force PKCE).
- OpenSSL on your machine (Git Bash includes it on Windows).
- `keytool` from your JDK (should already be available if you have Java set up).
- Anypoint Studio.

### Step 1: Generate the Private Key and Self-Signed Certificate

Create a clean folder so you don’t mix up files from different attempts:

```bash
mkdir ~/sf-jwt && cd ~/sf-jwt
```

Generate the key and cert in one go (this avoids annoying interactive prompts):

```bash
openssl req -newkey rsa:2048 -nodes -keyout server.key -x509 -days 365 -out server.crt -subj "/CN=MuleJWT"
```

- `-nodes` means the private key isn’t encrypted with a passphrase (fine for dev and testing).
- Keep `server.key` safe — never upload it anywhere. Only `server.crt` goes to Salesforce.

Quick checks:

```bash
ls -la server.key server.crt
openssl x509 -in server.crt -text -noout
```

### Step 2: Convert to Java KeyStore (.jks)

The Salesforce Connector in Studio needs a `.jks` file. Here’s the reliable way:

```bash
# Create PKCS12 first
openssl pkcs12 -export -in server.crt -inkey server.key -out keystore.p12 -name mulejwt -passout pass:YourPasswordHere

# Convert to JKS
keytool -importkeystore -srckeystore keystore.p12 -srcstoretype PKCS12 -srcstorepass YourPasswordHere \
        -destkeystore keystore.jks -deststoretype JKS -deststorepass YourPasswordHere -destkeypass YourPasswordHere
```

**Important**: Use the exact same password everywhere and type it manually in Studio later. Mismatches between store and key passwords cause a lot of headaches.
•	-srcstorepass — password to unlock and read the source .p12 file being converted.
•	-deststorepass — password to open/access the destination .jks keystore file as a whole.
•	-destkeypass — password to unlock the specific private key entry stored inside the keystore.


Verify it:

```bash
keytool -list -v -keystore keystore.jks -storepass YourPasswordHere
```

You should see the `mulejwt` alias.

### Step 3: Create the Connected App in Salesforce

Go to **Setup → App Manager → New Connected App** (or New External Client App).

Under OAuth settings:
- Check **Enable OAuth Settings**
- Add a dummy Callback URL (e.g. `https://login.salesforce.com/services/oauth2/callback`)
- Add these scopes: `api` and `refresh_token, offline_access`
- Check **Use digital signatures** and upload your `server.crt` file
- Save and wait a few minutes for it to propagate

### Step 4: Set Pre-Authorization Policies

Since this is a non-interactive flow, you need to pre-authorize users:

1. On the Connected App → **Manage → Edit Policies**
2. Set **Permitted Users** to **Admin approved users are pre-authorized**
3. Save
4. Now assign the relevant **Permission Set** or **Profile** under Manage Profiles/Permission Sets

This step is where most people get stuck — see the FAQ below.

### Step 5: Create a Dedicated Integration User

Don’t use your personal account. Create a proper integration user:

- **Setup → Users → New User**
- Use a clear name like “Integration MuleSoft”
- Choose **Salesforce** license (not Identity — the Identity license is too limited for most integrations)
- Give it System Administrator profile for testing (or a restricted one in real setups)
- Save and activate the user

### Step 6: Create and Assign a Permission Set

1. Create a new Permission Set (e.g. `JWT_Integration_User`)
2. Assign it to your integration user
3. Go back to the Connected App and make sure this Permission Set is added under Manage Profiles/Permission Sets

### Step 7: Configure the Connector in Anypoint Studio

In your Salesforce Config (OAuth JWT type):

| Field              | Value |
|--------------------|-------|
| Consumer Key       | From the Connected App |
| Key Store          | Path to your `keystore.jks` |
| Store Password     | The password you used |
| Certificate Alias  | `mulejwt` |
| Principal          | Exact username of the integration user |
| Token Endpoint     | `https://login.salesforce.com/services/oauth2/token` (use test.salesforce.com for sandboxes) |
| Audience URL       | `https://login.salesforce.com` |

Type the password manually instead of pasting it. Hit **Test Connection** — if it works, you’re good to go.

### FAQ – Common Issues

**invalid_grant: user hasn't approved this consumer**  
This is the #1 error. Double-check that the integration user’s Permission Set (or Profile) is correctly added to the Connected App’s authorized list, the user is active, and you’ve waited a few minutes after changes.

**Keystore was tampered with, or password was incorrect**  
Almost always caused by mismatched store/key passwords during conversion. Regenerate the JKS with matching `-deststorepass` and `-destkeypass`.

**missing required code challenge**  
You’re probably still on Authorization Code flow. Either switch to JWT Bearer or disable PKCE on the Connected App (only possible in Developer Edition orgs).

**'openssl' is not recognized** (Windows)  
Use Git Bash — it comes with OpenSSL.

**Identity license only shows limited profiles**  
That’s normal. Use the regular **Salesforce** license instead.

### Quick Checklist

- [ ] Private key + cert generated
- [ ] Converted to .jks with matching passwords
- [ ] Connected App created with digital signature uploaded and proper scopes
- [ ] Set to “Admin approved users are pre-authorized”
- [ ] Dedicated integration user with Salesforce license
- [ ] Permission Set created and linked everywhere
- [ ] Studio config filled in correctly
- [ ] Test Connection works

Let me know in the comments if you run into any weird issues — happy to help debug!

---

