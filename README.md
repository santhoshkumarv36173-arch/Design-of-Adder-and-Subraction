# Design-of-Adder-and-Subraction
Implementation-of-Full-Adder-and-Full-subtractor-circuit

AIM:

To design a Full Adder and Full Subtractor circuit and verify its truth table in Quartus
using Verilog programming.

Equipments Required:
Hardware – PCs, Cyclone II , USB flasher
Software – Quartus prime
Full Adder and Full Subtractor
Full Adder

Full adder is a digital circuit used to calculate the sum of three binary bits. It consists
of three inputs and two outputs. Two of the input variables, denoted by A and B,
represent the two significant bits to be added. The third input, Cin, represents the
carry from the previous lower significant position. Two outputs are necessary
because the arithmetic sum of three binary digits ranges in value from 0 to 3, and
binary 2 or 3 needs two digits. The two outputs are sum and carry.
Sum =A’B’Cin + A’BCin’ + ABCin + AB’Cin’ = A B Cin
Carry = AB + ACin + BCin



![WhatsApp Image 2025-11-25 at 18 29 54_32bb5b9d](https://github.com/user-attachments/assets/60bd697c-9a48-47a8-8452-fefdb684c0e7)


Figure -1 FULL ADDER
Full Subtractor
A full subtractor is a combinational circuit that performs subtraction involving three
bits, namely minuend, subtrahend, and borrow-in . It accepts three inputs: minuend,
subtrahend and a borrow bit and it produces two outputs: difference and borrow.\

![WhatsApp Image 2025-11-25 at 18 29 54_1dd52498](https://github.com/user-attachments/assets/039ed9ac-5120-41f0-af38-96a40ca3b928)

Diff = A B Bin
Borrow out = A'Bin + A'B + BBin
Truthtable
Procedure
Write the detailed procedure here
Program:
```
module EXP3(
    input  wire a, b,    
    output wire sum,      
    output wire carry     
);

    assign sum   = a ^ b;  
    assign carry = a & b;   

endmodule

module EXP4(
    input  wire a, b, cin,  
    output wire sum, carry   
);

    // Logic equations
    assign sum   = a ^ b ^ cin;                  
    assign carry = (a & b) | (b & cin) | (a & cin); 

endmodule


```
/* Program to design a half subtractor and full subtractor circuit and verify its truth
table in quartus using Verilog programming. Developed by: RegisterNumber: */
RTL Schematic

[EXP 4.pdf](https://github.com/user-attachments/files/23747671/EXP.4.pdf)

[EXP 3.pdf](https://github.com/user-attachments/files/23747651/EXP.3.pdf)



Output Timing Waveform

[EXPERIMENT 3.pdf](https://github.com/user-attachments/files/23747659/EXPERIMENT.3.pdf)

[EXPERIMENT 4.pdf](https://github.com/user-attachments/files/23747687/EXPERIMENT.4.pdf)


Result: Thus, the Full Adder and Full Subtractor circuits are designed and the truth
tables is verified using Quartus software.
