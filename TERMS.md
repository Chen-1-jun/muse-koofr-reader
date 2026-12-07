# Terms of Service — Muse-Koofr-Reader-v2

**Effective date:** 4 December 2026
**Application:** Muse-Koofr-Reader-v2
**Owner / operator:** Chen-1-jun
**Contact (public channel):** GitHub — https://github.com/Chen-1-jun, or Issues on the repository hosting these documents. The Support email field in the Koofr developer console is a separate backend field required by Koofr and is not published here.

## 1. What this application is

Muse-Koofr-Reader-v2 is a personal, non-commercial integration built for one
person only: its creator, Chen-1-jun. It will let the creator's own AI
assistant (Muse) read files from the creator's own Koofr account through
Koofr's OAuth2 authorisation flow, so the creator can check and synchronise
his own openGym training-backup files.

This application is planned to replace the earlier Muse-Koofr-Reader. A new
application (new client ID and new client secret) will be created, and the
old application will be deleted once the migration is complete. The old
application is not a fallback.

## 2. Who may use it

Only the creator may log in to this application via OAuth2. The application
is not offered to the public, and no other person is authorised to use it.
It will not be submitted for public-use approval, so only its creator will
be able to authorise it. The application is private, non-commercial and not
for public use.

## 3. What it accesses

- The application requests the Koofr OAuth2 scope `public`. **That scope,
  as granted by Koofr, permits both reading and writing files. It is not
  a read-only scope.**
- In practice the application is intended to be used read-only: it will
  list folders and files and download files the creator owns or has shared
  with himself. It will not modify, delete, move or share any file, and it
  will not change any Koofr account setting, unless the creator explicitly
  approves a specific write action in advance.
- **This read-only behaviour is planned to be enforced by the
  application's own design and by server-side permissions of the shared
  folder, which will be verified during permission acceptance before
  formal use. It is not a restriction imposed by the OAuth scope
  itself.** The scope allows writing; the application chooses not to
  write.
- It will access only the creator's own Koofr account — in practice, one
  shared folder containing the creator's own training-backup files.

## 4. Roles of Koofr and Muse in data processing

- **Koofr** provides the file storage and the OAuth2 authorisation
  service. Files are stored on Koofr's servers, and authorisation is
  granted through Koofr's OAuth2 flow. How Koofr stores, retains or
  otherwise handles data on its side is governed by Koofr's own Terms of
  Service (https://koofr.eu/tos/) and Privacy Policy
  (https://app.koofr.net/legal/privacy). This document does not describe
  Koofr's data practices and makes no claim about them.
- **Muse** is the creator's AI assistant. It will read files through this
  application and will store the OAuth2 access and refresh tokens in the
  creator's secure credential vault (Muse's vault). How the Muse platform
  itself retains or processes data it handles is governed by the Muse
  platform's own terms; this document does not describe the Muse
  platform's data practices and makes no claim about them.
- **GitHub** is planned as the host for these Terms and this application's
  Privacy Policy as public documents (repository Chen-1-jun/muse-koofr-
  reader). GitHub's handling of published documents is governed by
  GitHub's own terms. No file contents, tokens or training data are
  published to GitHub.

## 5. What it does not do

- It does not access, collect or process any other person's Koofr data.
- It does not sell data. It shares data only with the services it
  necessarily uses to function: Koofr (file storage) and Muse (the
  assistant that reads the files). It does not disclose file contents to
  any other third party.
- This application does not itself use accessed files for advertising or
  analytics, and does not submit files to any model-training process.
  This document makes no claim about how Koofr, the Muse platform, or
  GitHub handle data on their side; those services' practices are
  governed by their own terms and privacy policies.
- It does not charge any fee and contains no advertising.

## 6. Credentials and security

- OAuth2 access and refresh tokens will be stored only in the creator's
  secure credential vault (Muse's vault) and will never be sent through
  chat, email or any other channel.
- The application's client secret will be held only by the creator and
  will be captured only through the secure input flow (the vault's secure
  authorisation page) — never through chat, and never written into any
  ordinary file.
- **Credential handling order:** the secret is first saved through the
  secure input flow; those saved credentials are then used for a local
  validation test before formal deployment. Tokens issued for a
  validation test are temporary: they are not saved and not displayed,
  and they are discarded after the test. After the test passes, the test
  authorisation is revoked first, and only then are the credentials
  entered into the vault as the application's stored credentials.
- **If a credential is ever suspected to be exposed:** revoke the
  authorisation in Koofr; if the client secret itself is exposed, delete
  the application in Koofr so the exposed secret stops working; do not
  reuse an exposed secret.
- The creator can revoke access at any time by deleting the application
  in Koofr, revoking the authorisation, or removing the shared folder.

## 7. Relationship to Koofr

This application uses Koofr's services and is subject to Koofr's own
Terms of Service (https://koofr.eu/tos/) and Privacy Policy
(https://app.koofr.net/legal/privacy). If there is any conflict between
this page and Koofr's terms, Koofr's terms govern the use of Koofr's
service.

## 8. Future Notion integration (not yet connected)

In the future, the creator may authorise syncing training summaries to
Notion. That sync, if it happens, would be performed by a separate
process (ChatGPT), not by this application, and only after the creator's
explicit authorisation. Notion is not connected to this application at
present, and this application does not write to Notion.

## 9. Availability and liability

The application is provided "as is", without warranties of any kind. It
is a personal tool; the creator accepts that Koofr may change or
discontinue its API, and that the application may stop working if that
happens. The creator's use of his own data remains his own
responsibility.

## 10. Changes

If these terms change, the updated version will be published here with a
new effective date. Continued use of the application after a change means
acceptance of the updated terms.
