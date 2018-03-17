All port commands have the similar format, but implementation of commands may differ depending on connected device. 

## Command format

| Byte | Name | Value |
| --- | --- | --- |
| 0 | Port | Port number |
| 1 | Cmd | Command code |
| 2..n | Data | Command data |

## Common command codes

| Code | Name | Function |
| --- | --- | --- |
| 0 | Config | Configure port for device. |
| 1 | Id | Get device Id |
| 2 | Set | Set primary value |
| 3 | Get | Get primary value |
| ... | | |
| >0x80 | Custom | Device specific codes |

### Command result

Read value with the same format. First byte 0xFE indicates error, second byte - error code.
If the command generates no response, it should return error code 0.      

## Config

Set external port to use specified device

## Id

Responds with device code

                                                                                                                                                  