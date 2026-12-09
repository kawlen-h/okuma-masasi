# okuma-masasi

## Deliver to the phone

The user follows these sessions on their phone. Every link and file must reach the phone, not just a path on the server.

- Send every finished file (image, page, document, list) with SendUserFile. When the user is not waiting in the chat (a long or scheduled job finished), use status `proactive` so it arrives as a phone notification.
- Never give only a server path such as `/home/user/...`. Write web links in full, clickable, starting with `https://`. For files in this repository, also give the GitHub link: `https://github.com/kawlen-h/okuma-masasi/blob/main/<path>`, and for published pages the live site link.
- When a long job finishes or gets stuck, tell the user right away with a phone notification instead of waiting for them to ask.
