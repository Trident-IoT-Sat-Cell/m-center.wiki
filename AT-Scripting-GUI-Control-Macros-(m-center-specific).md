_**Supported m-center version: 02.06.00 and onwards**_

# 1. Introduction
This document provides details about all the macros, that can be used to control GUI features from AT scripting. e.g. open/close serial port, start/stop tracing etc.

# 2. COM Port Macros
## bool MC_PORT_CONNECT(void)
 This function connects the AT com port.

### Return value: 

  true... successfully connected/already connected 

  false... if the requested feature is failed 

### Example:
`MC_PORT_CONNECT();`

## bool MC_PORT_DISCONNECT(void)
 This function disconnects the AT com port.

### Return value: 

  true... successfully disconnected/already disconnected

  false... if the requested feature is failed 

### Example:
`MC_PORT_DISCONNECT();`

## bool SET_PORT_NAME(string in)
 This function sets the AT port name.

### Return value: 

  true... if the requested feature successful 

  false... if the requested feature is failed 

### Input Parameters:
 1.  string type com port name "COM0"
### Example:
`SET_PORT_NAME("COM1");`

## bool SET_PORT_BAUD(int baud)
 This function sets the AT port baud rate.

### Return value: 

  true... if the requested feature successful 

  false... if the requested feature is failed 

### Input Parameters:
  
 1.  int type 9600, 115200, 230400, 460800, 921600, 3M

### Example:
`SET_PORT_BAUD(115200);`

## bool SET_PORT_STOP_BITS(int bits)
 This function sets the AT port stop bits.

### Return value: 

  true... if the requested feature successful 

  false... if the requested feature is failed 

### Input Parameters:
  
 1.  int type  1 or 2

### Example:
`SET_PORT_STOP_BITS(1);`

## bool SET_PORT_DATA_BITS(int bits)
 This function sets the AT port data bits E.g., 

### Return value: 

  true... if the requested feature successful 

  false... if the requested feature is failed 

### Input Parameters:
 1.  int type  8 or 7 or 6 or 5 

### Example:
`SET_PORT_DATA_BITS(8);`

## bool SET_PORT_FLOW_CONTROL(int flow_control)
 This function sets the AT port flow control.

### Return value: 

  true... if the requested feature successful 

  false... if the requested feature is failed 

### Input Parameters:
 1.  int type Input values(0:none, 1:hardware, 2:xon-xoff)
### Example:
`SET_PORT_FLOW_CONTROL(1);`

## bool SET_PORT_PARITY(int parity)
 This function sets the AT port parity.

### Return value: 

   true... if the requested feature successful 

   false... if the requested feature is failed 

### Input Parameters:
 1.  int type  0:none, 1:even, 2:odd

### Example:
`SET_PORT_PARITY(0);`

# 3. Tracing Macros
## bool MC_TRACE_START(string file_name, bool trace_at_cmd, int trace_protocol, int trace_mode=0)
 This function starts the trace for selected parameters type.
### Return value: 

   true... if the requested feature successful 

   false... if the requested feature is failed 

### Input Parameters:
1. file_name: string type name with the path of trace file.
2. trace_at_cmd: bool type variable turn trace AT commands ON/OFF (TRUE: ON, FALSE: OFF)
3. trace_protocol: (0: NONE, 1: LEON/SARA-G, 2: LISA-U/SARA-U, 3: TOBY-L2/MPCI-L2, 4: TOBY-R2/LARA-R2/TOBY-L4, 5: LARA-R3, 6: SARA-R5, 7: SARA-G4/SARA-N3)
4. trace_mode: (0:Trace port, 1 :Trace socket, default:0/Trace port)

### Example:

```
// start tracing using trace port
MC_TRACE_START("C:\\traces\\trace_file", true, 0);

// start tracing using trace socket
MC_TRACE_START("C:\\traces\\trace_file", true, 0, 1);

```

## bool MC_TRACE_STOP(void)
This function stops tracing.

### Return value: 

  true... if the requested feature successful 

  false... if the requested feature is failed  

### Example:
 `MC_TRACE_STOP();`

## bool SET_TPORT_NAME(string in)
 This function sets the trace port name.

### Return value: 

  true... if the requested feature successful 

  false... if the requested feature is failed 

### Input Parameters:
 1.  string type com port name E.g., "COM0"
