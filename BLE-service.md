## Service UUID 
60ae**973a**-d019-4dd3-884f-96e834805f11

## Characteristics:

| ID | Description | Mode |
| --- | --- | --- |
| 973B | [Program](Program-Characteristic) | Write, Notify |
| 973C | [Port command](Port-command) | Write, Read, Notify |
| 973D | Battery low | Notify |
| 973E | Button | Read, Notify |
| 973F | Power off | Write |
| 9740 | Overload | Notify |


## Short characteristic descriptions

### "Battery Low" characteristic
Indicates battery low condition, issued before device switching off
Contains one byte, seconds before shutdown.

### "Power Off" characteristic
Writing magic value "0xBADF00D" to this characteristic will switch off device immediately

### "Overload" characteristic
One byte with port number where overload occurs