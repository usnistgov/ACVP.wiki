The [CAVP FAQ Document](https://csrc.nist.gov/csrc/media/projects/cryptographic-algorithm-validation-program/documents/cavpfaq.pdf) in section GEN.12 outlines the requirements for specifying implementations and operating environments on validations which required testing in a simulator.

The requirement that the implementation be of type "firmware" still stands and is straightforward on ACVTS.

However, in the era of the ACVTS, some clarification of the OE requirement appears necessary.  As such, please use the following format for specifying the operating environment when a simulator was used in testing.

```json
{
    "name": "Sample Hardware Simulator ABC",
    "dependencies": [
        {
            "name": "Sample Hardware Simulator ABC ",
            "type": "Firmware",
            "description": "A short description of the Sample Hardware Simulator ABC"
        }
    ]
}
```