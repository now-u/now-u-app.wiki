# How do I get started developing for now-u?

First things first - get flutter installed: https://flutter.dev/docs/get-started/install

Switch to the flutter master channel by running
`flutter channel master`

Once that's done clone this repo and make sure you are on the `dev` branch. Assuming all the above steps have been followed run the app (either on an emulator or your own device) and make sure everything works as expected. 

# Documentation
---
We dont have online documentation ( on platforms like readthedocs ) YET , but we have offline documentation.
Download dartdoc to generate html documentation from comments  
```dart
flutter pub global activate dartdoc
```
you can run `dartdoc` from  the project directory to generate the html files , after which you can manually open each file , but if you want a search function , you will have to install `dhttpd` like so 

```dart
flutter pub global activate dhttpd
```
Then use `dhttpd --path doc/api` ,  then go to `http://localhost:8080/` in your browser of choice 
and it will show you the same html files , but now you can search 
![Here is a gif ](https://slack-files.com/T011NB7E8R1-F01DHNGMN9E-5cbb708a33)  
Here is what I did in words :
- first use `dartdoc` to generate files 
- then use `dhttpd --path doc/api`  to generate the server 
- then I should have typed `http://localhost:8080/` in the browser but I skipped this in the gif 


For effective ways to document check [their official page](https://dart.dev/guides/language/effective-dart/documentation)  

# Development Philosophy 

Unoriginally we work off the concept of issues. An issue is something we want to change, it can be a critical bug or a nice addition. You can find all the issues [here](https://github.com/now-u/now-u-app/issues). Issues are then given priorities (in the forms of labels) and assigned to milestones. Milestones are a collection of issues, often with a due date and this often makes up a release cycle. 

When you are ready to work on your first issue make sure to follow these steps:

* On the issue make sure it is added to the `app` project and set it as in progress
* Assign your self to the issue
* Branch off the `dev` branch and name the new branch either bugfix/ or feature/ (depending on if its a bug or an enhancement) 
* Fix the thing (it helps if you split work into smaller commits)
* If you have any issues comment on the issue (or message someone directly if you're on slack/email [me](mailto:jamesnelgar@gmail.com))
* Make a pull request from your branch (which contains the fix) into `dev`. Add the issue that you fixed to the linked issues section of the pull request and any other useful info. 