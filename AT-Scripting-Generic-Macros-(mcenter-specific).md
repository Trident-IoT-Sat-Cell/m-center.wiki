> backslash (\\) is used to write (") inside a string. e.g. str\"str

# 1. Send Macros
## Send AT command
`string SENDAT(string cmd, int timeout, string resp, bool exactline = false); `

This function is useful when variable parameters are used in AT command, a specific type of response can be required, for instance, to send some data to the modem which does not start from "AT" keyword. Empty Quotes ('') could be used as a wild-card response to get any string till \r\n that is received in response to AT command. The timeout >= 20(ms) and can only be a multiple of 10. Parameter 'exactline' can be used for returning only the string containing response specified (false by default).

If ";" is used at the end of AT command, then it is recommended to use a double semicolon ";;" or use SENDAT() macro.

Example:
```
ATD+123456789123;;

or 

string resp = SENDAT("ATD+123456789123;", 1000, "OK");
```


## Send data into HEX format
`bool SENDHEX(string in);`

This function is used to send HEX data to the modem. Returns the response in bool.

## Send raw text
`bool SENDTEXT(string in);`

This function is used to send raw TEXT to the modem. Returns the response in bool.

Example

`bool resp = SENDTEXT("Hello World");`

# 2. Flow control SET/GET Macros
## Set RTS 
`void SETCOMRTS(bool &in); `

Sets the RTS (request-to-send) flow control (value in: true -> low, false -> high).

## Set DTR 
`void SETCOMDTR(bool &in); `

Sets the DTR (data-terminal-ready) flow control (value in: true -> low, false -> high).

## Get CTS 
`bool GETCOMCTS(void);`

Used to get the CTS (clear-to-send) status of modem (return value: true -> low, false -> high).

## Get DSR 
`bool GETCOMDSR(void);`

Used to get the DSR (data-set-ready) status of modem (return value: true -> low, false -> high).

## Get RI 
`bool GETCOMRI(void);`

Used to get the RI (ring indicator) status of modem (return value: true -> low, false -> high).

## Get DCD 
`bool GETCOMDCD(void);`

Used to get the RLSD (receive-line-signal-detect) status of modem (return value: true -> low, false -> high).

# 3. Utility Macros

## SWAPENDIAN
`string SWAPENDIAN(string in);`

This function is used to swap little-endian to big-endian and big-endian to little-endian, respectively. The command returns the response in string. <br>In case of the given string is not correctly formatted or the length of the given string is not an even number, the following warning message will be displayed. *"SwapEndian: WARNING: Ignoring last incomplete byte"*

E.g.,
```
string inputstr ="12345678";
string outputstr = SWAPENDIAN(inputstr);
uint64 outputInt64 = parseUInt(outputstr, 16);
```
 ## STOP
`void STOP(string msg);`

This function stops the script after printing "msg" string on the AT Terminal.

## FIND
`int FIND(string &str, string &search); `

This function is used to search in the string "str" for the first occurrence of the sequence specified by its argument "search". Returns an integer index of the first occurrence of the search pattern, -1 if the search pattern does not exist.

## WAIT
`string WAIT(string str1, int timeout, bool exactline = false);`

`string WAIT(string str1, string str2, int timeout, bool exactline = false);`

This command waits until a specified string "str1" is received from the modem or a timeout (milliseconds) has occurred. Returns the response containing "str1" or an empty string in case of timeout. The parameter 'exactline' can return only the str1 containing the response specified (false by default).
E.g.,
```
string resp = WAIT("OK", 10000);
string resp = WAIT("OK", 1000, true);
``` 
This command can also be used with two string parameters "str1" and "str2". Returns the response if any of the strings are received.
This command is useful for waiting until a given URC is received or an ERROR message is received. Also, in this case, the timeout >= 20(ms) can only be a multiple of 10.
E.g.,
```
string resp = WAIT("OK", "ERROR", 1000);
string resp = WAIT("OK", "ERROR", 1000, true);
``` 

## PAUSE
`void PAUSE(int timeout); `

This command is used to insert a delay between AT script commands, the keyword "PAUSE" has to be used along with the desired delay in milliseconds i.e., PAUSE + space + numerical value expressed in milliseconds.

E.g.,
```
PAUSE 1000;
PAUSE(1000);
```

## ECHO
`void ECHO(string echoString); `

This command is used to print commands on AT Terminal, the keyword "ECHO" can be used with the desired print string i.e., ECHO +space +string value in double quotation marks. The maximum supported length for the string is fixed to 512 bytes.

E.g.,
```
ECHO "To be printed";
ECHO("To be printed");
```
## STRING2HEX
`string STRING2HEX(string str);`

This command is used to convert string data to its hexadecimal format and return value in string. 

E.g.,
```
ECHO(STRING2HEX("AT"));
```
Output:
```
4154
```
## HEX2STRING
`string HEX2STRING(string str);`

This command is used to convert hexadecimal string data to its string format. 

E.g.,
```
ECHO(HEX2STRING("4154"));
```
Output:
```
AT
```

## SET_RXTX_TERMINATION
`bool SET_RXTX_TERMINATION(string str);`

This command sets the TX/RX termination characters. 
Supported values are 
```
"CR"     : TX=CR | RX=CR 
"LF"     : TX=LF | RX=LF 
"CRLF"   : TX=CRLF | RX=CRLF 
"DEFAULT": TX=CR | RX=CRLF
```
e.g.
```
SET_RXTX_TERMINATION("CR");
SET_RXTX_TERMINATION("LF");
SET_RXTX_TERMINATION("CRLF");
SET_RXTX_TERMINATION("DEFAULT");
```

## EXEC
`bool EXEC(string command, string par = "", string oper = "open", string dir = "", int show = 0)`

This command is used to execute an external application. It has the following parameters.
```
[in] string command
[in, optional] string parameters, default value empty
[in, optional] string operation, default value "open"
[in, optional] string directory, default value empty
[in, optional] int show, default value "0" (SW_HIDE)
```
Available values for parameter=oper
```
"edit"
"explore"
"find"
"open"
"print"
"runas"
```
Available values for parameter=show
```
0  = SW_HIDE, 
1  = SW_NORMAL, 
2  = SW_SHOWMINIMIZED, 
3  = SW_SHOWMAXIMIZED, 
4  = SW_SHOWNOACTIVATE, 
5  = SW_SHOW, 
6  = SW_MINIMIZE, 
7  = SW_SHOWMINNOACTIVE, 
8  = SW_SHOWNA, 
9  = SW_RESTORE, 
10 = SW_SHOWDEFAULT, 
11 = SW_FORCEMINIMIZE
```
e.g.
```
EXEC("m-center.exe","","open","",0);
```