# Copyright Notice

ESnet SmartNIC Copyright (c) 2022, The Regents of the University of
California, through Lawrence Berkeley National Laboratory (subject to
receipt of any required approvals from the U.S. Dept. of Energy),
12574861 Canada Inc., Malleable Networks Inc., and Apical Networks, Inc.
All rights reserved.

If you have questions about your rights to use or distribute this software,
please contact Berkeley Lab's Intellectual Property Office at
IPO@lbl.gov.

NOTICE.  This Software was developed under funding from the U.S. Department
of Energy and the U.S. Government consequently retains certain rights.  As
such, the U.S. Government has been granted for itself and others acting on
its behalf a paid-up, nonexclusive, irrevocable, worldwide license in the
Software to reproduce, distribute copies to the public, prepare derivative
works, and perform publicly and display publicly, and to permit others to do so.


# Support

The ESnet SmartNIC platform is made available in the hope that it will
be useful to the networking community. Users should note that it is
made available on an "as-is" basis, and should not expect any
technical support or other assistance with building or using this
software. For more information, please refer to the LICENSE.md file in
each of the source code repositories.

The developers of the ESnet SmartNIC platform can be reached by email
at smartnic@es.net.


Download the Xilinx Labtools Installer
--------------------------------------

* Open a web browser to this page: https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2026-2.html
* Under the `Vivado Lab Solutions - 2026.2 - Nov 16, 2026` section
  * Download `Vivado 2026.2: Lab Edition - SFD (supports all OS)`
  * Save the file as exactly: `Vivado_Lab_2026.2_1109_1430.tar`
* Move the file into the `vivado-installer` directory in this repo

Verify that you have the downloaded files all in the right places
-----------------------------------------------------------------

This is a map of where the downloaded files should be placed
```
$ tree
.
├── Dockerfile
├── entrypoint.sh
├── LICENSE.md
├── patches
│   └── vivado-2026.2-postinstall.patch
├── README.md
└── vivado-installer
    ├── install_config_lab.2026.2.txt
    └── Vivado_Lab_2026.2_1109_1430.tar                 <------- put the installer here
```

Building the xilinx-labtools container
--------------------------------------

```
docker build --pull -t xilinx-labtools-docker:${USER}-dev .
docker image ls
```

You should see an image called `xilinx-labtools-docker` with tag `${USER}-dev`.
