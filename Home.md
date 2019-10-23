Welcome to the expertiza wiki!

# E1961. Email notification to reviewers and instructors

## Mentor: Ed Gehringer (efg@ncsu.edu)

**What’s wrong: Expertiza** is supposed to email authors each time a review of their work is submitted.
It is supposed to email reviewers each time an author that they have reviewed submits new work. 
Those emails are enabled by default; however, any user can turn off by unchecking boxes in their profile.

However, these features have never worked reliably.  Two Gitub issues (87, 1330) document the failures.  In addition to fixing any bugs, two interventions should be undertaken to make them more reliable.
Appropriate tests should be written to check the functionalities that are likely to fail (i.e., not shallow tests).

The instructor should be able to get copies of emails that are sent by the system.  In fact, there is currently a bit in the instructor’s profile that is supposed to control this, but this feature too has proved unreliable.  Project E1834 was the best previous attempt at addressing this issue; links are below.

https://github.com/pratik-abhyankar/expertiza

https://github.com/expertiza/expertiza/compare/master...pratik-abhyankar:master

https://github.com/expertiza/expertiza/pull/1253

http://wiki.expertiza.ncsu.edu/index.php/CSC/ECE_517_Fall_2018/E1834_Improve_email_notifications

So tests should be written for this feature too, to make sure that the instructor does get emailed.

* Reviewers don't get e-mailed when their authors resubmit， #1330
1. link -  https://github.com/expertiza/expertiza/issues/1330
* Cc: instructor on e-mail to students #87
2. link - https://github.com/expertiza/expertiza/issues/87
* It's sometimes very difficult for an instructor to see if Expertiza is e-mailing students when it should. It would be very helpful to have a profile attribute for an instructor to get a copy of all e-mails (or certain kinds of e-mails) sent to students.
* Related to #111 Include links in e-mail notifications #111, which should be included in the same project.
3. link - https://github.com/expertiza/expertiza/issues/111

# issue
* when student checked email_on_review on profile page, the attribute can not be saved
* The same issue also happened in the email_on_submission and email_on_review_of_review, and the 
* instructor attribute get an copy_of_emails