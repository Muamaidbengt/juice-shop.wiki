# JWT Token Manipulation
After you've logged in to the Juice Shop, it uses Json Web Tokens (JWTs) to authenticate any subsequent requests. The tokens are Base64-encoded and contain a unique identifier for your session, along with various other information that pertains to you as a user of the site. Ideally, JWT tokens such as these should be *cryptographically signed* by the issuer (in this case, the juice shop), and any tokens without a valid signature (from a trusted party) should be rejected by the system. 

Let's test if this is true for the web shop.

1. You'll need 3 browser windows open simultaneously for this lab.
2. Log in to the Juice Shop as any user.
3. Use the developer tools of your web browser to check for any cookies used by the site.
4. Notice there's a cookie named `token`. Copy the _value_ of it.
5. Go to [jwt.io](https://jwt.io) and paste the token into the left-hand side. Notice how the contents of the token appear in the right hand side, and an indicator saying that the token signature was validated successfully. Great! But will the site still accept a token with an invalid signature? Let's find out.
## Create a JWT header without signature
6. Go to [base64encode.org](https://www.base64encode.org/) and indicate that the JWT token contains no signature by entering
```
{
  "alg": "none"
}
```
7. Copy the resulting Base64-encoded text into a new text file.
8. Enter a single dot/punctuation character (.) after the text, indicating that the JWT payload part begins.
## Create the forged JWT payload
9. From the decoded token in jwt.io, copy the payload into base64encode.org.
10. Change the email address to `jwtn3d@juice-sh.op` and the id to 42.
11. Copy the resulting Base64-encoded text and insert it after the dot in your text file.
12. Add a new dot after the text, indicating that the JWT signature part begins (but leave it empty).
13. You now have a complete (but unsigned) JWT token (i.e. your token should be formatted as `<base64 encoded header>.<base64 encoded payload>.`).
## Use the forged JWT token to authenticate to the site
14. In the developer tools for the Juice Shop, replace the value of the `token` cookie with your forged JWT token
15. Reload the page.
16. Check if you have access to content that requires an authenticated user (e.g. by adding an item to the cart).

## Questions
- What is the risk to the Juice Shop in this scenario?
- What is the risk to a general Web app in this type of scenario?