# Changelog

Changelog for WAContact https://readyspace.com/whatsapp-contact

## 21 December 2026

WAC Server: No change.

V1 Channel: No change.

V2 Channel (2.3.41): Updated the WhatsApp library. The channel now identifies itself with the current WhatsApp Web version, so WhatsApp is less likely to mark the session as outdated. Incoming messages now write a log when the channel receives them, before they are sent to WAC, and after WAC replies. Sending, incoming callbacks, and phone/LID handling are otherwise unchanged.

## 14 December 2026

WAC Server: No change.

V1 Channel: No change.

V2 Channel (2.3.40): Updated the WhatsApp library. The channel now identifies itself with the current WhatsApp Web version, so WhatsApp is less likely to mark the session as outdated. Wrapped messages, including spoilers, group mentions, and messages forwarded by a bot, now arrive as the message inside. A newly created group lets every member share the group's earlier messages. Sending, incoming callbacks, and phone/LID handling are otherwise unchanged.

## 5 November 2026

WAC Server: No change.

V1 Channel (1.0.42): Updated the WhatsApp library so chats open again after WhatsApp’s latest changes. Messages sent from the phone now reach WAC again; they had stopped after the channel recorded the outgoing message. Outgoing updates use the same details as V2, and the contact name is no longer included. The channel also uses the same server setting as V2: production, staging, or a custom address. Incoming messages and delivery receipts are otherwise unchanged.

V2 Channel (2.3.39): Updated the WhatsApp library. The channel now identifies itself with the current WhatsApp Web version, so WhatsApp is less likely to mark the session as outdated. A connection that times out during login now reconnects. Sending a message to a number that is not on WhatsApp fails with “recipient is not on WhatsApp” instead of only “no LID found”. Message sending, incoming callbacks, and phone/LID handling are otherwise unchanged.

## 16 October 2026

WAC Server: Incoming and outgoing WhatsApp messages now keep the phone number and the LID separately. A WAC contact is created automatically only when the channel is connected to HighLevel. A chat that has only a LID still reaches HighLevel on the existing dummy number. When a real phone number becomes known, HighLevel is updated to that number. If that number already belongs to another HighLevel contact, later messages use the real number and the WAC contact is tagged ghl-merged. The same update is applied when the dummy number is changed to a real phone inside HighLevel. Group chats are unchanged.

V1 Channel (1.0.40): Incoming messages use the same phone and LID split. The channel now reports messages sent from the account, so outbound triggers can run.

V2 Channel (2.3.37): Incoming and outgoing callbacks send the phone number and the LID separately. A LID is no longer treated as a phone number, and a reply to a LID-only chat is sent to that LID.
