## Processes:
To create the processes a process class was created that allowed for the creation of 50 separate process objects. Each of the 50 processes was assigned memory using a normal distribution, a mean of 200, and an standard deviation of 75. The sum of the memory assigned to each process is equal to 10,000. The service times of the processes were assigned randomly within a range of 200-2000. The service times were stored in two variables, one which is changed as the process runs, and one that stores the total number of cycles the process completes overall. Each process also has an integer ID.   
## Processors:
To create the processors, and array was created with the length of how much memory the processesor had available. To access the holes available  a linked list was created which pointed to the start of each of the available holes in memory. 

## Scenario 1:
### Handled by OS:
Scenario 1 used malloc() and free() calls to allocate memory for the 50 processes. To perform this scenario, the processes arrived in numerical order and 100 cycles were added to the cycle count prior to each arrival. To determine how much memory, in MB, had to be allocated for each process, the KB value of the memory of the process was multiplied by 1000. After the process had arrived, it was checked every addition of cycles to see if the cycles for that processs had been completed. If the process cycles had been completed, the memory of the process was deallocated and the process information was displayed. 
## Scenario 2:
### First-Fit:
### Best Fit:
## Scenario 3:
### First-Fit:
### Best Fit:
## Scenario 4:
### First-Fit:
### Best Fit: