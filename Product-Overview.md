## Overview

This project was formed from three EOIs submitted to ANDS from UNSW. These were:

The UNSW Analytical Centre's Data Capture across multiple platforms project. This aims to improve data management within the Analytical Centre, which holds many of UNSW's scientific instruments. Researchers can receive training on these instruments, book time on them, and come in to the Centre to use them.

The Membrane Library or Membrane Research Environment (MemRE) project. MemRE is a system for researchers in membrane science to share and re-use experimental data and information on experimental techniques. This project aims to add features to the existing system to make it production-ready.

The Electronic Lab Notebook project. The ELN is an existing system based on using a blog-based system as a replacement for paper lab notebooks. This project aims to add automated data capture to the existing system (ie instruments 'blog' a new entry when they are used).

Users of both MemRE and the ELN make use of some Analytical Centre instruments as well as other instruments. So, one requirement is for MemRE and the ELN to be able to extract data and related metadata from the Analytical Centre's system. This is a major motivation for merging the projects.

Other known duplicated requirements between the systems:

* Exporting collection/party/service metadata to the ANDS ARDC and performing any related national infrastructure tasks (e.g. retrieving researcher identity metadata from Trove?)
* Automated extraction of metadata from instrument file formats
* Large file handling and transfer

## Reuse Potential

ACData is designed to consolidate and extract metadata from a large range of instruments. Its reusable features include:

* Allows adding new instruments and associated file types with custom parser scripts
* Allows a range of ANDS handles to be specified, which ACData will use to assign unique identifiers to various records.
* Supports publishing activity/service/collection metadata to Research Data Australia.
* Supports exporting metadata to MemRE and ELN.
* Supports syncing data from an Aperio server and an NMR FTP server.
* Supports JCAMP-DX visualisation for datasets.