Part of the Play Store Checklist skill. Read `SKILL.md` first.

## Part 0. Set up the developer account first

**Play requirement. This has the longest lead time in the whole path, so it comes before the build, not after it.**

### 0.1 Personal or organisation

| | Personal | Organisation |
|---|---|---|
| Who can hold it | one individual | a legal entity |
| D-U-N-S number | not needed | required |
| Verification | the person's government ID and address | the entity's documents, its D-U-N-S record, and an authorised representative |
| Closed test gate before production | 12 testers opted in for 14 continuous days, for accounts created after 13 November 2023 | not required |
| If declared a trader | a contact phone number is displayed, and the address is publicly displayed | the D-U-N-S number is displayed to users on the app page |

- The choice is not a settings toggle. Converting goes through Play support and can mean a new account, so decide once, deliberately.
- **Owner decision:** which one, because it decides what is public and who carries the legal responsibility for the app.
- Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/14151465 and https://support.google.com/googleplay/android-developer/answer/17594752

### 0.2 The steps, in order

1. Create the account in Play Console.
2. Pay the one-time registration fee shown at signup. The figure is on the payment page; read it there rather than quoting a remembered price.
3. Verify identity: legal name, government ID, address.
4. Verify the address, using the code or document Google sends to the registered address.
5. Organisation only: enter the D-U-N-S number, upload the entity documents, and name the person authorised to act for the entity.
6. Accept the Developer Distribution Agreement and set the developer name. The developer name is what users see, and it is reviewed.
7. Turn on two-step verification and store the recovery codes somewhere the owner controls.
8. Give anyone else who needs access their own user with the narrowest role that works, rather than sharing the owner's login.

### 0.3 What becomes public

- The developer name, the developer contact email and the country.
- If the account declares trader status: a contact phone number for a personal account, and a public address. For an organisation, the D-U-N-S number is shown on the app page.
- The account's sign-in email is not shown. The developer contact email is.
- **Owner decision, before verification:** which email and which address they are willing to have public. The address is verified first and displayed afterwards, so changing it later means verifying again.

### 0.4 What blocks people most

- An address that does not match across the ID, the payment method and the registration.
- A D-U-N-S record whose legal name does not match the entity documents exactly.
- An organisation account where the authorised representative is not named on the documents.
- Starting verification once the build is finished, when it can take days to weeks.

Everything after this assumes a verified account. If it is not verified yet, put that at the top of the first report to the owner, because nothing else in the path can proceed.

---
