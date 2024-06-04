# AT+ commands for GEN3PLUS inverters

The WiFi module of the GEN3PLUS inverters can be accessed with `AT+` commands. It is possible to query and to set values. Each command starts with `AT+` followed by a command string and an optional operator. The operator can be `=?` or `=` followed by parameters.

With

```at
AT+<cmd>=?
```

you can retrieve a info/help text for the command. With

```at
AT+<cmd>=<value>
````

you can set a value. And with

```at
AT+<cmd>
````

you can retrieve a value.

```text
❗There are some AT+ commands that return critical information, such as passwords or access keys
  for your WiFi. You can block these commands with the proxy. To do this, please check your 
  config.toml file.

❗At least these commands pose a security risk:
AT+WSKEY, AT+WAKEY, AT+WEBU

There might be more!
```

## WiFi command

|Command| Description | Examples | Params |
|---|---|---|---|
|AT+WMODE| Set/Get the WIFI operation mode (AP or STA) | AT+WMODE<br>AT+WMODE=?<br>AT+WMODE=\<AP\|STA\|APSTA\> ||
|AT+WAP| Set/Get WiFi parameters for AP mode | AT+WAP<br>AT+WAP=?<br>AT+WAP=\<wifi_mode\>,\<ssid\>,\<channel\>| wifi_mode: \<11BG\|11B\|11G\|11BGN\|11N\><br>channel: \<AUTO\|CH1..CH11\> |
|AT+WAKEY| Set/Get WiFi security for AP mode| AT+WAKEY<br>AT+WAKEY=?<br>AT+WAKEY=\<auth\>,\<encr\>,\<key\>|auth: \<OPEN\|SHARED\|WPAPSK\><br>encr: \<NONE\|WEB\|TKIP\|AES\|TKIPAES\>|
|AT+WSSSID| Set/Get Wifi SSID for STA mode | AT+WSSSID<br>AT+WSSSID=?<br>AT+WSSSID=\<ssid\> ||
|AT+WSKEY| Set/Get WiFi security for STA mode| AT+WSKEY<br>AT+WSKEY=?<br>AT+WSKEY=\<auth\>,\<encr\>,\<key\>|auth: \<OPEN\|SHARED\|WPAPSK\><br>encr: \<NONE\|WEB\|TKIP\|AES\>|
|AT+WSLK| Get link status of the module for STA mode| AT+WSLK<br>AT+WSLk=?|returns: +ok=\<ssid\>(\<MAC\>) |
|AT+WSLQ| Get link quality of the module for STA mode | AT+WSLQ<br>AT+WSLQ=? ||

## Web Access

|Command| Description | Examples | Params |
|---|---|---|---|
|AT+WEBU| Set/Get the login parameters of WEB page | AT+WEBU<br>AT+WEBU=?<br>AT+WEBU=\<user\>,\<pwd\> ||

## Connections

|Command| Description | Examples | Params |
|---|---|---|---|
|AT+TCPTO|Set/Get TCP time out| AT+TCPTO<br>AT+TCPTO=?<br>AT+TCPTO=\<timeout\>|timeout in sek: 0..600 |
|AT+WANN| Set/Get the WAN IP setting for STA mode| AT+WANN<br>AT+WANN=?<br>AT+WANN=\<mode\>,\<addr\>,\<mask\>,\<gw\>|mode: \<static\>\|\<DHCP\><br>addr: IP address<br>mask: subnet mask<br>gw: IP address of gateway |
|AT+LANN| Set/Get the LAN IP setting for AP mode | AT+LANN<br>AT+LANN=?<br>AT+LANN=\<addr\>,\<mask\>|addr: IP address<br>mask: subnet mask|

## Common

|Command| Description | Examples | Params |
|---|---|---|---|
|AT+VER   |  Get module sw version | AT+VER | returns: +ok=\<version\> (\<datetime\>)|
|AT+UPURL |  Start upgrade command | AT+UPURL=\<url\>| |
|AT+SUPDATE | Start system upgrade command | | |
|AT+NDBGL | Set/Get debug level |AT+NDBGL<br>AT+NDBGL=?| returns: +ok=\<int\>,\<int\>|
|AT+MID   | Get the module id (serial number)|AT+MID<br>AT+MID=?|returns: +ok=\<serial_number\>|
|AT+H| Show help |AT+H||
|AT+Z| Re-start module |AT+Z||
