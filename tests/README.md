# Android client security and localization tests

Run from this repository root after `npm ci`:

```bash
npm run test:security
npm run test:attachments
npm run test:media-cache
npm run test:i18n
npm run build
```

## Android build validation

```bash
npx cap sync android
cd android
./gradlew --no-daemon assembleDebug lintRelease
```

The commands above validate the Android debug build and release lint. Release builds restrict native libraries to `arm64-v8a`. Signed release packaging requires the existing release keystore and its `KEYSTORE_PASSWORD` and `KEY_PASSWORD`.

## Cryptographic and synchronization coverage

The client security tests use the real sodium signatures,
X25519/secretbox encryption, PBKDF2 and AES-GCM. HTTP, WebSocket, identity-key
loading and encrypted-secret persistence are replaced with in-memory adapters.
They cover both copies of signed messages, message/context/signature tampering,
exact identity plaintext and AEAD binding, missing/wrong passwords, the complete
three-message mutual handshake, repeated proofs, stale challenges, unsigned
messages after pinning and substituted identity keys.

The group suite additionally covers signed key distribution using published member keys,
message type/sender/group/epoch/nonce/ciphertext tampering, authenticated nickname
display, concurrent key publication, revoked-member exclusion, old-key failure on
new ciphertext, multi-epoch catch-up, unsigned history labelling and account
isolation. The sync suite covers more than 100 pages, ciphertext persistence
before cursor advancement, storage/network failures and account changes.

The attachment suite checks authenticated downloads, access-token refresh, external URL rejection, legacy R2 URL mapping, relative avatar normalization and same-origin fallback.

## Persistent media cache

`npm run test:media-cache` checks original-byte persistence, concurrent download deduplication, reconnect revalidation, offline fallback, account isolation and unavailable-storage fallback. Native WebView and two-device UI acceptance remain manual. Reopen avatars, Moments, Timeline and chat attachments while inspecting network requests; reload/reconnect to verify refresh and disconnect to verify cached reads. Check Timeline scroll restoration after returning from several posts. Upload images and video, verify filename/percentage feedback and disabled publish/select controls, and exercise upload failures. Persistence requires WebView Cache Storage support.

## Protocol and trust model

Both contacts need a client build incorporating these changes. Older clients cannot parse the signed
header. Legacy unsigned messages are explicitly labelled before identity
verification; once a peer is pinned, unsigned messages are refused, including
old unsigned history. Pins are local, account-scoped Android Keystore-backed secrets.
A changed identity requires a new offline password check and explicit initiation
from the contact's identity-verification action.

The existing 12-group safety-number algorithm is retained. It uses the local
identity key and the peer identity key; the password-authenticated verification
transcript also binds both identities, the sender signing key, the safety
number, a fresh challenge and the receipt of the other party's challenge.
AES-GCM encrypts exactly `paperphone.app`, with the full transcript as AAD.
Ed25519 signs the resulting encrypted private-message envelope. A green badge
requires a valid peer proof and a password-authenticated receipt for the local
challenge. A signature alone is not evidence that a previously unknown key
belongs to the intended person.

The existing registration API's `kem_pub` field actually contains an Ed25519
signing public key. The signed path uses that field as a signing key and uses
X25519 encryption rather than passing it to ML-KEM and silently falling back.
This change does not introduce working post-quantum key registration. A future
migration must add a separate signing-key field and publish real ML-KEM keys.


## Group protocol and upgrade behavior
Both the server and every client must be upgraded together. New group messages
require signatures and sender-key encryption. Existing unencrypted groups are
migrated once, and encryption cannot be disabled through the API. Available
legacy history remains readable with an explicit unsigned warning and no badge.
Existing encrypted history whose sender key was already lost before this change
cannot be recovered cryptographically.

Sender Key distribution uses server-published member keys and signed envelopes.
Live message verification uses the current membership and key epoch. History
and offline messages use the sender’s published identity. Private password
verification remains independent. New group messages bypass the text-appearance
layer, and older group ciphertext can still be opened with its original password. The group message signature covers group ID, sender ID, key epoch,
client message ID, message type, identity/signing keys, nonce, nickname and
ciphertext. Only successful signature verification produces a green message badge;
missing decryption keys keep the content locked and eligible for retry. Badges are not loaded as trusted state from the encrypted message cache.

