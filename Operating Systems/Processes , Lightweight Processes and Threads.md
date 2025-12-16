	Process ---> contains multiple threads or lightweight processes ---> implements it by using `pthreads POSIX THREADS`

**pthread.h** header file used.

there are around 100 thread procedures ---> all start with pthread_...
these are categorised into five parts :-
1. Thread management:- creating , joining threads etc.
2. Mutexes 
3. Conditional Variables
4. Synchronization between threads using read lock and barriers
5. Spinlocks

```
#include <stdio.h>
#include <stdlib.h>
#include <assert.h>
#include <pthread.h>
#include <unistd.h>

#define NUM_THREADS 5

void *perform_work(void *arguments){
  int index = *((int *)arguments);
  int sleep_time = 1 + rand() % NUM_THREADS;
  printf("Thread %d: Started.\n", index);
  printf("Thread %d: Will be sleeping for %d seconds.\n", index, sleep_time);
  sleep(sleep_time);
  printf("Thread %d: Ended.\n", index);
  return NULL;
}

int main(void) {
  pthread_t threads[NUM_THREADS];
  int thread_args[NUM_THREADS];
  int i;
  int result_code;
  
  //create all threads one by one
  for (i = 0; i < NUM_THREADS; i++) {
    printf("In main: Creating thread %d.\n", i);
    thread_args[i] = i;
    result_code = pthread_create(&threads[i], NULL, perform_work, &thread_args[i]);
    assert(!result_code);
  }

  printf("In main: All threads are created.\n");

  //wait for each thread to complete
  for (i = 0; i < NUM_THREADS; i++) {
    result_code = pthread_join(threads[i], NULL);
    assert(!result_code);
    printf("In main: Thread %d has ended.\n", i);
  }

  printf("Main program has ended.\n");
  return 0;
}

```

`gcc pthreads_demo.c -pthread -o pthreads_demo`

```
Output :- 

In main: Creating thread 0.
In main: Creating thread 1.
In main: Creating thread 2.
In main: Creating thread 3.
Thread 0: Started.
In main: Creating thread 4.
Thread 3: Started.
Thread 2: Started.
Thread 0: Will be sleeping for 3 seconds.
Thread 1: Started.
Thread 1: Will be sleeping for 5 seconds.
Thread 2: Will be sleeping for 4 seconds.
Thread 4: Started.
Thread 4: Will be sleeping for 1 seconds.
In main: All threads are created.
Thread 3: Will be sleeping for 4 seconds.
Thread 4: Ended.
Thread 0: Ended.
In main: Thread 0 has ended.
Thread 2: Ended.
Thread 3: Ended.
Thread 1: Ended.
In main: Thread 1 has ended.
In main: Thread 2 has ended.
In main: Thread 3 has ended.
In main: Thread 4 has ended.
Main program has ended.

```

# Process Descriptor

`struct task_struct { ... }` ---> it is a process descriptor.

all the fields inside this descriptor contains information about the single process.
such as :- 
1. open files
2. address spaces
3. pending signals
4. process's state .... etc.

the `task_struct` also contains pointers to another structures and those structures have pointers to another structures. ------> very complex :0

**Note :- the task_structure is allocated via slab allocator**

```
struct task_struct {
#ifdef CONFIG_THREAD_INFO_IN_TASK
	/*
	 * For reasons of header soup (see current_thread_info()), this
	 * must be the first element of task_struct.
	 */
	struct thread_info		thread_info;
#endif
	unsigned int			__state;

	/* saved state for "spinlock sleepers" */
	unsigned int			saved_state;

	/*
	 * This begins the randomizable portion of task_struct. Only
	 * scheduling-critical items should be added above here.
	 */
	randomized_struct_fields_start

	void				*stack;
	refcount_t			usage;
	/* Per task flags (PF_*), defined further below: */
	unsigned int			flags;
	unsigned int			ptrace;
............
............
............
}

```

some of the fields inside the `struct task_struct` and their uses :-

```
thread_info ---> low level information for the process ---> this structure is                     architecture specific as it contains information about the                       registers and and stuff etc.
mm_struct ---> pointers to memory area descriptors

tty_struct ---> tty associated with the process.

fs_struct ---> current directory.

files_struct ---> pointers to file descriptors.

signal_struct ---> signals recieved.

```
![[Pasted image 20250226010858.png]]


# Process State

` unsigned int ___state;` ---> describes what is currently happening to the process.

it's an array of flags --> each flag describes different process state.
1. TASK_RUNNING
2. TASK_INTERRUPTIBLE
3. TASK_UNINTERRUPTIBLE
4. TASK_STOPPED
5. TASK_TRACED

`int exit_state` ---> this field shows the two state in which the process can be after it's execution is terminated.
These are :- 
1. EXIT_ZOMBIE
2. EXIT_DEAD
**Note :- The two states in the `exit_state` can be stored in the both field the` ___state` field and also the `exit_state`field**

the `state` field can be set by doing this :-
`p->state TASK_RUNNING`

```
set_task_state
set_current_state

```
these macros are also used to set the state of the specefied process.

# Identifying a process

each process ---> unique process ID (PID) ---> stored inside the `pid` field of the `task_struct` structure.

`pid_t				pid;`
`pid_t				tgid;`



