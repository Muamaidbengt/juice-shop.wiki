# JWT token manipulation
After you've logged in to this site, it uses Json Web Tokens to authenticate any subsequent requests. The tokens are Base64-encoded and contain information about your session. Ideally, JWT tokens should be signed by the issuer (in this case, the juice shop), and any tokens without a valid signature shouldn't be authorized. Let's test it.

1. You'll need 3 browser windows open simultaneously for this lab.
2. Log in to the Juice Shop as any user.
3. Use the developer tools of your web browser to check for any cookies used by the site.
4. Notice there's a cookie named `token`. Copy the _value_ of it.
5. Go to [jwt.io](https://jwt.io) and paste the token into the left-hand side. Notice how the contents of the token appear in the right hand side, and an indicator saying that the token signature was validated successfully. Great! But will the site still accept a token with an invalid signature? Let's find out.
## Create a JWT header without signature
6. Go to [base64encode.org](https://www.base64encode.org/) and enter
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
11. Copy the resulting Base64-encoded text and insert it after the dot in your text file
12. Add a new dot after the text, indicating that the JWT signature part begins (but leave it empty).
13. You now have a complete (but unsigned) JWT token.
## Use the forged JWT token to authenticate to the site
14. In the developer tools for the Juice Shop, replace the value of the `token` cookie with your forged JWT token
15. Reload the page.

