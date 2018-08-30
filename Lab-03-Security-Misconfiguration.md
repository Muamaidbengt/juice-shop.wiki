# Security Misconfiguration

## Challenge "Provoke an error that is not very gracefully handled"
1. Go to the login form.
2. Enter `'` as the email and any password.
3. Notice the error message.

## Questions
- What did the error message tell you?
  - If you have time, see if you can provoke error messages in other places or with different input the Juice Shop to see what information you may obtain from the error messages.
- What is the risk to the Juice Shop in this scenario?
- What is the risk to a general web app in this type of scenario?

## Recommended reading
- [OWASP Top 10-2017:A6 Security Misconfiguration](https://www.owasp.org/index.php/Top_10-2017_A6-Security_Misconfiguration)