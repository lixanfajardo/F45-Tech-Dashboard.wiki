# **CODE DOCUMENTATION**
***

## Main Activity
***
_**Contains overridden methods namely:**_
> onCreate, onRestart, onStop, onDestroy, onBackPressed

_**Custom methods namely:**_
>**private Future makeGraphFuture()**

>**private Future updateTicketsFuture()**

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

_**Methods**_

**TicketVolumeModel.Java**

_**Methods**_

## Controllers Package
***
### Classes
**TimeController.Java**

_**Methods**_

**TicketVolumeController.Java**

Creates the CountDownTimer.

_**Methods**_

**setTimer(long timeInMillis, long interval)**

set the timer

Parameters:

Variable Name:                                                                                                 
Definition:

timeInMillis            the time that the CountdownTimerStart()

long interval           the time that deducted in the CountDownTimer

**TimerController(Context context)**

creates the CountDownTimer.

Parameters:

Variable Name:          Definition:

context                 inflates the timerview.xml

**initComponents()**

initialize timerFragment

**setMinutesText(String text)**

sets minutes

Parameters:

Variable Name:          Definition:

text                    the minutes to be set.

**showAlert()**

it shows alert layout and play the audio alarm for 5 seconds.

**hideAlert()**

it hides the alert layout and stops the audio alarm after 5 seconds.

**pauseCount()**

pauses the CountDownTimer.

**getTimeleft**

gets time remaining.

**getsLayout**

gets Layout.

**NotificationController.Java**

_**Methods**_

**NotificationAdapter.Java**

_**Methods**_

## Interface Package
***
### Classes
**TLSSocketFactory.Java**

_**Methods**_

**RetrofitClient.Java**

_**Methods**_

**AuthenticationInterceptor.Java**

_**Methods**_

## Animation Package
***
### Classes
**MarqueeAnimation.Java**

_**Methods**_


