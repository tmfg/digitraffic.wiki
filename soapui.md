# Try interface

Try web services with soapUI -program

Download here: [SoapUI](http://soapui.org)

1. New project

*  File > New soapUI Project

*  enter project name

*  add WSDL -url
    * for example. http://open.digitraffic.fi/services/roadWeather?wsdl

*  Create Requests: checked

*  OK

{{:soapui_1.png?nolink|}}

2. Add HTTP Headers 

*  Open request 1 (1)

*  open Headers (2)

*  add HTTP Header (3)
    * add DT-User-Agent

*  OK (4)

*  add HTTP Header (3)
    * add DT-Contact-Info

*  OK (4)

{{:soapui_2.png?nolink|}}

3. Submit request

*  Headers are correct (1)

*  Submit request (2)

*  response (3)

{{:soapui_3.png?nolink|}}


----

{{fbc>}}
