# Changelog

Changelog for WAContact https://readyspace.com/whatsapp-contact

## 16 October 2026

WAC Server: Incoming and outgoing WhatsApp messages now keep the phone number and the LID separately. A WAC contact is created automatically only when the channel is connected to HighLevel. A chat that has only a LID still reaches HighLevel on the existing dummy number. When a real phone number becomes known, HighLevel is updated to that number. If that number already belongs to another HighLevel contact, later messages use the real number and the WAC contact is tagged ghl-merged. The same update is applied when the dummy number is changed to a real phone inside HighLevel. Group chats are unchanged.

V1 Channel (1.0.40): Incoming messages use the same phone and LID split. The channel now reports messages sent from the account, so outbound triggers can run.

V2 Channel (2.3.37): Incoming and outgoing callbacks send the phone number and the LID separately. A LID is no longer treated as a phone number, and a reply to a LID-only chat is sent to that LID.
