PWG 5100.12-2015: IPP 2.0, 2.1, and 2.2
=======================================

History:

- PWG 5100.10-2009: Internet Printing Protocol Version 2.0 (IPP/2.0) (Candidate Standard): Defined protocol versions 2.0 and 2.1
- PWG 5100.12-2011: Internet Printing Protocol Version 2.0 Second Edition (IPP/2.0 SE) (Candidate Standard): Added protocol version 2.2
- PWG 5100.12-2015: IPP 2.0, 2.1, and 2.2 (Standard): IPP/2.0 promoted to full standard.

Most of the specifications this standard depends on have changed.  Some key elements of Enterprise (2.1) and Production (2.2) have also changed, particularly with respect to core features such as proof print and job storage.  And IPP Everywhere has largely supplanted the bar set for the base 2.0 conformance level.

The goals for an updated PWG 5100.12 are:

1. Normalize the document version.  Each document has used the name "ipp20" which doesn't match the file naming policy for the PWG.  Because this will be the third update to 2.0, working drafts should be named "wd-ipp23-yyyymmdd[-rev].ext".

2. Retitle the document, proposed as "Internet Printing Protocol/2.0: Fourth Edition" to be closer to the original and consistent with the STD92 "Internet Printing Protocol/1.1: Subtitle" format.

3. Keep the IPP/2.0 conformance level as-is - IPP/1.1 + collections (which are part of STD92 now) and MSN2

4. Redefine the IPP/2.1 conformance level as Enterprise Printers that SHOULD conform to EPX 2.0

5. Redefine the IPP/2.2 conformance level as Production Printers that SHOULD conform to PPX 2.0

6. Provide non-normative references to NODRIVER 2.0 (for ipp-features-supported) and text that explains that the old hammer of IPP version is no longer used to identify major features.
