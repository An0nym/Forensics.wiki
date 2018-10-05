# Links

* [SANS Windows Forensics Poster](https://www.sans.org/security-resources/posters/windows-forensic-analysis/170/download)


***

# Registry forensics

For copying registry hives:
* `reg save hklm\sam c:\sam`
* `reg save hklm\system c:\system`

**RegRipper:** https://github.com/keydet89/RegRipper2.8

**Command examples:** https://resources.infosecinstitute.com/registry-forensics-regripper-command-line-linux/#gref
***


# Volatility

* **Docs:**

  * https://github.com/volatilityfoundation/volatility/wiki/Volatility-Usage
  * https://downloads.volatilityfoundation.org/releases/2.4/CheatSheet_v2.4.pdf


* **Examples:**

  * identify image: `volatility -f dump.vmem imageinfo`

  * identify connections (XP): `volatility -f dump.vmem --profile=WinXPSP2x86 connections`

  * identify connections (Others): `volatility -f dump.vmem --profile=Win7SP1x64 netscan`

  * identify all connections: `volatility -f dump.vmem --profile=WinXPSP2x86 connscan`

  * listing processes: `volatility -f dump.vmem --profile=WinXPSP2x86 pslist`

  * listing processes: `volatility -f dump.vmem --profile=WinXPSP2x86 psscan`

  * retrieving processes hierarchy: `volatility -f dump.vmem --profile=WinXPSP2x86 pstree`

  * scanning cmdline: `volatility -f dump.vmem --profile=WinXPSP2x86 cmdscan`
   
  * dumping process: `volatility -f dump.vmem --profile=WinXPSP2x86 procdump -p 952 --dump-dir /tmp/`

  * retrieve IE history: `volatility -f dump.vmem --profile=WinXPSP2x86 iehistory -p 1752`

  * retrieve process handles of type 'file': `volatility -f dump.vmem --profile=Win7SP1x64 handles -p 1760 -t file`
