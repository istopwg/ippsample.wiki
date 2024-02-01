# Printing Use Cases and IPP Solutions

This page describes printing related use cases and how the Internet Printing Protocol (IPP) supports those use cases. These use cases may apply equally to 2D and 3D printing.

## Basic Use Cases

### Find A Printer

A Client can find a Printer using discovery protocols, or can be directly pointed at a particular Printer. IPP print services are typically advertised using DNS-SD (DNS Service Discovery) over mDNS (Multicast DNS).

If provided an IP address or hostname, a Client can directly contact that host via IPP to see if it is in fact hosting an IPP print service.

### Validate Printer Reachability and User Access

### Identify a Printer

A Client can help the User identify a particular Printer using the "Identify-Printer" operation to have the Printer perform some action to identify itself (make a noise, flash a light, show a message on its control panel, etc.).

### Get Printer Capabilities

A Client can discover the capabilities of a Printer using the Get-Printer-Attributes operation. A Client can discover a Printer's capabilities by performing multiple Get-Printer-Attributes operations, where each time it provides parameters to limit the scope of the response to only return certain IPP attributes, or to filter its response based on other criteria such as document format, individual user, etc.

### Check Constraints Between Print Options

### Submit a Print Job

### Monitor Job Status

### Cancel a Print Job During Job or Document Creation

### Get Printer Supplies Status

### Error Handling


## Additional Basic Task Use Cases

1. Respond to Printer Authentication Challenge - HTTP Basic or Digest
2. Respond to Printer Authentication Challenge -OAuth 2.0
3. Find a Printer Across Multiple Transports
4. Job History

## User Print Feature Use Cases

1. Media Selection (By Size or Type) - Available Media Sizes
2. Media Selection (By Size or Type) - All Supported Media Sizes
3. Page Setup - Word Processor or Presentation
4. Page Setup - Web Browser or Spreadsheet
5. Page Layout - Photo App
6. Page Preview
7. Copies
8. Duplex / Two-sided printing
9. Color / Monochrome printing
10. Orientation
11. Margins Override
12. Scaling
13. Finishing and Finishing Preview
14. Constraints - Automatic Resolution
15. Constraints - Resolution Following Approval
16. Job Release - Push Release
17. Job Proof and Suspend
18. Job Storage

