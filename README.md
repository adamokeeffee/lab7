# lab7
What is the difference between a producer, a queue and a consumer?
The producer sends messages to rabbitmq the queue stores the messages until they are needed the consumer reciecies and processes the messages from the queue

When the worker was stopped, why did the Ready count increase?
the ready count increased because orders where still being sent in to the queue but no worker was running to process them

What changed in RabbitMQ Management while the worker was processing a message?
the ready count decreased and unacknowlwdged count increased once the worker finished processing the message it acknowledged it and the message was removed from queue

What does HTTP 202 Accepted tell the client, and what does it not guarantee?
http 202 tells the client that the order has been accepted for processing it does not guarantee that the order has been successfully processed

Why is await useful when a FastAPI endpoint communicates with RabbitMQ?
awaity allows fastapi to handle other requests while waiting fro a responce from rabbitmq instead of blocking the event loop

What changed when you set prefetch_count=2? Did the worker actually process two orders at the same time?
rabbitmq could deliver two unacknowlwded messages to the worker instead of one however the worker still processed the order one at a time

With two consumers using prefetch_count=1, what did the Consumers and Unacknowledged counts show?
the consumers count showed 2 and the unacknowledged count could reach 2 because each worker could have one unacknowledged message at a time

What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice?
the unacknowlwdged message could be returned to the queue and delivered to the other worker the same message can be delivered twice because rabbit has not recieved confirmation that it was successfully processed  

In your own words, what does an event loop do while an async function is awaiting a network operation?
the event loop allows other tasks to run while the asynchronus function waits for the network operation to finish