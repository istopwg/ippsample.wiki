# Overview

Traditional IPP uses the following attributes to describe the desired print quality:

- "print-content-optimize" (type2 keyword): 'auto', 'graphic', 'photo', 'text', and 'text-and-graphic'
- "print-quality" (type2 enum): 'draft', 'normal', and 'high'
- "printer-resolution" (resolution): Horizontal and vertical resolution in dots-per-inch or dots-per-centimeter

IPP 3D replaces "printer-resolution" with "print-accuracy" (collection) with members for the X, Y, and Z accuracy in nanometers.

Some PWG members have asked for greater control/flexibility in order to provide feature parity between their traditional printer driver software and IPP.  Specific features/use cases from the current NODRIVER working draft are:

- Manufacturer-Deployed Print Quality Mode ("X-Magic")
- Administrator-Deployed Print Quality Mode ("Eco-Draft")
- Manufacturer-Deployed Color Transformation Preferences ("Legacy Color Compatibility Mode")
- Administrator-Deployed Color Transformation Preference ("Blueprint Output Mode")
- Print Quality Hints to Influence Printer Color Processing (how to find/group color/quality options)

# IPP Workgroup Consensus

The most recent thinking is to adopt the proposal to replace or augment "print-quality" [STD92] with a new "print-quality-col" similar to the "media" / "media-col" or "finishings" / "finishings-col" design pattern.

## Job Template Attributes

### print-quality-col (collection)
A collection that supplies the requested print quality level.

#### print-quality-template (type2 keyword | name(MAX))
The name of the requested print quality level.

#### smixxx-yyy (syntax)
Vendor extension member attribute named in the "print-quality-attributes-supported" Printer Description attribute.

```
Should this (or any other member) be allowed in the Job Template attribute collection? For what purpose?
```

## Printer Description Attributes

### print-quality-col-database (1setOf collection)
Printer Description attribute that provides a list of Printer's supported "print-quality-col" collections. Each collection includes a number of members describing the particular print quality level. Each collection MUST include "print-quality-template" and "print-quality-percent". A collection MUST be provided for each enum value listed in the Printer's "print-quality-supported" Printer Description attribute [STD92].

#### print-quality-template (type2 keyword | name(MAX))
This member provides a unique name for the "print-quality-col" collection.

#### print-quality-percent (integer(0:100))
This member provides a unique number indicating the relative order of this collection in the set of collections provided by "print-quality-col-database". (Or should "print-quality-col-database" just be required to contain an ordered set of collections?)

#### print-quality-col-supported (1setOf keyword)
This provides a list of supported member attributes of "print-quality-col" collections.

#### print-quality-attributes-supported (1setOf keyword)
This provides a list of other supported Job Template attributes that are included in each collection as members. Examples of possibly relevant attributes:

- printer-resolution
- print-color-mode
- print-content-optimize
- print-rendering-intent


Earlier Discussion
------------------

## Proposals

The following options have been proposed:

- [Extend the "print-quality" enums](#print-quality-enum-proposal) to allow for vendor quality levels below and above the basic three values, along with custom values that may not fall on the same spectrum of print quality choices.

> Issues identified: The proposed value ranges make it difficult for Clients to present understandable UI - the current values allow for a quality slider (draft to best/high) but there is no such relationship for some of the custom values.

- Add a new "print-quality-hints-supported" (1setOf keyword) attribute that lists Job Template attributes that contribute to the print quality.  Some specific guidance and restrictions were placed on the attributes that were allowed. Clients could then group print quality attributes together, including vendor extension attributes, so that the User knows which attributes (options) will affect the output quality.

> Issues identified: Feedback from review of this proposal was to rename it to "print-quality-attributes-supported" and remove the restrictions.

- Add a new "print-quality-percent" (integer(0:100)) attribute that has a clear mapping to/from the existing "print-quality" enum.

> Issues identified: While this supports values below and above the current 'draft' and 'high' quality values, it does not address vendor/printer-specific quality modes that exist outside a simple spectrum or allow those values to be labeled using a vendor-provided non-numerical localized string.

- Add a new "print-quality-col" (collection) attribute that allows for any attribute contributing to the print quality to be specified. [See below](#print-quality-col-proposal) for the complete proposal.

> Issues identified: This proposal has not yet been fully discussed.


"print-quality" Enum Proposal
-----------------------------

| Enum Value | Enum Label | Description                                        |
| ---------- | ---------- | -------------------------------------------------- |
| 3          | draft      | [STD92]                                            |
| 4          | normal     | [STD92]                                            |
| 5          | high       | [STD92]                                            |
| 10         | custom-10  | Lowest custom print quality level                  |
| 11         | custom-11  | Custom print quality level lower that 'custom-12'  |
| 12         | custom-12  | Custom print quality level lower that 'draft'      |
| 16         | custom-16  | Custom print quality level higher than 'high'      |
| 17         | custom-17  | Custom print quality level higher than 'custom-16' |
| 18         | custom-18  | Highest custom print quality level                 |
| 20         | custom-20  | Non-linear custom print quality                    |
| 21         | custom-21  | Non-linear custom print quality                    |
| 22         | custom-22  | Non-linear custom print quality                    |


"print-quality-col" Proposal
----------------------------

Job Template attribute: "print-quality-col" (collection)
Printer Description attributes: "print-quality-col-database" (1setOf collection), "print-quality-col-default" (collection), "print-quality-col-supported" (1setOf keyword), and various "xxx-supported" attributes for each member attribute.

Member attributes:

- "quality-template" (type2 keyword | name(MAX)): REQUIRED name of the print quality level. 'draft', 'normal', and 'high' directly map to the "print-quality" enum values.

- "quality-percent" (integer(0:100)): RECOMMENDED relative quality level to support slider-style print quality selection. 'draft' = 25, 'normal' = 50, 'high' = 75.

- "quality-colorants" (type2 keyword): Colorants used for printing - 'all', 'black', 'cmy', 'cmyk'?

- "quality-color-accuracy" (type2 keyword): 'best', 'fast', 'normal'?

- "quality-resolution" (resolution): Minimum resolution required (2D only).

- "quality-image-sampling" (type2 keyword): 'auto', 'best', 'nearest-neighbor', 'bilinear', 'bicubic', etc.

- "quality-dimensional-accuracy" (collection): Minimum accuracy required in nanometers (3D only).

- "quality-strength" (integer(0:MAX)): Tensile strength in kilopascals (kPA) (3D only).

- Other member attributes? [Smith @ HP] - vendor extensions? or an attribute listing keywords that are attribute names of vendor-unique print quality related attributes, analogous to "print-quality-hints-supported"?

### Comments / Feedback

1. [Smith @ HP] This could provide an alternative for extending the "print-quality" attribute *and* also provide a container to replace the proposed "print-quality-hints-supported" attribute as well.
2. [Smith @ HP] We should consider the factors that contribute to users and operators offering different print quality levels.
   * Operators might be wanting to expose only certain quality levels to some users as a way to impose limits on the supplies those users can consume.
   * Users might be considering the "speed vs. quality" trade-off when choosing different print quality levels, if there are significant speed differences at different quality levels (resolution, half toning, etc.)
3. [Smith @ HP] Could design this to operate as a sort of quality-specific "preset", but the intention would be that it would be presented to the user as a print job choice, which is presented differently from the more general "preset" feature. An "expansion triangle" could expose the members individually. A sophisticated Client might provide a way to save modified value sets as a site-unique "print quality level".