### Example:
`SET_TPORT_NAME("COM1");`

## bool SET_TPORT_BAUD(int baud)
 This function sets the AT port baud rate.

### Return value: 

  true... if the requested feature successful 

  false... if the requested feature is failed 

### Input Parameters:
  
 1.  int type 9600, 115200, 230400, 460800, 921600, 3M

### Example:
`SET_TPORT_BAUD(115200);`
## bool SET_TPORT_STOP_BITS(int bits)
 This function sets the AT port stop bits.

### Return value: 

  true... if the requested feature successful 

  false... if the requested feature is failed 

### Input Parameters:
  
 1.  int type  1 or 2

### Example:
`SET_TPORT_STOP_BITS(1);`

## bool SET_TPORT_DATA_BITS(int bits)
 This function sets the AT port data bits E.g., 

### Return value: 

  true... if the requested feature successful 

  false... if the requested feature is failed 

### Input Parameters:
 1.  int type  8 or 7 or 6 or 5 

### Example:
`SET_TPORT_DATA_BITS(8);`

## bool SET_TPORT_FLOW_CONTROL(int flow_control)
 This function sets the AT port flow control.

### Return value: 

  true... if the requested feature successful 

  false... if the requested feature is failed 

### Input Parameters:
 1.  int type Input values(0:none, 1:hardware, 2:xon-xoff)
### Example:
`SET_TPORT_FLOW_CONTROL(1);`

## bool SET_TPORT_PARITY(int parity)
 This function sets the AT port parity.

### Return value: 

   true... if the requested feature successful 

   false... if the requested feature is failed 

### Input Parameters:
 1.  int type  0:none, 1:even, 2:odd

### Example:
`SET_TPORT_PARITY(0);`

## bool SET_TRACE_SOCKET_PARAM(string &ip, int port)
  This function sets the socket IP and port.

### Return value:

   true... if the requested feature successful 

   false... if the requested feature is failed 

### Input Parameters:
 1.  string type com port name E.g., "192.168.10.11"
 2.  int value of port E.g., 8080

### Example:
`SET_TRACE_SOCKET_PARAM("192.168.10.1",50000);`

# 4. File System Macros

## bool MC_FFS_STORE(string in)
   This function sends a file to the modem FFS. 

### Return value: 

  true... if file write is successful 

  false... if file write is failed 

### Input Parameters:
  
 1.  string type file path "C:\\test_dir\\testfile.txt" or "C:/test_dir/testfile.txt"

### Example:
  `MC_FFS_STORE("C:\\test_dir\\testfile.txt");`

## bool MC_FFS_RETRIEVE(string in, string in)
This function retrieves a file from the modem FFS.

### Return value: 

  true... if file retrieve is successful 

  false... if file retrieve is failed 

### Input Parameters:
1. string type file name "xyz.txt"
2. string type file path "C:\\test_dir\\testfile.txt" or "C:/test_dir/test_file.txt"

### Example: 
  `MC_FFS_RETRIEVE("test_file.txt","C:\\test_dir\\test_file.txt");`

## bool MC_FFS_DELETE(string in)
 This function deletes a file from the modem FFS.

### Return value: 

  true... if file delete is successful 

  false... if file delete is failed 

### Input Parameters:
1. string type filename "xyz.txt"

### Example:
`MC_FFS_DELETE("test_file.txt");`

## bool MC_FFS_DELETE_ALL(void); 
This function deletes all files from the modem FFS. 

### Return value: 

  true... if file delete is successful 

  false... if file delete is failed 

### Example:
 `MC_FFS_DELETE_ALL();`
# 5. AT Terminal Macros

## bool MC_TERMINAL_LOG(bool in)
 This function turns AT terminal's logging ON/OFF.

### Return value: 

  true... if the requested feature successful 

  false... if the requested feature is failed 

### Input Parameters:
1. bool type: (true:ON, false:OFF)

### Example:
`MC_TERMINAL_LOG(true);`
## void MC_TERMINAL_LOGCLEAR(void)
This function clears AT terminal's logging.

### Example:
`MC_TERMINAL_LOGCLEAR();`

# 6. AT Scripting Macros

## string GETSCRIPTPATH()
This function returns the location of AT scripts in the system in string format.

### Example:
`ECHO(GETSCRIPTPATH());`