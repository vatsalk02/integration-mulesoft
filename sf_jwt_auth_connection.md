Salesforce OAuth JWT Bearer Flow with MuleSoft – Step-by-Step Setup Guide

This guide walks you through setting up the OAuth 2.0 JWT Bearer flow between a Mule app and Salesforce, starting from scratch. We'll cover certificate generation, Connected App configuration, creating a proper integration user, and wiring everything up in Anypoint Studio. At the end, I’ve included a troubleshooting section with the errors I see most often.
Why JWT Bearer Flow?
If you’ve built integrations in MuleSoft, you already know the pain: most APIs need secure, reliable authentication especially when connecting to Salesforce.
The JWT Bearer Flow is usually the best choice for MuleSoft → Salesforce integrations because it’s purpose-built for server-to-server communication.
The Problem with Other Flows (like Authorization Code)
•	Authorization Code + PKCE is designed for user-facing apps (web apps, mobile apps, etc.). It requires a browser redirect and user login.
•	In MuleSoft, this means your flow would need to handle redirects, store refresh tokens, manage user sessions, and deal with PKCE challenges.
•	That’s overkill and messy when your Mule application is just acting as a backend service calling Salesforce APIs on a schedule, via triggers, or as part of a system-to-system process.
You don’t want your integration depending on a human logging in every time it needs a token.
Why JWT Bearer Makes Sense in MuleSoft
The JWT Bearer Flow lets your Mule application authenticate as a dedicated integration user using a signed JWT assertion (instead of a username/password or shared secret).
Here’s why MuleSoft developers love it:
•	No user interaction — Fully automated. Your Mule app can get a new access token whenever it needs one.
•	High security — Authentication is based on a digitally signed JWT using your private key. Salesforce verifies it with the public certificate you uploaded. No sensitive credentials travel over the wire.
•	Simple & Reliable in Anypoint Studio — The Salesforce Connector has native support for OAuth JWT. You just point it to your keystore, consumer key, and integration user — and it handles token refresh automatically.
•	Great for unattended processes — Batch jobs, real-time API syncs, event-driven flows, System APIs, Process APIs — any backend integration where Mule is the client.
•	Better governance — You use a dedicated integration user with least-privilege permissions, instead of a real person’s account.
In short: Authorization Code = “A person is using the app” JWT Bearer = “One system is talking to another system”
This is exactly the pattern you want for most enterprise MuleSoft + Salesforce integrations.


Prerequisites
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

