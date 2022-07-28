## Bus states
Name |Address value| Description|
|---|:---:|---| 
|**Idle**| 0 | no command is being sent over the bus|
|**Filling**| 0.001 |any device is in the process of writing to the bus.
|**Ready to Read**| &ge;1 |command is being sent over the bus.
|**Waiting for sender**|<0 |Receiving device is awaiting further data. Integer part should be equal to -Address|
## Public state states
Name |Time value| Description|
|---|:---:|---| 
|**Ready**|>0 |state is not in the process of being updated or known to the publisher to be partially or in whole invalid or unreliable. Value should be equal to update time according to global clock.
|**Not active**|0|public state was not pushed or doesn't exist.
|**Updating**|-1|Data is being updated
|**Invalid**|<-1|Data is known to the publisher to be unavailable, invalid or unreliable in part or wholly. Value should be used to indicate reason of invalidity if practical.

## Sending process
1. Check if the bus is idle.
2. Push data onto the bus.
    * If data and address can be pushed onto the bus in one tick last field to be updated should be address
    * Otherwise first set address field to 0.001 then set data fields and finally set address to the desired value. This action should be completed as quickly as possible.
3. If appropriate await response.
    * If receiver expects additional data by means of setting the bus to Waiting for sender state sender should respond as quickly as possible.
    * Otherwise bus is considered Idle as soon as the receiver sets it to Idle state.
## Receiving process
1. Monitor the address field. If correct address is set proceed to reading data
2. Read data and set bus to Idle if no further data is needed, otherwise set bus to waiting for sender state with appropriate command value (default is the same as was sent)

## Bus supervisor
Bus supervisor is a device that monitors the bus and prevents lockup by enforcing Idle state if a device fails to set the busz to idle or continue communication. Also acts as a target for broadcasts. Exact timing limits are to be decided but are expected to be in a range of 6 ticks or less.