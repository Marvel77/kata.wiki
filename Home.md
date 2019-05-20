Basic transfer flows (with commands and transaction statuses)


```
Success            command        status
tos -> acc1       hold        -                 100
tos -> acc2        prepare        -                  50

acc1 -> tos        holded         in_progress     90
acc2 -> tos        prepared    in_progress     50

tos -> acc1        clean        in_progress        90
tos -> acc2        deposit     in_progress        60

acc1 -> tos        cleaned        commited        90
acc2 -> tos        deposited     commited        60
```
```
Business reject
tos -> acc1        hold        -                 100
tos -> acc2        prepare        -                 50

acc1 -> tos        holded        in_progress     90
acc2 -> tos     rejected    rejected        50 

tos -> acc1     reject        in_progress        90
acc1 -> tos        rejected    rejected        100

tos -> acc1        cancel         rejected        100
tos -> acc2        cancel         rejected        50

acc1 -> tos        canceled    canceled        100
acc2 -> tos        canceled     canceled        50
```
```
Timeout reject
tos -> acc1     hold        -                100
tos -> acc2     prepare        -                50

acc1 -> tos     holded         in_progress        90
acc2 -> tos     ....        -                50
(timeout)

tos -> acc1     reject        in_progress        90
acc1-> tos         rejected    rejected        100

tos -> acc2     (repeat)reject    (-/in_progress)    50
acc2 -> tos         ...

tos -> acc2     (repeat)reject    (-/in_progress)    50
acc2 -> tos         rejected    rejeted            50    

tos -> acc1        cancel         rejected        100
tos -> acc2        cancel         rejected        50

acc1 -> tos        canceled    canceled        100
acc2 -> tos        canceled     canceled        50
```


Transaction state transfer model
```
- -> in_progress
- -> rejected

in_progress -> rejected
in_progress -> commited

rejected -> canceled
```