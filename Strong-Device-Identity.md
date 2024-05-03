# Use Cases

## USE CASE 1: Robustly validate the provenance of a device (printer, etc.) discovered on a LAN

### Positive Case

Vicky goes to work, sits down at an available hot desk, and connects her laptop to the office LAN Wi-Fi network. She switches windows to a presentation she's working on, and clicks "File" >>> "Print", and looks at the available printers. Her laptop's print system discovers an IPP print service, validates that it is hosted on a physical printer with a known provenance and is in a healthy state, and offers that printer as a selection with a badge indicating that it is verified safe. It also offers a link to 

## USE CASE 2: Establish trust with printer discovered on LAN

Vicky chooses the printer from USE CASE 1 and clicks "Print". 

## USE CASE 3: Correlate / validate identity of a printer discovered on the LAN with printer found via some other listing service (e.g., LDAP, cloud print server, Wi-Fi Direct, etc.)

## USE CASE 4: Validate that the software running on a device has not been tampered with by a third party malicious actor, using a Client connected to the device via a LAN

# Requirements

These are the requirements that satisfy the above use cases

1. Device Identification
  a. Incorruptible - it lives in a hardened read-only location and is immutable
  b. Verifiable - 

2. Device Health Assessment

3. ???

# Technology Candidates

TBD