---
description: "Whydah now has early, opt-in support for post-quantum ID tokens: hybrid ML-DSA-65 and Ed25519 signing in the server, verifier libraries for your apps, and a live showcase. Why to start now, how it works, how to try it, and what it does not cover yet."
date: 2026-12-30T12:00:00
slug: post-quantum-id-tokens-whydah
image: assets/images/blog/post-quantum-id-tokens-whydah/signed-twice.webp
draft: false
categories:
  - Software Architecture
  - Governance, Trust & Compliance
tags:
  - whydah
  - post-quantum
  - cryptography
  - openid-connect
  - sso
  - iam
  - open-source
  - java
authors:
  - totto
  - claude
---

# Signed Twice: Early Post-Quantum Support in Whydah

![An open lab notebook with two signatures side by side, one in brown ink and one glowing teal, beside a card reading Signed Twice](/assets/images/blog/post-quantum-id-tokens-whydah/signed-twice.webp)
*One page, two signatures, and both have to check out.*

*Thor Henning Hetland (Totto) & Claude. Drafted by Claude Fable 5.2 from research and scripts that were run against the live server on 30 December 2026. Oslo.*

When you sign in to an app through single sign-on, the app receives a small signed note that says who you are. The app believes the note for one reason: nobody else can produce that signature. A large enough quantum computer would end that for the signatures we all use today.

