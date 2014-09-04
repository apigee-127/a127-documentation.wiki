# Installation

Installation of `apigee-127` is done either through npm or by cloning and linking the code from GitHub.  This document covers the installation details for installing from npm.

## Installation from npm

The `apigee-127` module and its dependencies are designed for Node.js and is available through npm using the following command:

```bash
npm install -g apigee-127
```

> NOTE: The `-g` option automatically places the `a127` command-line commands in you PATH. If you do not use `-g`, then you need to add the `apigee-127/bin `directory to your PATH manually. 
> 
> Typically, the `-g` option places modules in: `/usr/local/lib/node_modules/apigee-127` on *nix-based machines.

## Location of files

Apigee-127 places most of its files that it depends on at a global level in `~/.a127`.  This includes an `accounts` file that has details about the configured accounts and an optional `usergrid` directory if you choose to download and use Usergrid through the `a127` command line.

## Dependencies

Here are the primary dependencies of relevant modules:
* `swagger-tools`: [package.json](https://github.com/apigee-127/swagger-tools/blob/master/package.json)
* `a127-magic`: [package.json](https://github.com/apigee-127/magic/blob/master/package.json)
* `a127` CLI: [package.json](https://github.com/apigee-127/a127/blob/master/package.json)
* `volos`: [package.json](https://github.com/apigee-127/volos/blob/master/package.json)
