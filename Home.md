## Interaction between Microservices using RabbitMQ
**RabbitMQ:** Configure RabbitMQ using following link:
https://cmatskas.com/getting-started-with-rabbitmq-on-windows/

**h2 database :** Embedded database

**Microservices :** In this we created two independent microservices "employee-managment" and "mail-sender" when we add employee in the database it will send a message in form of employee object to rabbitMQ. Now the mail service will listen the message in mq and it will send a mail to employee that user register successfully.