# Multiprocessing Lab


## Implementation Overview

The Mandelbrot program was modified to generate 50 images using multiprocessing. The fork() function creates child processes. The wait() function waits for a child process to finish before creating another child process when the process limit is reached. Each child generates an image with a progressively smaller scale. The images are combined into a .mp4 using FFmpeg.
## Runtime Results

![Runtime vs. Number of Child Processes](cpelab11.png)

As the number of child processes increased, the time the program took to generate 50 images decreased. 

# Multithreading Lab 

# Implementation Overview
compute_image() was modified to compute the images using multithreading. A struct containing the arguments of compute_image() was created so that it can be used in the worker function. Also, two additional members, start and end, were added to split the images. In the compute_image() function, two arrays were created, args and threads. Those two arrays were populated and threads were created. Then, pthread_join() was called at the end of the compute_image() function. 

# Runtime Results

![Table of #thread and #process](cpelab12.png)

Muliprocessing seems to have a bigger impact because the runtime drastically decreases when the number of process increased by 1 as shown in the table. The difference between the runtime with 1 process/1 thread and 20 process/1 thread was 23 seconds. This is because multiprocessing allowed multiple images to be generated simultaneously, while multithreading divided individual images into regions. 

There were two "sweet spots": 5 processes and 20 threads, 10 processes and 10 threads. 
Both had a runtime of 3.7 seconds. 
