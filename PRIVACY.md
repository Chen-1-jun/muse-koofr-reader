# Privacy Policy — Muse-Koofr-Reader-v2

**Effective date:** 4 December 2026
**Application:** Muse-Koofr-Reader-v2
**Owner / operator:** Chen-1-jun
**Contact (public channel):** GitHub — https://github.com/Chen-1-jun, or Issues on the repository hosting these documents. The Support email field in the Koofr developer console is a separate backend field required by Koofr and is not published here.

## 1. Scope

This policy covers the personal application Muse-Koofr-Reader-v2. Its only
user is its creator, Chen-1-jun. It is not offered to the public and
collects no data from any other person. The application is private,
non-commercial and not for public use.

This application is planned to replace the earlier Muse-Koofr-Reader. A new
application (new client ID and new client secret) will be created, and the
old application will be deleted once the migration is complete. The old
application is not a fallback.

## 2. Data the application accesses

Through Koofr OAuth2 (scope `public`), the application will be able to list
and download files in the creator's own Koofr account — in practice, one
shared folder containing the creator's own training-backup files.

**The scope `public`, as granted by Koofr, permits both reading and
writing files. It is not a read-only scope.** In practice the application
is intended to be used read-only: it will list and download files and will
not modify, delete, move or share them. This read-only behaviour is
planned to be enforced by the application's own design and by server-side
permissions of the shared folder, which will be verified during permission
acceptance before formal use — it is not a restriction imposed by the
OAuth scope itself.

No other personal data is collected: no contacts, no location, no
browsing history, no data about any other Koofr user.

## 3. Roles of Koofr and Muse in data processing

- **Koofr** provides the file storage and the OAuth2 authorisation
  service. Files are stored on Koofr's servers. How Koofr stores,
  retains or otherwise handles data on its side is governed by Koofr's
  own Privacy Policy (https://app.koofr.net/legal/privacy). This document
  does not describe Koofr's data practices and makes no claim about them.
- **Muse** is the creator's AI assistant. It will read files through this
  application and will store the OAuth2 tokens in the creator's secure
  credential vault (Muse's vault). How the Muse platform itself retains
  or processes data it handles is governed by the Muse platform's own
  terms; this document does not describe the Muse platform's data
  practices and makes no claim about them.
- **GitHub** is planned as the host for this Privacy Policy and the
  application's Terms of Service as public documents (repository
  Chen-1-jun/muse-koofr-reader). GitHub's handling of published documents
  is governed by GitHub's own terms. No file contents, tokens or training
  data are published to GitHub.

## 4. How the data is used

Accessed files are used only for the purpose the creator set: checking
and synchronising his own training backups. This application does not
itself use file contents for advertising or analytics, and does not submit
files to any model-training process. This document makes no claim about
how Koofr, the Muse platform, or GitHub handle data on their side; those
services' practices are governed by their own terms and privacy policies.

In the future, the creator may authorise syncing training summaries to
Notion. That sync, if it happens, would be performed by a separate
process (ChatGPT), not by this application, and only after the creator's
explicit authorisation. Notion is not connected to this application at
present, and this application does not write to Notion.

## 5. Storage and retention

- OAuth2 access and refresh tokens will be stored only in the creator's
  secure credential vault (Muse's vault). They will never be written into
  chat logs, documents, or sync-state files.
- File listings, hashes and sync state needed to avoid re-downloading
  the same files will be kept in the creator's own workspace only, for as
  long as the sync feature is in use.
- **Credential handling order:** the secret is first saved through the
  secure input flow; those saved credentials are then used for a local
  validation test before formal deployment. Tokens issued for a
  validation test are temporary: they are not saved and not displayed,
  and they are discarded after the test. After the test passes, the test
  authorisation is revoked first, and only then are the credentials
  entered into the vault as the application's stored credentials.
- The creator can delete the application in Koofr at any time; deleting
  it revokes the application's access. Tokens can also be revoked from
  the vault.

## 6. Sharing

This application does not sell data. It shares data only with the services
it necessarily uses to function: Koofr (file storage) and Muse (the
assistant that reads the files). It does not disclose file contents to any
other third party. The only services involved are Koofr itself, whose own
Privacy Policy (https://app.koofr.net/legal/privacy) governs data held by
Koofr, and Muse, whose data practices are governed by the Muse platform's
own terms.

## 7. Security

Access is protected by Koofr OAuth2 and by vault storage of tokens. The
application's client secret will be held only by the creator and captured
only through the secure input flow (the vault's secure authorisation
page) — never through chat.

**If a credential is ever suspected to be exposed:** revoke the
authorisation in Koofr; if the client secret itself is exposed, delete
the application in Koofr so the exposed secret stops working; do not
reuse an exposed secret.

## 8. Children's privacy

This application is a personal tool for its creator only. It is not
offered to children or to the public, and it does not knowingly collect
data from anyone other than the creator.

## 9. Changes

If this policy changes, the updated version will be published here with
a new effective date.