Membership changes advance a server-enforced monotonic epoch under a group row
lock. Old sender-key publications cannot authorize sends in a new epoch. Uploads
must cover exactly the current recipients, including an encrypted self copy,
and each sender can publish only once per epoch. The same lock serializes sends
and uploads against leave/kick/join. Online clients rotate on notification;
offline clients discover the durable epoch when reconnecting and before sending.
Missing or inconsistent member public keys can block key distribution.

Historical distributions for continuing recipients are retained by epoch,
including distributions authored by members who later leave. All distributions
addressed to a departed member are removed, and membership checks prevent further
message/key downloads or sending. Rejoining starts a new membership interval.
Already-held old keys and already-read messages cannot be remotely erased from
a departed member's device; rotation prevents those keys decrypting future
messages. Group membership and ordering remain server-authoritative; this is
not an MLS membership-consensus implementation and cannot prevent an authorized
member from sharing plaintext or keys.

Catch-up uses server_seq, not session.last_active. A short database barrier
serializes message allocation/commit with sync reads so a global cursor cannot
skip an uncommitted lower sequence. The client paginates to completion, retains
ciphertexts awaiting keys, selects exact historical key versions, retries after
key/identity recovery, deduplicates replays and saves its ciphertext cache before
advancing the account-scoped cursor. Group history also paginates by immutable sequence rather than timestamps,
with no fixed total-history cap. The existing auto-delete retention remains
in effect; already-expired messages are intentionally unavailable.

## Automatic trust refresh

Opening a private profile refreshes published identity keys, rechecks the pin,
and replays relevant signed verification receipts from history. An unlocked
presentation password resumes or initiates a pending handshake automatically.
Repeated opens share an in-flight refresh and preserve the existing challenge;
automatic retries are throttled. Key changes revoke trust without replacing the
pin. Opening the group member list refreshes membership and published
keys. Both views refresh on focus or visibility changes.

## Eight-language validation

Run `npm run test:i18n` from the repository root to validate the security, account deletion and password recovery text keys
in Chinese, English, Japanese, Korean, French, German, Russian and Spanish.
The suite checks explicit coverage (without fallback), duplicate keys,
placeholder consistency, current-language error rendering and verbatim handling
of protocol constants and user-supplied text.


## Manual acceptance and boundaries

Use two compatible native clients to verify password setup/unlock, both directions of the handshake, profile refresh, focus/visibility refresh and changed-key rejection. Reopen profiles while verification is pending to confirm that challenges survive and retries are throttled. Test two group members without private verification, with the text-appearance password locked. Exercise leave/kick, offline reconnect, pending-key recovery and reading older group messages with the original appearance password. Check all eight languages, especially interpolated errors, verification prompts and the green badge's meaning.

On upstream 2.7.0 or later, repair a one-sided accepted friendship from the server admin dashboard. On two Android clients, send and accept an invitation, remove the friendship from a user profile, and check that both contact lists and pending requests refresh. Repeat with one client offline and check the refreshed friend list after reconnecting.

The application and profile footer version is `2.8.5` (`versionCode 28005`). Tests of this shared source do not validate published native clients or Docker images. Local caches retain at most 2,000 messages per conversation; server-side auto-delete and attachment retention remain applicable. New group attachments are encrypted before upload. Existing attachments retain their original format, and upgrading cannot recover previously lost keys.

## 2.6.6 media cache and Timeline acceptance

The media cache suite checks persistent cache hits, concurrent download deduplication, cache reuse after reconnect, offline reads, account isolation and unavailable storage. Attachment tests retain authenticated download and token-refresh coverage.

On native clients, reopen user/group avatars, Moments, Timeline and private/group attachments and inspect network requests: repeat views in the same session should use local copies. Reload or reconnect to check cache reuse; disconnect to check previously cached media. Scroll the Timeline, open several posts, and confirm each return restores the same position. Upload multiple images and a video, verify filename/percentage/progress feedback and disabled publish/select controls, and test an upload failure. Cache persistence depends on the host supporting Cache Storage or IndexedDB; these automated tests do not substitute for native UI acceptance.

