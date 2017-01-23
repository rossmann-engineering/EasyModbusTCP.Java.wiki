<b>Package: de.re.easymodbus.server<br>
Class: ModbusServer</b>

<b>void Listen() throws IOException</b><br>
Method opens port and starts listening for incomming requests from client.

<b>void StopListening()</b><br>
Stops Server

<b>void setPort(int port)</b><br>
Sets Server Port

<b>void setFunctionCode1Disabled(boolean functionCode1Disabled)</b><br>
Disables Function Code 1 (Read Coils)

<b>void setFunctionCode2Disabled(boolean functionCode2Disabled)</b><br>
Disables Function Code 2 (Read Discrete Inputs)

<b>void setFunctionCode3Disabled(boolean functionCode3Disabled)</b><br>
Disables Function Code 3 (Read Holding Registers)

<b>void setFunctionCode4Disabled(boolean functionCode4Disabled)</b><br>
Disables Function Code 4 (Read Input Registers)

<b>void setFunctionCode5Disabled(boolean functionCode5Disabled)</b><br>
Disables Function Code 5 (Write Single Coil)

<b>void setFunctionCode6Disabled(boolean functionCode6Disabled)</b><br>
Disables Function Code 6 (Write Single Register)

<b>void setFunctionCode15Disabled(boolean functionCode15Disabled)</b><br>
Disables Function Code 15 (Write MultipleCoils)

<b>void setFunctionCode16Disabled(boolean functionCode16Disabled)</b><br>
Disables Function Code 16 (Write Multiple Registers)

<b>int getPort()</b><br>
Gets Server Port

<b>boolean getFunctionCode1Disabled()</b><br>
Returns Function Code 1 disabled (Read Coils)

<b>boolean getFunctionCode2Disabled()</b><br>
Returns Function Code 2 disabled (Read Discrete Inputs)

<b>boolean getFunctionCode3Disabled()</b><br>
Returns Function Code 3 disabled (Read Holding Registers)

<b>boolean getFunctionCode4Disabled()</b><br>
Returns Function Code 4 disabled (Read Input Registers)

<b>boolean getFunctionCode5Disabled()</b><br>
Returns Function Code 5 disabled (Write single cois)

<b>boolean getFunctionCode6Disabled()</b><br>
Returns Function Code 6 disabled (Write single Register)

<b>boolean getFunctionCode15Disabled()</b><br>
Returns Function Code 15 disabled (Write Multiple Coils)

<b>boolean getFunctionCode16Disabled()</b><br>
Returns Function Code 16 disabled (Write Multiple Registers)

<b>int getNumberOfConnectedClients()</b><br>
Returns Number of connected Clients to Server

<b>boolean getServerRunning()</b><br>
Returns if the Server is active

<b>ModbusProtocoll[] getLogData()</b><br>
Returns Log Data (Only for Advanced Operation)

<b>void setNotifyCoilsChanged(ICoilsChangedDelegator value)</b><br>
Gets notified if Coils has changed

<b>void setNotifyHoldingRegistersChanged(IHoldingRegistersChangedDelegator value)</b><br>
Gets notified if Holding Registers has changed

<b>void setNotifyNumberOfConnectedClientsChanged(INumberOfConnectedClientsChangedDelegator value)</b><br>
Gets notifies if Number of connected clients has been changed

<b>void setNotifyLogDataChanged(ILogDataChangedDelegator value)</b><br>
Gets notofied if Log data has been chenged