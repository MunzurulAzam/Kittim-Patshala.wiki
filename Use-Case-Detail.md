## Title: log In
## Actor: User
## Scenario:
* Users can view the login page.


## Exception:
* Handling unregistered users & redirecting them to the registration page.
## Precondition:
* Users have a device with internet connectivity.

* Users are registered.



## Post-condition:
Successful: Users log in to the web app.

Unsuccessful: Due to network error or internet connectivity, users are unable to log in.

Exception: Redirect the unregistered users to the register page.



## Title: Registration
## Actor: User
## Scenario:
* Fill up the information form.
* Can create new account.

## Exception:
* If there is any problem with the database, the page will be stuck.

## Precondition:
* Users have to have devices that support internet service.

* Users have an internet connection.

## Post-condition:
Successful: 
Registration successful.

Unsuccessful: 
Due to network error or internet connectivity,  unable to register.

Exception: 
Stay on the same page if possible.

## Title:Select class
## Actor:User
## Scenario:
* User use this option to select desire class.


## Precondition:
* User opens the application.

* Users have to log in first

## Post-condition:
Successful: user select desired class.

Unsuccessful: The user can’t find the desired class. 

Exception: Stay on the same page if possible.
## Title:Select subject
## Actor:user
## Scenario:
* User select his/her desired subject
## Precondition:
* User opens the application.
* Users have to log in first

## Post-condition:
Successful: user select desired subject.

Unsuccessful: The user can’t find the desired subject. 

Exception: Stay on the same page if possible.
## Title:Comment
## Actor:User,Admin.
## Scenario:
* User can add comment.
* Admin can add comment.


## Exception:
* User input error.
## Precondition:
* Have to be a registered user or admin.
* Must have to study the content.


## Post-condition:
Successful: Post a comment.

Unsuccessful: Unsuccessful due to some error.

Exception: Stay on the same page if possible.
## Title: Reply
## Actor: User,Admin.
## Scenario:
* User can reply to a comment.
* Admin can reply to a comment.

## Exception: 
* User input error.

## Precondition:
* Have to be a registered user or admin.
## Post-Condition

Successful: Successfully reply to a comment.

Unsuccessful: Unsuccessful due to some error.

Exception: Stay on the same page if possible.

## Title:Download.
## Actor: user.
## Scenario:
* User Can download the video study content. (if available)
* User Can download the notes. (if available)
* User Can download the ppt file. ( if available)
## Exception:
* Download error due to internet connection.
## Precondition:
* Must be a registered user.
## Post-condition:
Successful: Starts download.

Unsuccessful: Internet connection error.

Exception: Stay on the same page.


## Title:Create Lesson
## Actor: Admin.
## Scenario:
* Admin can add a lesson.
## Exception:
* Lesson was previously created.
## Precondition:
* Must be admin.
## Post-condition:
Successful: lesson created.

Unsuccessful: Unable to create lesson.

Exception: Stay on the same page.


## Title: Lesson List view.
## Actor: Admin, User.
## Scenario:
* Admin can view list.
* User can view list.

## Exception:
* Internet error.
## Precondition:
* Must be admin.
* Must be registered user.

## Post-condition:
Successful: Able to see lesson list.

Unsuccessful: Unable to find the lesson list.

Exception: Stay on the same page.



## Title: Delete lesson.
## Actor: Admin.
## Scenario:
* Admin can delete lesson.

## Exception:
* Internet error.
* lesson was not found or deleted or not created.
## Precondition:
* Must be admin.

## Post-condition:
Successful: lesson was successfully deleted.

Unsuccessful: Unable to find the lesson.

Exception: Stay on the same page.




## Title: Update lesson.
## Actor: Admin.
## Scenario:
* Admin can update lesson.
* Admin can add additional lesson file.

## Exception:
* Internet error.
* lesson was not found or deleted or not created.
## Precondition:
* Must be admin.

## Post-condition:
Successful: lesson was successfully updated.

Unsuccessful: Unable to find the lesson.

Exception: Stay on the same page.















