<div align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/mozahzah/IECore/raw/master/Resources/IE-Brand-Kit/IE-Logo-Alt-NoBg.png?">
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/mozahzah/IECore/raw/master/Resources/IE-Brand-Kit/IE-Logo-NoBg.png?">
  <img alt="IELogo" width="128">
  </picture>
</div>

<h1 align="center">IE's Development Guidelines</h1>

## License Compliance
All IE projects use the GPL-2.0-only license. The license can be identified using the [SPDX License Identifier](https://spdx.org/licenses/GPL-2.0-only.html) provided by the Linux Foundation.

### License Notice and Author Attribution

Each file in the codebase must include a license notice at the top. The license notice should contain the SPDX identifier and the copyright information in the following format:  

```cpp
// SPDX-License-Identifier: GPL-2.0-only  
// Copyright © Interactive Echoes. All rights reserved.  
// Author: AuthorName 
```

If the file already has a license notice, any contributors must append their name to the **Author** field, separated by a comma. For example:  

```cpp
// Author: PreviousAuthorName, NewAuthorName  
```

## Build System
All IE projects use CMake as the standard meta-build system for their build schemes.

## Project Structure 
IE repos follow established project structure standards, with separate structures for apps and libraries. Refer to [IE's Project Structure Standards](https://github.com/Interactive-Echoes/IE/wiki/IE's-Project-Structure-Standards).

## Coding Standards
IE projects adhere to a unified C++ coding standards. Refer to [IE's C++ Coding Standards](https://github.com/Interactive-Echoes/IE/wiki/IE's-Cpp-Coding-Standards).