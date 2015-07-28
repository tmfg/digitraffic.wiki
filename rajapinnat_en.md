# Interfaces

Digitraffic has two service levels: 

*  Public (Open) 

*  Business and community (Pro). 

The following table shows dirrerent user levels. 

 | Interface                         | Open | Pro | 
 | ---------                         | ---- | --- | 
 | Current fluency data              | yes  | yes | 
 | Current journey times             | no   | yes | 
 | History data for previous day     | no   | yes | 
 | Average medians for previous day  | no   | yes | 
 | Current data from LAM stations    | yes  | yes | 
 | Current free flow speeds          | yes  | yes | 
 | Current road weather station data | yes  | yes | 
 | Status of road stations           | yes  | yes | 
 | Camera presets                    | yes  | yes | 
 | Road weather forecasts            | yes  | yes | 
 | Traffic Disorders                 | yes  | yes | 
 | FTA FTP-server                    | no   | yes | 

## Open Digitraffic

Open and free for all. Request header must contain HTTP headers. Open interfaces are available for these conditions so far. The Service provider reserves the right to change permissions. 

Open Digitrafficin users questions should be asked on the wiki site. To this end, each page can be found in 'Comments' feature. 

#### HTTP header

Using Open Digitraffic doesn’t require a user account, but usage information is logged based on HTTP headers in the SOAP request. Following HTTP headers must be supplied in the SOAP request:

*  DT-User-Agent: Name and version of the application consuming the service. E.g. TrafficApp 1.0

*  DT-Contact-Info: Email address of the application’s developer. E.g. trafficapp@trafficapp.fi

## Pro Digitraffic

You can start using Digitraffic web service interfaces after making an agreement with Finnish Transport Agency (FTA). The contract form is available from the link below.

`<WRAP center round download 60%>`
{{:digitraffic-contract.pdf|Digitraffic -contract (pdf)}}
`</WRAP>`


You are requested to give the information marked by blue color in the contract form. The information is to be sent by email to the Digitraffic service center. After the service center has received the information, the agreement will be finalised and signed by the Finnish Transport Agency and the utiliser.

{{ :email.png?nolink&200 |}}

