First of all, the recommendation is to use the **start-up** list to control the CDM.

![image](https://user-images.githubusercontent.com/68125167/200067552-97a34f0d-7321-489f-a08b-7e658e97b8ca.png)

We will see data from the actual **CDM MASTER Controller**.

By default, you will be an slave and you will not have control of the CDM.
To have control you should transfer to master. But, **THERE CAN ONLY BE 1 MASTER AT THE SAME TIME**. To do it:

1. The **MASTER CONTROLLER** changes to Slave with command `.cdm slave [AIRPORT ICAO]`.

2. Once there are no master controllers, The **SLAVE CONTROLLER** changes to Master with command `.cdm master [AIRPORT ICAO]`.

3. You will have the full control of the CDM at the requested airport!
