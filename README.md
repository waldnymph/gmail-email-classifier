# Gmail classifier based on keyword rules

This Python project uses the Gmail API to sort up to 10 unread messages per run. It combines the subject with any plain text it extracts, applies the first matching rule, adds a Gmail label and prints category counts. It uses no trained model.

**Running `read_emails.py` changes the connected mailbox.** It creates and applies labels and archives newsletters by removing the INBOX label. Use a test account with synthetic messages.

## How classification works

The classifier lowercases the input and checks for substrings in the order shown. The first match wins.

| Category | Example input | Gmail label | Additional action |
| --- | --- | --- | --- |
| important | Оповещение системы безопасности | AI-Important | Print an alert in the terminal |
| newsletter | Weekly digest | AI-Newsletter | Archive |
| promo | Скидка 20% | AI-Promo | None |
| informational | IT-магистратура онлайн | AI-Other | None |
| personal | Встреча в пятницу | AI-Personal | Fallback if no rule matches |

For example, “SALE 20% unsubscribe” matches both newsletter and promo. The newsletter rule runs first, so the script archives this message. This can hide promotional messages from the inbox.

## Try the classifier without Gmail

From the repository root, run the following command with Python 3. It imports only the classifier and uses synthetic text.

```bash
python -c "from classifier import classify_email; print(classify_email('SALE 20% unsubscribe'))"
```

Expected output is `newsletter`.

## Optional Gmail integration

1. Create a Python virtual environment and activate it.
2. Run `python -m pip install google-api-python-client google-auth google-auth-oauthlib`.
3. Enable the Gmail API in a Google Cloud project and configure a desktop OAuth client. Save the downloaded client configuration as `credentials.json` in the project root.
4. Keep `credentials.json` and `token.json` out of version control. Add both to `.gitignore` before staging files. Avoid publishing console output containing real subjects.
5. Run `python auth.py` and authorize the test account. The script writes `token.json` locally.
6. Run `python read_emails.py` to apply the actions above. The query selects unread messages and is not restricted to the inbox.

## Limitations

- Only direct `text/plain` parts of a multipart payload are read. Single-part, nested or HTML-only messages may be classified by subject alone.
- The script contains branches for spam and routine questions, but the classifier never returns those categories. Spam filtering and automatic replies are inactive.
- A default prediction of personal means no keyword matched. The examples demonstrate the rules, not measured accuracy.
