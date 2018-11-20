# Using Components With Known Vulnerabilities
After you've logged in to the Juice Shop, it uses Json Web Tokens (JWTs) to authenticate any subsequent requests. The tokens consist of 3 separate parts. First is the header describing the token. After the header, the payload part typically contains a unique identifier for your session, along with various other information that pertains to you as a user of the site, but isn't secret. The last part may contain a *cryptographic signature*, created by the issuer (in this case, the juice shop). Ideally, when a system utilizes JWTs it should inspect the signature and completely disregard any tokens without a valid signature (from a trusted party). The sections are Base64Url-encoded, and separated by punctuation characters (`.`), so the structure is `<header>.<payload>.<signature>`.

Knowing that the shop uses JWTs is useful, since there [might be vulnerabilities in related libraries](https://www.npmjs.com/advisories/17). Let's see if the Juice Shop contains the JWT component with a known vulnerability.

## Challenge "Forge an essentially unsigned JWT token"
### Inspect an authentic JWT
1. You'll need 3 browser windows open simultaneously for this lab.
2. Log in to the Juice Shop as any user.
3. Use the developer tools of your web browser to check for any cookies used by the site.
4. Notice there's a cookie named `token`. Copy the _value_ of it.
5. Go to [jwt.io](https://jwt.io) and paste the token into the left-hand side. Notice how the contents of the token appear in the right hand side, including the signature (although it doesn't seem to be valid). Will the site still accept a token without a signature? Let's find out.

### Create a JWT header without signature
6. Go to [base64encode.org](https://www.base64encode.org/) and create a header that indicates that the JWT contains no signature by entering
```
{
  "alg": "none",
  "typ": "JWT"
}
```
7. Copy the resulting Base64-encoded text into a new text file.
9. Remove any trailing `=` characters (since it is just padding).
8. Enter a single dot/punctuation character `.` after the text, indicating that the JWT payload part begins.

### Create the forged JWT payload
9. From the decoded token in jwt.io, copy the payload into base64encode.org.
10. Change the email address to `jwtn3d@juice-sh.op` and the id to a different integer.
11. Copy the resulting Base64-encoded text and insert it after the dot in your text file.
12. Remove any trailing `=` characters.
13. Add a new dot after the text, indicating that the JWT signature part begins, but leave the signature part empty.
14. You now have a complete (but unsigned) JWT. Since it is unsigned, it should end immediately after the 2nd punctuation mark `.`.

### Use the forged JWT to authenticate to the site
15. In the developer tools for the Juice Shop, replace the value of the `token` cookie with your forged JWT token
16. Reload the page.
17. Check if you have access to content that requires an authenticated user (e.g. by adding an item to the cart).

## Questions
- What is the risk to the Juice Shop in this scenario?
- What is the risk to a general Web app in this type of scenario?

## Recommended reading
- [OWASP Top 10-2017:A9 Using Components with Known Vulnerabilities](https://www.owasp.org/index.php/Top_10-2017_A9-Using_Components_with_Known_Vulnerabilities)
- [JWT Cheat Sheet on the OWASP Wiki](https://www.owasp.org/index.php/JSON_Web_Token_(JWT)_Cheat_Sheet_for_Java)