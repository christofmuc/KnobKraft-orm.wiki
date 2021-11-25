# Ensoniq ESQ-1 Adaptation

## Contributors
[Mark Peters](https://github.com/Mostelin)

## Notes

This adaptation should also work with the Ensoniq SQ-80, which shares sysex codes and program and bank structure with the ESQ-1.

Work started on 24 November 2021.

## Issues

1. Bank import is not implemented.
1. Multiple sequential progam import is resulting in missed, duplicated and corrupted programs.

## References

## Code

`#
#   Copyright (c) 2020 Christof Ruch. All rights reserved.
#   Ensoniq ESQ-1 version 0.3 adaptation by Mark Peters, 2021.
#   Dual licensed: Distributed under Affero GPL license by default, an MIT license is available for purchase
#


def name():
    return "Ensoniq ESQ-1"


def setupHelp():
    return "The Ensoniq ESQ-1 must be prepared to receive sysex.\n\n" \
        "1. Press MIDI button - to open MIDI settings.\n" \
        "2. Press bottom-right soft button - to select Enable features.\n" \
        "3. Press Up data-entry button - to enable SX.\n" \
        "4. Press Internal button - to select a program page.\n\n" \
        "If a program has been received from Orm and is in the ESQ-1 edit buffer,\n" \
        "it must be cleared with *EXIT* or saved before a new program can be received."


def deviceDetectWaitMilliseconds():
    return 500


def createDeviceDetectMessage(channel):
    # The ESQ-1 has no device detect response. See Musician's Manual page A-9 for Current Program Dump Request:
    return [0xf0, 0x0f, 0x02, channel, 0x09, 0xf7]


def needsChannelSpecificDetection():
    return True


def channelIfValidDeviceResponse(message):
    # See Musician's Manual page A-5 for ESQ-1 header
    return True
##    if (len(message) > 5
##        and message[0] == 0xf0  # Sysex
##        and message[1] == 0x0f  # Ensoniq
##        and message[2] == 0x02):# ESQ-1
##        return message[3]       # Channel
##    return -1


def createEditBufferRequest(channel):
    # The ESQ-1 sends only the current program singly. See Musician's Manual page A-9 for Current Program Dump Request:
    return [0xf0, 0x0f, 0x02, channel, 0x09, 0xf7]


def isEditBufferDump(message):
    # See Musician's Manual pages A-5 and A-6 for ESQ-1 single-program header
    return True
##    return (len(message) > 5
##        and message[0] == 0xf0  # Sysex
##        and message[1] == 0x0f  # Ensoniq
##        and message[2] == 0x02  # ESQ-1
##        and message[4] == 0x01  # Single Program Dump
##        )


def createProgramDumpRequest(channel, program_number):
    # The ESQ-1 sends only the current program singly. See Musician's Manual page A-9 for Current Program Dump Request.
    # To request a specific program we must first send a program change in the range 0-119.  
    return [0xc0, channel, program_number, 0xf0, 0x0f, 0x02, channel, 0x09, 0xf7]


def isSingleProgramDump(message):
    # See Musician's Manual pages A-5 and A-6 for ESQ-1 single-program header
    return True
##    return (len(message) > 5
##        and message[0] == 0xf0  # Sysex
##        and message[1] == 0x0f  # Ensoniq
##        and message[2] == 0x02  # ESQ-1
##        and message[4] == 0x01  # Single Program Dump
##        )


def createBankDumpRequest(channel, bank):
    # See Musician's Manual page A-9 for All Program Dump Request:
    return [0xf0, 0x0f, 0x02, channel, 0x0a, 0xf7]


def isPartOfBankDump(message):
    # See Musician's Manual pages A-5 and A-6 for ESQ-1 all-program header
    return True
##    return (len(message) > 4
##        and message[0] == 0xf0  # Sysex
##        and message[1] == 0x0f  # Ensoniq
##        and message[2] == 0x02  # ESQ-1
##        and message[4] == 0x02  # All Program dump
##        )


def isBankDumpFinished(messages):
    for message in messages:
        if isPartOfBankDump(message):
            return True
    return False


def numberOfBanks():
    return 1


def numberOfPatchesPerBank():
    return 40


def nameFromDump(message):
    # For banks and programs, the 6 characters of the (first) name are encoded right after the header.
    # For banks there is an offset to be calculated for other names. This cannot be done here.
    name = ''
    i = 0
    if len(message) > 22: # 10 nybbles for header plus 12 nybbles for name, with data following.
        while i < 12: # need to deal with little-endian hex order
            a = message[i + 5]
            b = message[i + 6]
            c = a + 16 * b
            name += chr(c)
            i += 2
    return name


def convertToEditBuffer(channel, message):
    if isEditBufferDump(message):
        return message
    raise Exception("This is not an edit buffer - can't be converted")
`

[ESQ-1 Musician's Manual](http://www.buchty.net/ensoniq/files/manuals/ESQ1-MANUAL_TOTAL.pdf)

[SQ-80 Musician's Manual](http://www.buchty.net/ensoniq/files/manuals/ESQm.pdf)