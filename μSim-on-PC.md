The PC version of μSim can launch by executing `usim` with _bin_ file. The command-line arguments for `usim` executable are listed below:

**Parameters:**

_usim_ <_file name to the bin file_>

**Example:**

`usim ./demosource.bin`

The _bin_ file provided for the usim can create using [`hexconv`](https://github.com/dilshan/usim/wiki/hexconv-utility) utility.

In uSim each instruction is executed after the user hits the "_Enter_" key. Except "_Enter_" key, the following keys can use to control the simulator:

**P** or **R** keys: Dump CPU and memory status.

<pre>
---------------------------------CPU Registers----------------------------------
PC: 0x3F7	 W: 0x1C	 STACK: 0x00 
--------------------------------------------------------------------------------

--------------------------------------SFR---------------------------------------
INDF: 0x00	 TMR0: 0x00	 PCL: 0xF7	 FSR: 0x00
PORTA: 0x00	 PORTB: 0x01	 EEDATA: 0x00	 EEADR: 0x00
PCLATH: 0x00	 INTCON: 0x00	 OPTION: 0xFF	 TRISA: 0xFF
TRISB: 0x00	 EECON1: 0x00	 EECON2: 0x00 
--------------------------------------------------------------------------------
STATUS: 0x18	C: 0	 DC: 0	 Z: 0	 PD: 1
		TO: 1	 RP0: 0	 RP1: 0	 IRP: 0
--------------------------------------------------------------------------------
</pre>

**A** key: Dump the value of the program counter (PC).

<pre>
Current Address:  0x3F8
</pre>

**M** key: Dump content of the SRAM.

<pre>
0x10	0x09	0x00	0x00	0x00	0x00	0x00	0x00	
0x00	0x00	0x00	0x00	0x00	0x00	0x00	0x00	
0x00	0x00	0x00	0x00	0x00	0x00	0x00	0x00	
0x00	0x00	0x00	0x00	0x00	0x00	0x00	0x00	
0x00	0x00	0x00	0x00	0x00	0x00	0x00	0x00	
0x00	0x00	0x00	0x00	0x00	0x00	0x00	0x00	
0x00	0x00	0x00	0x00	0x00	0x00	0x00	0x00	
0x00	0x00	0x00	0x00	0x00	0x00	0x00	0x00	
0x00	0x00	0x00	0x01
</pre>

**I** key: Dump the last instruction executed by the CPU.

<pre>
DECFSZ 0x0C, 0x01
</pre>

**S** key: Dump content of the stack and value of the stack pointer.

<pre>
---------------------------------Stack Pointer----------------------------------
Current Index: 0
--------------------------------------------------------------------------------

-------------------------------------Stack--------------------------------------
0x00	0x00	0x00	0x00	0x00	0x00	0x00	0x00	0x00	
--------------------------------------------------------------------------------
</pre>

**1** key: Print value of the PORTA and execute the next instruction.

**2** key: Print value of the PORTB and execute the next instruction.