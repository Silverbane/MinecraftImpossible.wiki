# The effects of each food and their healing rates.
The initial heal rate is always 20hp per wave. After that the long term is 1hp per wave.

IHR = Initial Heal Rate at 20hp per wave formatted (delay in seconds/amount of waves).

LHR = Long Term Heal Rate at 1hp per 4 second delayed waves formatted (length in seconds).

| ItemID | Item Name | IHR | LHR |
| --- | --- | --- | --- |
|260| Apple| 4/2| 300|
|282| Mushroom Stew| 2/3| 600|
|297| Bread| 4/2| 200|
|320| Cooked Porkchop| 4/3| 600|
|322| Golden Apple| 2/6| 600|
|350| Cooked Fish| 4/3| 300|
|354| Cake| 1/3-3/2-7/1| 600|
|357| Cookie| 1/1| 40|
|360| Melon| 4/2| 200|
|364| Steak| 4/3| 600|
|366| Cooked Chicken| 4/3| 300|
|391| Carrot| 4/2| 600|
|393| Baked Potato| 4/3| 600|
|396| Golden Carrot| 2/6| 200|
|400| Pumpkin Pie| 4/6| 600|
|412| Cooked Rabbit| 4/3| 300|
|413| Rabbit Stew| 2/3| 600|
|424| Cooked Mutton| 4/3| 600|

Example Cake when fed to a Sentry will heal that sentry for 

IHR 1/3 20hp every second for 3 waves = 60hp in 3 seconds. Then it will heal the Sentry 3/2 20hp every 3 seconds for 2 waves = 40hp in 6 seconds. Then 7/1 20hp after 7 seconds = 20hp in 7 seconds. 

LHR And after that he will be full not being able to be fed again and will heal over time at 1hp per 4 seconds for 600 seconds.