## Processes:
To create the processes a process class was created that allowed for the creation of 50 separate process objects. Each of the 50 processes was assigned memory using a normal distribution, a mean of 200, and an standard deviation of 75. The sum of the memory assigned to each process is equal to 10,000. The service times of the processes were assigned randomly within a range of 200-2000. The service times were stored in two variables, one which is changed as the process runs, and one that stores the total number of cycles the process completes overall. Each process also has an integer ID.   
## Processors:
To create the processors, a Processor class was created with the attributes hz, memory, proMap, and proArr. Hz and memory are integers that store the speed and the memory of the processor, respectively. proMap is a map that each of the four processors has that stores the location of every hole in the processor as a key and the size of that hole as the value of the key. proArr is an array with the number of slots that each of the processors has KB.  

## Scenario 1:
### Handled by OS:
Scenario 1 used malloc() and free() calls to allocate memory for the 50 processes. To perform this scenario, the processes arrived in numerical order and 100 cycles were added to the cycle count prior to each arrival. To determine how much memory, in MB, had to be allocated for each process, the KB value of the memory of the process was multiplied by 1000. After the process had arrived, it was checked every addition of cycles to see if the cycles for that processs had been completed. If the process cycles had been completed, the memory of the process was deallocated and the process information was displayed. 
## Scenario 2:
### First-Fit:
To implement first-fit in scenario two, first the hole closest to the top of the processors was found that the process fit into. This was done using the function findHole. findHole returned the processor that the process was going to go on. The process was then placed on the proceesor using the my_alloc function which re found the hole in the processor for the process, set every KB of the hole that the process needed to the ID of the process, and marked in memory where the hole ended, if it ended. This was done for each process, unless it was determined that the process would not fit in memory. Once the process had been placed on a processor, it was checked every 100 cycles to see if it had completed. If it had completed, the my_free function was called with the process and the processor it was on. The my_free funtion displays that the process had finished, and set the spot in the processor array that the process had been in to a hole that was marked in the map of the processor. 
### Worst Fit:
## Scenario 3:
### First-Fit:
### Worst Fit:
## Scenario 4:
### First-Fit:
### Worst Fit: