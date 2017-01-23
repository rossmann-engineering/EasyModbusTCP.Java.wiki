<b>ModbusClient()</b><br>
Constructor - Executed when Object is created

<b>ModbusClient(string ipAddress, int port)</b><br>
Constructor - Executed when object is created<br>
Parameter ipAddress: IP-Address of Modbus-TCP Server<br>
Parameter port: Port of Modbus-TCP Server listening

<b>void Connect()</b><br>
Connects to the Modbus-TCP Server or Modbus-RTU Slave

<b>void Connect(string ipAddress, int port)</b><br>
Connects to the Modbus-TCP Server with a different IP-Address or Port as specified in constructor<br>
Parameter ipAddress: IP-Address of Modbus-TCP Server<br>
Parameter port: Port of Modbus-TCP Server listening

<b>boolean[] ReadDiscreteInputs(int startingAddress, int quantity)</b><br>
Read discrete Inputs from Server (Function Code 2)

<b>boolean[] ReadCoils(int startingAddress, int quantity)</b><br>
Read coils from Server (Function Code 1)

<b>int[] ReadHoldingRegisters(int startingAddress, int quantity)</b><br>
Read holding registers from Server (Function Code 3)

<b>int[] ReadInputRegisters(int startingAddress, int quantity)</b><br>
Read Input registers from Server (Function Code 4)

<b>void WriteSingleCoil(int startingAddress, boolean value)</b><br>
Write single Coil to Server (Function Code 5)

<b>void WriteSingleRegister(int startingAddress, int value)</b><br>
Write single Register to Server (Function Code 6)

<b>void WriteMultipleCoils(int startingAddress, boolean[] values)</b><br>
Write multiple coils to Server (Function Code 15)

<b>void WriteMultipleRegisters(int startingAddress, int[] values)</b><br>
Write multiple registers to server (Function Code 16)

<b>int[] ReadWriteMultipleRegisters(int startingAddressRead, int quantityRead, int startingAddressWrite, int quantityWrite)</b><br>
Reads and Writes Multiple Registers (Function Code 23)

<b>void Disconnect()</b><br>
close connection to Server

<b>static float ConvertRegistersToFloat(int[] registers)</b><br>
Converts two registers into float value - can be used to read float values from server<br>
First sent Register must be the "Low Register" - Second "High Register"<br>
Parameter int[] registers: Two Registers will be connected for the float value<br>
Example to read float values from server:<br>
EasyModbus.ModbusClient.ConvertRegistersToFloat(modbusClient.ReadHoldingRegisters(19,2));

<b>static float ConvertRegistersToFloat(int[] registers, RegisterOrder registerOrder)</b><br>
Converts two registers into float value - can be used to read float values from server<br>
Parameter int[] registers: Two Registers will be connected for the float value<br>
Parameter RegisterOrder registerOrder: The order of High Register and Low Register can determined<br>
Example to read float values from server:<br>
EasyModbus.ModbusClient.ConvertRegistersToFloat(modbusClient.ReadHoldingRegisters(19,2), RegisterOrder.LowHigh);

<b>static Int ConvertRegistersToDouble(int[] registers)</b><br>
Converts two registers into 32Bit value - can be used to read Dauble values from server<br>
First sent Register must be the "Low Register" - Second "High Register"<br>
Parameter int[] registers: Two Registers will be connected for the double value<br>
Example to read double values from server:<br>
EasyModbus.ModbusClient.ConvertRegistersToDouble(modbusClient.ReadHoldingRegisters(19,2));

<b>static float ConvertRegistersToDouble(int[] registers, RegisterOrder registerOrder)</b><br>
Converts two registers into 32Bit value - can be used to read double values from server<br>
Parameter int[] registers: Two Registers will be connected for the double value<br>
Parameter RegisterOrder registerOrder: The order of High Register and Low Register can determined<br>
Example to read double values from server:<br>
EasyModbus.ModbusClient.ConvertRegistersToDouble(modbusClient.ReadHoldingRegisters(19,2), RegisterOrder.LowHigh);

<b>static int[] ConvertFloatToTwoRegisters(float floatValue)</b><br>
Converts float value into two registers - can be used to write float values to server<br>
Example to write float value into server:<br>
modbusClient.WriteMultipleRegisters(24, EasyModbus.ModbusClient.ConvertFloatToTwoRegisters((float)1.22));

<b>static int[] ConvertFloatToTwoRegisters(float floatValue, RegisterOrder registerOrder)</b><br>
Converts float value into two registers - can be used to write float values to server<br>
Parameter RegisterOrder registerOrder: The order of High Register and Low Register can determined<br>
Example to write float value into server:<br>
modbusClient.WriteMultipleRegisters(24, EasyModbus.ModbusClient.ConvertFloatToTwoRegisters((float)1.22), RegisterOrder.LowHigh);

<b>static int[] ConvertDoubleToTwoRegisters(Int32 doubleValue)</b><br>
Converts 32Bit value into two registers - can be used to write double values to server<br>
Example to write double value into server:<br>
modbusClient.WriteMultipleRegisters(24, EasyModbus.ModbusClient.ConvertDoubleToTwoRegisters((Int32)122546));

<b>static int[] ConvertDoubleToTwoRegisters(Int32 doubleValue, RegisterOrder registerOrder)</b><br>
Converts 32Bit value into two registers - can be used to write double values to server<br>
Parameter RegisterOrder registerOrder: The order of High Register and Low Register can determined<br>
Example to write double value into server:<br>
modbusClient.WriteMultipleRegisters(24, EasyModbus.ModbusClient.ConvertDoubleToTwoRegisters((Int32)122546), RegisterOrder.LowHigh);

<b>boolean isConnected()</b><br>
returns the state of the TCP-connection. TRUE if connected, FALSE if disconnected

<b>String getipAddress()</b><br>
returns the IP-Address of the Server to connect with

<b>void setipAddress(String ipAddress)</b><br>
sets the IP-Address of the Server to connect with

<b>int getPort()</b><br>
returns the Port of the Server listening

<b>void setPort(int port)</b><br>
sets the Port of the Server listening

<b>boolean getUDPFlag()</b><br>
returns the UDP Flag, which enables Modbus UDP and disables Modbus TCP

<b>void setUDPFlag(boolean udpFlag)</b><br>
sets the UDP Flag, which enables Modbus UDP and disables Modbus TCP

<b>int getConnectionTimeout()</b><br>
returns the connection Timeout time

<b>void setConnectionTimeout(int connectionTimeout)</b><br>
sets the connection Timeout time

<b>void addReveiveDataChangedListener(ReceiveDataChangedListener toAdd)</b><br>
Adds a class, which implements the Interface ReceiveDataChangedListener, to notice any change of the Receive data

<b>void addSendDataChangedListener(SendDataChangedListener toAdd)</b><br>
Adds a class, which implements the Interface SendDataChangedListener, to notice any change of the Send data