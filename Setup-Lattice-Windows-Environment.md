Environment and Tools
=====================

These instructions are for BOTH a developer at their desk, AND the windows jenkins builds. This article covers additional steps for Lattice Diamond that you will need to run our testbench code.

Download
========

-   Lattice Diamond 3.9 (This article has paths assuming 3.9)
-   Powershell (Not needed on Windows 10)
    -   <https://www.microsoft.com/en-us/download/details.aspx?id=17851> (dotnet 4.0)
    -   <https://www.microsoft.com/en-us/download/details.aspx?id=34595> (select both x64 files)
-   Cygwin
    -   <https://cygwin.com/install.html>
-   Python 3.x for windows (32 bit)
    -   <https://www.python.org/downloads/>

Install Software
================

Follow these instructions: <https://superguppy.siglabs.com/wiki/Install_Cygwin>

Install Python
==============

During the install, use the default options. check the box to add the path

Set Windows System Path
=======================

After powershell AND Lattice Diamond are installed, you need to append to the Windows system path (not user)

``` bash
C:\lscc\diamond\3.10_x64\active-hdl\BIN;C:\lscc\diamond\3.10_x64\bin\nt64;
```

Set PowerShell Execution Permission
===================================

Launch Powershell as admin (Right click on icon and choose **Run as administrator**). Run run this command:

    Set-ExecutionPolicy RemoteSigned

Press **Y** and then enter to confirm. If the command prompt returns directly, it was successful. If it returns a bunch of red text it failed. Close the admin powershell.

Try a Powershell test
=====================

Open powershell. Run:

    cd C:\FPGA\ip-library\ldpc_encoder\sim
    ./go.ps1

Set the Cygwin path
===================

-   Right click My Computer -&gt; Properties -&gt; Advanced system settings -&gt; Environment Variables
-   Click 'New' under “System variables”
    -   Variable name: **ACTIVEHDLBIN**
    -   Variable value: **C:\\lscc\\diamond\\3.10_x64\\active-hdl\\BIN**

**Do not put a ; at the end of the Path**

Try a Cygwin test
=================

Open cygwin. Run:

    cd /cygdrive/c/FPGA/ip-library/graviton_ti_cfg/sim/
    ./sim.sh

Setup Python
============

From a normal windows cmd terminal, run:

``` bash
pip install numpy matplotlib
```

See Also
========

-   Powershell on other versions of Windows: <https://msdn.microsoft.com/en-us/powershell/scripting/setup/installing-windows-powershell>
-   Disable MSI Under Windows server 2012 (Required for Python) <http://serverfault.com/questions/580972/why-is-this-preventing-me-installing-an-msi-the-system-administrator-has-set-po/682770#682770>

<Category:Guides> <Category:FPGA>