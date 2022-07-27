The bus consists of multiple fields existing on a single network. Fields are divided into to categories bus fields and public states. Bus fields are defined here. Public states are described in documentations of modules that emit them.
### Bus fields 
|Name|Short name| Description|
|-----------|:---:|---|
|Address|Adr|Sender uses this field to specify target device and command to be performed. Receiver may use this field to acknowledge transmission or request further data from the sender|
|Data&#160;[1..n]|D[1..n]|Data fields used to transmit command arguments |
|Time | T | Global clock (workings not specified for now) |
|ZZ...&#160;("Z"&#160;x16)| --- | Filler for any memory chip inputs and outputs not in use |
| ... | ??? | Public states pushed by devices connected to the bus|

### Device requirements
1. Device shall not expose internal state on the bus. Deviations must be documented and justified.
2. Device must accept any fields existing on the bus, especially fields with short names (5 letters or less).
3. Device may put a public state on a bus if it meets requirements.
4. Device must be configured not to push global variables onto the bus by default. Such device must meet requirements for pushing global states.
5. Device may listen on any global variable but must tolerate lack of such input and check it for validity.
6. Device that is about to transmit on the bus must check if the bus is idle before starting transmission. Such check must be done on the same tick as Address is set to non 0 value.
## Public state
Public state is a field or group of fields used to continuously transmit information on the bus especially of kind that might be relevant to multiple devices such as position velocity or attitude.
### Public state use requirements
1. Public state should be used only for states that should be updated continuously or immediate transmission thereof is critical.
2. New public state should be defined only if requirements aren't covered by an already existing public state or group thereof.
### Public state structure
Public state consists of one or more data fields and last update field. Public state fields must be named in a format \<Data&#160;label\>_\<field&#160;name\>.    
* **Data label** is descriptive name of the block of data that is transmitted.
* **Field name** is descriptive name of the field.

One of the fields must be named \<Data&#160;label\>_Time and contain time when the state was last updated or negative number if data is incoherent (in the process of being updated) or is otherwise known to the sending device to be wrong or unavailable. Value -1 is reserved for data being updated.
###Public state requirements
1. Public state must be updated synchronously. If that is impossible Time field for a given state should be set to -1 on the first tick of the update and to current time on the last tick thereof.
2. Device pushing public state must not do so by default.
3. Device must provide commands to enable or disable pushing of global variables through the bus. 
4. Device may provide a way to enable pushing one or more public states by default.
