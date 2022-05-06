# These results were obtained with a seed value of 13. 
## Processes:
Average service time: 1084 cycles

Average memory requirements: 200 kb
## OS:
Time to complete: 0.126533 seconds / 126533000 nanoseconds

## First-Fit 10 MB:
Time to complete: 0.168494 seconds / 168494000 nanoseconds

## Worst-Fit 10 MB:
Time to complete: 0.162911 seconds / 162911000 nanoseconds

## First-Fit 5 MB:
Time to complete: 0.169627 seconds / 169627000 nanoseconds

## Worst-Fit 5 MB:
Time to complete: 0.158759 seconds / 158759000 nanoseconds

## First-Fit 1 MB:
Time to complete: 0.166837 seconds / 166837000 nanoseconds

## Worst-Fit 1 MB:
Time to complete: 0.170403 seconds / 170403000 nanoseconds

## Comparison:
![Seconds per method_](https://user-images.githubusercontent.com/60800120/167217931-6cc84a03-c001-4e86-9018-9643d11c7fb6.png)

This graph visually represents the different times, in seconds, that it takes for the 50 processes to be distributed throughout the predetermined memory by the specific method, run, and be removed from memory. Unsurprisingly, when the operating system is in charge of memory allocation and deallocation, the averall runtime is less. There is a trend throughout the different sizes of memory for the first-fit sorting method to work  faster than the worst-fit sorting method, this is probably due to the fact that the worst fit sorting method begins by taking the biggest openings in memory. However, by the time there was only 1 MB of memory, the worst-fit completed the process division and running faster than the first-fit, perhaps because there was so little memory that the size differences of the available holes did not differ greatly. 

