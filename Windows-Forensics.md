# Registry forensics

For copying registry hives:
* `reg save hklm\sam c:\sam`
* `reg save hklm\system c:\system`

**RegRipper:** https://github.com/keydet89/RegRipper2.8

**Command examples:** https://resources.infosecinstitute.com/registry-forensics-regripper-command-line-linux/#gref

# Volatility

* **Examples:**

  * identify image: `volatility -f dump.vmem imageinfo`

  * identify connections: `volatility -f dump.vmem --profile=WinXPSP2x86 connections`

  * identify all connections: `volatility -f dump.vmem --profile=WinXPSP2x86 connscan`

  * listing processes: `volatility -f dump.vmem --profile=WinXPSP2x86 pslist`

  * listing processes: `volatility -f dump.vmem --profile=WinXPSP2x86 psscan`

  * retrieving processes hierarchy: `volatility -f dump.vmem --profile=WinXPSP2x86 pstree`

  * scanning cmdline: `volatility -f dump.vmem --profile=WinXPSP2x86 cmdscan`
   
  * dumping process: `volatility -f dump.vmem --profile=WinXPSP2x86 procdump -p 952 --dump-dir /tmp/`
