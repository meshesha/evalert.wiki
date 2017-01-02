#events file format
##json format
###
    {
    "jcal": [
        {
            "name":"event name",
            "startdate":"event start date",
            "starttime":"event start time",
            "bgcolor":"event background color",
            "color":"event text color",
            "eventalert":"alert parametrs",
            "url":"event url link"
        }
    ]}
###more than one event
###
    {
    "jcal": [
        {
            "id":"1",
            "name":"event-1",
            .
            .
            .
        },
        {
            "id":"2",
            "name":"event-2",
            .
            .
            .
        },
            .
            .
            .
    ]}
##json parametrs Description:
_event name_ - the name of the event [_text_].<br>
_event start date_ - the start date of the event.**must be in format**: **YYYY**-**mm**-**dd** where **YYYY**-year,   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**mm**-month, **dd**-day [_2016-11-30_].<br>
_event start time_ - (optional) the start time of the event. in 24 hour format, **hh**:**mm **where hh-hour, mm-minute [23:30].<br> 
_event background color_ - (optional) background color of event ['red' or '#ff0000'].<br>
_event text color_ - (optional) text color of event ['blue' or '#0000ff'].<br>
_alert parametrs_ - format: <b>'TYPE=alert;BFOR=bb;VAL=value'</b>,<br>Where:
<ul>
<li>alert: ALERT (Uppercase)</li>
<li>bb: WEEK , DAY , HOUR , MIN (Uppercase)</li>
<li>value: intiger number.</li>
</ul>
Example:<br>
<i>'TYPE=ALERT;BFOR=WEEK;VAL=2'</i> - Alert 2 weeks befor the event occur.<br> 
<i>'TYPE=ALERT;BFOR=DAY;VAL=3'</i> - Alert 3 days befor the event occur.<br> 
<i>'TYPE=ALERT;BFOR=HOUR;VAL=4'</i> - Alert 4 hours befor the event occur.<br> 
<i>'TYPE=ALERT;BFOR=MIN;VAL=45'</i> - Alert 45 minutes befor the event occur.<br> 

_event url link_ - (optional) in list view mode, when click on the event ,the link will be run ['http://my/link'].<br>

##using ajax and php
This plugin use ajax technology and POST type connection.<br>
###
    $('#event_alarm_content').evalert({
        .
        .
        eventSource: 'php',
        eventUrl:'path/to/your.php',
        .
        .
        .
    });
###your.php
###
     if(isset($_POST["data"])){
         $data = $_POST["data"];
         .
         //yore code
         .
         echo $your_data; //most be in json format.
     }
The returned (echo) data from php file must be as above json formt.