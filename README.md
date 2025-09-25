# Lab 05 - Combinatorial Logic


In this lab, you’ve learned real world applications of digital logic, as well
as how to assemble your own Verilog modules. In addition, you’ve learned how
the constraints file maps your inputs and outputs to real pins on the FPGA.


## Rubric


| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |


## Lab Summary
	First, we implemented circuit A using the maxterms and circuit B using minterms using a K-map to find their equations and assigned them in Verilog.
	Circuit A: = -A.B
	Circuit B: -C.-D + B.-D + A.B
	Then we assigned the inputs/outputs in the top.v file to correspond with our circuits. After that, we uncommented the switches 0-6 and LED 0-1 in our constraint file so they can be usable on the board.


## Lab Questions


### 1 - Explain the role of the Top Level file.
	The top level file is the program entry point that combines functional RTL blocks
### 2 - Explain the function of the Constraints file.
	The constraints file is used to map the Verilog code to the physical components on the hardware.
### 3 - Was the selection of Minterm and Maxterm correct for each circuit? What would you have chosen?
	For circuit A, finding the maxterms works, but it makes it more complicated than if we used the minterms.  For circuit B, using the minterms was the easiest option.



