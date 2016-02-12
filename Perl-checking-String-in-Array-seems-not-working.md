Testing perl module `snmpttNms`. The sample trap is stored in `/usr/cad/AcServer/spool/sample` folder. Run program `/usr/cad/AcServer/run/2-SNMP-Processor.sh`, it will read trap files from folder `/usr/cad/AcServer/spool/snmptt`, if found the trap is match with stored trap OIDs, will create a record in database and convert output file into folder `/usr/cad/NmsDispatcher/trapspool` folder.

But the problem is when copy trap file `#snmptt-trap-1242640074719878` to the `snmptt` spool folder, the snmpttNms shows error message **"Exact match of trap NOT found in EVENT hash table"**.

In perl script `snmpttNms`, the checking is in line 3588:

`if (exists $event{"$receivedtrap"})`

If use actual String ".1.3.6.1.4.1.11.2.17.1.0.58916872" to replace $receivedtrap, the condition will pass.

After waste a lot of time, finally found the problem is the file `#snmptt-trap-1242640074719878` is not in Unix format but in Dos format. So us vi to set it as Unix format `:set ff=unix` then the problem solved.
