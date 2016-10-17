# How to install
phpBB's Extension Skeleton is just like any other extension and is installed into a phpBB board just the same as any other.

> The Extension Skeleton is a tool for extension developers. As such, it is intended to be installed in a phpBB board used for offline/local development of extensions. It is not necessarily intended to be installed on live/production web sites.

## Requirements
- A phpBB board, version 3.1.4 or newer or 3.2.0-b3 or newer.
- PHP version 5.3.9 or newer.
- PHP `ZipArchive` module enabled.

## Installation
- [Download the latest release](https://www.phpbb.com/customise/db/official_tool/ext_skeleton/).
- Unzip and install it to your phpBB `ext/` folder, e.g.: `phpBB/ext/phpbb/skeleton`
- In phpBB, go to "ACP" > "Customise" > "Extensions" and enable "phpBB Skeleton Extension".

# Create an extension (phpBB interface)
The easiest way to use the Extenson Skeleton is from its web-based user interface (UI).

In order to create an extension via the web UI, open the phpBB board you installed it in and visit the "Create skeleton extension" link in the board's navigation bar:

    https://localhost/phpBB/app.php/skeleton

You will be presented with a form where you can enter information about the extension you want to create. Complete the form and submit it.

A packaged ZIP file will begin to download in your browser. Additionally, a copy of it can be found in
`phpBB/store/tmp-ext/`.

Unzip your extension skeleton and begin writing your own code. 📝

> The extension skeleton is based on the ACME Demo extension. As a result, some of its files may have working classes and methods already. These are provided to make the skeleton both functional and educational. You will want to remove any ACME Demo code you do not need from the skeleton and replace it with your own custom code.

# Create an extension (command line interface)
The Extension Skeleton can also accommodate users that prefer working from a Command Line Interface (CLI).

In order to create an extension via the CLI, you need to open a console on your server and `cd` to the root directory of the phpBB board where you installed this extension:

    $ cd ./path/to/phpBB

To create an extension, run:

    $ ./bin/phpbbcli.php extension:create

You will be propmted to enter information about the extension you want to create.

A packaged ZIP file will be download to `phpBB/store/tmp-ext/`.

Unzip your extension skeleton and begin writing your own code. 📝

> The extension skeleton is based on the ACME Demo extension. As a result, some of its files may have working classes and methods already. These are provided to make the skeleton both functional and educational. You will want to remove any ACME Demo code you do not need from the skeleton and replace it with your own custom code.
