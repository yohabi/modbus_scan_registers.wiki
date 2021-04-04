Welcome to the **modbus_scan_registers** wiki!

The program scans the **Modbus RTU** device to find available registers and receive data.

In this version the analysis is not performed, but it can be performed manually if the output of the program is sent to a TXT file.

Program requires:

- [python 3](https://www.python.org/) with [pyserial](https://pypi.org/project/pyserial/) (pip install pyserial)
- change at the beginning of scan-registers change the address of the investigated device (modbus_slave_address), function number (modbus_function), start address (modbus_memory_address) and scan range (modbus_memory_range), amount of requested data (modbus_memory_count), port number (port_number) and baud rate (port_speed).

The program contains a function for calculating CRC 16, which can be borrowed for other projects.

![Screenshot](https://github.com/yohabi/modbus_scan_registers/blob/main/screenshot.PNG)