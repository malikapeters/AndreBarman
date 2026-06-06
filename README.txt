READ ME

---INFO---
The following folder contains two directories : SJF, FCFS

SJF contains the bin, src, data produced by the SJF altered code, as well as the makefile
bin contains all .class files, src contains all .java files

FCFS contains the bin, src, data produced by the given FCFS code, as well as the makefile
bin contains all .class files, src contains all .java files

---HOW TO USE MAKEFILE (IN LINUX)---
1. Go into directory SJF
2. Open directory within terminal
3. Type "make clean" within terminal to ensure .class files are removed
4. Type "make" within terminal to create .class files
5. Type "java -cp bin barScheduling.SchedulingSimulation ARGS" within terminal
   * ARGS is the number of patrons you wish to execute the code with *
   * eg. "java -cp bin barScheduling.SchedulingSimulation 50"        *
