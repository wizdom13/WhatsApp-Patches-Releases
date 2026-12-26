# Wisso WhatsApp Patches

This repository distributes Wisso patch bundles for [Morphe](https://github.com/MorpheApp/morphe-desktop). Wisso v1.11.0 contains 24 patches for standard WhatsApp on Android (`com.whatsapp`). Supply your own original WhatsApp APK.

[Latest release](https://github.com/wizdom13/WhatsApp-Patches-Releases/releases/latest) · [All releases](https://github.com/wizdom13/WhatsApp-Patches-Releases/releases) · [Update feed](https://raw.githubusercontent.com/wizdom13/WhatsApp-Patches-Releases/main/patches-bundle.json)

## Installation

- **Morphe Manager** — [Add Wisso as a remote source](https://morphe.software/add-source?github=wizdom13/WhatsApp-Patches-Releases) or paste the repository URL below into the remote source field.
- **Manual installation** — Download the signed `.mpp` from the latest release and import the file in Morphe. Local imports need manual updates.

```text
https://github.com/wizdom13/WhatsApp-Patches-Releases
```

If you previously added the development repository, switch to this URL for future updates.

## WhatsApp settings

Use the standard WhatsApp Android app. The seven settings categories and Separate Groups require WhatsApp **2.26.48.72 (264807200)**. Select the patches you want, review the patch log and open **Settings → Wisso WhatsApp** in the patched app.

**Upgrading to [v1.11.0](https://github.com/wizdom13/WhatsApp-Patches-Releases/releases/tag/v1.11.0)** — Install [Wisso Patcher v1.2.1](https://github.com/wizdom13/Wisso-Patcher-Releases/releases/tag/v1.2.1) or later first to keep your saved selections and option values. Twelve patch names have dropped the experimental label. Defaults and version requirements are unchanged.

**Upgrading from v1.9.0 or earlier** — The standalone **Usage data** patch has been removed. To keep the control, select **Privacy settings** when repatching WhatsApp **2.26.48.72 (264807200)**. Open **Settings → Wisso WhatsApp → Privacy → Screen capture and usage data**. **Disable usage data** starts off and keeps your saved choice. Other WhatsApp builds no longer have this switch. [Read the release notes](https://github.com/wizdom13/WhatsApp-Patches-Releases/releases/tag/v1.10.0).

For a different launcher label, choose **Change app name**. Changing the package name can break startup or registration.

Back up chats and media before testing. Modified clients may put your account at risk. Transcription and inline translation are off by default. Enabling these features sends audio or text to an external provider and may incur charges.

## Verification

Compare your download’s SHA-256 digest with the value in the release notes. The public signing key is in [patches-bundle.json](patches-bundle.json). Releases before v1.4.0 and the original v1.4.0 bundle predate signing. For v1.4.0 choose the file ending in `-signed.mpp`.

GitHub’s automatically generated ZIP and tar archives contain distribution metadata. Use the `.mpp` asset for patching.

## License

[GNU GPL v3](LICENSE) · [Notices](NOTICE). Wisso is an independent project compatible with Morphe.
