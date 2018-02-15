All port commands have similar format, but implementation of commands may differ depending on connected device

| Byte | Name | Value |
| --- | --- | --- |
| 0 | Len | Command length |
| 1 | Port | Port number |
| 2 | Cmd | Command code |
| 3..n | Data | Command data |

