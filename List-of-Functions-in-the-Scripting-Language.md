###### RunNetplay(bool **mode**, string **address**)
 * Runs the Netplay module in server or client **mode**, connecting to a computer of an **address** complete with a port. This function must be run first in order to use Netplay functionality.

###### SendNetData(string **data**, bool **direct**)
 * Sends data to the other person in the connection, either custom or **direct**ly any saved data

###### ReceiveNetData()
 * Receives data from the other person in the connection

###### GetNetData()
 * Returns any data that was recently saved by ReceiveNetData
   - returns: string