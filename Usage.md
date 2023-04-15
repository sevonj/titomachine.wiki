# Quick start
| ![image](Usage/window_edit.png) |
| :-----------------------------: |
|         *Initial view*          |

When opening Titomachine, you'll be greeted with an example program. Before it can be run, it needs to be compiled. To do so, click the **Compile** button. If compilation succeeds, the resulting binary will be loaded to the emulator. 

## Playback
|   ![image](Usage/window_emu.png)   |
| :--------------------------------: |
| *Emulator. Example program loaded* |

Now that the program has been loaded, click the power button and press play.

|   ![image](Usage/buttons_playback.png)    |
| :---------------------------------------: |
| ***POWER**, **PLAY/PAUSE**, and **STEP*** |

You can adjust playback speed in the Options menu.  
The **STEP** button will advance the program by one instruction. You'll be using this a lot.

## Writing your own program
Have a quick look at the [language reference](ISA) and [sample programs](https://github.com/sevonj/titomachine/tree/master/programs). Also explore other pages in the wiki, such as [CPU](CPU) to learn more about available hardware. Create a new file or open an existing one from the File menu. TTK-91 source files use `.k91` extension.


### Compiler Errors
|                        ![image](Usage/compiler_error.png)                         |
| :-------------------------------------------------------------------------------: |
| *Compiler output panel. The error is caused by misspelled **STORE** instruction.* |

The bottom panel in editor can be dragged up, revealing the compiler output. This is usually only relevant when the program fails to compile.