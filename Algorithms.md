This project also includes two types of algorithms to work with geographic data, we will expand the discussion about them now.

After creating a database, you can choose whether to use one of the following algorithms.

## Algorithm A
In this algorithm, given any router (AP), we can evaluate its location using the existing database.

Just enter the value of the requested router address in the field, and after clicking Generate Mac Location you can get the router's approximate location.

Note that using this algorithm is very useful in finding a high-power router location, so that the user can mark himself a geographical area with good WIFI transmission.

![AlgoA](https://i.imgur.com/lPiJx2D.png)

## Algorithm B
In this algorithm, given the number of sample routers (AP) we would like to evaluate the user's location.
This is very practical, especially in places where GPS reception on the cellular device is not optimal, due to entering an underground parking lot or under a high tower.

The user can choose one of two options to implement this algorithm:
1. Inserting a full line of scanning - The CSV output files that are exported from the WiGLE application are built from this server.
2. Inserting up to three router samples and their power.

After selecting the preferred method and filling in its fields, click Generate Self Location and get your approximate position.

![AlgoB](https://i.imgur.com/qYR2TWT.png)
