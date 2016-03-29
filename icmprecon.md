# ICMP Reconnaissance Tool

The goal of ```icmp_recon.rb``` is to carry out some basic ICMP ping sweeps across ranges of hosts and provide a summary view suitable for adapting into a security test report 

## Requirements

You can install the dependent gems using ```bundle install``` in the TestingScripts directory or you can install them manually.  This script depends on ```nmap-parser``` , ```rubyXL``` if you use the Excel reporting option, ```builder``` if you use HTML reporting and ```rtf``` if you use RTF reporting.  The script also requires access to nmap to run the scans.  

## Input

The input for this is a file containing ranges to scan.  the ranges can be in any format that nmap will accept.

## Output

There are a number of different formats available for the output.  csv is just plain text (rather obviously), the HTML, RTF and Excel outputs

## Usage

