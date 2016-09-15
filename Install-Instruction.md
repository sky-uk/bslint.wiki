#Installing via pip3


The package is published on pip3, so to install just follow the following instructions:
1. Ensure you've got Python3 on your machine (https://www.python.org/downloads/ , running python3 -V in your terminal will tell you if you've got Python 3 installed)

2. Type `pip3 install bslint`. Optionally you can type `pip3 install bslint --upgrade` if you already have bslint and just want to upgrade it to the latest version. 

3. If this the first time you're installing bslint then you will need to type `pip3 install pyenchant`. 
4. From the terminal, go to the directory where your bright script project is and type `bslint`

##Basic Options

You can run `bslint` in multiple ways:
* `bslint` -> Executes on the current directory and all subfolders
* `bslint <folder_path>` -> Executes on the specified directory
* `bslint <file_path>` -> Executes only on the specific file

##Advanced Options

You can create a .bslintrc file, that MUST be in the same folder as your manifest file. In this file you can specify specific directories you want to ignore each time and override the default styling rules checks. 

```json
{
    "ignore":
        ["components", "src/subfolder_name"]
}
```