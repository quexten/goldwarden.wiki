[WIP]

The threat model considers passive attackers against disk and memory, and very *simple* active attackers.

To prevent credential access from a copy of the filesystem, any config files are encrypted. The encryption key is derived from the pin using argon2 with a comparatively high config, such that is is prohibitively expensive to crack on consumer hardware (and, depending on the pin, even on non-consumer hardware clusters).

To prevent memory dumps, all encryption keys are stored in memguard enclaves, which use OS features and constantly rotating encryption to make memory dumps non-trivial. For more details on this scheme and the security implications, please visit the memguard wiki.

Furthermore, operating system features are used to prevent attaching debuggers, or dumping memory.

**This does not protect against active attackers, especially if they are root users**

For simple active attackers, biometric / pin access for credentials prevents easily dumping the vault / using the credentials.