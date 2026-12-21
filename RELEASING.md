# Releasing Kisa

Releases are built, signed and packaged by GitHub Actions (`.github/workflows/release.yml`) when a
version tag is pushed. Kisa's in-app updater only installs builds signed with the **Shutter Dev**
certificate, and only sees published releases (never drafts).

## Steps

1. **Bump the version** in `Resources/Info.plist`: `CFBundleShortVersionString` is the version people
   see, `CFBundleVersion` goes up by one every release.

   ```sh
   /usr/libexec/PlistBuddy -c 'Set CFBundleShortVersionString 0.1.6' -c 'Set CFBundleVersion 7' Resources/Info.plist
   git commit -am "Kisa 0.1.6" && git push
   ```

2. **Tag it and push the tag.** The tag must be `v` + the version in Info.plist, or the workflow stops.

   ```sh
   git tag v0.1.6 && git push origin v0.1.6
   ```

3. **Wait for the workflow** (about 5 minutes): `gh run watch`, or the Actions tab on GitHub. It runs
   the tests, builds a universal app (Apple Silicon + Intel), signs it, checks the signature and
   creates a **draft** release with `Kisa-0.1.6.zip`.

4. **Write the notes and publish.** Open the draft under Releases, fill in the `## What's new`
   section (the update alert shows that part, so keep it short and readable) and click
   **Publish release**. Kisa offers the update from then on: within a day, or straight away with
   **Check for Updates…**.

   ```sh
   gh release edit v0.1.6 --notes-file notes.md   # optional: notes from a file
   gh release edit v0.1.6 --draft=false --latest  # publish
   ```

To test the update alert locally, launch a build that pretends to be older:
`open build/Kisa.app --args -KisaPretendVersion 0.0.1`.

## If the workflow fails

- **Tag doesn't match Info.plist:** bump the version, then move the tag (see below).
- **No "Shutter Dev" signing identity:** the `SIGNING_CERT_P12` secret has the certificate without
  its private key. Export it again as described under *Secrets*.
- **Build or test error:** fix it on main, then move the tag (see below).

A re-run uses the workflow and code of the tagged commit, so after a fix, move the tag to the new
commit (fine as long as the release isn't published yet; delete a leftover draft first if there is one):

```sh
git push origin :refs/tags/v0.1.6 && git tag -f v0.1.6 && git push origin v0.1.6
```

## Secrets

The workflow needs two repository secrets (Settings → Secrets and variables → Actions):

| Secret | Value |
|---|---|
| `SIGNING_CERT_P12` | the Shutter Dev certificate **and private key**, as a base64-encoded `.p12` |
| `SIGNING_CERT_PASSWORD` | the password chosen when exporting the `.p12` |

To export the certificate:

1. Keychain Access → **login** → **My Certificates** (not "Certificates": that leaves out the key).
2. Expand **Shutter Dev** so its key shows, right-click the certificate → **Export "Shutter Dev"…**,
   format **Personal Information Exchange (.p12)**, choose a password.
3. Check it includes the key (it should list a "Shrouded Keybag"), then set the secrets:

   ```sh
   openssl pkcs12 -in ~/Desktop/Kisa-signing.p12 -info -noout -legacy
   base64 -i ~/Desktop/Kisa-signing.p12 | gh secret set SIGNING_CERT_P12 -R ofurtumi/kisa
   gh secret set SIGNING_CERT_PASSWORD -R ofurtumi/kisa   # prompts for the password
   ```

Keep the `.p12` somewhere safe outside the repository (`*.p12` is in `.gitignore`): it's also the
backup of the certificate. **The certificate expires on 17 December 2027.** A new certificate means
the updater refuses the update and everyone has to reinstall by hand once, so plan for that.

Anyone who can push to this repository can use the secrets, so only give write access to people you'd
trust to sign Kisa. Pull requests from forks never see them.

## By hand (without GitHub Actions)

With Shutter Dev in your keychain (`./build.sh dist` refuses to package an unsigned build):

```sh
./build.sh dist
gh release create v0.1.6 dist/Kisa-0.1.6.zip --title "Kisa 0.1.6" --notes-file notes.md
```
