# Exp-6-Waveform-Generation-using-TMS320C6745-Processor

# AIM: 
          
  To generate following waveforms using-TMS320C6745-Processor
  a.Triangular Waveform
  b. Sawtooth waveform
  c. Square Waveform

# Software REQUIRED: 

  PC Installed with CC V4
CCS v4
TMS320C6745 KIT
USB Cable
5V Adapter

# Procedure for build a project on wave generation using TMS320C6745 DSP
1. Connect the Kit: Connect the 5V adapter to the TMS320C6745 DSP kit and link it to the PC using the USB cable. Power on the kit.

2. Launch CCS v4: Open Code Composer Studio v4 and select a workspace folder.

3. Create a New Project: Go to File → New → CCS Project. Enter a project name (e.g., Waveform_Gen), set the Project Type to C6000, and select the target device TMS320C6745.

4. Add Source File: Right-click the project in the C/C++ Projects pane, select New → Source File, and name it main.c.

5. Add Linker Command File: Right-click the project, select Add Files to Project, and add the TMS320C6745 linker command file (linker.cmd or c6745.cmd) from your kit's support folder.

6. Configure Target: Go to File → New → Target Configuration File (.ccxml), select your emulator (e.g., Texas Instruments XDS100v1 USB Emulator) and device (TMS320C6745), then click Save.

7. Build the Project: Type the C program in main.c, save it, and click Project → Build Active Project to compile and generate the .out file.

8. Debug and Run: Click Target → Debug Active Project to load the .out file onto the DSP, then click Target → Run (or press F8).

9. View Output Waveform: Go to Tools → Graph → Single Time, set Start Address to wave, Acquisition Buffer Size to 200, Display Data Size to 200, and DSP Data Type to 32-bit signed integer (or 16-bit signed integer depending on array type), then click OK.

# Program for Triangualar wave generation using TMS320C6745 DSP
~~~scilab
#include <stdio.h>

#define SAMPLES 200
#define AMPLITUDE 50

int wave[SAMPLES];

void main(void)
{
    int i, val = 0, step = 2;

    for (i = 0; i < SAMPLES; i++)
    {
        wave[i] = val;
        val += step;

        if (val >= AMPLITUDE)
            step = -2;          // Reverse slope downward
        else if (val <= 0)
            step = 2;           // Reverse slope upward
    }

    while (1);                  // Halt for CCS Graph inspection
}
~~~


# Program for Sawtooth wave generation using TMS320C6745 DSP
~~~scilab
#include <stdio.h>

#define SAMPLES 200
#define PERIOD 50

int wave[SAMPLES];

void main(void)
{
    int i, val = 0;

    for (i = 0; i < SAMPLES; i++)
    {
        wave[i] = val;
        val++;

        if (val >= PERIOD)
            val = 0;            // Instant reset to form sawtooth edge
    }

    while (1);                  // Halt for CCS Graph inspection
}
~~~

# Program for Square wave generation using TMS320C6745 DSP
~~~scilab
#include <stdio.h>

#define SAMPLES 200
#define HALF_PERIOD 25
#define HIGH_VAL 50
#define LOW_VAL 0

int wave[SAMPLES];

void main(void)
{
    int i;

    for (i = 0; i < SAMPLES; i++)
    {
        if ((i / HALF_PERIOD) % 2 == 0)
            wave[i] = HIGH_VAL; // High state
        else
            wave[i] = LOW_VAL;  // Low state
    }

    while (1);                  // Halt for CCS Graph inspection
}
~~~


# OUTPUT

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/e9eb36de-ea82-4a0c-b901-7cb66a001ed5" />


# RESULT

Thus, C programs for generating Triangular, Sawtooth, and Square waveforms were written, compiled, and executed on the TMS320C6745 DSP processor using CCS v4, and the outputs were verified.
