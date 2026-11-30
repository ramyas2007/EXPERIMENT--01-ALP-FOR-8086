# EXPERIMENT--01-ALP-FOR-8086
### Name : RAMYA S
### Roll no : 212224040268


## Aim: To Write and execute ALP on fundamental arithmetic and logical operations
## Components required: 8086  emulator 
## Theory 
Running The Emulator (emu8086) Intro 8086 Microprocessor Emulator, also known as EMU8086, is an emulator of the program 8086 microprocessor. It is developed with a built-in 8086 assembler. This application is able to run programs on both PC desktops and laptops. This tool is primarily designed to copy or emulate hardware. These include the memory of a program, CPU, RAM, input and output devices, and even the display screen. There are instructions to follow when using this emulator. It can be executed into one of the two ways: backward or forward. There are also examples of assembly source code included. With this, it allows the programming of assembly language, reverse engineering, hardware architecture, and creating miniature operating system (OS). The user interface of 8086 Microprocessor Emulator is simple and easy to manage. There are five major buttons with icons and titles included. These are “Load”, “Reload”, “Step Back”, “Single Step”, and “Run”. Above those buttons is the menu that includes “File”, “View”, “Virtual Devices”, “Virtual Drive”, and “Help”. Below the buttons is a series of choices that are usually in numbers and codes. At the leftmost part is an area called “Registers” with an indication of either “H” or “L”. The other side is divided into two, which enables users to manually reset, debug, flag, etc. What is 8086 emulator emu8086 is an emulator of Intel 8086 (AMD compatible) microprocessor with integrated 8086 assembler and tutorials for beginners. Emulator runs programs like the real microprocessor in step-by-step mode. it shows registers, memory, stack, variables and flags.


 ## Running the Emulator :
1.	Download and install emu8086 (www.emu8086.com) It is usually installed in C:\EMU8086 subfolder in the “Windows” directory
2.	  Run  emu8086 icon (on the desktop or in the c:\EMU8086 folder of window) It has green color 
3.		write the code for the appropriate program for ADDITION,SUBTRACTION, MULTIPLICATION,  DIVISION operations 
4.	 Compile the program and check for the errors 
5.	Run (once there is no syntax error) 
6.	Click OK to see/view the output of your program on the Emulator screen. 
7.	After running the program, another menu screen will be displayed, where you have the option to “View” symbol table,

8.	                                                

![image](https://user-images.githubusercontent.com/36288975/189273263-d65baae9-4b8f-4723-afb3-c0ffa4052b04.png)


9.	Click on emulate to start emulation 


![image](https://user-images.githubusercontent.com/36288975/189273273-9bb36ec1-e2e8-4892-8d35-37707332bfdc.png)


10.	If no errors are found click on run the program and check the status of various flags in the flags tab as shown below 


![image](https://user-images.githubusercontent.com/36288975/189273277-113a2a33-4a40-4ff8-95a5-ecd3a1f504fe.png)


## Programs for arithmetic  operations
## Addition  of 8 bit ALP 
```
Mov AL,74H
MOV BL,69H
ADD AL,BL
HLT
```
## Output  
<img width="1917" height="1135" alt="Screenshot 2026-11-30 081641" src="https://github.com/user-attachments/assets/6b5be008-4e84-4d05-8490-d9d0dd117d40" />


## Subtraction   of 8 bit numbers  ALP 
```
Mov AL,74H
MOV BL,69H
SUB AL,BL
HLT
```
## Output  
<img width="1911" height="1136" alt="Screenshot 2026-11-30 084451" src="https://github.com/user-attachments/assets/a39b7e12-697e-4cc7-b5b3-5b15afed9a7f" />


## Multiplication alp 
```
org 100h
Mov AL,74H
MOV BL,69H
MUL BL
HLT
ret
```
 ## Output  
 <img width="1913" height="740" alt="Screenshot 2026-11-26 103826" src="https://github.com/user-attachments/assets/9b4e17ce-4013-40e2-8e0e-cff7823d1ae5" />


## Division alp 
```
MOV AL,68H
MOV BL,18H
DIV BL
HLT
```
## Output  
<img width="1917" height="745" alt="Screenshot 2026-11-26 104018" src="https://github.com/user-attachments/assets/da87197a-9318-4ede-9da8-1e7b63570445" />

## And of 8 bit numbers ALP
```assembly
MOV AL,33H
MOV BL,44H
AND AL,BL
HLT
```
## Output
<img width="1917" height="595" alt="Screenshot 2026-11-26 104414" src="https://github.com/user-attachments/assets/58962412-6605-4f16-bcbb-310048046062" />


## OR of 8 bit numbers ALP
```assembly
MOV AL,45H
MOV BL,66H
OR AL,BL
HLT
```
## Output
<img width="1606" height="655" alt="Screenshot 2026-11-26 104903" src="https://github.com/user-attachments/assets/29c4eb02-00ce-41fc-be5d-86ba4235c2fa" />


## NOT of 8 bit number ALP
```assembly
MOV AL,65H
NOT AL
HLT
```
## Output
<img width="1917" height="600" alt="Screenshot 2026-11-26 105629" src="https://github.com/user-attachments/assets/afcf0fa5-ef82-4d55-815b-40b097799ddd" />


## XOR of 8 bit number ALP
```assembly
MOV AL,66H
MOV BL,77H
XOR AL,BL
HLT
```

## Output
<img width="1511" height="632" alt="Screenshot 2026-11-26 105850" src="https://github.com/user-attachments/assets/33150b95-53f5-4719-a8e7-8a7c7a53779e" />


## Result :

The execution of ALP on fundamental arithmetic and logical operations is successfully completed.







