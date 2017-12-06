LMP uses many standard windows libraries that KSP does not include for example:
- System.Data
- System.Runtime.Serialization
- System.Threading
- System.Transactions

KSP will require them upon start so in this case, install Unity 5.4.0p4 and pick the correct dlls from there and copy them to External/Dependencies

Usually the folder to pick the dlls in unity is: `C:\Program Files\Unity\Editor\Data\Mono\lib\mono\unity`
