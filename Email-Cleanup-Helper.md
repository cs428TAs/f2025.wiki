# Email Cleanup Helper
## Pitch
I can't be the only one who has tons of old emails that I will never need or read taking up cloud storage. This project would help users specify types of emails they want deleted in mass so they don't have to waste time doing so manually.

## Summary of features
- Ability for users to control which types of emails are deleted. This could be very broad with multiple levels of filtering (i.e. unread emails sent over 2 years ago, promotional emails from over 3 years ago, emails with large attachments, etc).
- Ability for users to control which types of emails are NOT deleted. (i.e. don't delete emails from this sender no matter what, etc).
- Ability for users to do a manual review of emails to be deleted before they are gone forever.

## Possible Architectures
Ideally this should be architected so that the same base logic can be reused for different email providers. I was thinking it would originally start with a connection to Gmail, but should be created in a way that integration with other systems would be easy.