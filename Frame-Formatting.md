# Frame Formatting
Our program has 4 different kinds of frames: the start frame, the data frame, the end frame, and the response frame.

## Start Frame
|0x1           |0x2      |0x2            |0x2                   |0x3F9    |0x20  |0x10   |
|--------------|---------|---------------|----------------------|---------|------|-------|
| Message Type | Version | Firmware Size | Release Message Size | Padding | Hash |  IV   |

The message type for the start frame is 1.  
Random padding is added after the release message size so that the total size of the metadata will be 16 bytes.

## Data Frame
|0x1           |0x400   |0x20  |0x10   |
|--------------|--------|------|-------|
| Message Type |  Data  | Hash |  IV   |

The message type for the data frame is 2.  
This format is used for both the firmware and the release message.

## End Frame
|0x1           |0x400    |0x20  |0x10   |
|--------------|---------|------|-------|
| Message Type | Padding | Hash |  IV   |

The message type for the end frame is 3.

## Return Frame
|0x1           |0x1            |
|--------------|---------------|
| Message Type | Error Message |

The message type for the return frame is 4.
Valid error messages are:
- 0: Success - send next packet
- 1: Error - resend the last packet
- 2: End Error - do not send any packets