## 2.6.7 account deletion acceptance

Use an isolated MySQL instance to check migration of an existing account and restart the server to verify the selected period persists. In Profile → Account deletion, verify the default of one year and save each of the five options. Check that successful password, two-factor and recovery-code sign-ins update the last-login timestamp. An invalid password, a pending second factor and automatic token refresh should leave it unchanged.

Set a test account’s last-login timestamp beyond its selected period, restart the server to trigger the first sweep, and verify the account and its sessions are removed. Test a newer account that should survive the sweep. Exercise immediate deletion with an incorrect and a correct password, then verify the open session receives the deletion event and disconnects. Run `npm run test:i18n` to check explicit account deletion translations in all eight languages.

## 2.6.7 password recovery acceptance

Check that an account with enabled two-factor authentication can reset its password from sign-in with a valid authenticator code and then sign in with its new password. Test unknown accounts, disabled enrollment, incorrect or expired codes, repeated codes, and the attempt limit. Verify that old passwords, pre-reset pending sign-in tokens, and existing device sessions are rejected after a successful reset. The recovery flow returns users to sign-in and preserves their existing authenticator setup. Verify the prompt, validation, failure and success text in all eight languages with the localization suite.

## 2.6.8 Android interface acceptance

- Open Profile and confirm the footer reads `PaperPhonePlus v2.8.5`. Complete mutual verification and confirm the green Lucide check appears on the contact profile. Open a signed group message and confirm its signature indicator.
- Open the chat emoji panel. Confirm the toolbar and category tabs use Lucide icons. Select and send an emoji, confirm it appears in Recent, then open the sticker tab and send a sticker.
- Check that the call speed control, QR scanner, language picker, and proxy controls display Lucide icons.

## Federated timeline and admin acceptance

- Deploy two test instances with public HTTPS. Enable publishing on the source and enable its domain in the reader’s admin dashboard. Confirm the source appears automatically, then disable it in the dashboard and reload the client to check it disappears.
- Publish local, public named, and public anonymous posts on the source. In the reader, select the source’s timeline tab. Check that the named post shows `username@domain`, the anonymous post shows no author, and the local post is absent. Open post details and verify media and read-only controls. Load another page, delete a public post at the source, and reopen the tab to verify the updated feed.
- In the admin dashboard, check registration dates, group totals, group names and member counts. With an isolated database, seed an accepted friendship with a missing reciprocal row and confirm it survives a restart in that state. Try both the single-user and all-user repair controls, including repeated runs. Verify pending and blocked relationships are preserved and ordinary user credentials cannot perform repair.
- Switch the client and admin dashboard through Chinese, English, German, Spanish, French, Japanese, Korean and Russian. Check the timeline controls, source controls, directory labels and repair messages.

## Cross-server encrypted group acceptance

Use two HTTPS instances with their public domains configured and enabled in both admin dashboards.

1. Invite a cross-server friend to an existing group and scan the group owner’s QR code with another remote account. Confirm both accounts see the same group and member list, with no history from before their admission.
2. Send text, an image, video, voice message, and file in both directions. Confirm uploads contain ciphertext and that a recipient can open or save each attachment.
3. Remove the remote account and confirm it loses access, stale Sender Key messages are rejected, and remaining members can post in the new epoch.
4. Check local voice and video, then verify remote users cannot obtain a group call token. Seed a mixed roster of 2,000 members, publish all 2,000 key distributions for one sender, send a group message and verify admission of member 2,001 fails.

The automated MySQL suite seeds 1,999 local members and one remote member. It checks a full 2,000-recipient Sender Key distribution, one stored group ciphertext, local WebSocket fan-out, remote history access, and rejection of member 2,001. Run `npm run test:attachments` from the repository root to check upload encryption, credential-free HTTPS fetch, and tamper rejection. Complete the two-instance checklist separately to validate the public HTTPS and Nginx deployment.

## 2.7.6 Android call acceptance

On two Android devices connected to the same server, place a direct voice call and a video call, then join a group meeting. Verify microphone and camera permissions, remote audio and video, mute and camera toggles, reconnection after a brief network interruption, and leaving the call.

## Timeline and unlock checks

