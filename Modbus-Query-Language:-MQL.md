
# Language Specification
The Modbus Query Language provides a quick and intuitive way to interact with Modbus devices. It is an interpreted, case-insensitive language that converts queries into the byte stream a traditional Modbus device can read and respond to. Based on principles similar to other query languages like SQL, it remains invariant to Modbus RTU and Modbus ASCII packet formatting. However, communication with the device depends on the selected _Input Format_ and _Output Format_. There is no formatting choice when writing a query. Queries can be in one line or span across multiple lines. 

Currently, mathematical expressions and comments are not supported in the current builds of Serial Monitor. These will be added later and hence, not mentioned in this documentation. 

# Modbus Query Editor
## Code Blocks (Modbus Query Editor only)
Code blocks are separate blocks of queries that can be executed from a single file. Only the _Modbus Query Editor_ can use this functionality. This cannot be used through the _Step Programs_ nor can it be used through the _Terminal_. 

Every block begins with the `BEGIN` keyword and ends with the `END` keyword.

For example:\
`BEGIN`\
&nbsp;&nbsp;&nbsp;&nbsp;`<YOUR QUERY HERE>`\
`END`

Only ONE query can be used per a block. 
## Using a Channel (Modbus Query Editor only)
If you require to use a particular channel using the Modbus Query Editor, the `USING` keyword is required to select the channel. The `USING` keyword is followed by the name of the channel set. If no name is set for a Serial Monitor Channel, the selected COM port is then used. 
For example:\
`BEGIN`\
&nbsp;&nbsp;&nbsp;&nbsp;`USING COM3`\
&nbsp;&nbsp;&nbsp;&nbsp;`<YOUR QUERY HERE>`\
`END`

When using the name of a particular channel:
`BEGIN`\
&nbsp;&nbsp;&nbsp;&nbsp;`USING Main`\
&nbsp;&nbsp;&nbsp;&nbsp;`<YOUR QUERY HERE>`\
`END`

If you would like to set the channel as a master during a query (if not already done so), use the sequence `AS MASTER` after the name of your requested channel, e.g.:\
`BEGIN`\
&nbsp;&nbsp;&nbsp;&nbsp;`USING Main AS MASTER`\
&nbsp;&nbsp;&nbsp;&nbsp;`<YOUR QUERY HERE>`\
`END`


# Basic Operations
## Keywords

`UNIT` - Sets the selected slave address, e.g.: `UNIT 2` equates to a Modbus device's address of 2. If not specified, an address of `1` is set.\
`READ` - Initiates a read action.\
`WRITE` - Initiates a write action.\
`DIAGNOSTICS` - Begins a serial diagnostics function. Not all devices may support this functionality.


## Reading
Reading Input Registers: Using Length\
`UNIT <MODBUS SLAVE ADDRESS> READ INREGISTERS FROM <START ADDRESS> QTY <NUMBER OF REGISTERS>`

Reading Input Registers: Using Start and End Registers\
`UNIT <MODBUS SLAVE ADDRESS> READ INREGISTERS FROM <START ADDRESS> TO <END ADDRESS>`

Reading Holding Registers: Using Length\
`UNIT <MODBUS SLAVE ADDRESS> READ HOLDINGS FROM <START ADDRESS> QTY <NUMBER OF REGISTERS>`

Reading Holding Registers: Using Start and End Registers\
`UNIT <MODBUS SLAVE ADDRESS> READ HOLDINGS FROM <START ADDRESS> TO <END ADDRESS>`

Reading Coils: Using Length\
`UNIT <MODBUS SLAVE ADDRESS> READ COILS FROM <START ADDRESS> QTY <NUMBER OF REGISTERS>`

Reading Coils: Using Start and End Registers\
`UNIT <MODBUS SLAVE ADDRESS> READ COILS FROM <START ADDRESS> TO <END ADDRESS>`

Reading Discrete Inputs: Using Length\
`UNIT <MODBUS SLAVE ADDRESS> READ DISCRETE FROM <START ADDRESS> QTY <NUMBER OF REGISTERS>` 

Reading Discrete Inputs: Using Start and End Registers\
`UNIT <MODBUS SLAVE ADDRESS> READ DISCRETE FROM <START ADDRESS> TO <END ADDRESS>`


For example, you would like to read a Modbus device with Modbus address 45. With input registers 2, 3, 4 and 5. Your query would look like the below:

`UNIT 45 READ INREGISTERS 2 QTY 4` or,\
`UNIT 45 READ INREGISTERS FROM 2 QTY 4` or,\
`UNIT 45 READ INREGISTERS FROM 2 TO 5`

## Writing

Writing Holding Registers: Single Register\
`UNIT <MODBUS SLAVE ADDRESS> WRITE HOLDING <START ADDRESS> = <DATA0>` 

Writing Holding Registers: Multiple Registers\
`UNIT <MODBUS SLAVE ADDRESS> WRITE HOLDINGS FROM <START ADDRESS> WITH <DATA0>, <DATA1>, <DATA2> .... <DATAn>` 

Writing Coils: Single Coil\
`UNIT <MODBUS SLAVE ADDRESS> WRITE COIL <START ADDRESS> = <DATA0>` 

Writing Coils: Multiple Coils\
`UNIT <MODBUS SLAVE ADDRESS> WRITE COILS FROM <START ADDRESS> WITH <DATA0>, <DATA1>, <DATA2> .... <DATAn>` 
