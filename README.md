One pager CV, printer friendly.
Print on A4. Letter tested on Safari, Chrome, Firefox.

## Env

```
PHONE=your phone number
EMAIL=your email address
```

## Develop

```
pnpm dev
```

## Deploy

Run the deploy script from `master`. GitHub Pages publishes the site from the `gh-pages` branch at https://vtrofin.github.io.

### First time

1. Check out `master`.
2. Do not delete the `gh-pages` branch.
3. In the repo settings, set Pages to publish from the `gh-pages` branch, folder `/`. [![Pages setting](https://i.gyazo.com/220155689821d4641e45d8b37160dd8c.png)](https://gyazo.com/220155689821d4641e45d8b37160dd8c)
4. Put `PHONE` and `EMAIL` in `.env.production`.
5. Run `pnpm install`.
6. Run `pnpm deploy`.

### Every time after that

1. Merge your changes into `master`.
2. Check out `master`.
3. Run `pnpm deploy`.

## Check HTTPS encryption

GitHub Pages handles HTTPS for this site. The app does not. The live site negotiates `X25519MLKEM768` when the client offers it. That group is X25519 and ML-KEM-768 together. You do not set this in the repo. Pages settings can enforce HTTPS. They cannot pick the key exchange. Chrome 131 and newer, Firefox 132 and newer, and Safari 26 use this group when the server offers it.

To check the live site from your computer, run this command.

```bash
echo | openssl s_client -connect vtrofin.github.io:443 -servername vtrofin.github.io -tls1_3 -groups X25519MLKEM768 2>&1 | grep -E "Negotiated TLS|Cipher is|Protocol:|alert|error:"
```

The site is using hybrid post-quantum encryption when the first line is `Negotiated TLS1.3 group: X25519MLKEM768`. A result that is not vulnerable looks like this.

```text
Negotiated TLS1.3 group: X25519MLKEM768
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
```

The session key comes from X25519 and ML-KEM-768 together. Someone who records the session cannot read it later by breaking only RSA-2048. They also cannot read it later by breaking only X25519. Both parts of the key have to fail. In TLS 1.3 the certificate only signs the handshake. The certificate does not carry the session key.

If you offered `X25519MLKEM768` and the first line names a group with no ML-KEM, the site did not accept the hybrid group. Those groups include `X25519` and `secp256r1`. Someone who records that session can decrypt it later if they break X25519. That result is vulnerable.

If OpenSSL says the group is unknown, your OpenSSL is too old to ask for it. The test is not valid. Run `openssl version`. You need 3.5 or newer.

Clients that do not know ML-KEM still get a normal TLS 1.3 handshake. That older handshake keeps the site reachable. You cannot turn it off on GitHub Pages. A later break of X25519 can expose sessions from those clients.

The certificate is a separate check. Run this command.

```bash
echo | openssl s_client -connect vtrofin.github.io:443 -servername vtrofin.github.io -showcerts 2>/dev/null | openssl x509 -noout -text | grep -E "Public-Key:|Signature Algorithm:|Issuer:|Subject:"
```

Read `Subject`, `Public-Key`, and `Signature Algorithm`. A current run shows `CN=*.github.io`, `2048 bit`, and `sha256WithRSAEncryption`. The issuer is Let's Encrypt. This is GitHub's shared certificate for `github.io` sites, not a certificate from this repo. Breaking that certificate key would let someone pretend to be the site while the key is still trusted. Breaking the key that signed the certificate would do the same. Neither break unlocks old sessions that used `X25519MLKEM768`. You cannot replace this certificate from the repo.
