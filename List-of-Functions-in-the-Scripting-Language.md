###### RunNetplay(bool **client**, string **address**)
 * Runs the Netplay module in the mode specified in **client**; if it's `false`, then it's run in server mode, and your computer starts to wait for other computers to connect to it using the port in **address**. If it's `true`, then it's run in client mode, and it connects to a computer of an **address** specified complete with the port. This function must be run first in order to use Netplay functionality, and **address** needs to be a valid IP address.

###### SendNetData(string **data**, bool **saved**)
 * Depending on whether **saved** is set or not, it sends any data previously **saved** or custom **data** to the other person in the connection respectively.

###### ReceiveNetData()
 * Receives data from the other person in the connection.

###### SetLocalNetData(string **data**)
 * Modifies the data that was recently saved by ReceiveNetData into a string specified in **data**.

###### GetLocalNetData()
 * Returns any data that was recently saved by ReceiveNetData.
   - return type: string