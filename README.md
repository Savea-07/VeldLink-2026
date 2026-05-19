fix(sync): identify root cause of data loss during offline-to-online transition

Traced sync failure to a race condition in the queue handler. Data packets
were being cleared before confirmation of successful server receipt.
