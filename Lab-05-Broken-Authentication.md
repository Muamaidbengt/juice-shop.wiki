# Broken authentication

## Password strength
1. Download the [password dictionary](SecLists/Passwords/Common-Credentials/worst-passwords-2017-top100-slashdata.txt) to your computer.
2. Start OWASP ZAP.
3. Launch the ZAP JxBrowser by clicking the "Launch Browser" button.
4. Enter your Juice Shop url.
5. Go to the Login page and attempt to login using a random username and password.
6. Check the History tab in ZAP.
7. Select the most recent HTTP POST request and inspect the request and response.
8. Right click the POST request and choose Attack -> Fuzz.
9. 



## Reset Jim's password

## Recommended reading
- [OWASP Top 10-2017:A2 Broken Authentication](https://www.owasp.org/index.php/Top_10-2017_A2-Broken_Authentication)