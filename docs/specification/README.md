This README explains the organization of documentation files for the VERS
specification.

*NB: References to "ECMA-xxx-VERS" will be updated soon to "ECMA-436" soon
including the https://github.com/Ecma-TC54/ECMA-xxx-VERS repository and the
related websites.*

# VERS specification documentation

There are two levels of VERS specification documentation:
- The `docs/specification/standard` folder has selected Markdown files with
  text that matches the content of [ECMA-436](https://ecma-tc54.github.io/ECMA-xxx-VERS/).
- The other files in the `docs/specification` folder are also
  specification documentation, but they are not part of the ECMA-436 Standard.
  These documents provide information to support implementation of the VERS
  Specification in tools or databases.

## ECMA-436 documentation
ECMA-436 is the official documentation for the the Version Range Specifier
(VERS) Standard. The source for this documentation is located at:
https://github.com/Ecma-TC54/ECMA-xxx-VERS/blob/main/spec.html. The text from
this HTML file is processed with Ecma tools to produce an HTML version at:
https://ecma-tc54.github.io/ECMA-xxx-VERS/.

We keep Markdown copies of selected ECMA-436 files in the
`docs/specification/standard/` folder because these are files that are likely
candidates for updates related to other changes in the `vers-spec` repo.
These files map to ECMA-436 1st Edition as follows:

- Clause 3 Normative references: `Clause-3-Normative-References.md`
- Clause 5 Package-URL specification: `Clause-5-Package-URL-Specification.md`

The text formatting in the `docs/specification/standard` files matches the
official text with some exceptions including:
- examples are left-justified, not centered, to avoid using HTML tags for
  centering
- italics are used instead of intra-document links
- some other formatting differences between the official Ecmarkup format and
  Markdown

The other ECMA-436 content is maintained directly in the
[ECMA-436 repo](https://github.com/Ecma-TC54/ECMA-xxx-VERS). This content
includes the following major sections:

- About this specification
- Introduction
- Clause 1 Scope
- Clause 2 Conformance
- Clause 4 Overview
- Clause 6 VERS Type Definition Schema
- Annex A (normative) VERS Type Definition

and the Bibliography, Colophon and Copyright sections.

*NB: The primary "source" content for Clause 6 and Annex A is the VERS `type`
definition schema - currently `schemas/vers-type-definition.schema-1.0.json` -
so we maintain the schema in the `vers-spec` repo and update Clause 6 and
Annex A as needed for submission of a new ECMA-436 edition to Ecma for
approval.*
