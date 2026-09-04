# OpenColink Licensing Policy

## Purpose

OpenColink uses a component- and release-specific licensing model. The
project owner decides whether each PL, PS, source, binary, bitstream,
documentation, or other deliverable is proprietary or released under Apache
License 2.0.

The project follows this model to make selected components available for open
use and collaboration while preserving the resources needed for continued
engineering, validation, documentation, and support. See
`OPEN_DEVELOPMENT_NOTE.md` for the non-binding community note.

This policy does not itself grant a commercial license. Commercial use of a
proprietary OpenColink material requires the applicable commercial agreement.

## Default Status

All project materials are proprietary OpenColink Commercial Materials unless
they are expressly designated as Apache-2.0 Materials under this policy.
Source visibility, public repository access, a shared build, API compatibility,
linking, packaging, or co-distribution with Apache-2.0 Materials does not
create an Apache-2.0 license for a proprietary material.

The presence of `LICENSES/Apache-2.0.txt` is not an Apache-2.0 designation for
any project material.

## Apache-2.0 Designation

An Apache-2.0 designation is effective only when all of the following are
true for a published release:

1. `OPEN_SOURCE_MANIFEST.yml` identifies the release tag, immutable Git commit,
   component name, applicable paths or artifacts, and `Apache-2.0` as the
   license.
2. Source files carry an `SPDX-License-Identifier: Apache-2.0` header or are
   covered by a directory-level Apache-2.0 license notice.
3. Binary artifacts, including EXE files, bitstreams, firmware images, and
   archives, have an adjacent `.license` file or release-note entry that names
   the artifact, version, SHA-256 digest, and Apache-2.0 license.
4. The release includes a readable copy of `LICENSES/Apache-2.0.txt` and any
   applicable third-party notices.
5. The preferred source form for every material represented as open source is
   available at the designated repository commit or through a stable public
   source location recorded in the manifest. An Apache-2.0 binary designation
   must identify the corresponding source location.

The release manifest is the authoritative scope record. The required headers
and artifact notices must agree with it.

## Scope of an Apache-2.0 Designation

An Apache-2.0 designation applies only to the exact component, path, artifact,
and release version recorded in the manifest. It does not automatically apply
to:

- other files in the same directory;
- other PL or PS components;
- later releases or new code;
- generated bitstreams, firmware, keys, tool configurations, or build outputs;
- private IP, third-party materials, or documentation not listed in the
  manifest.

## Published Apache-2.0 Materials

Once a material is expressly released under Apache License 2.0, that released
version remains subject to Apache License 2.0 for recipients who obtained it
under that license. The project owner will not use a later repository change,
release, or commercial agreement to withdraw those Apache-2.0 rights.

The project owner may independently choose the license for unpublished
materials and future releases, subject to the rights of all copyright holders,
third-party licenses, and any rights already granted for earlier releases.

## Proprietary Materials

Proprietary materials may include, without limitation, PL IP, HDL, XDC files,
Vivado project files, generated bitstreams, PS applications, firmware, EXE
files, libraries, keys, scripts, configuration, documentation, and hosted
services. A proprietary material may be distributed only under an applicable
OpenColink commercial agreement, evaluation agreement, or other written grant
from the project owner.

For a proprietary binary in a public release, provide an adjacent license
notice and state clearly in the release notes that the binary is not licensed
under Apache License 2.0.

`OpenColink-Commercial-License-Agreement-TEMPLATE.md` is a public,
non-binding reference template. It may be revised for a particular
authorization and does not grant a commercial license by itself. Commercial
rights arise only under a completed agreement and applicable Order Form for
the relevant Commercial Materials.

## Public Repository Hosting

Public repository access does not turn a proprietary material into an
Apache-2.0 Material. It does, however, make the hosted content visible and may
permit copying or forking through the hosting service under that service's
terms. Publicly hosted content must not be treated as confidential.

Do not place proprietary source, credentials, private keys, customer material,
or any material that requires confidential treatment in a public repository.
When a commercial component must remain undisclosed, keep its source in
private source management and distribute only the authorized binary, bitstream,
or other artifact under the applicable commercial agreement.

## Third-Party Materials

Third-party materials retain their own license terms. Do not list a
third-party material as Apache-2.0 or commercial unless the project owner has
the right to do so. Record applicable notices and redistribution conditions in
the release material that contains them.

## Contributions

No external contribution may be accepted into an Apache-2.0 or proprietary
OpenColink component without an applicable contributor agreement that gives
the project owner the rights required for the intended release model. A
contribution must identify its target component and intended license status.

## Release Procedure

When choosing to release a component under Apache License 2.0:

1. Identify the component and exact release commit.
2. Make the component's preferred source form available at that commit or add
   its stable public source location to the release record.
3. Add source headers or directory notices, and artifact-side notices for any
   released binaries.
4. Add the component, paths, artifact hashes, source location, and license to
   `OPEN_SOURCE_MANIFEST.yml`.
5. Include `LICENSES/Apache-2.0.txt` and applicable notices in the release.
6. Create an immutable release tag. Do not later alter that tag or delete its
   Apache-2.0 designation.

When releasing a proprietary component, do not add it to
`OPEN_SOURCE_MANIFEST.yml`. Include the applicable commercial license and
state its scope in the release notes or adjacent license file.

## Document Precedence

For a material expressly designated as Apache-2.0, Apache License 2.0 governs
the permissions for that material. For a proprietary material, the applicable
OpenColink commercial agreement governs. This policy explains how to determine
which category applies; it does not narrow rights granted by an applicable
open-source license.
