## General

Most operating environments will generally be of the format "A on B" in which A is an operating system and B is a processor.  For example, "Windows 10 Professional (64 bit) on Intel Core i7-4790k".

In these cases, the dependencies should be two in number: one of type "OS" or "Operating System" and one of type "Processor" or "CPU".  The dependency fields are free-form, and as such, can be whatever most correctly describes the operating environment in which testing occurred.  But these above are the most common.

For example, an operating environment named "Windows 10 Professional (64 bit) on Intel Core i7-4790k" would be defined in the raw JSON as follows:

```json
[
    {"acvVersion": "{acvp-version}"},
    {
        "name": "Windows 10 Professional (64 bit) on Intel Core i7-4790k",
        "dependencyUrls": [
            {
                "type": "Operating System",
                "name": "Windows 10 Professional (64 bit)",
                "description": "<A short description, if applicable>"
            },
            {
                "type": "Processor",
                "name": "Intel Core i7-4790k",
                "description": "<A short description, if applicable>"
            }
        ]
    }
]
```

Also, please note, if another piece of software runs between the implementation under test and the operating system, perhaps something like OpenSSL or Windows .NET, it is entirely reasonable to continue the "A on B on C" construction as long as needed.  For example, "Windows .NET Core 3.0 on Windows 10 Professional (64 bit) on Intel i7-4790k".  The above JSON structure would be extended likewise, adding one more dependency of type "Software".

This general concept is how all operating environments should be defined.  Always think "A on B".  And remember, the implementation under test should never appear in the operating environment.  That should always be a separate implementation object.

## Dependency Data

Dependencies are the lowest level of metadata object and have the greatest level of freedom in their definition.  While the fields within a dependency are free-from and can include or exclude whatever a user wishes, there is one important best practice to remember: dependencies should always contain at least a "name" and "type".  A "description" is also commonplace but not as critical.  Please see JSON sample in the above section for a sample dependency object format.

## Special Case: Firmware implementation running directly on a processor

Often, there is no traditional operating system between a software and its processor.  In these cases, the same logic applies, simply without the operating system.  As such, in cases of firmware running directly on hardware, the operating environment contains only one dependency.  For example:

```json
[
    {"acvVersion": "{acvp-version}"},
    {
        "name": "ACME CPU 1234",
        "dependencyUrls": [
            {
                "type": "Processor",
                "name": "ACME CPU 1234",
                "description": "<A short description, if applicable>"
            }
        ]
    }
]
```

## Special Case: Simulators

The [CAVP FAQ Document](https://csrc.nist.gov/csrc/media/projects/cryptographic-algorithm-validation-program/documents/cavpfaq.pdf) in section GEN.12 outlines the requirements for specifying implementations and operating environments on validations which required testing in a simulator.

The requirement that the implementation be of type "Firmware" still stands and is straightforward on ACVTS.

Regarding the OE, please use the following format for specifying the operating environment when a simulator was used in testing.

```json
{
    "name": "Sample Hardware Simulator ABC",
    "dependencies": [
        {
            "name": "Sample Hardware Simulator ABC ",
            "type": "Firmware",
            "description": "<A short description, if applicable>"
        }
    ]
}
```

## Special Case: Hardware

In most cases, the OE for hardware implementations should be simply the name of the hardware implementation.  The OE would contain simply one dependency, also named the same thing as the implementation, i.e.:

```json
{
    "name": "Sample Hardware ABC",
    "dependencies": [
        {
            "name": "Sample Hardware ABC ",
            "type": "hardware",
            "description": "<A short description, if applicable>"
        }
    ]
}
```

While this may initially seem duplicative, this data format is requested such that the data in the database is useful, specifically the OE data.  This is especially important in light of future features which are in development utilizing OE and Dependency data.  Providing filler values like "N/A" not only cause data duplication, but provides no useful inputs for these future feature sets.

NOTE: We are aware that "N/A" is an allowed value per past CAVP FAQ documentation.  If requested, certification of hardware implementations using that value can be allowed to occur until the FAW is updated formally.  However, users are encouraged to avoid that when possible, utilizing the above pattern for OE data.