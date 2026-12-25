# Advanced - 01

## A short lived process is a resource intensive task, which hogs but lives for very small amount of time, thus they are hard to find out

Example Code
```c++
/*
Original Source: https://github.com/brendangregg/perf-labs/blob/master/src/lab004.c
*/

#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

const char *datafile = "lab004.data";

#define BUFSIZE		(8 * 1024)
#define FILESIZE	(10 * 1024 * 1024)

void
init_data()
{
	int fd;
	long long i;
	char buf[BUFSIZE];

	if ((fd = open(datafile, O_CREAT | O_WRONLY, 0644)) < 0) {
		printf("ERROR: Can't open datafile: %s\n", datafile);
		exit(1);
	}

	for (i = 0; i < FILESIZE / BUFSIZE; i++) {
		if (write(fd, buf, BUFSIZE) < 0) {
			printf("ERROR: write error.\n");
			exit(2);
		}
	}

	close(fd);
}

void
check_log()
{
	char cmd[256];
	snprintf(cmd, sizeof (cmd), "cksum %s >/dev/null 2>&1", datafile);

	system(cmd);
}

int
main()
{
	init_data();

	for (;;) {
		check_log();
	}

	return (0);
}
```

In this scenario, if we do top we can see zero idle, but no process is taking significant resource

## top output
![alt text](assets/images/image-18.png)

### *__we have 0% idle, means cpu hogged to the edge, but look, top's output is so lame, like nothing happened. barely touching cpu__*

In these scenarios, it means we are having a ton of short lived processes, we need to sample to figure this out

Use Perf tools to figure out & also strace with follow mode

Lets run perf top
```bash
sudo perf top

##Or we can dump data

sudo perf record -F 99 -a -g -- sleep 10

sudo perf report --stdio
```

![alt text](assets/images/image-19.png)

Ahh, someone is calling checksum (cksum)


Lets see our output of perf report

![alt text](assets/images/image-20.png)

Much cleaner 


### Now we figured out someone is calling these cksum processes, and i mean a lot. How we find them ?

### perf trace

```bash
sudo perf trace -e sched:sched_process_fork 
```

*__this will show us all the fork trails, the first step of short lived process creation__*

![alt text](assets/images/image-21.png)


*__now lets dig deeper, we want to know what was called using fork, so lets run scheduler events for exec__*

```bash
sudo perf trace -e sched:sched_process_exec
```


The output

![alt text](assets/images/image-22.png)

### OMG, Shell is now calling checksum like nuts! Thats how we track down short lived process

Remember,
- perf record and record whole system stats, use -a -g to record all CPUs with call graphs
- perf trace events, to find out who is forking and then exec to find out who is calling cksum
