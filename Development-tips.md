LMP uses many standard windows libraries that KSP does not include for example:
- System.Data
- System.Runtime.Serialization
- System.Threading
- System.Transactions

KSP will require them upon start so in this case, install Unity 5.4.0p4 and pick the correct dlls from there and copy them to External/Dependencies

Usually the folder to pick the dlls in unity is: `C:\Program Files\Unity\Editor\Data\Mono\lib\mono\unity`

-----

If you want to see an example of how a new system can be added (in this case for syncing facilities between clients, check [this](../../commit/2adb3984e48559b1771103b674fd99e5d8b05d78) commit