From the repository root, run `npm run test:media-cache` and `npm run test:timeline`. The timeline test uses a temporary Chrome profile and loopback server. Set `CHROME_BIN` to the Chrome executable outside the default macOS installation. It checks a 60-post fixture, both back actions, scroll restoration at 1320 px, request counts, IndexedDB fallback and clearing.

On Android, verify the profile footer shows `PaperPhonePlus v2.8.5`. Open local and federated posts repeatedly, return during a video download, reconnect, and check for white screens or repeated downloads. Test manual refresh and reopening after five minutes. With text appearance enabled, restart the app, confirm no password dialog appears, unlock in Message privacy and verify the configured background lock still applies.

## Server 2.7.9 timeline maintenance acceptance

On a disposable server with FFmpeg, use the admin panel's Timeline maintenance page. Seed a video with a black intro and visible frames later. Use it in posts with no cover, a black JPEG, and a usable JPEG. Also seed a completely black video and a missing or external video URL. Start repair and reload the page while it runs. Verify that the missing and black covers get new JPEGs showing visible frames, the usable JPEG keeps its URL, and a second run reports zero repairs. The completely black video should count as an extraction failure. Switch through all eight admin languages and check the actions, confirmations and result messages.

With federation publishing enabled on the test server, confirm both visibility actions and check `/federation/v1/timeline` after each operation. Verify that an anonymous post remains anonymous and that the local timeline keeps the same posts. Start the test server with publication disabled and verify the admin warning and the disabled federation endpoint.

## Client 2.7.8 acceptance

With server federation publishing enabled, open a timeline draft and verify the federation checkbox starts checked. Clear it and publish locally, then open a new draft and verify it starts checked again. With federation publishing disabled, verify the checkbox is hidden and the post stays local.

With text appearance enabled and locked, enter Profile and check the red outline around Message privacy, the reminder copy, the close button and the opt-out checkbox. Close the reminder and re-enter Profile to verify it returns. Check the opt-out and verify it stays hidden after reloading with the same account. An unlocked or disabled text appearance setting should leave the reminder hidden. Verify the footer shows `PaperPhonePlus v2.8.5` and the reminder text is translated in all eight languages.

## 2.8.0 video cover acceptance

Run the MySQL timeline maintenance integration test with a black JPEG at an absolute legacy upload URL, a black intro followed by a visible scene, and a completely black video with an existing black JPEG. The first two cases must receive a non-black cover where a usable frame exists. The completely black video must lose its cover reference. Verify that a shared black JPEG remains available until the final reference is cleared, then check its removal from permanent storage. Repeat the admin action and verify no valid cover changes. In the Android Timeline and Moments composers, select a video with a black intro and verify a later frame is uploaded. A completely black video should display the localized message and publish with no thumbnail. Verify the Profile footer is 2.8.5.

See the [English guide](../README_EN.md) and [中文说明](../README.md). These client suites exercise cryptography with mocked transport and persistence.

## Cross-server profiles

Run `npm run test:federated-chat`, `npm run test:security` and `npm run test:i18n` from the repository root. Run the isolated MySQL federated contact test for access checks. Open a remote profile from Contacts and the chat header. Check that the call buttons and bottom navigation remain hidden. Confirm a private alias survives reopening, appears only on the local account, and clears on save with empty input. Compare the two safety numbers, exchange verification messages with the same offline password, then confirm mismatched keys do not produce a verified badge. Test pending, accepted and removed contacts. A missing presence response must not imply offline.

## 2.8.4 encrypted media acceptance

Run `npm run test:security` to exercise signed media key exchange and synthetic audio and video frames through the LiveKit worker. On Android, verify audio and video with an upgraded server, add and remove a third meeting participant, and reconnect. Check that calls fail if encoded transforms or the worker are unavailable.

## 2.8.5 identity repair acceptance

Run `npm run test:security` for staged enrollment, signed prekeys, account isolation and device mismatch coverage. On Android with a test 2.8.5 server, reset one account and verify login with and without TOTP, interrupted enrollment, the retained identity on the enrolled device and rejection of obsolete keys on a second device. Confirm the profile footer displays `PaperPhonePlus v2.8.5`.
