https://www.zabbix.com/forum/zabbix-help/24233-simulating-mouse-click-for-web-synthetic-transaction
I have done this using webinject...its a perl module and/or script...(they provide a working script but it uses their own perl module, so you could write your own if you wanted). I only did this because some of our web apps include an auth ticket in the query string that is used only on the first HTTP GET and since Zabbix does not currently support grabbing values and using them on subsequent requests I was stuck building something.

I had a working setup using Selenium but it wasn't very reliable (not sure why, it think there were many factors involved, but I didn't really care about using actual mouse clicks to drive the app so I moved on - I might revisit it one day).


https://github.com/sni/Webinject

I used the nagios.pm notification plugin as a base and changed it to use zabbix_sender...

Zabbix.pm
PHP Code:
            for my $file (@{$webinject->{'result'}->{'files'}}) {
                for my $case (@{$file->{'cases'}}) {
                    my $warn   = $case->{'warning'}  || 0;
                    my $crit   = $case->{'critical'} || 0;
                    my $label  = $case->{'label'}    || 'CASE'.$case->{'id'};
                    $perfdata .= ' '.$label.'='.$case->{'latency'}.';'.$warn.';'.$crit.';0;0';
                    $lastid = $case->{'id'};
                    my $sendercli = "/home/zabbix/sbin/zabbix_sender -z btcboszab01.btci.com -s $webinject->{'config'}->{baseurl} -k web.syn.test[$label] -o $case->{'latency'} 2>&1";
                    my $sender = `/home/zabbix/sbin/zabbix_sender -z btcboszab01.btci.com -s $webinject->{'config'}->{baseurl} -k web.syn.test[$label] -o $case->{'latency'} 2>&1`;
                print $sendercli."\n".$sender."\n";
                }
            }  

The down fall of this is you have to build items manually on each website you want that corresponds to each of the test case labels in the webcheck script.

Here is a sample of a web check...

app-config.xml:
PHP Code:
<testcasefile>/home/zabbix/httptests/app/app.xml</testcasefile>
<globalhttplog>onfail</globalhttplog>
<reporttype>external:/home/zabbix/httptests/Zabbix.pm</reporttype>
<baseurl>app.domain.com</baseurl>
<break_on_errors>1</break_on_errors>
<output_dir>/home/zabbix/httptests/logs/app/</output_dir>  
Using firebug or an equivelent tool, you should be able to get all the proper POST/GET fields and URLs to build a test case.

app.xml:
PHP Code:
<testcases repeat="1">

<testvar varname="URL">http://app.domain.com</testvar>
<testvar varname="LOGIN">user</testvar>
<testvar varname="PASSWD">pass</testvar>
<testvar varname="NUMBER">xxxxxxxx</testvar>
<testvar varname="ACCOUNT">xxxxxx</testvar>
<testvar varname="SERVICE">xxxxx</testvar>
<testvar varname="PASSCODE">xxxxxx</testvar>


<case
    id="1"
    description1="App Login"
    label="App_Login"
    method="post"
    url="${URL}/cas/login?service=${URL}/app"
    postbody="username=${LOGIN}&password=${PASSWD}&service=${URL}/app"
    logrequest="no"
    logresponse="no"
    sleep="1"
    parseresponse='ticket=|"'
/>

<case
    id="2"
    label="App_Home_Page"
    description1="App Home Page"
    method="get"
    url="${URL}/app/?ticket={PARSEDRESULT}"
    logrequest="no"
    logresponse="no"
    verifypositive="Search"
/>

<case
    id="3"
    label="App_Contact_Search"
    description1="App Contact Search"
    method="post"
    url="${URL}/app/ws/person/query"
    postbody='{"type":"STANDARD", "resultList":[],  "totalResults":0}'
    addheader="Content-Type: application/json"
    logrequest="no"
    logresponse="no"
    sleep="1"
    verifypositive="${NUMBER}"
/>

<case
    id="4"
    label="App_Contact_Details"
    description1="App Contact Details"
    method="post"
    url="${URL}/app/contact/load.initialize?action=VIEW&cid=14831"
    logrequest="no"
    logresponse="no"
    sleep="1"
    verifypositive="${ACCOUNT}"
/>

<case
    id="5"
    label="App_Contact_Services"
    description1="App Contact Services"
    method="get"
    url="${URL}/app/meeting/listContactServices.initialize"
    logrequest="no"
    logresponse="no"
    sleep="1"
    verifypositive="${SERVICE}"
/>

<case
    id="6"
    label="App_Details"
    description1="App Details"
    method="post"
    url="${URL}/app/meeting/listContactServices.process"
    postbody="_CHECKBOXES=&meetingType=xxxxx"
    logrequest="no"
    logresponse="no"
    sleep="1"
    verifypositive="${PASSCODE}"
/>
<case
    id="7"
    label="App_Logout"
    description1="App Logout"
    method="get"
    url="${URL}/cas/logout?service=${URL}/app"
    logrequest="no"
    logresponse="no"
    sleep="1"
    verifypositive="Login"
/>
</testcases>  
You would then run via cron...

# Webinject HTTP Tests
*/5 * * * * zabbix perl /usr/bin/webinject.pl -c /home/zabbix/httptests/app/app-config.xml >/dev/null 2>&1