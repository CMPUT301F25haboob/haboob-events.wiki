# Bug Log

| Field        | Details                                                                                                                                                                                                                                                                          |
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Issue**    | Creating a dummy event didn't seem to be pushing to Firestore.                                                                                                                                                                                                                   |
| **Notes**    | The emulator can “push” to a local Firestore cache even without internet. Logs may show that events are being “received,” but they are only being stored locally, not uploaded to the real Firestore database.                                                                  |
| **Cause**    | The Android emulator lost internet connectivity. Enabling airplane mode for 5 seconds and turning it back off restored the connection. Once reconnected, new events properly appeared in the Firestore console.                                                                  |
| **Author:**    | David T, on Nov 8th, 2025                                                               |

