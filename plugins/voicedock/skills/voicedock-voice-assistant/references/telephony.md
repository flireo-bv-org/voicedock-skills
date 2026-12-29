# Telephony: numbers, trunks and forwarding

Sources: `https://doc.voicedock.ai/docs/phone-systems`, `https://doc.voicedock.ai/docs/core-concepts/phone-numbers`, `https://doc.voicedock.ai/docs/features/call-transfers` (Using SIP Trunks).

## Getting calls to the assistant

| Situation | Route |
|---|---|
| A new number is fine | A managed number from VoiceDock (requested in the dashboard, assigned by VoiceDock). Inbound only; it cannot place outbound calls. |
| The business has its own phone system (3CX, FreePBX, Asterisk, Yeastar and others) | Connect it in the dashboard under Numbers > Connect your own telephony. The phone system signs in to VoiceDock and the number stays where it is. See below. |
| The business has its number at Voys, without a phone system | Same place in the dashboard, choose the provider. |
| The business has its number at Telnyx or Twilio | Connect the SIP trunk to VoiceDock and point the number at the assistant. Needed for outbound calls and transfers from that number. |
| The business keeps its own number, none of the above | Forward the existing number to the assistant's number: always, when busy, when not answered, or on a schedule. Many hosted business phone systems only offer forwarding. The forwarding minutes are charged by their own provider. |

- On a SIP trunk, inbound calls are accepted from the provider's fixed addresses. A provider that can only register a phone or extension cannot send calls directly; use forwarding, or ask VoiceDock support.
- If you connect your own carrier account, check where it anchors media. A media region on another continent adds delay in both directions, and a transferred call pays it twice. Pick a region close to the platform (Europe).
- Trunks can use TLS (`transport: tls`, port 5061).

## Connecting the user's own phone system

The user does this in the dashboard, not through the connector: the setup shows a password once, and it never belongs in the conversation. Send them to Numbers > Connect your own telephony and to the guide for their system: `https://doc.voicedock.ai/docs/phone-systems/3cx`, `https://doc.voicedock.ai/docs/phone-systems/voys` or `https://doc.voicedock.ai/docs/phone-systems/other-phone-systems`. They need the role owner or admin in VoiceDock, and access to the settings of the phone system or provider.

- **Check first whether it can work.** The system must support TLS with SRTP (SDES) and a trunk that signs in with a username and password. 3CX FREE and SMB cannot add their own trunk, and 3CX BASIC cannot call out this way.
- **Every number that can arrive must be on the connection.** A call to another number is refused, and the dashboard shows which number arrived. Usually the phone system sent an extension or account ID as the called number.
- **Outbound calls and transfers are a separate step** on the same connection. VoiceDock then signs in to the phone system and calls from there, on the user's own contract and with their own number.
- **Countries**: the countries of the numbers on the connection, the rest of the EEA, the United Kingdom and Switzerland. The user can allow all countries. Satellite and emergency numbers stay blocked, and so do known premium-rate numbers in Europe and some other countries. For other countries, the user blocks premium-rate numbers at the provider.
- **Give the transfer tool fixed destinations.** Without them, a caller can ask to be put through to any number, on the user's bill.
- Once it is connected, the number shows up in `listNumbers` like any other. Assign the assistant with `updateNumber` or in the dashboard. Leave the trunk on such a number alone: the connection manages it.

## Caller ID

- Behind forwarding or a phone system, the call often arrives with the business's own number as caller ID. The assistant then does not know who is calling: always ask for a callback number in the prompt, and after setting up forwarding place one test call to see which number comes through.
- A withheld number arrives without a number (`null`). Tools and webhooks must handle that.
- On a transfer, whether the destination sees the caller's number depends on the carrier.

## Before switching a live number

Changing which assistant a number points to, or its trunk, changes what real callers reach. Do it with the user's go, after testing a copy (skill `voicedock-test-and-review`), and check afterwards with one real call.
