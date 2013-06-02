Hi Team,<br/><br/>

Here are the list of emails that Nix is sending out. Please update this when you create a function that sends an email.<br/><br/>

Lore and I agreed to use include files for some of email body so people can easily modify the email text. This are usually for emails that are sent to the users.

***

TRIGGER: /contact form is submitted (not the modal one)<br/>
SUBJECT: Contact Form Submission at Nutritionix<br/>
BODY: details for the form (see /protected/models/ContactForm.php)<br/>
FROM: email that was entered on the form<br/>
FROM NAME: name that was entered on the form

***

TRIGGER: modal window contact form<br/>
SUBJECT: Feedback Form Submission at Nutritionix<br/>
BODY: details for the form (see /protected/models/FeedbackForm.php)<br/>
FROM: email that was entered on the form<br/>
FROM NAME: Nutritionix User (static text)

***

TRIGGER: forgot password form is submitted<br/>
SUBJECT: Forget Password at Nutritionix<br/>
BODY: (see /protected/views/email/emailForgetPass.php)<br/>
FROM: no-reply@nutritionix.com<br/>
FROM NAME: Nutritionix

***

TRIGGER: email sent when a user signs up on nix<br/>
SUBJECT: Activate your Nutritionix Account<br/>
BODY: /protected/views/email/emailSignUp.php<br/>
FROM: no-reply@nutritionix.com<br/>
FROM NAME: Nutritionix

***

TRIGGER: email sent when a user reactivates Nutritionix account<br/>
SUBJECT: Reactivate your Nutritionix Account<br/>
BODY: /protected/views/email/emailReactivate.php<br/>
FROM: no-reply@nutritionix.com<br/>
FROM NAME: Nutritionix

***

TRIGGER: Restaurant Request Form Submission at Nutritionix<br/>
SUBJECT: Restaurant Request Form Submission at Nutritionix<br/>
BODY: /protected/modules/restaurant/models/RequestCalculatorForm.php<br/>
FROM: no-reply@nutritionix.com<br/>
FROM NAME: Nutritionix

***

TRIGGER: Pledge Form Submission at Nutritionix<br/>
SUBJECT: Pledge Form Submission at Nutritionix<br/>
BODY: details for the form (see /protected/models/PledgeForm.php)<br/>
FROM: no-reply@nutritionix.com<br/>
FROM NAME: Nutritionix

***

(template)<br/><br/>

TRIGGER:<br/>
SUBJECT:<br/>
BODY:<br/>
FROM:<br/>
FROM NAME:

***
