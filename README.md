# Lightspeed HDL

Lightspeed HDL is a Visual Studio Code extension for HDL and FPGA work. It adds highlighting, navigation, snippets, formatting, and viewers for common vendor files.

This repository is the public home for documentation and issue tracking. The extension source code is not published here.

## Install

1. Open Extensions in VS Code
2. Search for **Lightspeed HDL**
3. Install the extension published by **CFOGE LOGIC**

Marketplace listing: [cfogelogic.lightspeed-hdl](https://marketplace.visualstudio.com/items?itemName=cfogelogic.lightspeed-hdl)

Requires VS Code 1.97 or later.

## Features

- Syntax highlighting for VHDL, Verilog, SystemVerilog, TL-Verilog, Bluespec, Tcl, XDC/SDC, UCF, LDC, PDC, log, and report files
- Outline view and **Copy as Instance**
- Hover and go to definition for VHDL, Verilog, and SystemVerilog
- Snippets and glossary, including Xilinx interface, primitive, and IP completions
- Formatter for VHDL, Verilog, and SystemVerilog
- Viewers for `.xci`, `.coe`, `.bit`, and `.ltx`
- Optional CSV table viewer via **Reopen Editor With...**
- HDL helper commands for number conversion, bit math, clocks, sequences, a calculator, file headers, and MD5 hashes

## Usage

- Open a VHDL, Verilog, or SystemVerilog file to use hover, go to definition, outline, and formatting
- Run **Lightspeed HDL: Open Lightspeed HDL Settings** to enable or disable snippets and viewers
- Use the Command Palette and search for **Lightspeed HDL** or **HDL:** to find helper commands
- Open `.xci`, `.coe`, `.bit`, or `.ltx` files to use the built-in viewers
- For a `.csv` file, choose **Reopen Editor With...** → **CSV Editor**

## Support

Please use [GitHub Issues](https://github.com/catfullofghosts/LIGHTSPEED_HDL_VS_CODE/issues) for:

- bug reports
- feature requests
- documentation problems

Include your VS Code version, operating system, Lightspeed HDL version, and a small example file when reporting a bug.

## License

Lightspeed HDL is proprietary software from CFOGE LOGIC. Installation and use of the official extension are allowed under the license shipped with the extension. The source code is not open source.

Third-party snippets, grammars, and the icon remain under their own licenses.
