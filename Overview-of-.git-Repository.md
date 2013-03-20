# Overview of .git Repository

## Branches

A majority of the development occurs in the "["dev" branch](https://github.com/cmlh/Maltego-Facebook/tree/dev)" with stable releases being merged into the "master" branch as shown in the [GitHub Network Graph](https://github.com/cmlh/Maltego-Facebook/network).

## Tags

### latest

Latest release in the "master" branch

### stable

Latest "stable" release in the "dev" branch

### vx.x.x

.git repository for a specific vx.x.x release

## Directories/Folders

### ./Graph

Example Maltego Graph(s) of each Local Transform for Facebook.

### ./Entities

Maltego Entities that are to be imported are .mtz files.

The Entities.csv file is the tracking spreadsheet of the configuration of each imported Maltego Entity. 

### ./Local_Transforms

./Local_Transforms/etc is the configuration common to all Maltego Local Transforms.

### ./Build

Various shell scripts used to bundle each release, which are subsequently transferred to ./Releases.

### ./Releases

Available for download from Google Code at [OSINT](https://code.google.com/p/osint/downloads/list?can=2&q=Facebook) and [Maltego](https://code.google.com/p/maltego/downloads/list?can=2&q=Facebook)