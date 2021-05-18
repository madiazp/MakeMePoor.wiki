## Strategy State Machine

![](https://github.com/madiazp/MakeMePoor/blob/develop/assets/Untitled%20Diagram(8).png)

* State 0:
Scaning for spike, if a spike is detected a position is open on the price, a target is set and the state change to 1.

* State 1:
Scaning for target, if the target is met the state change to 2. The scan is stopped and the state change to 2 if a stop loss or a EMA-stop condition is met.

* State 2:
The position is close. When the execution of the order is confirmed by the API the state change to 0.

* State 3:
Trending market. When a trending market is detected all the orders ongoing are liquidated and all other scan are stopped. When the trending market stops the state change to 0.
