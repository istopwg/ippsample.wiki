This page discusses the IPP model for firmware updates as described in:

- [PWG 5100.22-2025: IPP System System v1.1 (SYSTEM)](https://ftp.pwg.org/pub/pwg/candidates/cs-ippsystem11-20250328-5100.22.pdf) - Published Candidate Standard
- [IPP Firmware Update Extensions v1.0 (FWUPDATE)](https://ftp.pwg.org/pub/pwg/ipp/wd/wd-ippfwupdate10-20260814.pdf) - *Prototype Draft*

The goal of this page is to discuss changes to both documents to normalize how firmware updates are modeled for IPP.


Firmware Update Model(s)
------------------------

The SYSTEM spec models firmware updates as Resource objects of type 'executable-firmware'.  To install new firmware, you create a Resource object with the Create-Resource operation, send the new firmware file/image using the Send-Resource-Data operation, and install it using the Install-Resource operation.  FWUPDATE calls this a Directed Firmware Update, and a Client can monitor the progress of the update using Get-Resource-Attributes requests.

The FWUPDATE spec models firmware updates as abstract firmware files with associated metadata that are retrieved from one or more firmware repositories.  New firmware is discovered either automatically by the Printer or manually by the Client using the Check-For-New-Printer-Firmware operation, with attributes and "printer-state-reasons" keywords that allow a Client to discover whether there is new firmware to install.  New firmware can be installed autonomously by the Printer or manually by the Client using the Update-New-Printer-Firmware operation.  Additional "printer-state-reasons" keywords provide hints to the Client about the current phase/state of the update.

The following tables show the corresponding SYSTEM and FWUPDATE firmware update state information:

SYSTEM "resource-state/-reasons"        | FWUPDATE "printer-state-reasons"
--------------------------------------- | --------------------------------------
'3' (pending)                           | 'new-firmware-available'
'3' + 'resource-incoming'               | 'new-firmware-acquisition-in-progress'
'4' (available)                         | 'new-firmware-acquisition-success'
'4' + 'install-requested'               | 'firmware-update-in-progress' + 'new-firmware-XXX-in-progress'
'5' (installed)                         | 'firmware-update-success' + 'new-firmware-XXX-success'
'6' (canceled)                          | N/A
'7' (aborted)                           | 'firmware-update-failure' + 'new-firmware-XXX-failure'
'7' + 'digital-signature-XXX'           | 'new-firmware-validation-failure'
N/A                                     | 'firmware-repository-access-error'
N/A                                     | 'firmware-repository-unreachable'

SYSTEM Resource Attributes              | FWUPDATE Printer Attributes
--------------------------------------- | --------------------------------------
"date-time-at-XXX"                      | N/A
"resource-data-uri"                     | N/A
"resource-format"                       | N/A
"resource-id"                           | N/A
"resource-info"                         | "printer-new-firmware-info-uri" (semantically equivalent)
"resource-name" (single value)          | "printer-new-firmware-name"
"resource-k-octets"                     | "printer-new-firmware-k-octets"
"resource-natural-language"             | N/A
"resource-patches" (single value)       | "printer-new-firmware-patches"
"resource-signature"                    | N/A
"resource-state"                        | See previous table
"resource-state-message"                | N/A
"resource-state-reasons"                | See previous table
"resource-string-version" (single value)| "printer-new-firmware-string-version"
"resource-type"                         | Assumed to be 'executable-firmware'
"resource-use-count"                    | N/A
"resource-uuid"                         | N/A
"resource-version" (single value)       | "printer-new-firmware-version"
"time-at-XXX"                           | N/A


Missing Information
-------------------

FWUPDATE is planning on adding a Printer Status attribute with the syntax "integer(0:MAX)" that reports the estimated number of seconds that a Printer will be inaccessible while performing a firmware update (rebooting, etc.)  Several names have been proposed:

- "printer-new-firmware-restart-duration" (Smith)
- "printer-new-firmware-restart-delay" (Ira)
- "printer-new-firmware-update-time" or "printer-new-firmware-restart-time" (Mike)

The corresponding Resource Status attribute for a future SYSTEM update could then be "resource-restart-time".

Smith also noticed we do not have a "printer-state-reasons" or "system-state-reasons" keyword that indicates that the Printer or System is/will soon be restarting, and Mike has proposed adding a 'restarting' keyword for this purpose.  Presumably a Client would see this immediately prior to the Printer/System doing its restart, either from a Get-Printer/System-Attributes response or via a notification event in a Get-Notifications response.


Proposed Changes to FWUPDATE
----------------------------

### First Revision

For FWUPDATE, simplify the "printer-state-reasons" keywords to the following list:

- 'firmware-repository-access-error': Unable to access the configured firmware repository (permissions/server-side issue)
- 'firmware-repository-unreachable': Unable to connect to the configured firmware repository
- 'firmware-update-acquisition-failed': Unable to download new firmware
- 'firmware-update-acquisition-in-progress': Downloading new firmware
- 'firmware-update-activation-failed': Unable to activate new firmware
- 'firmware-update-activation-in-progress': Activation in progress (might be paired with 'restarting')
- 'firmware-update-available': New firmware is available
- 'firmware-update-delay-until-specified': The "delay-update-until" operation attribute was specified
- 'firmware-update-failed': The most recent firmware update has failed (might be paired with other 'xxx-failed' keywords)
- 'firmware-update-in-progress': A firmware update is in progress (might be paired with other 'xxx-in-progress' keywords)
- 'firmware-update-installation-failed': Unable to install new firmware
- 'firmware-update-installation-in-progress': Installing new firmware
- 'firmware-update-pending': New firmware is scheduled to be installed
- 'firmware-update-requested': New firmware has been requested to be installed
- 'firmware-update-successful': Firmware has been updated successfully
- 'firmware-update-validation-failed': Unable to validate new firmware
- 'firmware-update-validation-in-progress': Validating new firmware
- 'restarting': Printer is/about to restart and will not be accessible for a period of time.

This uses a common "firmware-update" prefix instead of "new-firmware-update" and eliminates the "cleanup" and "recovery" values which are both implementation-specific and probably unnecessary details - all the Client cares about is "the Printer did this work for the firmware update".  Also, failed cleanup/recovery isn't actionable by the Client.

Also add a "printer-new-firmware-restart-time (integer(0:MAX))" Printer Status attribute that provides the estimated number of seconds that the Printer will be inaccessible when installing/activating new firmware.

### Second Revision

From state diagram analysis, firmware update states occur in three groups, "pre-update", "in-update", and "post-update". The list can be simplified to the following:

- 'firmware-repository-access-error': Unable to access the configured firmware repository (permissions/server-side issue)
- 'firmware-repository-unreachable': Unable to connect to the configured firmware repository
- 'firmware-update-available': New firmware is available (sticky as long as there is new firmware available)
- 'firmware-update-pending': A firmware update has been scheduled and/or requested (sticky until processing, successful, or failed)
- 'firmware-update-processing': The Printer has started doing the firmware update (sticky until successful or failed)
  - 'firmware-update-acquiring': The Printer is acquiring new firmware
  - 'firmware-update-acquisition-failed': The Printer failed to acquire new firmware
  - 'firmware-update-validating': The Printer is validating new firmware
  - 'firmware-update-validation-failed': The Printer failed to validate new firmware
  - 'firmware-update-installing': The Printer is installing new firmware
  - 'firmware-update-installation-failed': The Printer failed to install new firmware
  - 'firmware-update-activating': The Printer is activating new firmware
  - 'firmware-update-activation-failed': The Printer failed to activate new firmware
  - 'firmware-update-aborting': Aborting a firmware update (vs. 'cleanup-in-progress')
- 'firmware-update-failed'/'firmware-update-aborted': The most recent firmware update failed
- 'firmware-update-successful/'firmware-update-completed'': The most recent firmware update succeeded

The sub-states for 'firmware-update-processing' can be RECOMMENDED or CONDITIONALLY REQUIRED, so that printers that don't implement some of the substates can leave them out. The aborted/completed naming is Job-inspired.

We can drop 'firmware-update-delay-until-specified' as we have the Printer Status attribute providing the value anyways.

Separately there is:

- 'restarting': The Printer is restarting

which often is needed for firmware updates (sometimes multiple times) but is also used in other IPP situations (e.g. Restart-Printer operations). It can be RECOMMENDED or CONDITIONALLY REQUIRED so that printers that don't need it don't need to support it. 

Mermaid state diagram:

```mermaid

%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'trebuchet ms, verdana, arial, sans-serif',
    'primaryColor': '#d5e681',
    'primaryTextColor': '#000000',
    'primaryBorderColor': '#5499C7',
    'lineColor': '#c7545a',
    'stateBkg': '#ffffff',
    'stateBorder': '#5499C7'
  },
  'state': {'htmlLabels': false},
  'flowchart': {'htmlLabels': false}
}}%%
stateDiagram-v2
    state "Firmware Update Available" as Available
    Available : 'firmware-update-available'

    state "Firmware Update Pending" as Pending
    Pending : 'firmware-update-pending'

    state "Firmware Update In Progress ('firmware-update-processing')" as InProgress {
        state "Acquisition Phase" as Acquisition
        Acquisition : 'firmware-update-acquiring'

        state "Validation Phase" as Validation
        Validation : 'firmware-update-validating'

        state "Installation Phase" as Installation
        Installation : 'firmware-update-installing'

        state "Activation Phase" as Activation
        Activation : 'firmware-update-activating'

        state "Acquisition Failed" as AcquisitionFailed
        AcquisitionFailed : 'firmware-update-acquisition-failed'

        state "Validation Failed" as ValidationFailed
        ValidationFailed : 'firmware-update-validation-failed'

        state "Installation Failed" as InstallationFailed
        InstallationFailed : 'firmware-update-installation-failed'

        state "Activation Failed" as ActivationFailed
        ActivationFailed : 'firmware-update-activation-failed'

        state "Cleanup Phase" as Cleanup
        Cleanup : 'firmware-update-aborting'

        state "Printer Restarting" as Restarting
        Restarting : 'restarting'

        Acquisition        --> Validation
        Acquisition        --> AcquisitionFailed
        AcquisitionFailed  --> Cleanup

        Validation         --> Installation
        Validation         --> ValidationFailed
        ValidationFailed   --> Cleanup

        Installation       --> Activation
        Installation       --> InstallationFailed
        InstallationFailed --> Cleanup

        Activation         --> Restarting
        Activation         --> ActivationFailed
        ActivationFailed   --> Cleanup
    }

    state "Firmware Update Aborted" as Aborted
    Aborted : 'firmware-update-aborted'

    state "Firmware Update Completed" as Completed
    Completed : 'firmware-update-completed'

    Available --> Pending
    Pending --> InProgress
    Cleanup --> Aborted
    Activation --> Completed: .
    Restarting --> Completed

    classDef normal fill:#d5e681,stroke:#5499C7,color:#1B2631
    classDef error fill:#c7545a,stroke:#CA6F1E,color:#ffffff

    class Available,Pending,Acquisition,Validation,Installation,Activation,Restarting,Completed normal
    class Cleanup,Aborted error

```

Proposed Changes to SYSTEM
--------------------------

For SYSTEM, adopt the terminology/model from FWUPDATE and add (applicable) new "resource-state-reasons" keywords to correspond to the "printer-state-reasons" from FWUPDATE to reflect intermediate/terminating state for the Install-Resource operation, e.g.:

- 'activation-failed': Unable to activate new firmware
- 'activation-in-progress': Activation in progress (might be paired with 'restarting')
- 'installation-failed': Unable to install new firmware
- 'installation-in-progress': Installing new firmware
- 'validation-failed': Unable to validate new firmware
- 'validation-in-progress': Validating new firmware

Also add a "resource-restart-time (integer(0:MAX))" Resource Status attribute that provides the estimated number of seconds that the Printer/System will be inaccessible when installing/activating the resource.
