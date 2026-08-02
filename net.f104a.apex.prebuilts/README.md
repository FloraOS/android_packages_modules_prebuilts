# net.f104a.apex.prebuilts

Ships FloraOS' bundled third-party apps as an updatable APEX instead of as
loose APKs in `/product/app`, so the set can be replaced with an APEX update
rather than a full OTA.

Installed to `/product/apex`, mounted at `/apex/net.f104a.apex.prebuilts`.
PackageManagerService scans `app/` and `priv-app/` inside every active APEX at
boot and treats what it finds as system apps of the partition the APEX was
preinstalled on - here, product.

| App | Package | Version | Location | Upstream license |
| --- | --- | --- | --- | --- |
| Nextcloud | `com.nextcloud.client` | 34.1.0 (340010090) | `app/` | GPL-2.0-only |
| Neo Store | `com.machiav3lli.fdroid` | 1.2.6 (1209) | `priv-app/` | GPL-3.0-or-later |
| Breezy Weather | `org.breezyweather` | 6.2.1_freenet (60201) | `app/` | LGPL-3.0-only |

All three come from the F-Droid main repository and are shipped byte-identical
to what F-Droid serves, still carrying the upstream signature. That is what
lets a user update them in place later from F-Droid or Neo Store: an update
only installs over a system app while the signer stays the same.

## Updating an app

```sh
# 1. Find the current version code.
curl -s https://f-droid.org/api/v1/packages/<package> | python3 -m json.tool

# 2. Fetch it.
curl -O https://f-droid.org/repo/<package>_<versionCode>.apk

# 3. Check the signer still matches the digest recorded in Android.bp. If it
#    does not, upstream rotated keys and a plain update will fail on device.
prebuilts/jdk/jdk21/linux-x86/bin/java \
    -jar prebuilts/sdk/tools/linux/lib/apksigner.jar \
    verify --print-certs -v <package>_<versionCode>.apk

# 4. Drop it in apk/, delete the old file, update the apk path, version comment
#    and signer digest in Android.bp.
```

The APK must be zipaligned to 4 bytes and have uncompressed `lib/**/*.so`, both
of which F-Droid builds already satisfy; `preprocessed: true` in `Android.bp`
makes Soong verify that and then copy the file through without repacking it.

## Neo Store as a priv-app

Neo Store installs and updates the rest of the device's apps, so it ships in
`priv-app/` with `android.permission.INSTALL_PACKAGES`. Two things follow from
that.

The permission needs an allowlist entry or PackageManagerService refuses to
boot. For an app inside an APEX that allowlist has to be inside the *same* APEX
- `permissions/privapp-permissions-com.machiav3lli.fdroid.xml` here, installed
to `/apex/net.f104a.apex.prebuilts/etc/permissions/`. `SystemConfig` keys
apk-in-apex allowlists by the module directory they were found under, and an
entry on the system image is ignored for such a package (with a warning from
`AppIdPermissionPolicy`).

A privileged app is also expected to ship uncompressed dex, which F-Droid's
build does not. Complying would mean repacking and losing the upstream
signature, so `skip_preprocessed_apk_checks: true` turns that check off. It is
all-or-nothing, so the zipalign and uncompressed-lib checks go with it -
re-verify those by hand when bumping this APK:

```sh
prebuilts/build-tools/linux-x86/bin/zipalign -c -p -v 4 <apk> | tail -1
unzip -v <apk> | grep 'lib/.*\.so'   # must all say Stored
```

Sysconfig and default-permissions entries for Neo Store cannot ride along in
this APEX - neither is read from `/apex` - and live in `vendor/f104a/etc`
instead.

## Keys

`*.pem`, `*.pk8` and `*.avbpubkey` are gitignored, same as
`packages/modules/apns`. Regenerate them with:

```sh
N=net.f104a.apex.prebuilts
SUBJ="/C=US/ST=California/L=Mountain View/O=Android/OU=Android/CN=$N/emailAddress=android@android.com"

# AVB key, signs the APEX payload
openssl genrsa -f4 -out $N.pem 4096
python3 external/avb/avbtool.py extract_public_key --key $N.pem --output $N.avbpubkey

# APK signing key, signs the APEX container
openssl genrsa -f4 -out cert.key 4096
openssl req -new -x509 -sha256 -key cert.key -out $N.x509.pem -days 1000000 -subj "$SUBJ"
openssl pkcs8 -in cert.key -topk8 -outform DER -out $N.pk8 -nocrypt
shred -u cert.key
```

Replacing these keys on a device that already shipped the APEX breaks APEX
updates for it, so treat them as release keys.
