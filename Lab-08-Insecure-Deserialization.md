## Challenge "Give a devastating zero-star feedback to the store"
1. Go to the "Contact us" section.
2. Open the Developer tools (F12) in your browser.
3. Enter a comment and solve the CAPTCHA equation, but do not select any stars for your rating.
4. Notice how the submit button is disabled? Go to the Elements tab of the Developer tools and select the corresponding `<button>` tag. 
5. Remove the `disabled="disabled"` attribute from the button.
5. Submit the review.
6. Go to the Network tab of the developer tools and inspect the request.
7. Click the stars to give a three-star rating.
8. Inspect the corresponding request. Notice any difference?
9. Copy the request payload JSON.
10. Open Postman and create a new request.
11. Change the request type to POST.
12. Set the Body content type to Raw and change the mime type from Text to JSON(application/json).
13. Paste the request payload as the body, but change the rating to 0.
14. Copy the request URL from the developer tools into Postman.
15. Send the request from Postman.

## Questions
- How could the application be protected against this type of attacks?
- What do you think of the [CAPTCHA](https://en.wikipedia.org/wiki/CAPTCHA) implementation in this application?

## Challenge "Upload a file that has no .pdf extension"
1. Log in as any user.
2. Go to the complaints section.
3. Open the Developer tools (F12) and go to the Network tab.
4. Submit a valid complaint (i.e. use a [PDF file smaller than 100Kb](https://github.com/ArturT/Test-PDF-Files/blob/master/not_encrypted.pdf)).
5. Inspect the corresponding request(s) in the network tab.
6. Copy the URL for the file upload
7. Create a new request in Postman.
8. Set the type to POST and set the request URL to the one you copied from Developer tools.
9. Set the Body type to form-data
10. Add a new row with the key `file`.
11. Set the row type to "File" and set it to [a non-pdf file](https://en.wikipedia.org/wiki/All_your_base_are_belong_to_us#/media/File:Aybabtu.png).
12. Send the request.

## Questions
- What is the risk posed to the application here?
- How could the risk be mitigated?
- If you have the time, try experimenting with the developer tools and the UI to see if you can upload a non-pdf file without using Postman.

## Recommended reading
- [OWASP Top 10-2017:A8 Insecure Deserialization](https://www.owasp.org/index.php/Top_10-2017_A8-Insecure_Deserialization)
- [Defensive Programming (Wikipedia)](https://en.wikipedia.org/wiki/Defensive_programming)