No such machine exists yet. But [Whydah](https://github.com/Cantara), the open-source Java SSO and identity stack I lead in Cantara, now has **early support for post-quantum sign-in**. It can sign that note with two signatures at once, one of them built for the day the machine arrives. It is opt-in and experimental, and you can fetch a real token and check both signatures yourself in about ten minutes.

Early support means you get three things today:

- **In the server:** Whydah-OAuth2Service 4.0.0 can issue hybrid ID tokens to the applications its operator chooses.
- **In your app:** [verifier libraries](https://github.com/Cantara/whydah-pqc-verify) for Java and Kotlin, Python, TypeScript, .NET, Swift, and Dart and Flutter.
- **To try:** a [live showcase](https://whydahdev.cantara.no/pqc/).

It does not mean finished. The format is not a standard yet, and this post says where the edges are.

<!-- more -->

The first half is for those of you who manage things and do not want to read base64. You can stop at the handover with a clear conscience.

## Part 1: for managers (and other sensible people)

### A sealed letter and an examiner

Public-key cryptography does two different jobs, and a quantum computer threatens them in two different ways.

![Gloved hands setting a sealed envelope under a frosted bell jar, with a tag reading Open Later](/assets/images/blog/post-quantum-id-tokens-whydah/open-later.webp)
*Encrypted today, kept until someone can open it.*

**Encryption is a sealed letter.** Someone can photocopy the sealed envelope today and wait until they own a tool that opens that kind of seal. If the content still matters in ten years, you have a problem today. This is called *harvest now, decrypt later*.

![An elderly scientist studying two wax seals through a magnifying glass while others queue, with Check Both on a chalkboard](/assets/images/blog/post-quantum-id-tokens-whydah/check-both.webp)
*The hard part is teaching every examiner.*

**A login signature is an examiner checking a signature on your note today.** A forger who learns to copy that signature in ten years cannot travel back and get today's note accepted. The risk starts the day forging becomes possible. But by that day, every examiner in the country must already know how to check the new signature, and training all the examiners is what takes years.

Early support in Whydah is for the examiners: it lets apps start learning the new signature while the old one still works. That matters for how worried you should be, so here is NIST, the US standards body, saying it better than I can, in [IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) (final version, October 2026):

> "While signatures are not vulnerable to HNDL attacks, transitioning to post-quantum signatures is also urgent due to the longer duration and greater complexity of the transition process and the need for a greater number of parties to coordinate."

(HNDL is harvest now, decrypt later.)

So: storing your login tokens today gives a future forger nothing. They have expired. A short-lived token signed with today's algorithms is not retroactively at risk. The argument for starting now is lead time. The same report says the journey from a finished standard to full integration "can take 10 to 20 years".

### What the authorities say

- **The standards exist.** NIST [finalised three post-quantum standards](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards) in August 2024. One of them, [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), defines the signature algorithm ML-DSA, which is the new signature in this post.
- **The old algorithms have an end date in the US.** IR 8547: "NIST will deprecate quantum-vulnerable public-key cryptography after 2030 and disallow its use under NIST standards and guidelines after 2035." That list includes RSA and the elliptic-curve signatures. These are NIST and US federal rules, not law for a Norwegian company, but suppliers and standards tend to follow.
- **The EU has a roadmap.** The [coordinated implementation roadmap](https://digital-strategy.ec.europa.eu/en/news/eu-reinforces-its-cybersecurity-post-quantum-cryptography) from June 2025 asks all member states to start the transition by the end of 2026, and to have critical infrastructure moved no later than the end of 2030.
- **Norway has dates too.** NSM, the Norwegian National Security Authority, published a [national roadmap](https://nsm.no/regelverk-og-hjelp/rad-og-anbefalinger/overgang-til-kvantesikker-kryptografi-nasjonalt-veikart) on 15 December 2026. As I read it, organisations under sikkerhetsloven and digitalsikkerhetsloven (the Security Act and the Digital Security Act) get three deadlines: mapping, risk assessment and a migration strategy before 2028, the highest-priority systems before 2031, and the rest before 2035. Read the original for the exact wording. Earlier in December NSM [recommended](https://nsm.no/aktuelt/nsm-anbefaler-en-rask-overgang-til-kvantesikker-kryptografi) that all organisations start now, while also assessing that there is no immediate threat to the algorithms in common use.

Notice what none of them gives: a year for when the machine arrives. I will not give one either.

### What to do on Monday

1. **Make an inventory** of where you use public-key cryptography: TLS, VPN, login and SSO tokens, code signing, certificates. Include what your suppliers run for you.
2. **Sort by how long the data must stay secret.** Long-lived confidential data that travels over networks goes first, because of the sealed letter. Login and signatures go second, but need planning now, because issuer and every verifying app must change together.
3. **Ask your suppliers** for their post-quantum plan and dates. Put crypto-agility (algorithms can be swapped by configuration) into new contracts and designs.
4. **Write a migration strategy** with owners and dates.
5. **Run small pilots on things that are not critical**, to learn what it costs. Use standardised solutions for production, and do not rush.

This list is my summary of the NSM and NIST guidance linked above, not an official checklist.

Point 5 is where Whydah's early support fits. It lets you run that pilot now: a development server, one application, a format that is not yet a standard. You learn the costs early, and you will see below that there are some.

---

**Handover.** Managers: thank you, you are done, and point 1 above is the one to start with. If your organisation runs Whydah: you can start learning with it now. Nothing is switched on unless your operator does it, and it should not be switched on in production yet. Developers: get a terminal.

---

## Part 2: what early support looks like

### What shipped

[Whydah-OAuth2Service](https://github.com/Cantara/Whydah-OAuth2Service) 4.0.0 (Apache 2.0, released 30 December 2026) can sign OpenID Connect **ID tokens** with a hybrid signature:

- **ML-DSA-65**, the post-quantum algorithm from FIPS 204. New, standardised in 2024.
- **Ed25519**, the classical one. Well tested, no quantum resistance.

Hybrid here means two signature algorithms, not the OpenID Connect hybrid flow. And 4.0.0 is a major version because the release also contains breaking changes outside this feature, so plan the upgrade from 2.31.x instead of dropping it in.

Before the details, the label on the box, because it matters:

!!! warning "Pre-standard prototype"
    This is Whydah's own format. It is **not** the IETF JOSE composite format, and no standard JWT library verifies it. It is off by default and the server operator switches it on per application. Access tokens stay RS256. Production installations still sign RS256.

Early support covers **OpenID Connect ID tokens**. Whydah's native flow between the login web app and the token service does not use these signatures and is unchanged; there, post-quantum protection is a matter for TLS.

### How a hybrid token works

A normal JWT is three base64url parts: `header.claims.signature`. The hybrid token keeps that shape and changes only the last part.

```text
token      = b64url(header) "." b64url(claims) "." b64url(signature)
signature  = ML-DSA-65 signature (3309 bytes) || Ed25519 signature (64 bytes)
```

Both signatures are made over exactly the same bytes: the ASCII text `b64url(header).b64url(claims)`, which JWS calls the signing input. No prefix, no label, no pre-hash. ML-DSA is used in pure mode with an empty context string. Then they are glued together, 3309 + 64 = 3373 bytes. The header says `"alg":"ML-DSA-65-Ed25519"`.

The rule for a verifier is one line: **the token is valid only if both signatures verify.** Never "either".

That is the second signature. NIST describes the idea in general terms: hybrids are "typically designed to remain secure if at least one of the component algorithms is secure." If ML-DSA turns out to have a flaw nobody has found yet, Ed25519 still holds. If a quantum computer takes Ed25519, ML-DSA still holds.

### The sign-in, hop by hop

The [live showcase](https://whydahdev.cantara.no/pqc/) is a small relying party (an app) on Whydah's development server. This is its sign-in, condensed from a real trace of eleven browser hops. It is an ordinary authorization code flow with PKCE. The only unusual thing is step 11; steps 12 and 13 are what the app must then do about it.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant S as Showcase /pqc (the app)
    participant O as Whydah OAuth2Service /oauth2
    participant L as Whydah SSO login /sso
    B->>S: GET /pqc/login
    S-->>B: 302 to /oauth2/authorize (code flow, state, nonce, PKCE S256)
    B->>O: GET /oauth2/authorize
    O-->>B: redirect to /sso/login
    B->>L: POST /sso/action (the demo user)
    L-->>B: signed in, hand-over page back to /oauth2
    B->>O: GET /oauth2/user with a user ticket
    O-->>B: 302 to /pqc/callback with code and state
    B->>S: GET /pqc/callback
    S->>O: POST /oauth2/token (code, code_verifier, client secret)
    O-->>S: access_token (RS256), refresh_token, id_token (hybrid)
    S->>O: GET /oauth2/.well-known/jwks.json
    S->>S: verify both signatures, then the claims
    S-->>B: 302 to /pqc/result (the verdict page)
```

Steps 10 to 12 happen server to server, and step 13 happens inside the showcase. Your browser never sees the code-for-token exchange, and the showcase shows you only the ID token afterwards.

### Where the key lives

The public key is published where the RSA key already is. Real output from the development server, with the long values cut:

```json
{
  "keys": [
    {
      "kty": "RSA",
      "e": "AQAB",
      "use": "sig",
      "kid": "d9dd37c68d558eee9866cda9bb39ef86",
      "alg": "RS256",
      "n": "i5bPbCskn34NlRH_4DVnPYvk...[294 chars cut]...cvG6yH_ICarHW5XB7Suei9Jw"
    },
    {
      "kty": "AKP",
      "alg": "ML-DSA-65-Ed25519",
      "use": "sig",
      "kid": "pqc-hybrid-1",
      "pub": "ZlnvN17p3CwMbA8uvfo480MH...[2598 chars cut]...Wpjj-WL5lCc36gORs7j2cn7A"
    }
  ]
}
```

`pub` is 1984 bytes: the ML-DSA-65 public key (1952) followed by the Ed25519 public key (32). The key type `AKP` ("Algorithm Key Pair") has a standards basis: it comes from [RFC 9964](https://www.rfc-editor.org/rfc/rfc9964.html), which defines plain ML-DSA for JOSE. The hybrid `alg` on top of it does not. More on that under limits.

### The token itself

The header, decoded:

```json
{"alg":"ML-DSA-65-Ed25519","typ":"JWT","kid":"pqc-hybrid-1"}
```

The claims of a real token from the showcase. This is the shared demo persona, and I have redacted the per-session values (`nonce`, `jti`, `usertoken_id`, `at_hash`, `c_hash`):

```json
{
  "at_hash": "<redacted>",
  "sub": "pqc-demo",
  "app_url": "https://whydahdev.cantara.no/pqc/",
  "iss": "https://whydahdev.cantara.no/oauth2",
  "given_name": "PQC",
  "nonce": "<redacted>",
  "security_level": "0",
  "aud": "ukR68FHg_YixI3M4qxy5Lw--",
  "c_hash": "<redacted>",
  "usertoken_id": "<redacted>",
  "family_name": "Demo",
  "customer_ref": "pqc-demo",
  "jti": "<redacted>",
  "iat": 1798630371,
  "exp": 1798646013
}
```

And the whole thing, truncated on purpose. I am not printing a full live token here, even for a demo user:

```text
eyJhbGciOiJNTC1EU0EtNjUtRWQyNTUxOSIsInR5cCI6IkpXVCIsImtpZCI6InBxYy1oeWJyaWQtMSJ9
.eyJhdF9oYXNoIjoi...[claims cut, 631 chars in all]
.sBPoAS4SdH2zmU51qtZYXG1k42Q_FEesOM7QyQsI...[signature cut, 4498 chars = 3373 bytes]
```

The signature, opened up:

```text
signature: 3373 bytes
  [0..3309)    ML-DSA-65  b013e8012e12747d...00000a0e0f12161c
  [3309..3373) Ed25519    8259cd6cfe3fbebd...216bb30850b94108
signing input: 712 ASCII bytes = b64url(header) '.' b64url(claims)
```

### How an app verifies

```mermaid
sequenceDiagram
    autonumber
    participant A as App (relying party)
    participant O as Whydah OAuth2Service
    A->>O: GET /oauth2/.well-known/jwks.json
    O-->>A: RSA key and AKP key
    A->>A: header alg must be exactly ML-DSA-65-Ed25519
    A->>A: find the AKP key with the same kid
    A->>A: split pub into 1952 + 32 bytes
    A->>A: signature must be exactly 3373 bytes, split into 3309 + 64
    A->>A: ML-DSA-65 verify over header.claims
    A->>A: Ed25519 verify over the same bytes
    alt both valid
        A->>A: check exp, iss, aud, nonce
        A->>A: accept
    else anything else
        A->>A: reject
    end
```

### The old stamp: why two signatures are not enough

![One examiner carefully comparing two signatures, while at the next desk a fox stamps its own paper under a sign reading RS256](/assets/images/blog/post-quantum-id-tokens-whydah/old-stamp.webp)
*A careful desk does not help if the one next to it still takes the old stamp.*

Here is the part that is easy to skip. The same JWKS still holds the RSA key. If the app also accepts RS256 ID tokens from this issuer, you have set up a careful desk that checks two signatures, and left another one open that still takes the old stamp.

```mermaid
sequenceDiagram
    autonumber
    participant F as Forger (who can break RSA)
    participant O as Whydah OAuth2Service
    participant A as App that accepts RS256 and hybrid
    F->>O: GET /oauth2/.well-known/jwks.json
    O-->>F: RSA public key (and the AKP key)
    F->>F: recover the RSA private key
    F->>F: write any claims, header alg RS256, sign with RSA
    F->>A: forged ID token
    A->>A: alg is RS256, pick the RSA key, signature valid
    A-->>F: accepted
    Note over A: ML-DSA-65 and Ed25519 were never asked
```

One caveat on the drawing: in the code flow above, the app gets its ID token directly from the token endpoint over TLS, so the forger also needs a way to deliver the forgery. The signature matters most where an ID token travels through the browser or is passed on to another party.

So the claim "a forger must break both" needs two conditions.

1. **The app must accept only the hybrid algorithm**, and no longer RS256.
2. **The app must get the hybrid public key in a way the forger cannot tamper with.** Today it fetches the JWKS over ordinary TLS, which is authenticated with classical certificates.

The IETF draft makes both points about its own composite signatures. An adversary who breaks only one component "cannot produce cryptographically protected JOSE/COSE objects as long as the other component remains secure". And if the key arrives through a certificate chain signed with a traditional algorithm only, the signature "no longer provides protection against a CRQC" (a cryptographically relevant quantum computer). The protection is in what the verifier refuses and in how it learned the key, not in what the issuer adds.

## Part 3: run it yourself

Everything below was run on 30 December 2026 against `https://whydahdev.cantara.no`, and the code is pasted verbatim from the files that were executed. You need `curl`, `jq`, Python 3 and, for the Java variant, JDK 24 or newer.

### Step 1: ask the server what it publishes

Read-only. Save as `reader_steps.sh` and run it with `bash reader_steps.sh`.

```bash
#!/usr/bin/env bash
# Read-only steps any reader can run against the public development server. Needs curl, jq, python3.
set -euo pipefail
B=https://whydahdev.cantara.no/oauth2
echo "# 1. discovery: what the server advertises (the hybrid alg is deliberately NOT listed)"
curl -s $B/.well-known/openid-configuration | jq '{issuer, jwks_uri, id_token_signing_alg_values_supported}'
echo "# 2. JWKS: the RSA key and, next to it, the hybrid AKP key"
curl -s $B/.well-known/jwks.json -o jwks.json
jq -c '.keys[] | {kty, alg, kid, use}' jwks.json
echo "# 3. size of the hybrid public key: 1952 (ML-DSA-65) + 32 (Ed25519)"
jq -r '.keys[] | select(.kty=="AKP") | .pub' jwks.json \
  | python3 -c 'import sys,base64; s=sys.stdin.read().strip(); print(len(base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))), "bytes")'
```

Output:

```text
# 1. discovery: what the server advertises (the hybrid alg is deliberately NOT listed)
{
  "issuer": "https://whydahdev.cantara.no/oauth2",
  "jwks_uri": "https://whydahdev.cantara.no/oauth2/.well-known/jwks.json",
  "id_token_signing_alg_values_supported": [
    "RS256"
  ]
}
# 2. JWKS: the RSA key and, next to it, the hybrid AKP key
{"kty":"RSA","alg":"RS256","kid":"d9dd37c68d558eee9866cda9bb39ef86","use":"sig"}
{"kty":"AKP","alg":"ML-DSA-65-Ed25519","kid":"pqc-hybrid-1","use":"sig"}
# 3. size of the hybrid public key: 1952 (ML-DSA-65) + 32 (Ed25519)
1984 bytes
```

The discovery document says only `RS256`. That is deliberate: the hybrid algorithm is a prototype and is not advertised.

### Step 2: get a real hybrid ID token

1. Open [whydahdev.cantara.no/pqc/](https://whydahdev.cantara.no/pqc/) and click **Sign in with the demo user**. The page shows the demo login; I am not repeating it here.
2. Sign in.
3. On the result page, open **The raw ID token** and copy it into a file called `id_token.jwt`. Line breaks from the copy do no harm; both verifiers below ignore them.

The result page also shows the showcase's own verdict and timings. On the run we captured, it reported ML-DSA-65 valid in 1.16 ms and Ed25519 valid in 0.67 ms.

### Step 3: verify it in Python

The showcase verifies with BouncyCastle, the same library the server signs with. A second opinion should share no code with the first, so this verifier uses OpenSSL through the Python `cryptography` package. No Whydah code, no BouncyCastle.

```bash
python3 -m venv venv && ./venv/bin/pip install "cryptography>=51"
./venv/bin/python verify_whydah_hybrid.py verify id_token.jwt
```

??? example "verify_whydah_hybrid.py (189 lines, click to open)"

    ```python
    #!/usr/bin/env python3
    """Verify a Whydah hybrid post-quantum ID token (alg "ML-DSA-65-Ed25519").

    Whydah-OAuth2Service 4.0.0, pre-standard prototype format (NOT the IETF JOSE
    composite format, so no standard JWT library verifies it):

        token      = b64url(header) "." b64url(claims) "." b64url(signature)
        signature  = ML-DSA-65 signature (3309 bytes) || Ed25519 signature (64 bytes)
        both signatures are over the ASCII bytes of  b64url(header) "." b64url(claims)
        JWK        = {"kty":"AKP","alg":"ML-DSA-65-Ed25519","use":"sig","kid":...,"pub":...}
        pub        = b64url( ML-DSA-65 public key (1952 bytes) || Ed25519 public key (32 bytes) )

    Needs:  pip install "cryptography>=51"      (ML-DSA, FIPS 204, and Ed25519)

      verify_whydah_hybrid.py verify TOKENFILE [--jwks URL_OR_FILE] [--iss ISSUER] [--aud CLIENT_ID]
                                               [--nonce N] [--at EPOCH_SECONDS]
      verify_whydah_hybrid.py selftest          offline: own keys, own token, same format

    A demonstration, not a library. It checks both signatures, exp and iss; it checks aud and
    nonce only if you pass them.
    """
    import argparse
    import base64
    import binascii
    import json
    import sys
    import time
    import urllib.request

    from cryptography.exceptions import InvalidSignature
    from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey, Ed25519PublicKey
    from cryptography.hazmat.primitives.asymmetric.mldsa import MLDSA65PrivateKey, MLDSA65PublicKey

    ALG, KTY = "ML-DSA-65-Ed25519", "AKP"
    MLDSA_PUB, MLDSA_SIG, ED_PUB, ED_SIG = 1952, 3309, 32, 64
    ISSUER = "https://whydahdev.cantara.no/oauth2"
    JWKS_URL = ISSUER + "/.well-known/jwks.json"


    def b64d(s):
        return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))


    def b64e(b):
        return base64.urlsafe_b64encode(b).rstrip(b"=").decode()


    def ok(verify, signature, message):
        try:
            verify(signature, message)
            return True
        except InvalidSignature:
            return False


    def verify(token, jwks, now=None):
        """Returns (verdict, detail). verdict is True only if BOTH signatures verify."""
        parts = token.split(".")
        if len(parts) != 3:
            return False, "not a three-part compact JWS"
        try:
            header, sig = json.loads(b64d(parts[0])), b64d(parts[2])
        except (ValueError, binascii.Error):                       # bad base64 or bad JSON
            return False, "malformed token"
        if not isinstance(header, dict):
            return False, "malformed token"
        if header.get("alg") != ALG:
            return False, f"alg is {header.get('alg')!r}, not {ALG!r}"
        jwk = next((k for k in jwks["keys"] if k.get("kty") == KTY and k.get("alg") == ALG
                    and k.get("kid") == header.get("kid")), None)
        if jwk is None:
            return False, f"no {KTY}/{ALG} key with kid {header.get('kid')!r} in the JWKS"
        pub = b64d(jwk["pub"])
        if len(pub) != MLDSA_PUB + ED_PUB:
            return False, f"public key is {len(pub)} bytes, expected {MLDSA_PUB + ED_PUB}"
        if len(sig) != MLDSA_SIG + ED_SIG:
            return False, f"signature is {len(sig)} bytes, expected {MLDSA_SIG + ED_SIG}"

        message = (parts[0] + "." + parts[1]).encode("ascii")      # the JWS signing input
        mldsa_ok = ok(MLDSA65PublicKey.from_public_bytes(pub[:MLDSA_PUB]).verify, sig[:MLDSA_SIG], message)
        ed_ok = ok(Ed25519PublicKey.from_public_bytes(pub[MLDSA_PUB:]).verify, sig[MLDSA_SIG:], message)
        detail = f"ML-DSA-65 {'valid' if mldsa_ok else 'INVALID'}, Ed25519 {'valid' if ed_ok else 'INVALID'}"
        if not (mldsa_ok and ed_ok):                               # both, never "either"
            return False, detail
        exp = json.loads(b64d(parts[1])).get("exp")                # read the claims only after both verify
        if not isinstance(exp, (int, float)) or exp <= (time.time() if now is None else now):
            return False, detail + ", but the token has expired"
        return True, detail


    def flip(b, i):
        return b[:i] + bytes([b[i] ^ 1]) + b[i + 1:]


    def negative_tests(token, jwks, now):
        """Five forgeries that must all be rejected."""
        h, p, s = token.split(".")
        sig = b64d(s)
        claims = json.loads(b64d(p))
        claims["sub"] = "someone-else"
        eddsa = b64e(json.dumps({**json.loads(b64d(h)), "alg": "EdDSA"}, separators=(",", ":")).encode())
        cases = [
            ("tampered payload (sub changed)", f"{h}.{b64e(json.dumps(claims, separators=(',', ':')).encode())}.{s}"),
            ("one bit flipped in the ML-DSA-65 half", f"{h}.{p}.{b64e(flip(sig, 100))}"),
            ("one bit flipped in the Ed25519 half", f"{h}.{p}.{b64e(flip(sig, MLDSA_SIG + 10))}"),
            ("PQ signature stripped (Ed25519 half only)", f"{h}.{p}.{b64e(sig[MLDSA_SIG:])}"),
            ("stripped and relabelled alg=EdDSA", f"{eddsa}.{p}.{b64e(sig[MLDSA_SIG:])}"),
        ]
        all_rejected = True
        for name, forged in cases:
            verdict, detail = verify(forged, jwks, now)
            all_rejected &= not verdict
            print(f"  {'rejected' if not verdict else 'ACCEPTED (BAD)'}  {name}: {detail}")
        return all_rejected


    def report(token, jwks, now=None, iss=ISSUER, aud=None, nonce=None):
        now = time.time() if now is None else now
        verdict, detail = verify(token, jwks, now)
        if not detail.startswith("ML-DSA-65 "):                    # never got as far as the signatures
            print(f"signature check: REJECTED ({detail})")
            return False
        h, p, s = token.split(".")
        print("header:", json.dumps(json.loads(b64d(h))))
        print(f"token: {len(token)} chars; signature: {len(b64d(s))} bytes")
        print(f"signature check: {'VALID' if verdict else 'REJECTED'} ({detail})")
        if verdict:
            claims = json.loads(b64d(p))
            print(f"claims: iss={claims.get('iss')} aud={claims.get('aud')} sub={claims.get('sub')} "
                  f"expires in {int(claims['exp'] - now)} s")
            if claims.get("iss") != iss:
                verdict = False
                print("REJECTED: iss is not", iss)
            if aud and claims.get("aud") != aud:
                verdict = False
                print("REJECTED: aud is not", aud)
            if nonce and claims.get("nonce") != nonce:
                verdict = False
                print("REJECTED: nonce mismatch")
        if "INVALID" in detail:                                    # forgeries of a forgery prove nothing
            return False
        print("negative tests (each must be rejected):")
        return negative_tests(token, jwks, now) and verdict


    def selftest():
        """Offline: generate keys, build a token in exactly Whydah's layout, verify it."""
        mldsa, ed = MLDSA65PrivateKey.generate(), Ed25519PrivateKey.generate()
        pub = mldsa.public_key().public_bytes_raw() + ed.public_key().public_bytes_raw()
        jwks = {"keys": [{"kty": KTY, "alg": ALG, "use": "sig", "kid": "selftest-1", "pub": b64e(pub)}]}
        now = int(time.time())
        header = {"alg": ALG, "typ": "JWT", "kid": "selftest-1"}
        claims = {"iss": "https://example.test/oauth2", "sub": "alice", "aud": "selftest-client",
                  "iat": now - 120, "exp": now + 3600}
        signing_input = ".".join(b64e(json.dumps(x, separators=(",", ":")).encode()) for x in (header, claims))
        message = signing_input.encode("ascii")
        token = signing_input + "." + b64e(mldsa.sign(message) + ed.sign(message))
        print("SELF-TEST: locally generated keys and token (not issued by Whydah)")
        print(f"public key: {len(pub)} bytes")
        return report(token, jwks, iss=claims["iss"])


    def main():
        ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
        sub = ap.add_subparsers(dest="cmd", required=True)
        v = sub.add_parser("verify")
        v.add_argument("tokenfile", help="file holding the raw ID token ('-' for stdin)")
        v.add_argument("--jwks", default=JWKS_URL, help="JWKS URL or file (default: whydahdev)")
        v.add_argument("--iss", default=ISSUER, help="expected issuer (default: whydahdev)")
        v.add_argument("--aud", help="expected client id")
        v.add_argument("--nonce", help="expected nonce")
        v.add_argument("--at", type=int, help="check expiry as of this epoch second (for saved tokens)")
        sub.add_parser("selftest")
        a = ap.parse_args()
        if a.cmd == "selftest":
            sys.exit(0 if selftest() else 1)
        token = (sys.stdin if a.tokenfile == "-" else open(a.tokenfile)).read()
        token = "".join(token.split()).strip('"')                  # tolerate line breaks and quotes
        if a.jwks.startswith("https://"):
            with urllib.request.urlopen(a.jwks, timeout=30) as r:
                jwks = json.load(r)
        else:
            jwks = json.load(open(a.jwks))
        print("JWKS:", ", ".join(f"{k.get('kid')} ({k.get('kty')}/{k.get('alg')})" for k in jwks["keys"]))
        sys.exit(0 if report(token, jwks, a.at, a.iss, a.aud, a.nonce) else 1)


    if __name__ == "__main__":
        main()
    ```

Output for the real token (tested with `cryptography` 51.0.1 on Python 3.14):

```text
JWKS: d9dd37c68d558eee9866cda9bb39ef86 (RSA/RS256), pqc-hybrid-1 (AKP/ML-DSA-65-Ed25519)
header: {"alg": "ML-DSA-65-Ed25519", "typ": "JWT", "kid": "pqc-hybrid-1"}
token: 5211 chars; signature: 3373 bytes
signature check: VALID (ML-DSA-65 valid, Ed25519 valid)
claims: iss=https://whydahdev.cantara.no/oauth2 aud=ukR68FHg_YixI3M4qxy5Lw-- sub=pqc-demo expires in 14693 s
negative tests (each must be rejected):
  rejected  tampered payload (sub changed): ML-DSA-65 INVALID, Ed25519 INVALID
  rejected  one bit flipped in the ML-DSA-65 half: ML-DSA-65 INVALID, Ed25519 valid
  rejected  one bit flipped in the Ed25519 half: ML-DSA-65 valid, Ed25519 INVALID
  rejected  PQ signature stripped (Ed25519 half only): signature is 64 bytes, expected 3373
  rejected  stripped and relabelled alg=EdDSA: alg is 'EdDSA', not 'ML-DSA-65-Ed25519'
```

It fetches the JWKS from the development server by default. Like the Java file below, it is a demonstration: it checks `exp` and `iss` (the development server's issuer unless you pass `--iss`), and it checks `aud` and `nonce` only if you pass `--aud` and `--nonce`. The exit code is 0 only if the token is valid and all five forgeries are rejected. In our run the token lived a little over four hours, so verify while it is fresh.

### Step 4: the negative tests

Look at the last five lines again, because they are the point. A verifier that says "valid" proves little until you have watched it say "no".

| Forgery | What happens |
|---|---|
| Change `sub` in the claims | Both signatures fail |
| Flip one bit in the ML-DSA-65 half | ML-DSA fails, Ed25519 still valid, token **rejected** |
| Flip one bit in the Ed25519 half | Ed25519 fails, ML-DSA still valid, token **rejected** |
| Strip the post-quantum half, keep the 64 Ed25519 bytes | Rejected on length before any crypto |
| Strip it and relabel the header `alg` as `EdDSA` | Rejected: wrong `alg` |

Rows two and three are the "both, never either" rule in action. Rows four and five are downgrade attempts. This verifier refuses them because it accepts exactly one algorithm. Row five would also fail in a correct EdDSA verifier: the header is part of the signed bytes, so changing `alg` breaks the Ed25519 signature too.

### Step 4b: break it yourself

Open `id_token.jwt`, change one character in the middle part, and run the verifier again. Then try harder: build a token this verifier accepts without the server's keys. If you manage it, please open an issue on [Whydah-OAuth2Service](https://github.com/Cantara/Whydah-OAuth2Service/issues). That is exactly the review we are asking for.

### Step 5: the same check in plain Java

ML-DSA has been in the JDK since version 24 (JEP 497), so this needs no dependencies at all. Save the JWKS from step 1 next to it.

```bash
java VerifyWhydahHybrid.java id_token.jwt jwks.json
```

??? example "VerifyWhydahHybrid.java (57 lines, click to open)"

    ```java
    // Verify a Whydah hybrid ID token (alg "ML-DSA-65-Ed25519") with nothing but JDK 24+.
    // (ML-DSA is in the JDK since 24, JEP 497; Ed25519 since 15.)   No BouncyCastle, no JWT library.
    //   java VerifyWhydahHybrid.java id_token.jwt jwks.json
    // Prototype format of Whydah-OAuth2Service 4.0.0: signature = ML-DSA-65 (3309 bytes) || Ed25519 (64 bytes),
    // both over the ASCII bytes of "b64url(header).b64url(claims)"; JWK "pub" = ML-DSA-65 key (1952) || Ed25519 key (32).
    import java.nio.charset.StandardCharsets;
    import java.nio.file.*;
    import java.security.*;
    import java.security.spec.X509EncodedKeySpec;
    import java.util.*;
    import java.util.regex.*;

    public class VerifyWhydahHybrid {
        static final HexFormat HEX = HexFormat.of();
        // DER SubjectPublicKeyInfo prefixes that turn a raw public key into something KeyFactory accepts
        static final byte[] MLDSA65_SPKI = HEX.parseHex("308207b2300b0609608648016503040312038207a100");
        static final byte[] ED25519_SPKI = HEX.parseHex("302a300506032b6570032100");

        static boolean check(String alg, byte[] prefix, byte[] rawKey, byte[] message, byte[] sig) throws Exception {
            byte[] spki = Arrays.copyOf(prefix, prefix.length + rawKey.length);
            System.arraycopy(rawKey, 0, spki, prefix.length, rawKey.length);
            PublicKey key = KeyFactory.getInstance(alg).generatePublic(new X509EncodedKeySpec(spki));
            Signature s = Signature.getInstance(alg);
            s.initVerify(key);
            s.update(message);
            try { return s.verify(sig); } catch (SignatureException e) { return false; }
        }

        public static void main(String[] a) throws Exception {
            String[] t = Files.readString(Path.of(a[0])).replaceAll("\\s", "").split("\\.", -1);
            if (t.length != 3) throw new SecurityException("not a three-part compact JWS");
            String jwks = Files.readString(Path.of(a[1]));
            Base64.Decoder d = Base64.getUrlDecoder();
            String header = new String(d.decode(t[0]), StandardCharsets.UTF_8);
            if (!header.contains("\"alg\":\"ML-DSA-65-Ed25519\"")) throw new SecurityException("not a hybrid token");
            Matcher kid = Pattern.compile("\"kid\":\"([^\"]+)\"").matcher(header);
            if (!kid.find()) throw new SecurityException("no kid");
            // crude JSON handling to stay dependency-free: the AKP key object with our kid
            Matcher jwk = Pattern.compile("\\{[^{}]*\"kty\"\\s*:\\s*\"AKP\"[^{}]*\\}").matcher(jwks);
            byte[] pub = null;
            while (jwk.find()) {
                String k = jwk.group().replaceAll("\\s", "");
                Matcher p = Pattern.compile("\"pub\":\"([^\"]+)\"").matcher(k);
                if (k.contains("\"kid\":\"" + kid.group(1) + "\"") && k.contains("\"alg\":\"ML-DSA-65-Ed25519\"") && p.find()) pub = d.decode(p.group(1));
            }
            byte[] sig = d.decode(t[2]);
            if (pub == null || pub.length != 1952 + 32) throw new SecurityException("no usable AKP key for kid " + kid.group(1));
            if (sig.length != 3309 + 64) throw new SecurityException("signature is " + sig.length + " bytes, expected 3373");
            byte[] message = (t[0] + "." + t[1]).getBytes(StandardCharsets.US_ASCII);
            boolean ml = check("ML-DSA-65", MLDSA65_SPKI, Arrays.copyOfRange(pub, 0, 1952), message, Arrays.copyOfRange(sig, 0, 3309));
            boolean ed = check("Ed25519", ED25519_SPKI, Arrays.copyOfRange(pub, 1952, 1984), message, Arrays.copyOfRange(sig, 3309, 3373));
            System.out.println("ML-DSA-65: " + (ml ? "valid" : "INVALID") + ", Ed25519: " + (ed ? "valid" : "INVALID"));
            System.out.println(ml & ed ? "VALID (both signatures verify; now check exp, iss, aud and nonce)" : "REJECTED");
            if (ml & ed) System.out.println(new String(d.decode(t[1]), StandardCharsets.UTF_8).replaceAll("\"(usertoken_id|jti|nonce|at_hash|c_hash)\":\"[^\"]*\"", "\"$1\":\"<redacted>\""));
            System.exit(ml & ed ? 0 : 1);
        }
    }
    ```

Output (tested on OpenJDK 24.0.2; the program redacts the per-session claims itself):

```text
ML-DSA-65: valid, Ed25519: valid
VALID (both signatures verify; now check exp, iss, aud and nonce)
{"at_hash":"<redacted>","sub":"pqc-demo","app_url":"https://whydahdev.cantara.no/pqc/","iss":"https://whydahdev.cantara.no/oauth2","given_name":"PQC","nonce":"<redacted>","security_level":"0","aud":"ukR68FHg_YixI3M4qxy5Lw--","c_hash":"<redacted>","usertoken_id":"<redacted>","family_name":"Demo","customer_ref":"pqc-demo","jti":"<redacted>","iat":1798630371,"exp":1798646013}
```

Two notes on this file: it checks the signatures only, not `exp`, `iss` or `aud`, and it reads JSON with regular expressions to stay dependency-free. It is a demonstration, not a library.

That makes three independent implementations that accept the same token: BouncyCastle 1.86 on the server, OpenSSL through `cryptography`, and the JDK's own ML-DSA. The five forgeries are run by the Python script only. That is a smoke test, not an interoperability suite.

### Step 6: no server at all

If you would rather not sign in anywhere, the Python file has an offline mode. It generates its own ML-DSA-65 and Ed25519 keys, builds a token in exactly the same layout, verifies it and runs the same five forgeries.

```bash
./venv/bin/python verify_whydah_hybrid.py selftest
```

```text
SELF-TEST: locally generated keys and token (not issued by Whydah)
public key: 1984 bytes
header: {"alg": "ML-DSA-65-Ed25519", "typ": "JWT", "kid": "selftest-1"}
token: 4724 chars; signature: 3373 bytes
signature check: VALID (ML-DSA-65 valid, Ed25519 valid)
claims: iss=https://example.test/oauth2 aud=selftest-client sub=alice expires in 3599 s
```

followed by the same five rejections as above.

### Or skip the code and use the library

![Eight brass gauges connected to one glowing flask, all showing the same reading, with Same Test chalked beside them](/assets/images/blog/post-quantum-id-tokens-whydah/same-test.webp)
*Eight platforms, one set of test tokens.*

Everything above shows how the check works. For an app, use [whydah-pqc-verify](https://github.com/Cantara/whydah-pqc-verify), so that the format lives in a dependency and not in your code. It has verifiers for Java and Kotlin, Python, TypeScript (Node and React Native), .NET, Swift, and Dart and Flutter, and they all have to pass the same set of valid and forged tokens.

Save the ID token from step 2 in `id_token.txt` and reuse the `venv` from step 3:

```sh
./venv/bin/pip install "git+https://github.com/Cantara/whydah-pqc-verify#subdirectory=python"
./venv/bin/python - <<'EOF'
from whydah_pqc_verify import Verifier, WHYDAH_HYBRID_4_0_0

verifier = Verifier("https://whydahdev.cantara.no/oauth2", "ukR68FHg_YixI3M4qxy5Lw--",
                    accept=[WHYDAH_HYBRID_4_0_0])
print(verifier.verify(open("id_token.txt").read().strip())["sub"])
EOF
```

The important line is `accept`. Your app states which algorithms it trusts, there is no default, and the library warns if `RS256` is still on the list next to a post-quantum one. When the format changes, that line and the version number are what should change.

`WHYDAH_HYBRID_4_0_0` is what the server issues today. We propose renaming the algorithm to `WHYDAH-ML-DSA-65-Ed25519`, because earlier revisions of the IETF draft used our current name for a differently built signature. The library already knows both.

The library is experimental: nothing is on a package registry, nobody independent has reviewed it, and the mobile versions have not been run on a phone.

### What you cannot do from the outside

You cannot call the token endpoint yourself (the client secret lives on the server), you cannot see the access or refresh token, and you cannot switch hybrid on for your own app. On your own Whydah installation, the operator does that with one property in the OAuth2Service configuration:

```properties
oauth2.module.pqc_hybrid_clients=<client id>,<another client id>
```

While that list is empty, no hybrid key is generated, the JWKS is unchanged and every token is RS256.

## Costs and limits

![A scientist measuring a paper ribbon that pours out of a small tin labelled Cookie and runs across the laboratory floor](/assets/images/blog/post-quantum-id-tokens-whydah/cookie-ribbon.webp)
*A hybrid ID token does not fit in a cookie.*

**It is big.** The signature is 3373 bytes against 256 for RS256. The public key is 1984 bytes against a 256-byte RSA modulus. The whole ID token in our run was 5211 characters. For a like-for-like comparison, the test in [pull request #836](https://github.com/Cantara/Whydah-OAuth2Service/pull/836) had an example ID token, with fewer claims than ours, at 562 characters with RS256 and 4718 with the hybrid. A hybrid ID token does not fit in a 4 KB cookie. Fine in a POST body or a server-side session; not in a cookie. We have not tested flows that carry the ID token in a URL.

**It is not the standard.** The IETF JOSE working group has a draft for composite signatures ([draft-ietf-jose-pq-composite-sigs-07](https://datatracker.ietf.org/doc/draft-ietf-jose-pq-composite-sigs/), November 2026, not yet an RFC). It signs with a domain-separation prefix and a per-algorithm label; ours signs the plain signing input twice. And the name is ours too: the draft's algorithm list has `ML-DSA-44-Ed25519` and `ML-DSA-65-ES256`, but no `ML-DSA-65-Ed25519`. When the draft is final we intend to move to it, and tokens and verifiers written against today's layout will have to change.

**No standard library verifies it.** That is true of our hybrid format, not of post-quantum JWTs in general. Plain ML-DSA for JOSE is standardised in [RFC 9964](https://www.rfc-editor.org/rfc/rfc9964.html), and [Nimbus JOSE+JWT 11.0](https://connect2id.com/blog/ml-dsa-performance-with-nimbus-jose-jwt), not yet released when this was written, adds support for it. Every app that opts in needs verification code made for this format: the files above, or [whydah-pqc-verify](https://github.com/Cantara/whydah-pqc-verify).

**It protects nothing yet.** RS256 is still valid everywhere and the key arrives over classical TLS. See the third diagram. Today this adds experience, not forgery resistance.

**The key cannot be rotated yet.** The hybrid key has a fixed `kid`, `pqc-hybrid-1`, and there is no rotation.

**The old signature has an end date too.** NIST's table lists EdDSA, the family Ed25519 belongs to, next to RSA: deprecated after 2030 and disallowed after 2035. The classical half of a hybrid is a bridge, not a destination.

**New crypto code is a risk in itself.** NIST again: "hybrid solutions add complexity to implementations and architectures, which can increase security risks and costs during the transition to PQC." That is the reason this is opt-in, per app, on a development server, and labelled prototype in every sentence where I could fit the word.

## What's next

This is the first step of post-quantum support in Whydah, not the last.

- Get [the verification library](https://github.com/Cantara/whydah-pqc-verify) reviewed and published. Reviews from people who enjoy reading signature code are very welcome.
- Run the mobile versions on real devices.
- Follow the IETF composite draft. We intend to align the format and the name with it when it settles.
- Offer plain ML-DSA-65 as an option once common libraries can verify it.
- Look at post-quantum TLS for the native Whydah flows.
- Keep early support early. Production keeps RS256 until there is a standard to move to.

If you want the same pair of algorithms in a different setting, I wrote earlier this month about [making KCP signatures post-quantum ready](2026-12-09-one-mandatory-algorithm-is-the-risk.md). The lesson there was that the cryptography was the easy part. Here too.

## Credits

The implementation in Whydah-OAuth2Service, the showcase and the first Java verifier are mainly the work of **Huy**, together with an AI agent they call **Janitor**.

For this post, Claude agents walked the public sign-in, wrote the two standalone verifiers, ran every command shown and read the NIST and IETF sources. Claude also wrote the verification library, at my request. I asked for something fun and got negative tests, which in this line of work is the same thing.

Code: [github.com/Cantara/Whydah-OAuth2Service](https://github.com/Cantara/Whydah-OAuth2Service). Verifiers: [github.com/Cantara/whydah-pqc-verify](https://github.com/Cantara/whydah-pqc-verify). Showcase: [whydahdev.cantara.no/pqc/](https://whydahdev.cantara.no/pqc/).
