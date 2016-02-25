###Welcome to the voters_i1b wiki!

The REST Voter interface suports POST petitions to a web service, allocated in localhost:8080.

* In order to access Voter info a POST to localhost:8080/user in JSON or XML with the email and password must be made. The information of the user will be returned in JSON format to the user

* In order to change a Voter password a POST to localhost:8080/changePass in JSON or XML with the email, password and new password must be made. A response OK will be returned if the changes are applied.

[2015-2016 Notes](https://github.com/Arquisoft/voters_i1b/wiki/2016-02-04-Meeting-notes)