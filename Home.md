PARSEC
======

Parse, Analyse, and Report on Solaris Explorer Configuration

Introduction
------------

A ruby script to parse a Sun Oracle Solaris explorer file and extract information.
There is some reporting capability being built into the script.

Some of the features included:

- Map IO paths and disk
- Determine part numbers where possible
- Report on firmware versions
- Security checks for defaults and kernel parameters
- Mask customer information, WWNs, etc

License
-------

This software is licensed as CC-BA (Creative Commons By Attrbution)

http://creativecommons.org/licenses/by/4.0/legalcode

Documentation
-------------

- [Usage](2.-Usage)

Examples
--------

- [Memory](4.1-Memory)
- [IO](4.2-IO)
- [Host](4.3-Host)
- [CPU](4.4-CPU)
- [LDoms](4.5-LDoms)

Requirements
------------

Available firmware information gathered using oort:

- [oort](https://github.com/lateralblast/oort)

Available firmware information files created using oort:

- [Firmware](5.-Firmware)
