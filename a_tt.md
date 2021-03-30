# List/ListItem

## list macro API

# Task

## TCB member

```
# xStateListItem

                      TCB_1             TCB_3             TCB_9
xxxTaskList =>   xStateListItem <-> xStateListItem <-> xStateListItem
```

```
# xEventListItem

                TCB_2             TCB_3             TCB_5
xxxQueue =>   xEventListItem <-> xEventListItem <-> xEventListItem

```

## Task status

+ ready
+ delay
+ overflow
+ suspend

## TaskDelay

## xNextTaskUnblockTime

## TaskNotify

# Queue

+ Semaphore
+ BinarySemaphore
+ Mutex/RecursiveMutex


# Event

# S/w Timer

# Idle Task 

## tickless (low power)

#

