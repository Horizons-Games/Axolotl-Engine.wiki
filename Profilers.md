## Optick

- In order to use Optick it is necessary to download the latest release, which can be found at [github.com/bombomby/optick/releases](https://github.com/bombomby/optick/releases)
- Once downloaded, click on `Optick.exe` to run it. After that, run the Axolotl Engine program and click on the play button in the top left corner of Optick ("Start Profiling Session"). After this, a message will be displayed indicating the number of collected CPU frames and the memory usage of the program. The more CPU frames collected, the more accurate the comparisons will be, although it is not necessary to collect a very large number. After having collected the desired number of CPU frames, click on the stop button in the top left corner. 
- Finally, a number of panels will appear that provide a breakdown of CPU-related information. The content of these is fairly intuitive. To access and understand information correctly, it must be read from top to bottom:
  * The panel in the top half refers to each of the CPU frames collected along with a label indicating the CPU time spent for each. To visualise information in the following panels, a CPU frame must be selected.
  * The panel immediately below shows the threads started to monitor the program. In this panel, below the CPU Frame label, each of the categories used to divide the code is presented (the macro used is called `OPTICK_CATEGORY`). To visualise information in the following panels, a category must be selected.
  * Finally, the three panels immediately below show the function chart, the function tree and a breakdown of function information, respectively. Macro `OPTICK_EVENT` can be used as a performance counter. This macro extracts CPU time information from where the macro is called until the end of the function.
- The official Optick documentation can be found at the following link: [github.com/bombomby/optick/wiki/Optick-API](https://github.com/bombomby/optick/wiki/Optick-API)

## Very Sleepy