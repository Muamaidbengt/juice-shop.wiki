# Injection

## Challenge "Login Admin"
In this lab, we're going to try using some basic SQL injection to circumvent the username/password verification subsystem.

- Go to the login form.
- Enter `' or 1=1;--` as the email and any password.
- Login.
- Check if the system treats you as a logged in user, e.g. by going to the administration view.
## Challenge "Login Jim"
In this lab, we're going to try logging in as a specific user (Jim). First, you need to get Jims user name. Fortunately, the Juice Shop lists all registered users in the administration view. For a different application, you could try finding Jim on LinkedIn and then guessing Jims email address based on his current employer. You could also use some sort of social engineering to get hold of his user name.

For this lab, we're going to use the administration view though.

- Login as any user. Create a new user if you need to.
- Go to the administration view. Note Jims email address there.
- Log out.
- Go to the login form.
- Enter Jims email address followed by `';--` as the email and any password.
- Check if the system treats you as a logged in user, e.g. by going to the administration view.

# Questions
- What happened on the back-end during this scenario? 
  - What do you think the SQL code looked like that got executed?
- What is the risk to the Juice Shop during this scenario?
- What is the risk to a general Web app for this type of scenario?