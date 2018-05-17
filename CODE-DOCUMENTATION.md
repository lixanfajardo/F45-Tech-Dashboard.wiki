# **CODE DOCUMENTATION**
***

## Main Activity

_**Contains overridden methods namely:**_
> onCreate, onRestart, onStop, onBackPressed

* `onCreate will basically initialize and create all objects needed. It will also call the custom methods. `
* `onRestart method will allow the timer to resume.`
* `onStop method contains the line of code to pause the timer.`
* `onBackPressed method will only allow the user exiting the app through the back button when pressed twice`

_**Custom methods namely:**_
>**private Future makeGraphFuture()**
* `Returns an ExecutorService(Executors.newSingleThreadExecutor()) that submits a runnable that calls makeGraph() function `
>**private Future updateTicketsFuture()**
* `Returns an ExecutorService(Executors.newSingleThreadExecutor()) that submits a runnable that calls updateTickets() function and in this runnable it also compares the previous number of tickets and the current number of tickets and swaps them`
>**protected void makeGraph()**

>**protected void startFreshdeskRequest()**

>**protected void checkComplete()**

>**protected void updateTickets()**

>**protected void startKlipfolio()**
### Methods

## Model Package
***
### Classes
**TVReportsValueModel.Java**
 
` .`
***
_**Methods**_
***

**TicketVolumeModel.Java**

` .`
***
_**Methods**_
***

## Controllers Package
***

### Classes
**TimeController.Java**

`Creates the CountDownTimer.`

***
_**Methods**_

>setTimer(long timeInMillis, long interval)

* `set the timer`

Parameters:

`Variable Name: timeInMillis`                                                                                                  

`Definition:    the time that the CountdownTimerStart()`

`Variable Name: long interval `

`Definition:    the time that deducted in the CountDownTimer`         
          
>TimerController(Context context)

* `creates the CountDownTimer.`

Parameters:

`Variable Name:   context`          

`Definition:      inflates the timerview.xml`

>initComponents()

* `initialize timerFragment.`

>setMinutesText(String text)

* `sets minutes.`

Parameters:

`Variable Name: text`          

`Definition: the minutes to be set.`
                   
>showAlert()

* `it shows alert layout and play the audio alarm for 5 seconds.`

>hideAlert()

* `it hides the alert layout and stops the audio alarm after 5 seconds.`

>pauseCount()

* `pauses the CountDownTimer.`

>getTimeleft()

* `gets time remaining.`

>getsLayout()

* `gets Layout.`
***

**TicketVolumeController.Java**

` .`
***
_**Methods**_
***

**NotificationController.Java**

 ` .`
***
_**Methods**_

>NotificationController(String id,String subject, String source, String priority)

* ` .`

Parameters:

`Variable Name: id`

`Defintion: .`

`Variable Name: source`

`Defintion: .`

`Variable Name: priority`

`Defintion: .`

>getPositon()

* ` .`

>setPosition(int position)

* ` .`

Parameters:

`Variable Name:position`

`Definition:    .`

* ` .`

>getID()

* `gets the ID.`

>getSubject()

* `gets the subject.`

>getSource()

* `gets the source.`

>getPriority()

* `gets the priority.`

>getRead()

* `gets read.`

>setRead()

* `sets read.`
***

**NotificationAdapter.Java**

` .`
***
_**Methods**_

>NotificationAdapter(Context context, List<NotificationController> notificationList)
***

## Interface Package
***
### Classes
**TLSSocketFactory.Java**

` .`
***
_**Methods**_
***

**RetrofitClient.Java**

` .`
***
_**Methods**_
***

**AuthenticationInterceptor.Java**

` .`
***
_**Methods**_
***



