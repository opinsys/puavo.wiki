# HowTo: Install Puavo Bootserver

*NOTE: THIS DOCUMENT IS A DRAFT AND DOES NOT DESCRIBE THE CURRENT PRACTICE.*

This document describes how to install Puavo Bootserver.

## Requirements

- The host has two ethernet interfaces, one connected to internet
  (`eth0`), the other to a local network (`eth1`).

- The host is a standard Ubuntu server installation.

## Overview

1. Run `wget http://archive.puavo.org/puavo-bootserver-install.deb`.

1. Run `sudo dpkg -i puavo-bootserver-install.deb`.

1. Run `sudo puavo-bootserver-install`.

1. Installation has finished and the host is a fully functional Puavo
   Bootserver.

## Details

1. Run `wget http://archive.puavo.org/puavo-bootserver-install.deb`.

   Package `puavo-bootserver-install` does not have any dependencies
   other than what would already be satisfied by a minimal Ubuntu server
   installation.

1. Run `sudo dpkg -i puavo-bootserver-install.deb`.

1. Run `sudo puavo-bootserver-install`.

   1. Check the latest Puavo release and add corresponding APT
      sources.

   1. Install `puavo-bootserver` package.

      1. Register to Puavo.

         Get organization and bootserver specific configuration from
         Puavo:

         - Additional APT sources and their priorities.

         - Additional packages.

         - Additional `/etc/hosts`: all names not in a public DNS needs
           to be conveyed from Puavo to `/etc/hosts`.

         - Puavo VPN gateways, Puavo Backup servers, Puavo Log servers,
           etc.

         - PuavoOS release series.

      1. Update and configure.

         All vendor-specific configurations are received from
         Puavo. They could include new package sources, which could
         include new packages, which could augment the update, but in
         the end, everything works through the standard Puavo Bootserver
         interface.

         - Install all required packages.

         - Configure with Puppet.

1. Installation has finished and the host is a fully functional Puavo
   Bootserver.
