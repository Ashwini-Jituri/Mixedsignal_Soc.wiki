## EDA TOOLS USED

eSim is an open source EDA tool for circuit design, simulation, analysis and PCB design. It is an integrated tool built using open source softwares such as 
* KiCad (https://www.kicad.org/)
* Ngspice (https://ngspice.sourceforge.io/)
*  GHDL (http://ghdl.free.fr), Verilator (https://www.veripool.org/verilator/)
*  Makerchip IDE (https://www.makerchip.com/), and SkyWater SKY130 PDK (https://skywater-pdk.rtfd.io/).
*  eSim source is released under GNU General Public License. 

## MAKERCHIP

### VERILOG CODE

```timescale 1ns / 1ps``

``//////////////////////////////////////////////////////////////////////////////////``

``// Company: ``
``// Engineer: ``

// Design Name: ``

// Module Name:    pri_case ``

``// Project Name: 

``// Target Devices: 

``// Tool versions: 

``// Description: ``
``//``
``// Dependencies: 

``//``
``// Revision: ``
``// Revision 0.01 - File Created

``// Additional Comments: 

``//``
``//////////////////////////////////////////////////////////////////////////////////``

`module aj_pri_en(en,i,y);`
 `input en;`
  `input [7:0]i;`
  
  `output reg [2:0]y;`
  `always @(en,i)`
  `begin`
    `if(en==1)`
      `begin`
      
        `if(i[7]==1) y=3'b111;`
        `else if(i[6]==1) y=3'b110;`
        `else if(i[5]==1) y=3'b101;`
        `else if(i[4]==1) y=3'b100;`
        `else if(i[3]==1) y=3'b011;`
        `else if(i[2]==1) y=3'b010;`
        `else if(i[1]==1) y=3'b001;`
        `else`
        `y=3'b000;`
      `end`
     
	   else y=3'bzzz;
  end
endmodule

### TLV FILE
\TLV_version 1d: tl-x.org
\SV
/* verilator lint_off UNUSED*/  /* verilator lint_off DECLFILENAME*/  /* verilator lint_off BLKSEQ*/  /* verilator lint_off WIDTH*/  /* verilator lint_off SELRANGE*/  /* verilator lint_off PINCONNECTEMPTY*/  /* verilator lint_off DEFPARAM*/  /* verilator lint_off IMPLICIT*/  /* verilator lint_off COMBDLY*/  /* verilator lint_off SYNCASYNCNET*/  /* verilator lint_off UNOPTFLAT */  /* verilator lint_off UNSIGNED*/  /* verilator lint_off CASEINCOMPLETE*/  /* verilator lint_off UNDRIVEN*/  /* verilator lint_off VARHIDDEN*/  /* verilator lint_off CASEX*/  /* verilator lint_off CASEOVERLAP*/  /* verilator lint_off PINMISSING*/  /* verilator lint_off BLKANDNBLK*/  /* verilator lint_off MULTIDRIVEN*/  /* verilator lint_off WIDTHCONCAT*/  /* verilator lint_off ASSIGNDLY*/  /* verilator lint_off MODDUP*/  /* verilator lint_off STMTDLY*/  /* verilator lint_off LITENDIAN*/  /* verilator lint_off INITIALDLY*/    

//Your Verilog/System Verilog Code Starts Here:
`timescale 1ns / 1ps
//////////////////////////////////////////////////////////////////////////////////
// Company: 
// Engineer: 
// 
// Design Name: 
// Module Name:    pri_case 
// Project Name: 
// Target Devices: 
// Tool versions: 
// Description: 
//
// Dependencies: 
//
// Revision: 
// Revision 0.01 - File Created
// Additional Comments: 
//
//////////////////////////////////////////////////////////////////////////////////
module aj_pri_en(en,i,y);
 input en;
  input [7:0]i;
  
  output reg [2:0]y;
  always @(en,i)
  begin
    if(en==1)
      begin
      
        if(i[7]==1) y=3'b111;
        else if(i[6]==1) y=3'b110;
        else if(i[5]==1) y=3'b101;
        else if(i[4]==1) y=3'b100;
        else if(i[3]==1) y=3'b011;
        else if(i[2]==1) y=3'b010;
        else if(i[1]==1) y=3'b001;
        else
        y=3'b000;
      end
     
	   else y=3'bzzz;
  end


![14 139 97 87 - Google Chrome 05-10-2022 21_30_56 (2)](https://user-images.githubusercontent.com/84078024/194716723-e637855e-5063-4323-891f-0fe4f15c95d4.png)

### MODEL CREATION
Using verilog to ngveri converter

![14 139 97 87 - Google Chrome 06-10-2022 15_55_00 (2)](https://user-images.githubusercontent.com/84078024/194717335-1e538571-fa05-4faa-ab82-62173f42dceb.png)

### SCHEMATIC
![14 139 97 87 - Google Chrome 08-10-2022 19_08_48 (2)](https://user-images.githubusercontent.com/84078024/194717554-1df5df41-813b-4765-9399-cc60d2923401.png)
![14 139 97 87 - Google Chrome 08-10-2022 19_09_08 (2)](https://user-images.githubusercontent.com/84078024/194717578-28be37a1-2ef1-45f1-ae0f-a458cf2e17ea.png)

* The analog input voltage is compared with all the comparators’ reference voltages of the Flash analog to digital converter. After comparison, we noticed that the reference voltages of the first three comparators i.e 1V, 2V, and 3V are less as compared to the input 3.3 V that is why the output of the first three comparators is high while the remaining comparators are at a low state.

* These outputs are the inputs of the priority encoder. We can see that these reference voltages are seven in number so the 8th input line is connected to logic 1 and is given the least priority. It means that it is a descending order priority encoder. This helps in the case where all the comparators’ output voltages are zero. Hence the importance would be given to the higher priority outputs so the encoder generates an all-zero output.
As three input lines of the encoder are high at the same time, priority will be given to the third input and a corresponding output binary code is generated.

* This is the process through which a Flash analog to digital converter takes a continuous analog input and converts it into a binary output. For this ADC to be accurate, the input voltage must not vary otherwise it affects the output and produces errors. To tackle this, the Flash ADC is used in a combination with a sample and hold circuit. The respective circuit samples the input circuit and holds that sample circuit until the conversion is completed and the next signal arrives.

### ACKNOWLEDGEMENT
* Kunal Ghosh (Co-Founder, VLSI System Design Pvt. Ltd.)

* IIT Bombay http://iitb.ac.in/

* Steve Hoover (Founder, Redwood EDA)

* Sumanto Kar (eSim Team, FOSSEE, IIT Bombay)

* GOOGLE https://www.google.co.in/

* https://fossee.in/  
FOSSEE (Free/Libre and Open Source Software for Education) project promotes the use of FLOSS tools in academia and research. The FOSSEE project is part of the National Mission on Education through Information and Communication Technology (ICT), Ministry of Education (MoE), Government of India. Below is the list of projects which are promoted by FOSSEE.

* Spoken tutorial https://spoken-tutorial.org/

* VLSI system design https://www.vlsisystemdesign.com/

* Chips to startup https://www.c2s.gov.in/

### REFERENCES
https://microcontrollerslab.com/flash-adc-working-3-bit-example-advantages-applications/
